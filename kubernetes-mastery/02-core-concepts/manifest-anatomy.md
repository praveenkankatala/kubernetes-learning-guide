# Manifest Anatomy — Every Field, Explained

## Overview — the *Why* and *What*

Every object you create in Kubernetes — a Pod, a Deployment, a Service — is declared in a
**manifest**: a YAML (or JSON) document that describes your **desired state**. Understanding
the anatomy of a manifest is the single highest-leverage skill in Kubernetes, because *every*
object shares the same four top-level keys. Learn them once, apply them everywhere.

> A manifest is a work order handed to the API server. You describe **what** you want; the
> control plane figures out **how** to make reality match.

Cloud analogy: a manifest is to Kubernetes what a Terraform resource block is to AWS — a
declarative description of intent that a reconciler drives toward.

---

## Diagram — the universal skeleton

```mermaid
graph TB
    ROOT["Kubernetes Object"]
    AV["apiVersion<br/>(which API group + version)"]
    K["kind<br/>(what type of object)"]
    M["metadata<br/>(name, namespace, labels, annotations)"]
    S["spec<br/>(desired state — YOU write this)"]
    ST["status<br/>(actual state — KUBERNETES writes this)"]

    ROOT --> AV
    ROOT --> K
    ROOT --> M
    ROOT --> S
    ROOT --> ST

    M --> M1["name"]
    M --> M2["namespace"]
    M --> M3["labels"]
    M --> M4["annotations"]
    M --> M5["ownerReferences"]
```

The four keys you always write are `apiVersion`, `kind`, `metadata`, and `spec`.
`status` is **read-only** — the control plane owns it. Never set it by hand.

---

## Deep Dive — the four top-level keys

### 1. `apiVersion` — which API contract to use

Tells the API server which **API group** and **version** to validate against. The format is
`group/version`, except for the *core* group (Pods, Services, ConfigMaps) which has no group
prefix — it's just `v1`.

| Object | apiVersion | Notes |
|---|---|---|
| Pod, Service, ConfigMap, Secret, Namespace | `v1` | Core group, no prefix |
| Deployment, ReplicaSet, StatefulSet, DaemonSet | `apps/v1` | The workloads group |
| Job, CronJob | `batch/v1` | Batch group |
| Ingress, NetworkPolicy | `networking.k8s.io/v1` | Networking group |
| Role, RoleBinding, ClusterRole | `rbac.authorization.k8s.io/v1` | RBAC group |
| HorizontalPodAutoscaler | `autoscaling/v2` | Autoscaling group |

Version suffixes signal maturity: `v1alpha1` (experimental, may change), `v1beta1`
(reasonably stable), `v1` (stable, backward-compatible). Find the right value with:

```bash
kubectl api-resources        # lists every kind + its apiVersion + short name
kubectl explain deployment   # shows the apiVersion at the top of the docs
```

### 2. `kind` — what type of object

The `kind` is the object type in PascalCase: `Pod`, `Deployment`, `Service`, `Ingress`. The
`(apiVersion, kind)` pair uniquely identifies the schema the object is validated against.

### 3. `metadata` — identity and organization

| Field | Purpose |
|---|---|
| `name` | Unique name **within a namespace** for this kind. Required. DNS-compatible (lowercase, `-`). |
| `namespace` | Which virtual partition the object lives in. Defaults to `default` if omitted. |
| `labels` | Key/value tags used by selectors to *find and group* objects. This is the glue. |
| `annotations` | Key/value metadata for *tools and humans* — not used for selection (e.g., change-cause, ingress config, sidecar hints). |
| `ownerReferences` | Links a child to its parent (e.g., a Pod owned by a ReplicaSet). Enables cascading deletion. Usually set automatically. |
| `finalizers` | Keys that block deletion until a controller finishes cleanup. |
| `resourceVersion` | Optimistic-concurrency token; used internally to detect conflicting writes. |

**Labels vs annotations** is a classic interview point: labels are for *machines to select on*
(and must be short, valid values); annotations are for *arbitrary metadata* (can be long, can
hold JSON) and are never used by selectors.

### 4. `spec` — the desired state (you write this)

The `spec` is where the real work is. Its shape depends entirely on the `kind`. A `Pod` spec
lists containers; a `Service` spec lists ports and a selector; a `Deployment` spec wraps a Pod
template plus replica count and strategy. When you don't know a field, ask the API itself:

```bash
kubectl explain pod.spec                       # top-level pod spec fields
kubectl explain pod.spec.containers            # container-level fields
kubectl explain deployment.spec.strategy --recursive   # every nested field
```

### 5. `status` — the actual state (Kubernetes writes this)

Continuously updated by controllers to reflect reality: how many replicas are ready, which
node a Pod landed on, current conditions. You **read** it (via `kubectl get -o yaml` or
`describe`); you never author it.

---

## Hands-on — a fully annotated, production-shaped manifest

This single Deployment manifest exercises nearly every common field. Every line is real and
deployable — no placeholders.

```yaml
apiVersion: apps/v1                 # API group 'apps', version 'v1'
kind: Deployment                    # object type
metadata:
  name: web                         # unique name within the namespace
  namespace: production             # virtual partition; must already exist
  labels:                           # tags on the Deployment object itself
    app: web
    tier: frontend
    team: platform
  annotations:                      # metadata for humans/tools, not selectors
    kubernetes.io/change-cause: "Initial rollout v1.0.0"
    contact: "platform-team@example.com"
spec:
  replicas: 3                       # desired number of Pods
  revisionHistoryLimit: 10          # keep 10 old ReplicaSets for rollback
  selector:                         # HOW the Deployment finds its Pods
    matchLabels:
      app: web                      # must match template.metadata.labels below
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                   # up to 1 extra Pod during rollout
      maxUnavailable: 0             # never drop below desired capacity
  template:                         # the Pod TEMPLATE — a Pod spec in miniature
    metadata:
      labels:
        app: web                    # Pods get these labels; selector matches them
        tier: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:1.27.3       # pinned tag, never 'latest' in production
          ports:
            - name: http
              containerPort: 80
          resources:                # requests = guarantee, limits = hard cap
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          env:
            - name: APP_ENV
              value: "production"
      terminationGracePeriodSeconds: 30
```

Apply and inspect:

```bash
# The namespace must exist first
kubectl create namespace production

# Apply with server-side dry-run to validate WITHOUT creating anything
kubectl apply -f web-deployment.yaml --dry-run=server

# Real apply
kubectl apply -f web-deployment.yaml

# See the full object INCLUDING the status Kubernetes filled in
kubectl get deployment web -n production -o yaml | less
```

---

## Verify & Troubleshoot

```bash
# Validate a manifest's schema locally without a cluster round-trip
kubectl apply -f web-deployment.yaml --dry-run=client -o yaml

# Explain any field you don't recognize
kubectl explain deployment.spec.template.spec.containers.resources

# Diff a manifest against the live cluster BEFORE applying (catches drift)
kubectl diff -f web-deployment.yaml

# Common error: selector doesn't match template labels
#   "selector does not match template labels"
#   Fix: spec.selector.matchLabels must be a subset of spec.template.metadata.labels

# Common error: wrong apiVersion
#   "no matches for kind X in version Y"
#   Fix: run `kubectl api-resources | grep -i X` to find the correct apiVersion

# Common error: immutable field change
#   "field is immutable" (e.g., changing a Deployment's selector)
#   Fix: delete and recreate the object; selectors cannot be edited in place
```

**Field-ordering myth:** YAML keys can appear in any order — `spec` before `metadata` is
valid. Convention keeps them in `apiVersion → kind → metadata → spec` order purely for
readability. What matters is nesting and indentation (spaces, never tabs).
