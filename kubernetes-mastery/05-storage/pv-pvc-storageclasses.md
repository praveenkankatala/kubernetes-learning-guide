# Volumes, PersistentVolumes, PVCs & StorageClasses

## Overview — the *Why* and *What*

By default, a container's filesystem is **ephemeral** — when a Pod dies, everything it wrote
is wiped. That's fine for a stateless web server, but catastrophic for a database.

Kubernetes storage layers solve this in increasing order of durability:

| Layer | Lifetime | Use for |
|-------|----------|---------|
| **`emptyDir` volume** | As long as the *Pod* lives | Scratch space; sharing files between containers in one pod |
| **`hostPath` volume** | Tied to one *node* | Node-level agents (logging/monitoring) that read host files |
| **PersistentVolume (PV)** | Independent of any pod | Databases, user uploads — data that must survive pod death |
| **ConfigMap/Secret volume** | Config data mounted read-only | Injecting config files & certs (see [06-configuration](../06-configuration/configmaps-secrets.md)) |

The durable path is the **PV / PVC / StorageClass** trio, which cleanly separates *"I need
storage"* (developer) from *"here's how storage is actually provisioned"* (cluster/cloud).

---

## Diagram — the PVC → PV → cloud disk binding

```mermaid
graph TB
    subgraph Developer["Developer's concern"]
        POD["Pod"]
        PVC["PersistentVolumeClaim<br/>'I need 5Gi RWO fast storage'"]
    end

    subgraph Cluster["Cluster / Admin concern"]
        SC["StorageClass: fast-ssd<br/>(provisioner + params)"]
        PV["PersistentVolume<br/>(auto-created, 5Gi)"]
    end

    subgraph Cloud["Cloud provider"]
        DISK[("Real disk<br/>AWS EBS / Azure Disk")]
    end

    POD -->|"mounts"| PVC
    PVC -->|"requests class"| SC
    SC -->|"dynamically provisions"| PV
    PV -->|"backed by"| DISK
    PVC -.->|"bound to"| PV
```

**The two-step request model:**

- **PVC (the ticket):** the developer writes *"I don't care how — give my pod 5Gi of fast
  storage."*
- **PV (the disk):** either an admin pre-created it (**static**), or a **StorageClass**
  creates it on demand (**dynamic**). The control plane talks to the cloud, makes the disk,
  and **binds** the PV to the PVC.

If the pod dies, the PV detaches and waits; a replacement pod's PVC re-binds the same PV, so
data is intact.

---

## Deep Dive — the objects & their fields

### `StorageClass` — the menu of disk types

Defines *how* to provision storage. Clusters usually have a `default` StorageClass so PVCs
that don't name one still get a disk.

Key fields:

- **`provisioner`** — the CSI driver that creates the disk (`ebs.csi.aws.com`,
  `disk.csi.azure.com`, `pd.csi.storage.gke.io`, `rancher.io/local-path` locally).
- **`parameters`** — driver-specific (disk type `gp3`/`io2`, IOPS, filesystem, encryption).
- **`reclaimPolicy`** — what happens to the PV when its PVC is deleted:
  - `Delete` (default for dynamic) — the underlying disk is destroyed.
  - `Retain` — the PV/disk is kept for manual recovery (safe for prod data).
- **`volumeBindingMode`**:
  - `Immediate` — provision as soon as the PVC is created.
  - `WaitForFirstConsumer` — wait until a pod is scheduled, so the disk lands in the pod's
    zone (essential for zonal disks like EBS).
- **`allowVolumeExpansion: true`** — lets you grow a PVC later.

### `PersistentVolume` (PV) — the actual disk

A cluster-scoped resource representing a piece of storage. In **dynamic** provisioning you
never write PVs by hand — the StorageClass makes them. Key status: `Available` → `Bound` →
`Released` → (reclaimed or `Failed`).

### `PersistentVolumeClaim` (PVC) — the request

Namespaced. A pod references a PVC by name in `volumes`. The PVC asks for `storage` size,
`accessModes`, and optionally a `storageClassName`.

### Access Modes — who can mount, and how

| Mode | Short | Rule | Real-world backing |
|------|-------|------|--------------------|
| `ReadWriteOnce` | RWO | Read-write by **one node** at a time | Block storage: AWS EBS, Azure Disk (most databases) |
| `ReadOnlyMany` | ROX | Read-only by **many nodes** | Shared static assets / datasets |
| `ReadWriteMany` | RWX | Read-write by **many nodes** | Network file systems: NFS, AWS EFS, Azure Files |
| `ReadWriteOncePod` | RWOP | Read-write by a **single pod** (strictest) | Ensures exclusive single-pod access |

> ⚠️ RWO means "one **node**", not "one pod" — multiple pods on the *same* node can share an
> RWO volume. Use `ReadWriteOncePod` when you need true single-pod exclusivity.

---

## Hands-on — dynamic provisioning end to end

```yaml
# ---------------------------------------------------------------
# 1. StorageClass — a "fast SSD" tier (example uses AWS EBS CSI;
#    swap provisioner/parameters for your cloud, or use
#    rancher.io/local-path on a kind/minikube cluster)
# ---------------------------------------------------------------
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com          # local clusters: rancher.io/local-path
parameters:
  type: gp3
  encrypted: "true"
reclaimPolicy: Retain                  # keep the disk if the PVC is deleted (prod-safe)
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
---
# ---------------------------------------------------------------
# 2. PersistentVolumeClaim — the developer's request
# ---------------------------------------------------------------
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-claim
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-ssd           # omit to use the cluster default class
  resources:
    requests:
      storage: 5Gi
---
# ---------------------------------------------------------------
# 3. A Pod that mounts the PVC
# ---------------------------------------------------------------
apiVersion: v1
kind: Pod
metadata:
  name: writer
  namespace: default
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo persisted-$(date) >> /data/log.txt && sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data-claim          # references the PVC above
```

### A static PV (when an admin pre-provisions, e.g. an existing NFS share)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-static-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""                  # empty = no dynamic class; bind manually
  nfs:
    server: 10.0.0.100
    path: /exports/shared
```

### Deploy

```bash
kubectl apply -f storage-demo.yaml
```

---

## Verify & Troubleshoot

### Watch the binding happen

```bash
kubectl get storageclass                         # list classes; note the (default) one
kubectl get pvc data-claim                        # STATUS: Pending → Bound
kubectl get pv                                    # the auto-created PV, RECLAIM POLICY, STATUS
kubectl describe pvc data-claim                    # events show provisioning/binding steps
```

With `WaitForFirstConsumer`, the PVC stays `Pending` until the pod is scheduled — that's
expected, not an error.

### Prove data persists across pod deletion

```bash
kubectl exec writer -- cat /data/log.txt          # see the written line
kubectl delete pod writer
kubectl apply -f storage-demo.yaml                # recreate the pod
kubectl exec writer -- cat /data/log.txt          # data is STILL there (same PV rebound)
```

### Expand a volume (if `allowVolumeExpansion: true`)

```bash
kubectl patch pvc data-claim -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'
kubectl get pvc data-claim -w                     # CAPACITY grows once the FS resizes
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| PVC stuck `Pending`, no events | No default StorageClass and none specified | set a `storageClassName` or mark a class default |
| PVC `Pending` with `WaitForFirstConsumer` | Expected until a pod consumes it | schedule a pod that mounts the PVC |
| PVC `Pending`: "no persistent volumes available" | Static PV of matching size/mode/class doesn't exist | create a matching PV or use dynamic provisioning |
| Pod stuck `ContainerCreating`, "failed to attach volume" | Zone mismatch (disk in zone A, pod in zone B) | use `WaitForFirstConsumer` binding mode |
| `Multi-Attach error` | RWO volume being mounted on a second node | ensure only one node mounts it; use RWX for shared writes |
| Deleted PVC but disk remains / disappears unexpectedly | `reclaimPolicy` = `Retain` (kept) or `Delete` (gone) | choose the policy deliberately for prod data |

### Clean up

```bash
kubectl delete -f storage-demo.yaml
# with reclaimPolicy: Retain, the PV persists as 'Released' — remove it explicitly:
kubectl get pv
kubectl delete pv <pv-name>
```
