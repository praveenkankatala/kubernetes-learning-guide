# Network Policies — Micro-segmentation

## Overview — the *Why* and *What*

By default, Kubernetes networking is completely flat and open: **every Pod can reach every
other Pod** in the cluster. That means a compromised frontend container can freely probe your
production database, and a stray test Pod can reach services it should never touch.

A **NetworkPolicy** is a firewall for Pods. It uses labels (not IPs, since Pods are mortal) to
declare exactly which traffic is allowed in (`ingress`) and out (`egress`). Applied well, it
gives you **zero-trust micro-segmentation**: nothing talks to anything unless explicitly
permitted.

Cloud analogy: a NetworkPolicy is an AWS Security Group / Azure NSG, but attached to Pods by
label instead of to VMs by ENI.

---

## Diagram — default-open vs segmented

```mermaid
graph TB
    subgraph "Default (no policy) — everything reachable"
        F1[frontend] --> B1[backend]
        T1[test-pod] -->|"can reach!"| DB1[(database)]
        F1 -->|"can reach!"| DB1
    end
    subgraph "With NetworkPolicy — least privilege"
        F2[frontend] --> B2[backend]
        B2 --> DB2[(database)]
        T2[test-pod] -.->|"BLOCKED"| DB2
        F2 -.->|"BLOCKED"| DB2
    end
```

**The switch-flip behavior:** a Pod with **no** NetworkPolicy selecting it accepts all
traffic. The moment **any** policy selects it for a direction (ingress or egress), that Pod
becomes **default-deny** for that direction — only explicitly allowed traffic passes.

---

## Deep Dive — anatomy of a policy

A NetworkPolicy (`networking.k8s.io/v1`) has:

- **`podSelector`** — which Pods this policy applies to (empty `{}` = all Pods in the
  namespace).
- **`policyTypes`** — `Ingress`, `Egress`, or both. This is what "turns on" default-deny for a
  direction.
- **`ingress`** — a list of allowed *sources* (`from`) and `ports`.
- **`egress`** — a list of allowed *destinations* (`to`) and `ports`.

**The three peer selectors** inside `from`/`to`:

| Selector | Matches |
|---|---|
| `podSelector` | Pods (in the same namespace) with matching labels |
| `namespaceSelector` | All Pods in namespaces with matching labels |
| `ipBlock` | A CIDR range (with optional `except`) — for external IPs |

**Critical AND/OR nuance:** within a single `from` entry, `podSelector` **and**
`namespaceSelector` combine with logical **AND** (Pods matching the label *in* the matching
namespaces). Put them in **separate** `from` list items to get **OR**. This trips up almost
everyone once.

⚠️ **CNI requirement:** Kubernetes stores NetworkPolicies but does **not** enforce them itself.
You need a policy-aware CNI plugin — **Calico**, **Cilium**, or similar. With a basic CNI like
Flannel, policies are accepted but silently ignored.

---

## Hands-on — a zero-trust namespace

### Step 1: default-deny all ingress and egress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}                    # selects every Pod in the namespace
  policyTypes:
    - Ingress
    - Egress
  # No ingress/egress rules => nothing allowed. Full lockdown.
```

### Step 2: allow DNS egress (almost everything needs this)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector: {}      # kube-dns lives in kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### Step 3: allow frontend → backend, and backend → database only

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-from-frontend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend               # this policy guards the backend Pods
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend      # ONLY frontend Pods may connect
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-allow-from-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend       # ONLY backend may reach the DB
      ports:
        - protocol: TCP
          port: 5432
  egress:
    - to:
        - ipBlock:
            cidr: 10.0.50.0/24   # e.g. the managed backup service subnet
      ports:
        - protocol: TCP
          port: 5432
```

---

## Verify & Troubleshoot

```bash
# List policies and see which Pods they select
kubectl get networkpolicy -n production
kubectl describe networkpolicy backend-allow-from-frontend -n production

# Prove enforcement: exec into a Pod that SHOULD be blocked and try to connect
kubectl run tester --image=nicolaka/netshoot -n production --rm -it -- \
  curl --max-time 5 http://database:5432
# Expected with a correct policy: connection times out / is refused

# Confirm the allowed path still works from the frontend
kubectl exec -n production deploy/frontend -- \
  curl --max-time 5 http://backend:8080/health

# Check your CNI actually enforces policy (Calico example)
kubectl get pods -n kube-system | grep -E "calico|cilium"
```

**Common pitfalls:**

1. **No policy-aware CNI** → everything you write is ignored. Verify Calico/Cilium is running.
2. **Forgetting egress DNS** → after a default-deny-egress, Pods can't resolve names and every
   connection fails with a DNS error. Always allow UDP/TCP 53 to kube-system.
3. **AND vs OR mistake** → combining `namespaceSelector` and `podSelector` in one `from` item
   means "that Pod label *in* that namespace," not "either." Split into two items for OR.
4. **Policies are additive** → there's no explicit "deny" rule; you deny by *not allowing*.
   Multiple policies selecting a Pod union their allow-lists.
