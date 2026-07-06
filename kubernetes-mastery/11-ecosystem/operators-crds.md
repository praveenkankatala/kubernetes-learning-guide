# The Operator Pattern & CRDs

## Overview — the *Why* and *What*

Kubernetes ships with built-in objects (Pod, Deployment, Service). But what if you want the
cluster to understand *your* domain — a `PostgresCluster`, a `KafkaTopic`, an `MLJob`? Two
features let you extend the Kubernetes API itself:

- **Custom Resource Definitions (CRDs)** — teach the API server a **new kind** of object. After
  applying a CRD, `kubectl get postgresclusters` just works, with the same RBAC, validation,
  and storage as native objects.
- **Operators** — a custom **controller** that watches those custom resources and runs a
  reconciliation loop encoding **operational knowledge**. It's how you automate the tasks a
  human SRE would otherwise do by hand: provisioning, backups, failover, upgrades.

> An Operator = a CRD (the *what*) + a controller (the *how*). It packages a human operator's
> runbook as software that runs continuously inside the cluster.

Cloud analogy: an Operator is like an AWS service team's automation — but running in your
cluster, managing your custom infrastructure.

---

## Diagram — the Operator reconciliation loop

```mermaid
graph TB
    USER["kubectl apply -f mydb.yaml<br/>(a custom resource)"] --> API["kube-apiserver"]
    API --> ETCD[(etcd)]
    API -->|"watch event"| OP["Operator (custom controller)"]
    OP --> RECON{"Reconcile:<br/>compare desired vs actual"}
    RECON -->|"create/update"| RES["Managed resources<br/>StatefulSet, Service, Secret,<br/>PVCs, external cloud DB..."]
    RES -->|"observed state"| OP
    OP -->|"update .status"| API
    RECON -->|"already matches"| WAIT["requeue / wait for next event"]
```

The loop is identical in spirit to how the built-in Deployment controller works — watch,
diff, act, update status, repeat. You're just adding controllers for *your* objects.

---

## Deep Dive — building blocks

### The CRD

A CRD defines: the API group/version, the plural/singular/kind names, the **scope**
(`Namespaced` or `Cluster`), and an **OpenAPI v3 schema** that validates the `spec` of every
custom resource. The schema is what lets the API server reject a malformed custom resource just
like it would a malformed Pod.

Useful CRD extras:

- **`subresources.status`** — separates `spec` (user-owned) from `status` (controller-owned).
- **`additionalPrinterColumns`** — custom columns in `kubectl get` output.
- **`versions`** with conversion webhooks — evolve the schema over time.

### The controller / Operator

Written most often in Go with **kubebuilder** or the **Operator SDK** (Ansible- and
Helm-based operators also exist for simpler cases). It runs as a Deployment in the cluster with
a ServiceAccount granting it RBAC over the resources it manages. The core is a `Reconcile()`
function: given the name of a changed custom resource, make the world match its `spec`.

### The Operator Maturity Model (capability levels)

1. Basic install
2. Seamless upgrades
3. Full lifecycle (backup, failover)
4. Deep insights (metrics, alerts)
5. Autopilot (auto-scaling, auto-tuning, auto-remediation)

Real-world examples: the **Prometheus Operator** (`ServiceMonitor`, `PrometheusRule`), the
**CloudNativePG**/**Zalando Postgres** operators, **Strimzi** for Kafka, and **cert-manager**
(`Certificate`, `Issuer`).

---

## Hands-on — a CRD + a custom resource

### 1. Define a new kind with `kubectl`

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backupjobs.ops.example.com     # must be <plural>.<group>
spec:
  group: ops.example.com
  scope: Namespaced
  names:
    plural: backupjobs
    singular: backupjob
    kind: BackupJob
    shortNames: ["bj"]
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["schedule", "target"]
              properties:
                schedule:
                  type: string
                  description: "Cron expression for the backup"
                target:
                  type: string
                  description: "Datastore to back up"
                retentionDays:
                  type: integer
                  minimum: 1
                  default: 7
            status:
              type: object
              properties:
                lastRun:
                  type: string
                phase:
                  type: string
      subresources:
        status: {}
      additionalPrinterColumns:
        - name: Schedule
          type: string
          jsonPath: .spec.schedule
        - name: Target
          type: string
          jsonPath: .spec.target
        - name: Phase
          type: string
          jsonPath: .status.phase
```

### 2. Now create instances of your new kind

```yaml
apiVersion: ops.example.com/v1
kind: BackupJob
metadata:
  name: nightly-db-backup
  namespace: production
spec:
  schedule: "0 2 * * *"
  target: "postgres-primary"
  retentionDays: 30
```

```bash
kubectl apply -f backupjob-crd.yaml
kubectl apply -f nightly-backup.yaml

# The custom kind behaves like any native object:
kubectl get backupjobs -n production          # uses your printer columns
kubectl get bj -A                             # shortname works too
kubectl describe backupjob nightly-db-backup -n production
```

At this point the CRD **stores** custom resources but nothing acts on them — you'd deploy an
Operator (the controller) to watch `BackupJob` objects and actually run backups. For real
workloads, install an existing operator via Helm rather than writing one:

```bash
# Example: install the Prometheus Operator's CRDs + controller
helm install kube-prometheus prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl get crds | grep monitoring.coreos.com   # ServiceMonitor, PrometheusRule, etc.
```

---

## Verify & Troubleshoot

```bash
# List all CRDs installed in the cluster (operators register theirs here)
kubectl get crds
kubectl get crd backupjobs.ops.example.com -o yaml | grep -A20 "openAPIV3Schema"

# Confirm the API server now serves your custom kind
kubectl api-resources | grep backupjob

# Validation in action: a bad spec is REJECTED by the schema
kubectl apply -f - <<'EOF'
apiVersion: ops.example.com/v1
kind: BackupJob
metadata: { name: bad, namespace: production }
spec: { schedule: "0 2 * * *" }     # missing required 'target'
EOF
#   error: BackupJob.ops.example.com "bad" is invalid:
#   spec.target: Required value

# Watch an operator's own logs when your custom resource isn't being acted on
kubectl logs -n <operator-ns> deploy/<operator-name> -f

# Check the operator's RBAC — the #1 reason reconciliation silently fails
kubectl auth can-i create statefulsets \
  --as=system:serviceaccount:<operator-ns>:<operator-sa>
```

**Common pitfalls:**

1. **CRD applied but no controller** → custom resources just sit in etcd doing nothing. A CRD
   without an Operator is inert storage.
2. **Deleting a CRD deletes all its instances** → removing a CRD cascades to every custom
   resource of that kind. Handle with care in production.
3. **Operator RBAC too narrow** → reconciliation fails silently; the operator can't create the
   resources it manages. Check `kubectl auth can-i --as` the operator's ServiceAccount.
4. **Schema too loose** → without a strict `openAPIV3Schema`, users submit invalid specs that
   only fail deep in reconciliation. Validate at the API layer with `required` and types.
5. **Finalizer deadlocks** → an operator that sets a finalizer but crashes can block deletion.
   Know how to inspect and (carefully) clear a stuck finalizer.
