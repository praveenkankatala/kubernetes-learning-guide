# Cluster & Component Troubleshooting

## Overview — the *Why* and *What*

When a production cluster breaks, the expert skill is **isolating the failure domain fast**:
is it the app, the node, the network, or the control plane? This file is a systematic
playbook for the failures that page you at 3 AM — node `NotReady`, expired certificates,
crashing control-plane Pods, and CNI routing breakage.

The guiding principle: **follow the layers, top to bottom.**
`Control Plane → Node → CNI/Network → Pod → App`. Confirm each layer is healthy before
descending to the next.

---

## Diagram — the failure-domain decision tree

```mermaid
graph TD
    START([Something is broken]) --> API{"kubectl responds?"}
    API -->|"No"| CP["Control plane / apiserver / etcd<br/>→ check certs, static pods, etcd health"]
    API -->|"Yes"| NODES{"All nodes Ready?"}
    NODES -->|"No"| NODE["Node issue<br/>→ kubelet, disk, memory, container runtime"]
    NODES -->|"Yes"| PODS{"Pods Running & Ready?"}
    PODS -->|"No"| POD["Pod issue<br/>→ describe: Pending / CrashLoop / ImagePull"]
    PODS -->|"Yes"| NET{"Pods can talk?"}
    NET -->|"No"| CNI["Network issue<br/>→ CNI, DNS, NetworkPolicy, Service endpoints"]
    NET -->|"Yes"| APP["Application-level bug<br/>→ logs, config, dependencies"]
```

---

## Deep Dive — the four control-plane / node failure classes

### 1. Node `NotReady`

The node's `kubelet` stopped reporting healthy. Common causes: kubelet crashed, disk pressure,
memory pressure, or the container runtime died.

```bash
kubectl get nodes                              # find the NotReady node
kubectl describe node <node> | grep -A15 Conditions
#   MemoryPressure / DiskPressure / PIDPressure = True are red flags
# On the node itself (SSH):
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager
systemctl status containerd                    # runtime health
df -h ; free -m                                # disk / memory exhaustion
```

Fix: restart `kubelet`/`containerd`, free disk (prune images/logs), or cordon+drain and
replace the node.

### 2. Certificate expiration

`kubeadm` client/serving certs are valid for **1 year**. When they expire, the API server
rejects components and `kubectl` fails with x509 errors. This is a classic "cluster was fine,
then died exactly a year after install."

```bash
# Check every kubeadm-managed cert's expiry
kubeadm certs check-expiration
# Renew all of them, then restart the control-plane static pods
kubeadm certs renew all
# etcd/apiserver static pods restart when their manifests are touched:
# (kubelet watches /etc/kubernetes/manifests and restarts on change)
```

Symptom to recognize: `Unable to connect to the server: x509: certificate has expired or is
not yet valid`.

### 3. Crashing control-plane Pods

On kubeadm clusters, `apiserver`, `controller-manager`, `scheduler`, and `etcd` run as
**static Pods** (manifests in `/etc/kubernetes/manifests/`, managed by the kubelet, not the
scheduler).

```bash
kubectl get pods -n kube-system
kubectl describe pod kube-apiserver-<node> -n kube-system
kubectl logs kube-apiserver-<node> -n kube-system --previous   # last crash's logs
# If the API server itself is down, read container logs directly on the node:
crictl ps -a | grep apiserver
crictl logs <container-id>
```

Common causes: a bad flag in the static-pod manifest, etcd unreachable, or expired certs.

### 4. etcd health

etcd is the source of truth; if it's unhealthy, everything degrades.

```bash
# From the etcd static pod (endpoints/certs paths are the kubeadm defaults)
kubectl -n kube-system exec etcd-<node> -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
```

Always keep etcd **snapshots** (`etcdctl snapshot save`); a lost, unbacked etcd means a lost
cluster.

### 5. CNI / routing failures

Symptoms: Pods stuck `ContainerCreating`, `Pod sandbox` errors, cross-node Pod traffic
failing, or DNS resolution broken.

```bash
# CNI plugin pods (Calico/Cilium/Flannel) run as a DaemonSet in kube-system
kubectl get pods -n kube-system -o wide | grep -E "calico|cilium|flannel"
kubectl describe pod <cni-pod> -n kube-system

# DNS is the most common "network is broken" culprit
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl run dnstest --image=nicolaka/netshoot --rm -it -- nslookup kubernetes.default
# "ContainerCreating" with "failed to setup network" = CNI not ready on that node
```

---

## Hands-on — a reusable triage sequence

Run these top-to-bottom the moment something breaks:

```bash
# 1. Is the API server reachable at all?
kubectl cluster-info
kubectl get --raw='/healthz?verbose'

# 2. Control-plane component health
kubectl get pods -n kube-system
kubectl get componentstatuses          # legacy but still informative

# 3. Node health
kubectl get nodes -o wide
kubectl top nodes                       # needs metrics-server

# 4. Cluster-wide event stream, newest last — the fastest signal
kubectl get events -A --sort-by=.lastTimestamp | tail -40

# 5. Find not-Running pods everywhere
kubectl get pods -A --field-selector=status.phase!=Running

# 6. Drill into a specific broken pod
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous   # logs from the crashed instance
```

---

## Verify & Troubleshoot — symptom → cause → fix

| Symptom | Likely cause | First move |
|---|---|---|
| `kubectl` x509 error | Expired certs | `kubeadm certs check-expiration` → `renew all` |
| Node `NotReady` | kubelet/runtime/disk/memory | `journalctl -u kubelet`; `df -h`, `free -m` |
| Pod `Pending` | No schedulable node (resources/taints/affinity) | `kubectl describe pod` → read Events |
| Pod `ContainerCreating` (stuck) | CNI not ready, image pull, volume mount | describe pod; check CNI DaemonSet |
| Pod `CrashLoopBackOff` | App exits / bad config / failed liveness | `logs --previous`; check probes & env |
| Pod `ImagePullBackOff` | Wrong image/tag or missing registry creds | check image name; `imagePullSecrets` |
| Cross-node traffic fails | CNI routing / NetworkPolicy | test with `netshoot`; check policies |
| DNS fails | CoreDNS down / egress policy blocks :53 | check `kube-dns` pods; allow DNS egress |
| Control-plane pod crash | Bad manifest flag / etcd down / certs | `logs --previous`; `crictl logs` on node |

**The two habits that matter most:** (1) always read the **Events** section of `describe`
before guessing, and (2) always keep and test **etcd snapshots** so a control-plane disaster is
recoverable.
