# Deployments

## Overview — the *Why* and *What*

A **Deployment** is the standard way to run **stateless** applications (web servers, APIs).
Because Pods are mortal, you almost never create Pods directly — you declare a Deployment,
and it creates and manages the Pods for you through an intermediate object called a
**ReplicaSet**.

A Deployment gives you three superpowers:

1. **Self-healing** — you declare "I want 3 replicas"; the Deployment continuously ensures
   exactly 3 exist. A pod dies → a replacement is created. (This is the reconciliation loop.)
2. **Rolling updates** — release a new version with **zero downtime** by swapping pods a few
   at a time.
3. **Instant rollbacks** — the Deployment keeps a revision history, so a bad release can be
   undone in seconds.

Cloud analogy: a Deployment is an AWS **Auto Scaling Group** or Azure **VM Scale Set**, but
wrapped around Pods instead of VMs.

---

## Diagram — the Deployment → ReplicaSet → Pod hierarchy

```mermaid
graph TB
    DEP["Deployment: web<br/>(versioning, rollouts, rollback history)"]
    RSnew["ReplicaSet: web-v2<br/>(desired: 3)"]
    RSold["ReplicaSet: web-v1<br/>(desired: 0, kept for rollback)"]
    P1["Pod web-v2-a"]
    P2["Pod web-v2-b"]
    P3["Pod web-v2-c"]

    DEP -->|"owns & scales up"| RSnew
    DEP -->|"scaled down / retained"| RSold
    RSnew -->|"maintains count"| P1 & P2 & P3
```

**Division of labor:**

- The **Deployment** handles *versioning* (v1 → v2) and *strategy*.
- The **ReplicaSet** handles the *math* — keeping exactly N pods of one version alive.
- You interact with the **Deployment**; you rarely touch a ReplicaSet directly.

### Rolling update animation

```
Desired: 3 pods, strategy RollingUpdate (maxSurge=1, maxUnavailable=0)

Step 0:  [v1][v1][v1]                         (3 running)
Step 1:  [v1][v1][v1][v2*]  surge +1          (4 running, v2 warming)
Step 2:  [v1][v1][v2 ][—  ] v2 ready, kill v1 (3 running)
Step 3:  [v1][v2][v2 ][v2*] surge again
Step 4:  [v2][v2][v2 ]                         done, v1 ReplicaSet → 0
```

---

## Deep Dive — ReplicaSet vs Deployment

| Feature | ReplicaSet | Deployment |
|---------|-----------|------------|
| Primary job | Maintain N identical pods | Manage rollouts, updates, rollbacks |
| Awareness | Only understands *quantity* | Understands *versions & strategies* |
| Updating | Kills all at once → downtime | Smooth rolling update → zero downtime |
| Rollback | Cannot | Keeps history; instant undo |
| You use it | Auto-created, don't touch | The object you write and manage |
| Selector type | Set-based (`matchExpressions`) | Set-based |

> Historical note: the **ReplicationController** is the obsolete predecessor of ReplicaSet.
> It only supported equality-based selectors. Never write one today.

### Deployment strategies

Set under `spec.strategy`:

**`RollingUpdate` (default)** — incremental replacement controlled by two dials:

- **`maxSurge`** — how many *extra* pods above desired may exist during the update
  (absolute number or %). Higher = faster rollout, more temporary capacity used.
- **`maxUnavailable`** — how many pods may be *missing* during the update. `0` guarantees
  full capacity at all times (safest).

**`Recreate`** — kill *all* old pods, then start new ones. Guaranteed downtime, but avoids
running v1 and v2 simultaneously (needed for incompatible DB schema changes).

### Advanced deployment strategies (beyond native)

| Strategy | How | Trade-off |
|----------|-----|-----------|
| **Blue/Green** | Run full v2 alongside v1, flip the Service selector | Instant switch/rollback; 2× cost |
| **Canary** | Route a small % to v2, watch, then ramp | Very safe; needs Ingress/Service-Mesh for % routing |
| **A/B testing** | Route by user attribute (device, geo) via L7 headers | Business-metric testing; most complex |

Native Kubernetes does Rolling and Recreate out of the box; Blue/Green and Canary are
achieved by manipulating labels/Services or using a mesh like Istio/Argo Rollouts.

---

## Hands-on — production-shaped Deployment

Every field annotated: strategy, probes, resources, security, rollout controls.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: default
  labels:
    app: web
    tier: frontend
spec:
  replicas: 3                       # desired steady-state pod count
  revisionHistoryLimit: 5           # keep last 5 ReplicaSets for rollback
  minReadySeconds: 10               # pod must be ready 10s before counted "available"
  progressDeadlineSeconds: 600      # fail the rollout if it stalls this long

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                    # allow 1 extra pod during rollout
      maxUnavailable: 0              # never drop below full capacity

  selector:
    matchLabels:
      app: web
      tier: frontend

  template:
    metadata:
      labels:
        app: web
        tier: frontend
        version: v1
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 101               # nginx unprivileged user in the image
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 8080     # nginx-unprivileged listens on 8080
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 15
            periodSeconds: 10
      # spread replicas across nodes for high availability
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: web
```

> The manifest uses `nginxinc/nginx-unprivileged`-style port 8080 conceptually. If you use
> the standard `nginx:1.27` image (which listens on 80 and wants root), drop
> `runAsNonRoot`/`runAsUser` and set `containerPort: 80`.

### Deploy

```bash
kubectl apply -f web-deployment.yaml
```

---

## Verify & Troubleshoot

### Confirm the rollout

```bash
kubectl get deployment web                       # READY / UP-TO-DATE / AVAILABLE columns
kubectl get replicaset -l app=web                 # see the auto-created ReplicaSet
kubectl get pods -l app=web -o wide               # the actual pods
kubectl rollout status deployment/web             # blocks until rollout completes
```

### Perform a rolling update

```bash
# Change the image → triggers a new ReplicaSet + rolling update
kubectl set image deployment/web nginx=nginx:1.28

# Watch it roll
kubectl rollout status deployment/web
kubectl get rs -l app=web            # old RS scales to 0, new RS to 3
```

### Scale

```bash
kubectl scale deployment/web --replicas=5
# or declaratively: edit replicas in the YAML and re-apply
kubectl autoscale deployment/web --min=3 --max=10 --cpu-percent=70   # create an HPA
```

### Roll back a bad release

```bash
kubectl rollout history deployment/web                 # list revisions
kubectl rollout history deployment/web --revision=2    # inspect a specific one
kubectl rollout undo deployment/web                    # back to previous revision
kubectl rollout undo deployment/web --to-revision=2    # back to a specific revision
```

### Pause / resume (batch several edits into one rollout)

```bash
kubectl rollout pause deployment/web
kubectl set image deployment/web nginx=nginx:1.28
kubectl set resources deployment/web -c nginx --limits=cpu=1,memory=512Mi
kubectl rollout resume deployment/web        # one rollout applies all changes
```

### Deep inspection

```bash
kubectl describe deployment web              # events, conditions, strategy, rollout status
kubectl get deployment web -o yaml           # full spec + status
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| Rollout stuck, `ProgressDeadlineExceeded` | New pods never become Ready (bad image / failing probe) | `kubectl describe deploy web`; `kubectl logs` a new pod; `rollout undo` |
| `AVAILABLE` stays below `DESIRED` | Readiness probe failing or `minReadySeconds` not met | check probe path/port; `describe pod` |
| Update took everything down | Strategy was `Recreate`, or `maxUnavailable` too high | set `RollingUpdate` with `maxUnavailable: 0` |
| Two ReplicaSets both non-zero | Rollout mid-flight or stuck | `kubectl rollout status`; if stuck, `rollout undo` |
| `selector does not match template labels` | Mismatch between `matchLabels` and pod labels | align them (selector is immutable — recreate if needed) |

### Clean up

```bash
kubectl delete -f web-deployment.yaml
```
