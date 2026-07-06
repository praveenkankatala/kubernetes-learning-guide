# RBAC — Role-Based Access Control

## Overview — the *Why* and *What*

RBAC is Kubernetes' authorization system: it decides **who** is allowed to do **what** on
**which** resources. The API server is default-deny — if no rule grants an action, it's
forbidden. In a multi-tenant cluster, RBAC is the primary boundary that stops one team (or a
compromised Pod) from touching another team's workloads or reading their Secrets.

The mental model is four objects working in two pairs:

- **Rules** live in a `Role` (namespaced) or `ClusterRole` (cluster-wide). A Role is just a
  list of permissions — it grants nothing until it's bound.
- **Bindings** attach a Role to a **subject** via a `RoleBinding` (namespaced) or
  `ClusterRoleBinding` (cluster-wide). Subjects are Users, Groups, or ServiceAccounts.

Cloud analogy: Roles are IAM policies, bindings are IAM policy attachments, and
ServiceAccounts are IAM roles for workloads.

---

## Diagram — how the four objects connect

```mermaid
graph LR
    subgraph "Permissions (WHAT)"
        R["Role<br/>(namespaced rules)"]
        CR["ClusterRole<br/>(cluster-wide rules)"]
    end
    subgraph "Bindings (WHO gets WHAT)"
        RB["RoleBinding<br/>(grants in one namespace)"]
        CRB["ClusterRoleBinding<br/>(grants cluster-wide)"]
    end
    subgraph "Subjects (WHO)"
        U["User / Group<br/>(humans, via external IdP)"]
        SA["ServiceAccount<br/>(Pods / robots)"]
    end

    R --> RB
    CR --> RB
    CR --> CRB
    RB --> U
    RB --> SA
    CRB --> U
    CRB --> SA
```

**Key combination trick:** a `RoleBinding` can reference a `ClusterRole`. This lets you define
a reusable permission set *once* (as a ClusterRole) and grant it *scoped to a single namespace*
(via a RoleBinding) — the standard way to give a team admin rights in just their namespace.

---

## Deep Dive — the pieces

### Verbs and resources

A rule combines an `apiGroups`, `resources`, and `verbs` list:

| Verb | Meaning |
|---|---|
| `get`, `list`, `watch` | Read (single, collection, stream) |
| `create`, `update`, `patch` | Write |
| `delete`, `deletecollection` | Remove |
| `*` | All verbs (avoid in least-privilege designs) |

`apiGroups: [""]` is the **core** group (pods, services, configmaps, secrets). Named groups
like `apps`, `batch`, `networking.k8s.io` cover other kinds. You can also restrict to specific
objects by name with `resourceNames`.

### Role vs ClusterRole

- **Role** — permissions confined to **one namespace**. Can only reference namespaced
  resources.
- **ClusterRole** — cluster-scoped. Required for (a) cluster-scoped resources (nodes, PVs,
  namespaces themselves), (b) `/healthz`-style non-resource URLs, or (c) granting the same
  permissions across *all* namespaces.

### RoleBinding vs ClusterRoleBinding

- **RoleBinding** — grants within a single namespace (even if it references a ClusterRole).
- **ClusterRoleBinding** — grants across the whole cluster. Powerful; use sparingly.

### Subjects: humans vs robots

- **Users/Groups** — Kubernetes has **no built-in user database**. Identity comes from an
  external system (client certs, OIDC/an IdP like Azure AD or Google, or the cloud's IAM). RBAC
  only decides what an already-authenticated identity can do.
- **ServiceAccounts** — the identity **Pods** use to call the API. Every namespace has a
  `default` ServiceAccount; best practice is to create a dedicated one per workload with
  exactly the permissions it needs.

---

## Hands-on — least-privilege for an app + a human

### A ServiceAccount that can only read ConfigMaps in its namespace

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: config-reader
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: configmap-reader
  namespace: production
rules:
  - apiGroups: [""]                 # core API group
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"] # read-only, no write/delete
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: config-reader-binding
  namespace: production
subjects:
  - kind: ServiceAccount
    name: config-reader
    namespace: production
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
```

Attach the ServiceAccount to a Pod so its workload runs with those exact rights:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: reader-app
  namespace: production
spec:
  serviceAccountName: config-reader   # Pod authenticates to the API as this SA
  automountServiceAccountToken: true  # set false if the Pod never calls the API
  containers:
    - name: app
      image: nginx:1.27.3
      resources:
        requests:
          cpu: "50m"
          memory: "64Mi"
```

### Namespace-scoped admin for a team, from a reusable ClusterRole

```yaml
# Reuse the built-in 'admin' ClusterRole but scope it to ONE namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: team-a-admins
  namespace: team-a
subjects:
  - kind: Group
    name: "team-a-devs"              # comes from your OIDC/IdP claims
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: admin                        # built-in, aggregated admin permissions
  apiGroup: rbac.authorization.k8s.io
```

---

## Verify & Troubleshoot

```bash
# The single most useful RBAC command — test a permission
kubectl auth can-i list secrets --namespace production
kubectl auth can-i create deployments --namespace team-a

# Test as another identity (impersonation) — invaluable for debugging
kubectl auth can-i get pods \
  --as=system:serviceaccount:production:config-reader -n production
kubectl auth can-i '*' '*' --as=jane@example.com

# List every binding and role in a namespace
kubectl get roles,rolebindings -n production
kubectl get clusterroles,clusterrolebindings

# Inspect exactly what a Role grants
kubectl describe role configmap-reader -n production

# Find which subjects hold a given ClusterRole
kubectl get clusterrolebindings -o wide | grep cluster-admin
```

**Common pitfalls:**

1. **`roleRef` is immutable.** To change which Role a binding points at, delete and recreate
   the binding.
2. **Wrong subject namespace.** A ServiceAccount subject must specify its `namespace`; omitting
   it silently fails to match.
3. **Over-broad `cluster-admin`.** Binding `cluster-admin` to a Group is the #1 cause of
   privilege sprawl. Prefer namespaced RoleBindings to the built-in `edit`/`view`/`admin`
   ClusterRoles.
4. **Forgotten default SA.** If you don't set `serviceAccountName`, the Pod uses the namespace
   `default` SA — audit what that SA can do, and set `automountServiceAccountToken: false` for
   Pods that never call the API to shrink the attack surface.
