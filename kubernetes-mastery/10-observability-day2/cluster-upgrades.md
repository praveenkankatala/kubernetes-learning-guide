# Cluster Upgrades — Zero-Downtime with kubeadm

## Overview — the *Why* and *What*

Kubernetes releases a minor version roughly every ~4 months, and each is supported for about a
year. Staying current is not optional — you upgrade for security patches and to keep within the
supported window. The expert skill is upgrading **without dropping application traffic**: drain
one node at a time, upgrade it, bring it back, repeat.

Two hard rules govern the sequence:

1. **Control plane before workers.** Never let a worker's kubelet run a newer minor version
   than the API server.
2. **One minor version at a time.** You cannot jump 1.28 → 1.30 directly; go 1.28 → 1.29 →
   1.30. (Patch releases within a minor, e.g. 1.29.2 → 1.29.7, are fine to do directly.)

The **version skew policy**: kubelet may be up to *3* minor versions **behind** the API server,
but never ahead.

---

## Diagram — the upgrade order

```mermaid
graph TB
    START([Upgrade 1.28 → 1.29]) --> CP1["1. First control-plane node<br/>upgrade kubeadm → plan → apply → kubelet"]
    CP1 --> CPN["2. Other control-plane nodes<br/>kubeadm upgrade node → kubelet"]
    CPN --> W["3. Worker nodes, ONE at a time"]
    W --> DRAIN["cordon + drain node"]
    DRAIN --> UPG["upgrade kubeadm + kubelet on node"]
    UPG --> UNCORDON["uncordon node"]
    UNCORDON --> MORE{"More workers?"}
    MORE -->|"yes"| W
    MORE -->|"no"| DONE([Cluster fully on 1.29])
```

Because you drain and upgrade **one worker at a time**, the Deployment's other replicas keep
serving traffic — and a **PodDisruptionBudget** guarantees a minimum stay up during the drain.

---

## Deep Dive — the moving parts

### Components and their upgrade tools

| Component | Upgraded by |
|---|---|
| `kubeadm` (the CLI) | Your package manager (`apt`/`yum`) — upgrade it *first* |
| Control-plane static pods (apiserver, controller-manager, scheduler, etcd) | `kubeadm upgrade apply` (first CP node), `kubeadm upgrade node` (others) |
| `kubelet` + `kubectl` | Your package manager, then `systemctl restart kubelet` |
| Add-ons (CoreDNS, kube-proxy) | Upgraded automatically by `kubeadm upgrade apply` |

### `drain` vs `cordon`

- **`cordon`** — mark the node **unschedulable**. New Pods won't land here; existing Pods stay.
- **`drain`** — cordon **plus** evict all evictable Pods so they reschedule elsewhere.
  `--ignore-daemonsets` is required (DaemonSet Pods aren't drained); `--delete-emptydir-data`
  is needed if Pods use `emptyDir`.

### PodDisruptionBudget protects the drain

A PDB (see below) makes `drain` **wait** rather than violate availability — Kubernetes will
refuse to evict a Pod if doing so would drop you below the budget, blocking the drain until a
replacement is Ready elsewhere.

---

## Hands-on — the full sequence

### 0. Protect workloads with a PDB (before you ever drain)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: production
spec:
  minAvailable: 2                 # never let fewer than 2 web Pods run during maintenance
  selector:
    matchLabels:
      app: web
```

```bash
kubectl apply -f web-pdb.yaml
kubectl get pdb -n production      # ALLOWED DISRUPTIONS shows current headroom
```

### 1. First control-plane node

```bash
# See what's available and the recommended path
sudo apt update
sudo apt-cache madison kubeadm | head          # find the exact 1.29.x package

# Upgrade kubeadm itself first
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.29.7-1.1
sudo apt-mark hold kubeadm

# Dry-run plan — shows exactly what will change
sudo kubeadm upgrade plan

# Apply the control-plane upgrade
sudo kubeadm upgrade apply v1.29.7

# Now upgrade the kubelet + kubectl on this node
kubectl drain <cp-node> --ignore-daemonsets
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.29.7-1.1 kubectl=1.29.7-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
kubectl uncordon <cp-node>
```

### 2. Additional control-plane nodes

```bash
# Same as above, but the apply step is:
sudo kubeadm upgrade node        # (instead of 'upgrade apply')
# then the same kubelet/kubectl package upgrade + restart
```

### 3. Worker nodes — one at a time

```bash
# From a control-plane node / your workstation: safely evacuate the worker
kubectl drain <worker> --ignore-daemonsets --delete-emptydir-data
#   → drain BLOCKS here if it would violate the PDB, until replicas recover

# On the worker node itself:
sudo apt-mark unhold kubeadm && sudo apt-get install -y kubeadm=1.29.7-1.1 && sudo apt-mark hold kubeadm
sudo kubeadm upgrade node
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.29.7-1.1 kubectl=1.29.7-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet

# Back on the control plane: return the node to service
kubectl uncordon <worker>
# Wait until it's Ready and Pods reschedule, THEN move to the next worker
```

---

## Verify & Troubleshoot

```bash
# Before starting: back up etcd (non-negotiable)
sudo ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-pre-upgrade.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Watch the version roll across nodes (VERSION column updates node by node)
kubectl get nodes -o wide

# Confirm the control-plane components came back healthy
kubectl get pods -n kube-system
kubectl version           # server version should now read 1.29.x

# Confirm the PDB is doing its job during a drain
kubectl get pdb -n production        # ALLOWED DISRUPTIONS = 0 means drain will wait

# If a drain hangs: something can't be evicted (PDB with too few replicas,
# or a bare Pod not backed by a controller)
kubectl get pods -o wide --field-selector spec.nodeName=<worker>
```

**Common pitfalls:**

1. **Skipping a minor version** → `kubeadm upgrade apply` refuses. Upgrade sequentially.
2. **No PDB (or `minAvailable` = replica count)** → either traffic drops during drain, or the
   drain deadlocks because *nothing* can be evicted. Set `minAvailable` below your replica count.
3. **Worker kubelet upgraded ahead of the API server** → violates skew policy; upgrade the
   control plane first.
4. **Bare Pods and `emptyDir` data** → `drain` errors without `--force`/`--delete-emptydir-data`.
   Understand what you're discarding before forcing.
5. **No etcd backup** → a failed control-plane upgrade with no snapshot can mean rebuilding the
   cluster. Snapshot first, every time.
