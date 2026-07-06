# Labels & Selectors

## Overview — the *Why* and *What*

**Labels** and **Selectors** are the glue that holds Kubernetes together. Because a cluster
runs thousands of ephemeral pods with constantly-changing IPs, Kubernetes never tracks
objects by IP or exact name. It tracks them by **labels** — key/value tags you attach to
objects — and queries them with **selectors**.

- A **Label** is a key/value pair stuck onto an object (like a name tag / hashtag).
- A **Selector** is a query that finds all objects matching a set of labels (like shouting
  "everyone wearing the *night-shift* tag, step forward").

This decoupling is what lets a Service keep routing traffic even as the pods behind it are
destroyed and recreated — the new pods just need the right label, and the Service finds them.

> **Annotations** are the sibling of labels: same key/value shape, but for *non-identifying
> metadata* you never select on (build info, contact email, tooling config). Rule of thumb:
> **label** what you select/filter on; **annotate** everything else.

---

## Diagram — how selectors bind objects to pods

```mermaid
graph TB
    subgraph Selectors
        SVC["Service<br/>selector: app=web, tier=frontend"]
        DEP["Deployment<br/>selector: app=web"]
    end

    subgraph Pods["Pods (each carries labels)"]
        P1["Pod 1<br/>app=web, tier=frontend, ver=v2"]
        P2["Pod 2<br/>app=web, tier=frontend, ver=v2"]
        P3["Pod 3<br/>app=web, tier=frontend, ver=v1"]
        P4["Pod 4<br/>app=db, tier=backend"]
    end

    SVC -->|"matches"| P1
    SVC -->|"matches"| P2
    SVC -->|"matches"| P3
    SVC -.->|"no match (app=db)"| P4
    DEP -->|"manages"| P1 & P2 & P3
```

```
   Label (name tag)                 Selector (search query)
   ────────────────                 ───────────────────────
   app: web            ◄────────►   "give me all pods where app=web"
   tier: frontend                   "...AND tier IN (frontend)"
   environment: prod                "...AND environment NOT IN (dev)"
```

---

## Deep Dive — label rules & syntax

### Valid label keys and values

- **Key** may have an optional DNS-subdomain **prefix** + `/` + name:
  `example.com/team` or just `team`.
- The name segment and values: ≤ 63 chars, alphanumeric with `-`, `_`, `.`, must start/end
  alphanumeric.
- Prefixes `kubernetes.io/` and `k8s.io/` are reserved for Kubernetes core components.

### Recommended standard labels (the `app.kubernetes.io/*` set)

Using the community-standard labels makes your objects tooling-friendly:

```yaml
labels:
  app.kubernetes.io/name: payments-api        # the app
  app.kubernetes.io/instance: payments-prod    # this specific deployment of it
  app.kubernetes.io/version: "2.4.1"          # the app version
  app.kubernetes.io/component: backend         # role within the architecture
  app.kubernetes.io/part-of: payments-platform # the higher-level product
  app.kubernetes.io/managed-by: helm           # tool managing it
```

### Two kinds of selectors

**1. Equality-based** — exact match with `=`, `==`, `!=`:

```yaml
selector:
  matchLabels:
    app: web
    tier: frontend        # means: app=web AND tier=frontend
```

**2. Set-based** — richer logic with `In`, `NotIn`, `Exists`, `DoesNotExist`:

```yaml
selector:
  matchLabels:
    app: web
  matchExpressions:
    - key: environment
      operator: In
      values: ["production", "staging"]
    - key: tier
      operator: Exists            # has a 'tier' label, any value
    - key: canary
      operator: DoesNotExist      # must NOT have a 'canary' label
```

> ⚠️ A Deployment/ReplicaSet `selector.matchLabels` is **immutable** after creation and
> **must** match the pod template's labels. Getting these out of sync is the #1 cause of
> "my Deployment won't apply" errors.

---

## Hands-on — labels, selectors, and a Service that uses them

```yaml
# ---------------------------------------------------------------
# A Deployment whose pods are labeled, plus a Service that
# selects them. This is the canonical label→selector binding.
# ---------------------------------------------------------------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: default
  labels:
    app: web
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:            # which pods this Deployment owns (MUST match template labels)
      app: web
      tier: frontend
  template:
    metadata:
      labels:               # labels stamped onto every pod this Deployment creates
        app: web
        tier: frontend
        version: v2
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: default
spec:
  selector:                 # route traffic to ANY pod carrying these labels
    app: web
    tier: frontend
  ports:
    - port: 80
      targetPort: 80
```

### Deploy

```bash
kubectl apply -f web-labeled.yaml
```

---

## Verify & Troubleshoot

### View labels

```bash
kubectl get pods --show-labels                        # labels column
kubectl get pods -L app,tier,version                   # each label as its own column
```

### Filter with selectors on the command line

```bash
kubectl get pods -l app=web                            # equality
kubectl get pods -l 'app=web,tier=frontend'            # AND
kubectl get pods -l 'environment in (prod,staging)'    # set-based
kubectl get pods -l 'version'                          # has a 'version' label
kubectl get pods -l '!canary'                          # does NOT have 'canary' label
kubectl get pods -l 'app=web,version!=v1'              # exclusion
```

### Add / change / remove labels imperatively

```bash
kubectl label pod <pod-name> release=stable            # add
kubectl label pod <pod-name> release=canary --overwrite # change existing
kubectl label pod <pod-name> release-                  # remove (trailing minus)
kubectl label pods -l app=web team=payments            # bulk-label all matching pods
```

### Prove the Service found the right pods

```bash
# The endpoints of a Service are exactly the pods its selector matched.
kubectl get endpoints web
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl describe service web        # shows selector + endpoint IPs
```

If `kubectl get endpoints web` shows `<none>`, the Service selector matches **zero** pods.

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| Service returns `no endpoints` / connection refused | Service `selector` doesn't match any pod labels | compare `kubectl get svc web -o yaml` selector vs `kubectl get pods --show-labels` |
| `Deployment.spec.selector` immutable error on apply | Trying to change a selector after creation | delete & recreate the Deployment, or don't change the selector |
| Deployment creates pods but they're not "owned" | template labels don't match `matchLabels` | align `spec.template.metadata.labels` with `spec.selector.matchLabels` |
| Wrong pods receiving traffic | Selector too broad (e.g. only `app=web`) | add discriminating labels like `tier`, `version` |

### Clean up

```bash
kubectl delete -f web-labeled.yaml
```
