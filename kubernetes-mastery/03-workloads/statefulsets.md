# StatefulSets

## Overview — the *Why* and *What*

A **StatefulSet** manages **stateful** applications — databases (MySQL, PostgreSQL,
MongoDB), message queues (Kafka), and anything that needs a stable identity and its own
persistent storage.

A Deployment treats its pods like interchangeable "cattle": random names, any pod can
replace any other, storage is shared or throwaway. That's perfect for stateless web servers
but disastrous for a database, where each replica has a distinct role and its own data.

A StatefulSet gives its pods three guarantees a Deployment cannot:

| Guarantee | Deployment | StatefulSet |
|-----------|-----------|-------------|
| **Stable, ordered names** | random (`web-7d9f...`) | `db-0`, `db-1`, `db-2` |
| **Ordered, graceful create/scale/delete** | all at once | one at a time, in order |
| **Stable per-pod storage** | shared/ephemeral | each pod keeps its *own* PVC forever |

The killer feature: if `db-1` dies, its replacement is *also* named `db-1` and gets **the
exact same PersistentVolume** re-attached — so no data is lost and its identity survives.

---

## Diagram — sticky identity + per-pod storage

```mermaid
graph TB
    SS["StatefulSet: db<br/>replicas: 3, serviceName: db-headless"]
    HSVC["Headless Service: db-headless<br/>clusterIP: None (DNS per-pod)"]

    subgraph Ordered["Ordered pods with stable identity"]
        P0["db-0<br/>(bootstraps first)"]
        P1["db-1<br/>(after db-0 Ready)"]
        P2["db-2<br/>(after db-1 Ready)"]
    end

    PVC0[("PVC data-db-0<br/>persists")]
    PVC1[("PVC data-db-1<br/>persists")]
    PVC2[("PVC data-db-2<br/>persists")]

    SS --> P0 & P1 & P2
    HSVC -.->|"db-0.db-headless<br/>db-1.db-headless<br/>db-2.db-headless"| P0 & P1 & P2
    P0 --- PVC0
    P1 --- PVC1
    P2 --- PVC2
```

Each pod is individually addressable via stable DNS:

```
db-0.db-headless.default.svc.cluster.local
db-1.db-headless.default.svc.cluster.local
db-2.db-headless.default.svc.cluster.local
```

This is why apps like Kafka/Zookeeper can be configured with fixed peer addresses.

---

## Deep Dive — the mechanics

### Ordered lifecycle

- **Scale up / create:** pods are created strictly in order — `db-0`, then `db-1` only after
  `db-0` is Running and Ready, etc. Databases need the primary up before replicas join.
- **Scale down / delete:** happens in *reverse* order — `db-2` first, then `db-1`, then `db-0`.
- **`podManagementPolicy`:** default is `OrderedReady`; set to `Parallel` to create/delete
  all pods at once (skip ordering) when your app doesn't need it.

### The Headless Service (required)

A StatefulSet needs a **headless Service** (`clusterIP: None`) named in `spec.serviceName`.
Instead of one virtual IP, a headless Service creates a **DNS record per pod**, giving each
its stable network identity. You typically also add a *normal* Service for clients that just
want "any healthy replica".

### `volumeClaimTemplates` — storage that follows the pod

Instead of a single shared volume, a StatefulSet defines a **template**. Kubernetes creates
one PVC per pod (`data-db-0`, `data-db-1`, ...). When a pod is rescheduled, its PVC is
re-bound to the new pod. **Deleting the StatefulSet does NOT delete these PVCs** — that's a
safety feature so you don't lose data by accident.

### Update strategies

- **`RollingUpdate` (default):** updates pods in reverse ordinal order, one at a time.
- **`partition: N`:** only pods with ordinal ≥ N are updated — enables **canary/staged**
  rollouts of stateful apps (update `db-2` only, verify, then lower the partition).
- **`OnDelete`:** pods update only when you manually delete them.

---

## Hands-on — a 3-replica stateful database

```yaml
# ---------------------------------------------------------------
# 1. Headless Service — gives each pod stable DNS
# ---------------------------------------------------------------
apiVersion: v1
kind: Service
metadata:
  name: db-headless
  namespace: default
  labels:
    app: db
spec:
  clusterIP: None                # headless: no VIP, DNS per pod
  selector:
    app: db
  ports:
    - name: pg
      port: 5432
      targetPort: 5432
---
# ---------------------------------------------------------------
# 2. Normal Service — clients connect here for "any replica"
# ---------------------------------------------------------------
apiVersion: v1
kind: Service
metadata:
  name: db
  namespace: default
spec:
  selector:
    app: db
  ports:
    - name: pg
      port: 5432
      targetPort: 5432
---
# ---------------------------------------------------------------
# 3. The StatefulSet
# ---------------------------------------------------------------
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
  namespace: default
spec:
  serviceName: db-headless        # MUST reference the headless Service
  replicas: 3
  podManagementPolicy: OrderedReady
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0                # 0 = update all; raise for staged rollouts
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      terminationGracePeriodSeconds: 30
      securityContext:
        fsGroup: 999              # postgres group owns the data dir
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - name: pg
              containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: "changeme"    # in production use a Secret (see 06-configuration)
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 30
            periodSeconds: 10
          volumeMounts:
            - name: data           # matches the volumeClaimTemplate name below
              mountPath: /var/lib/postgresql/data

  # One PVC is created PER POD from this template: data-db-0, data-db-1, data-db-2
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]   # each replica owns its own disk
        storageClassName: standard        # match a StorageClass on your cluster
        resources:
          requests:
            storage: 5Gi
```

### Deploy

```bash
kubectl apply -f db-statefulset.yaml
```

---

## Verify & Troubleshoot

### Watch the ordered startup

```bash
kubectl get statefulset db                        # READY column (e.g. 3/3)
kubectl get pods -l app=db -w                      # watch db-0, then db-1, then db-2 appear
kubectl get pvc -l app=db                          # data-db-0/1/2, each Bound
```

### Confirm per-pod DNS identity

```bash
# Run a throwaway pod and resolve a specific replica
kubectl run -it --rm dns-test --image=busybox:1.36 --restart=Never -- \
  nslookup db-0.db-headless.default.svc.cluster.local
```

### Scale (respects order)

```bash
kubectl scale statefulset db --replicas=5          # creates db-3 then db-4 in order
kubectl scale statefulset db --replicas=2          # deletes db-4, then db-3, then db-2
```

> ⚠️ Scaling down does **not** delete the leftover PVCs (`data-db-2`, etc.). They wait for a
> future pod with that ordinal to reclaim them.

### Staged (canary) update using a partition

```bash
# Only update db-2 (highest ordinal); db-0/db-1 stay on the old version
kubectl patch statefulset db -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'
kubectl set image statefulset/db postgres=postgres:16.2
# verify db-2 is healthy, then roll to everyone:
kubectl patch statefulset db -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
```

### Inspect & debug

```bash
kubectl describe statefulset db
kubectl logs db-0 -f
kubectl exec -it db-0 -- psql -U postgres -c '\l'
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| `db-0` stuck `Pending` | No PV can satisfy the PVC (no StorageClass / no capacity) | `kubectl get pvc`, `describe pvc`; fix `storageClassName` |
| `db-1` never starts | `db-0` isn't Ready (ordered policy) | fix `db-0` first; check its readiness probe |
| Data lost after recreate | Used a Deployment instead of StatefulSet, or wrong volume | use `volumeClaimTemplates`; confirm PVCs persist |
| Deleting StatefulSet left PVCs behind | Intended safety behavior | delete PVCs manually if you truly want the data gone |
| Split-brain / replicas can't find peers | Headless Service missing or `serviceName` wrong | ensure `clusterIP: None` Service exists and matches `serviceName` |

### Clean up (note: PVCs survive on purpose)

```bash
kubectl delete -f db-statefulset.yaml
kubectl get pvc -l app=db                          # still there
kubectl delete pvc -l app=db                        # explicitly remove the data
```
