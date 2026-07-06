# Worker Nodes

## Overview — the *Why* and *What*

**Worker Nodes** are the muscle of the cluster. These are the physical or virtual machines
that actually run your application containers (wrapped in Pods). They provide the CPU,
memory, storage, and network that your workloads consume.

Where the Control Plane *decides*, the Worker Node *executes*. Every worker runs three
mandatory pieces of software plus a networking plugin:

| Component | Role | Factory analogy |
|-----------|------|-----------------|
| `kubelet` | Node agent; talks to API server, runs pods | The floor foreman |
| `kube-proxy` | Programs network rules for Services | The traffic cop |
| Container runtime | Pulls images and runs containers | The engine |
| CNI plugin | Gives every pod an IP and wires pod-to-pod networking | The wiring/telephone system |

---

## Diagram — inside a Worker Node

```mermaid
graph TB
    subgraph CP["Control Plane"]
        API["kube-apiserver"]
    end

    subgraph Node["Worker Node"]
        direction TB
        KUBELET["kubelet<br/>(node agent)"]
        PROXY["kube-proxy<br/>(iptables / IPVS rules)"]
        CRI["Container Runtime<br/>containerd via CRI"]
        CNI["CNI plugin<br/>Calico / Cilium / Flannel"]

        subgraph Pods
            P1["Pod A<br/>10.244.1.5"]
            P2["Pod B<br/>10.244.1.6"]
        end
    end

    API <-->|"watch assigned pods<br/>+ report status"| KUBELET
    KUBELET -->|"CRI: create/stop container"| CRI
    CRI --> P1 & P2
    KUBELET -->|"CNI: attach network"| CNI
    CNI -.->|"assign IP + routes"| P1 & P2
    PROXY -.->|"route Service VIP → Pod IP"| P1 & P2
    API -->|"Service/Endpoints updates"| PROXY
```

```
        ┌──────────────────── Worker Node ────────────────────┐
        │                                                      │
        │   kubelet ──(CRI)──► containerd ──► [ Pod: nginx ]   │
        │      ▲                                   │           │
        │      │ (CNI attach)                      │ IP:10.244 │
        │      ▼                                   ▼           │
        │   CNI plugin ─────────────────────► veth pair        │
        │                                                      │
        │   kube-proxy ── iptables/IPVS ──► Service VIP routing │
        └──────────────────────────────────────────────────────┘
```

---

## Deep Dive — each component

### 1. `kubelet` — the node agent / foreman

The kubelet runs on **every** node (control-plane nodes included). It is the bridge
between the API server and the container runtime on that specific machine.

Responsibilities:

- **Watches** the API server for Pods bound to its node (`spec.nodeName == myNode`).
- **Starts/stops containers** by calling the container runtime through the **CRI**
  (Container Runtime Interface).
- **Runs probes** — liveness, readiness, startup (see [pods.md](../02-core-concepts/pods.md#probes))
  — and restarts or removes pods from Service endpoints accordingly.
- **Reports status** — continuously heartbeats node health (via node `Lease` objects) and
  pod status back to the API server. Missed heartbeats → node marked `NotReady`.
- **Mounts volumes** and injects ConfigMaps/Secrets into containers.

The kubelet does **not** manage containers you create outside Kubernetes, and it does not
manage pods that aren't assigned to its node.

### 2. `kube-proxy` — the traffic cop

`kube-proxy` runs on every node (usually as a DaemonSet) and implements the **Service**
abstraction at the network layer. Pods are mortal and their IPs change; a Service gives a
stable virtual IP (ClusterIP). kube-proxy is what makes that virtual IP actually route to a
healthy pod.

Modes:

- **iptables mode (default):** installs iptables rules that DNAT the Service VIP to a
  randomly chosen backing pod IP. Simple, ubiquitous.
- **IPVS mode:** uses the Linux IPVS kernel load balancer — scales to thousands of Services
  with better performance and real load-balancing algorithms (round-robin, least-conn).
- **nftables mode:** newer replacement for iptables mode on modern kernels.

When Endpoints/EndpointSlices change (a pod became ready or died), the API server notifies
kube-proxy, which rewrites the rules.

### 3. Container Runtime — the engine

Kubernetes does not run containers itself; it delegates to a runtime that implements the
**CRI**. The runtime pulls images from registries and starts/stops containers.

- **containerd** — the industry-standard default (used by EKS, AKS, GKE).
- **CRI-O** — lightweight, purpose-built for Kubernetes (OpenShift default).
- **Docker** — historically common; since Kubernetes 1.24 the built-in "dockershim" was
  removed, so Docker is no longer directly supported as a CRI (containerd underneath it is).

### 4. CNI plugin — the wiring

The **Container Network Interface** plugin gives every pod its own routable IP and builds
the flat pod network so any pod can reach any other pod without NAT. Popular plugins:

- **Calico** — L3 routing + full NetworkPolicy enforcement.
- **Cilium** — eBPF-based, high performance, rich policy + observability.
- **Flannel** — simple overlay; note: **does not enforce NetworkPolicy**.

> ⚠️ If your CNI doesn't support NetworkPolicy (e.g. plain Flannel), you can *write* policy
> YAML but nothing enforces it. See [services.md](../04-networking/services.md).

---

## Hands-on — working with nodes

You don't "create" a node with YAML (the cloud/kubeadm joins it). But you manage node
scheduling extensively. Here is a complete workflow plus a manifest that *targets* a node.

### A Pod pinned to a specific node using a nodeSelector label

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-workload
  namespace: default
  labels:
    app: gpu-workload
spec:
  # Only schedule onto nodes carrying this label (see commands below to add it)
  nodeSelector:
    disktype: ssd
  containers:
    - name: worker
      image: nginx:1.27
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
```

### Deploy & label

```bash
# 1. See your nodes and their current labels/roles
kubectl get nodes -o wide
kubectl get nodes --show-labels

# 2. Add the label the pod is selecting on
kubectl label node <node-name> disktype=ssd

# 3. Apply the pod and confirm it landed on the labeled node
kubectl apply -f gpu-workload.yaml
kubectl get pod gpu-workload -o wide      # NODE column should match

# 4. Remove the label later (note the trailing minus)
kubectl label node <node-name> disktype-
```

---

## Verify & Troubleshoot

### Inspect node health & capacity

```bash
kubectl get nodes -o wide                          # Ready status, IPs, versions
kubectl describe node <node-name>                  # conditions, capacity, allocatable, pods
kubectl top node                                    # live CPU/memory (needs metrics-server)
kubectl get node <node-name> -o jsonpath='{.status.conditions}' | jq
```

Key `conditions` to read in `describe node`:

| Condition | Healthy value | Meaning |
|-----------|---------------|---------|
| `Ready` | `True` | kubelet is healthy and accepting pods |
| `MemoryPressure` | `False` | node is *not* low on memory |
| `DiskPressure` | `False` | node is *not* low on disk |
| `PIDPressure` | `False` | node is *not* out of process IDs |

### Safely drain a node for maintenance

```bash
# Mark unschedulable AND evict pods (respecting PodDisruptionBudgets)
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# ...do OS patching / reboot...

# Bring it back
kubectl uncordon <node-name>
```

- `cordon` = mark unschedulable but leave existing pods running.
- `drain` = cordon **and** evict pods elsewhere.
- `uncordon` = allow scheduling again.

### Debug a node's kubelet / runtime (on the node itself)

```bash
# kubelet is a systemd service on most distros
systemctl status kubelet
journalctl -u kubelet -f

# List containers the runtime actually has
crictl ps
crictl images
```

### Common failure modes

| Symptom | Likely cause | First move |
|---------|--------------|------------|
| Node `NotReady` | kubelet crashed, CNI not installed, network partition | `describe node`; `journalctl -u kubelet` |
| All pods on a node stuck `ContainerCreating` | CNI plugin unhealthy / no IPs left | check CNI pods in `kube-system`; `describe pod` events |
| `ImagePullBackOff` on one node only | runtime can't reach registry / bad creds | `describe pod`; check node egress + imagePullSecrets |
| Pods `Evicted` | `DiskPressure` / `MemoryPressure` | `describe node`; free disk, add capacity, set resource limits |
| Service traffic not reaching pods | kube-proxy down or stale rules | check kube-proxy DaemonSet; `kubectl get endpoints <svc>` |
