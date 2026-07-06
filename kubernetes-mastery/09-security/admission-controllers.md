# Admission Controllers — Gatekeeper & Kyverno

## Overview — the *Why* and *What*

RBAC decides **who** can do something. **Admission controllers** decide **whether a specific
request is allowed and well-formed** *after* authentication and authorization but *before* the
object is persisted to etcd. They are the last gate — the bouncer reading the manifest before
it's allowed into the cluster.

Two categories:

- **Mutating** admission — can **modify** an incoming object (inject a sidecar, add default
  labels, set `runAsNonRoot`).
- **Validating** admission — can **accept or reject** an object (block images from untrusted
  registries, require resource limits, forbid `:latest` tags).

Kubernetes ships with ~30 built-in controllers (e.g. `NamespaceLifecycle`, `ResourceQuota`,
`LimitRanger`, `PodSecurity`). For custom org policy you extend admission with **webhooks**,
most commonly via **OPA Gatekeeper** or **Kyverno**.

---

## Diagram — the admission pipeline

```mermaid
graph LR
    REQ["kubectl apply"] --> AUTHN["Authentication<br/>(who are you?)"]
    AUTHN --> AUTHZ["Authorization / RBAC<br/>(are you allowed?)"]
    AUTHZ --> MUT["Mutating Admission<br/>(modify the object)"]
    MUT --> SCHEMA["Schema Validation<br/>(is the YAML valid?)"]
    SCHEMA --> VAL["Validating Admission<br/>(does it meet policy?)"]
    VAL -->|"accepted"| ETCD[(Persisted to etcd)]
    VAL -->|"rejected"| DENY["Request denied<br/>error returned to user"]
```

Mutating webhooks always run **before** validating webhooks, so a mutation (e.g. adding a
default label) can then be checked by validation in the same request.

---

## Deep Dive — Gatekeeper vs Kyverno

### OPA Gatekeeper

Built on the Open Policy Agent engine. Policies are written in **Rego** (a declarative policy
language) and delivered as two objects:

- A **`ConstraintTemplate`** defines the reusable policy logic (the Rego) and a schema for
  parameters.
- A **`Constraint`** instantiates the template with concrete parameters and a scope (which
  kinds/namespaces it applies to).

Powerful and CNCF-graduated, but Rego has a learning curve.

### Kyverno

Kubernetes-native: policies are **YAML**, no new language. A single `ClusterPolicy` can
`validate`, `mutate`, or `generate` resources. Rules read like the manifests they govern,
which makes Kyverno the faster on-ramp for teams that don't want to learn Rego.

| | Gatekeeper | Kyverno |
|---|---|---|
| Policy language | Rego | YAML |
| Actions | validate, mutate | validate, mutate, **generate**, verifyImages |
| Learning curve | Higher | Lower |
| Audit mode | Yes (Constraints) | Yes (`Audit` vs `Enforce`) |

Both run as validating/mutating webhooks and both support a **dry-run/audit** mode so you can
see what *would* be blocked before you start enforcing.

---

## Hands-on — the same policy in both tools

**Goal:** reject any Pod whose containers don't set CPU/memory *limits*.

### Kyverno version (YAML policy)

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-resource-limits
spec:
  validationFailureAction: Enforce     # 'Audit' to warn only, 'Enforce' to block
  background: true
  rules:
    - name: check-container-limits
      match:
        any:
          - resources:
              kinds:
                - Pod
      validate:
        message: "CPU and memory limits are required on every container."
        pattern:
          spec:
            containers:
              - resources:
                  limits:
                    memory: "?*"       # ?* = any non-empty value
                    cpu: "?*"
```

### Gatekeeper version (ConstraintTemplate + Constraint)

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlimits
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLimits
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlimits
        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not container.resources.limits.cpu
          msg := sprintf("Container %v is missing a CPU limit", [container.name])
        }
        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not container.resources.limits.memory
          msg := sprintf("Container %v is missing a memory limit", [container.name])
        }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLimits
metadata:
  name: pods-must-have-limits
spec:
  enforcementAction: deny              # 'dryrun' to audit without blocking
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
```

### A mutating example (Kyverno) — inject a default label

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: add-team-label
spec:
  rules:
    - name: default-team-label
      match:
        any:
          - resources:
              kinds: ["Pod"]
      mutate:
        patchStrategicMerge:
          metadata:
            labels:
              +(team): "unassigned"   # +() = add only if not already present
```

Install either engine with Helm before applying policies:

```bash
# Kyverno
helm install kyverno kyverno/kyverno -n kyverno --create-namespace

# Gatekeeper
helm install gatekeeper gatekeeper/gatekeeper -n gatekeeper-system --create-namespace
```

---

## Verify & Troubleshoot

```bash
# Prove enforcement: this Pod has no limits and should be REJECTED
kubectl run bad --image=nginx --restart=Never
#   Error from server: admission webhook denied the request:
#   "CPU and memory limits are required on every container."

# Kyverno: see policies and per-resource results
kubectl get clusterpolicy
kubectl get policyreport -A          # what passed/failed cluster-wide

# Gatekeeper: see constraints and current violations (audit)
kubectl get constraints
kubectl get k8srequiredlimits pods-must-have-limits -o yaml | grep -A20 status

# Inspect the webhook registrations themselves
kubectl get validatingwebhookconfigurations
kubectl get mutatingwebhookconfigurations
```

**Common pitfalls:**

1. **Webhook down = cluster wedged.** A webhook with `failurePolicy: Fail` that becomes
   unavailable can block *all* matching API writes. Exempt `kube-system`, scope narrowly, and
   consider `failurePolicy: Ignore` for non-critical policies.
2. **Enforce before audit.** Always run in `Audit`/`dryrun` first, read the reports, fix
   existing violations, *then* switch to `Enforce`/`deny`.
3. **Ordering surprises.** Mutations run before validation — a validating policy sees the
   mutated object, not the original.
4. **Namespace exclusions.** Forgetting to exclude system namespaces can prevent core
   components from starting.
