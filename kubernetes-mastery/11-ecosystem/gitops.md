# GitOps — ArgoCD & Flux

## Overview — the *Why* and *What*

Running `kubectl apply` or `helm install` by hand from a laptop is dangerous in production: no
audit trail, no review, and the live cluster drifts from what anyone thinks is deployed.
**GitOps** fixes this by making a **Git repository the single source of truth** for cluster
state. A controller running *inside* the cluster continuously compares Git to reality and
**reconciles** any difference automatically.

The four GitOps principles:

1. **Declarative** — the entire desired state is described declaratively (YAML/Helm/Kustomize).
2. **Versioned & immutable** — that state lives in Git, with full history.
3. **Pulled automatically** — an in-cluster agent pulls approved changes (no CI pushing creds
   into the cluster).
4. **Continuously reconciled** — the agent detects and corrects drift.

The two dominant tools are **Argo CD** (feature-rich, great UI) and **Flux** (lightweight,
CNCF, GitOps Toolkit).

---

## Diagram — the GitOps loop

```mermaid
graph LR
    DEV["Developer"] -->|"1. commit + PR"| GIT["Git repo<br/>(desired state)"]
    GIT -->|"2. merge after review"| MAIN["main branch"]
    AGENT["Argo CD / Flux<br/>(in-cluster controller)"] -->|"3. pulls & compares"| MAIN
    AGENT -->|"4. applies diff"| CLUSTER["Kubernetes cluster"]
    CLUSTER -->|"5. reports live state"| AGENT
    AGENT -->|"drift detected → auto-correct"| CLUSTER
```

**The direction is a pull, not a push.** The cluster reaches out to Git; CI/CD never needs
cluster credentials. If someone manually `kubectl edit`s a resource, the agent notices the
drift and reverts it to match Git (self-healing).

---

## Deep Dive — Argo CD vs Flux

| | Argo CD | Flux |
|---|---|---|
| Core object | `Application` | `Kustomization` / `HelmRelease` + source objects |
| UI | Rich web UI | CLI-first (works with Grafana/Weave GitOps UI) |
| Multi-tenancy | `AppProject` boundaries | Namespace + RBAC scoping |
| Rendering | Helm, Kustomize, plain YAML, Jsonnet | Helm, Kustomize, plain YAML |
| Sync trigger | Polling + optional webhook | Polling (interval) + optional webhook |

### Argo CD core concept — the `Application`

An `Application` maps **a Git source** (repo + path + revision) to **a destination** (cluster +
namespace). Sync policy controls automation:

- `automated.prune: true` — delete resources removed from Git.
- `automated.selfHeal: true` — revert manual cluster changes back to Git.
- `syncOptions` — e.g. `CreateNamespace=true`.

### Flux core concept — source + reconciler

Flux splits *where the config comes from* (`GitRepository`, `HelmRepository`) from *what to do
with it* (`Kustomization`, `HelmRelease`). Each reconciler has an `interval` and a `prune` flag.

---

## Hands-on — deploy an app via GitOps

### Argo CD: install, then define an Application

```bash
# Install Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example-org/k8s-manifests.git
    targetRevision: main
    path: apps/web                 # folder in the repo holding the manifests
  destination:
    server: https://kubernetes.default.svc   # the local cluster
    namespace: production
  syncPolicy:
    automated:
      prune: true                  # remove resources deleted from Git
      selfHeal: true               # revert manual drift
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f web-application.yaml
# Access the UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Initial admin password:
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

### Flux: bootstrap and point it at a repo path

```bash
# Install the Flux CLI, then bootstrap (writes Flux's own config into your repo)
flux bootstrap github \
  --owner=example-org \
  --repository=k8s-manifests \
  --branch=main \
  --path=./clusters/production \
  --personal
```

```yaml
# A Flux source + reconciler pair committed to the repo
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: web-repo
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/example-org/k8s-manifests.git
  ref:
    branch: main
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: web
  namespace: flux-system
spec:
  interval: 5m
  sourceRef:
    kind: GitRepository
    name: web-repo
  path: ./apps/web
  prune: true                      # delete what's removed from Git
  targetNamespace: production
```

---

## Verify & Troubleshoot

```bash
# --- Argo CD ---
kubectl get applications -n argocd
kubectl describe application web -n argocd | grep -A10 "Sync Status\|Health"
# SYNC STATUS: OutOfSync means live ≠ Git; HEALTH: Degraded means resources unhealthy
argocd app get web                 # with the argocd CLI logged in
argocd app sync web                # force a manual sync

# --- Flux ---
flux get kustomizations            # READY column shows reconcile status
flux get sources git
flux logs --level=error            # recent reconcile errors
flux reconcile kustomization web   # force reconcile now
```

**Common pitfalls:**

1. **`selfHeal` fights your hotfix.** With self-heal on, a manual `kubectl edit` is reverted
   within seconds. That's the point — make the change in Git, not the cluster.
2. **`prune` deletes surprises.** If you move a manifest out of the watched path, prune removes
   it from the cluster. Understand the watched `path` scope.
3. **OutOfSync forever** → the rendered manifest differs from live due to mutating webhooks or
   defaulted fields. Use `ignoreDifferences` (Argo) to whitelist server-managed fields.
4. **Secrets in Git** → never commit plaintext Secrets. Use Sealed Secrets, SOPS, or an
   external secrets operator so Git holds only encrypted material.
