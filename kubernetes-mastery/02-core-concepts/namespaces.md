# Namespaces

## Overview — the *Why* and *What*

A **Namespace** carves one physical cluster into multiple isolated **virtual clusters**. As
soon as multiple teams or multiple environments (dev/staging/prod) share a cluster, dumping
everything into one bucket becomes chaos. Namespaces solve four distinct problems:

1. **Name scoping** — object names only need to be unique *within* a namespace, so two teams
   can both have a `web-server` Deployment without colliding.
2. **Environment separation** — run `dev`, `staging`, and `prod` on one cluster, isolated.
3. **Resource quotas** — cap how much CPU/memory/objects a namespace can consume so one team
   can't starve another.
4. **Access control** — RBAC is applied per-namespace, so juniors get full rights in `dev`
   and read-only (or nothing) in `prod`.

Cloud analogy: a Namespace is loosely like an AWS **VPC** or an Azure **Resource Group** —
a logical grouping boundary.

> ⚠️ Namespaces are **not** a hard security boundary by themselves. Pods in different
> namespaces can still reach each other over the network unless you add
> [NetworkPolicies](../04-networking/services.md). Namespaces scope *names, quotas, and RBAC*,
> not network traffic.

---

## Diagram — one cluster, many namespaces

```mermaid
graph TB
    subgraph Cluster["Single Physical Cluster"]
        subgraph NSdev["namespace: dev"]
            D1["Deployment: web-server"]
            D2["Service: web"]
            DQ["ResourceQuota: 4 CPU / 8Gi"]
        end
        subgraph NSprod["namespace: prod"]
            P1["Deployment: web-server"]
            P2["Service: web"]
            PQ["ResourceQuota: 16 CPU / 64Gi"]
        end
        subgraph NSsys["namespace: kube-system"]
            S1["CoreDNS"]
            S2["kube-proxy"]
        end
    end
```

Fully-qualified DNS makes the isolation concrete. A Service `web` resolves as:

```
web.dev.svc.cluster.local      # the dev copy
web.prod.svc.cluster.local     # the prod copy
```

---

## Deep Dive — namespaced vs cluster-scoped objects

Not everything lives in a namespace. Know the split:

| Namespaced (live inside a namespace) | Cluster-scoped (global) |
|--------------------------------------|-------------------------|
| Pods, Deployments, ReplicaSets | Nodes |
| Services, Ingresses, Endpoints | PersistentVolumes |
| ConfigMaps, Secrets | StorageClasses |
| ServiceAccounts, Roles, RoleBindings | ClusterRoles, ClusterRoleBindings |
| ResourceQuotas, LimitRanges | Namespaces themselves |
| Jobs, CronJobs, PVCs | IngressClasses, PriorityClasses |

List them for yourself:

```bash
kubectl api-resources --namespaced=true      # namespaced kinds
kubectl api-resources --namespaced=false     # cluster-scoped kinds
```

### The built-in namespaces

| Namespace | Purpose |
|-----------|---------|
| `default` | Where objects go if you don't specify a namespace |
| `kube-system` | The control plane's own components (DNS, proxy, controllers) — **never** put your apps here |
| `kube-public` | Readable by everyone (even unauthenticated); used for cluster info |
| `kube-node-lease` | Node heartbeat `Lease` objects for fast failure detection |

### `ResourceQuota` vs `LimitRange` — don't confuse them

- **`ResourceQuota`** — an **aggregate** cap for the whole namespace ("this namespace may
  use at most 8 CPU total and hold at most 20 pods").
- **`LimitRange`** — **per-object defaults and bounds** ("each container defaults to 256Mi
  and may not request more than 1Gi"). LimitRange also *forces* pods to declare requests/limits
  when a ResourceQuota requires them.

They complement each other: LimitRange sets per-pod defaults so pods don't get rejected by
the namespace-wide ResourceQuota.

---

## Hands-on — a fully governed namespace

This single manifest creates a namespace, an aggregate quota, and per-container defaults.

```yaml
# ---------------------------------------------------------------
# 1. The namespace itself
# ---------------------------------------------------------------
apiVersion: v1
kind: Namespace
metadata:
  name: team-payments
  labels:
    team: payments
    environment: dev
---
# ---------------------------------------------------------------
# 2. Aggregate cap for the ENTIRE namespace
# ---------------------------------------------------------------
apiVersion: v1
kind: ResourceQuota
metadata:
  name: payments-quota
  namespace: team-payments
spec:
  hard:
    requests.cpu: "4"           # sum of all container CPU requests ≤ 4 cores
    requests.memory: 8Gi        # sum of all memory requests ≤ 8Gi
    limits.cpu: "8"             # sum of all CPU limits ≤ 8 cores
    limits.memory: 16Gi         # sum of all memory limits ≤ 16Gi
    pods: "20"                  # at most 20 pods
    services: "10"
    persistentvolumeclaims: "5"
    count/deployments.apps: "10"
---
# ---------------------------------------------------------------
# 3. Per-container defaults & bounds (so pods satisfy the quota)
# ---------------------------------------------------------------
apiVersion: v1
kind: LimitRange
metadata:
  name: payments-limits
  namespace: team-payments
spec:
  limits:
    - type: Container
      default:                  # applied as LIMITS if a container omits them
        cpu: "500m"
        memory: 512Mi
      defaultRequest:           # applied as REQUESTS if a container omits them
        cpu: "250m"
        memory: 256Mi
      max:                      # a container may not exceed these
        cpu: "1"
        memory: 1Gi
      min:                      # a container must request at least these
        cpu: "50m"
        memory: 64Mi
```

### Deploy

```bash
kubectl apply -f governed-namespace.yaml
```

---

## Verify & Troubleshoot

### Inspect namespaces & their governance

```bash
kubectl get namespaces                                  # or: kubectl get ns
kubectl describe namespace team-payments

# See current quota usage vs limits (the "used / hard" columns are what matter)
kubectl get resourcequota -n team-payments
kubectl describe resourcequota payments-quota -n team-payments

kubectl describe limitrange payments-limits -n team-payments
```

### Work inside a namespace without `-n` every time

```bash
# Set the namespace on your current context so it becomes the default
kubectl config set-context --current --namespace=team-payments

# Verify which namespace your context now targets
kubectl config view --minify | grep namespace:
```

### Test the quota actually enforces

```bash
# Try to create a pod with no resource requests — LimitRange fills defaults;
# if you exceed the ResourceQuota totals, the API server rejects it.
kubectl run over -n team-payments --image=nginx \
  --requests='cpu=5' 2>&1     # will be rejected: exceeds requests.cpu quota
```

### See everything in a namespace at once

```bash
kubectl get all -n team-payments
```

### Common failure modes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `pods "x" is forbidden: exceeded quota` | Namespace ResourceQuota is full | scale down, delete unused objects, or raise the quota |
| `must specify requests.cpu` when creating pods | Quota requires requests but pod omits them | add a `LimitRange` with `defaultRequest`, or set requests explicitly |
| Deleting a namespace hangs in `Terminating` | A finalizer on a contained resource is stuck | `kubectl get ns <name> -o json` → inspect/remove finalizers; delete the blocking resource |
| Objects "disappeared" | You're looking in the wrong namespace | add `-A` (all namespaces) or `-n <name>` |

### Delete (removes everything inside it)

```bash
kubectl delete namespace team-payments      # cascades to ALL objects in it
```
