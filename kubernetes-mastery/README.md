# Kubernetes Mastery

> A production-grade, end-to-end Kubernetes learning and reference repository.
> Every concept ships with a plain-English explanation, a visual diagram, a fully
> working YAML manifest (no placeholders), and the exact `kubectl` commands to
> **deploy, verify, and troubleshoot** it.

---

## Table of Contents

| # | Section | File | What you learn |
|---|---------|------|----------------|
| 01 | Architecture | [`control-plane.md`](01-architecture/control-plane.md) | The brain of the cluster: API Server, etcd, Scheduler, Controller Manager, Cloud Controller Manager |
| 01 | Architecture | [`worker-nodes.md`](01-architecture/worker-nodes.md) | The muscle: kubelet, kube-proxy, container runtime, CNI |
| 02 | Core Concepts | [`pods.md`](02-core-concepts/pods.md) | The smallest deployable unit, multi-container patterns, lifecycle, probes |
| 02 | Core Concepts | [`namespaces.md`](02-core-concepts/namespaces.md) | Virtual clusters, ResourceQuotas, LimitRanges |
| 02 | Core Concepts | [`labels-selectors.md`](02-core-concepts/labels-selectors.md) | The tagging system that glues everything together |
| 02 | Core Concepts | [`manifest-anatomy.md`](02-core-concepts/manifest-anatomy.md) | Every top-level field explained: apiVersion, kind, metadata, spec, status |
| 02 | Core Concepts | [`probes-lifecycle.md`](02-core-concepts/probes-lifecycle.md) | Liveness/readiness/startup probes, postStart & preStop hooks, graceful shutdown |
| 03 | Workloads | [`deployments.md`](03-workloads/deployments.md) | Stateless apps, ReplicaSets, rolling updates, rollbacks, strategies |
| 03 | Workloads | [`statefulsets.md`](03-workloads/statefulsets.md) | Databases, sticky identity, ordered rollout, per-pod storage |
| 03 | Workloads | [`daemonsets.md`](03-workloads/daemonsets.md) | One pod per node: logging, monitoring, networking agents |
| 04 | Networking | [`services.md`](04-networking/services.md) | ClusterIP, NodePort, LoadBalancer, Headless, endpoints |
| 04 | Networking | [`ingress.md`](04-networking/ingress.md) | Layer-7 routing, Ingress Controllers, TLS termination |
| 05 | Storage | [`pv-pvc-storageclasses.md`](05-storage/pv-pvc-storageclasses.md) | PersistentVolumes, Claims, StorageClasses, access modes, CSI |
| 06 | Configuration | [`configmaps-secrets.md`](06-configuration/configmaps-secrets.md) | Externalizing config, secret types, mounting strategies, encryption |
| 07 | Troubleshooting | [`cheatsheet.md`](07-troubleshooting/cheatsheet.md) | Every command topic-wise + the debugging flowchart |
| 08 | Scheduling | [`advanced-scheduling.md`](08-scheduling/advanced-scheduling.md) | nodeSelector, node/pod affinity & anti-affinity, taints & tolerations, topology spread |
| 09 | Security | [`rbac.md`](09-security/rbac.md) | Least-privilege Roles, ClusterRoles, Bindings, ServiceAccounts |
| 09 | Security | [`network-policies.md`](09-security/network-policies.md) | Zero-trust micro-segmentation, ingress/egress, default-deny |
| 09 | Security | [`admission-controllers.md`](09-security/admission-controllers.md) | Validating/mutating webhooks with OPA Gatekeeper & Kyverno |
| 09 | Security | [`pod-security-standards.md`](09-security/pod-security-standards.md) | Privileged / Baseline / Restricted profiles, securityContext, PSA |
| 10 | Observability & Day-2 | [`cluster-troubleshooting.md`](10-observability-day2/cluster-troubleshooting.md) | Node failures, cert expiry, control-plane crashes, CNI/DNS |
| 10 | Observability & Day-2 | [`metrics-logging.md`](10-observability-day2/metrics-logging.md) | Prometheus + Grafana, EFK/LGTM logging, ServiceMonitor, alerts |
| 10 | Observability & Day-2 | [`cluster-upgrades.md`](10-observability-day2/cluster-upgrades.md) | Zero-downtime kubeadm upgrades, drain/cordon, PodDisruptionBudgets |
| 11 | Ecosystem & Automation | [`gitops.md`](11-ecosystem/gitops.md) | Argo CD & Flux, drift prevention, pull-based reconciliation |
| 11 | Ecosystem & Automation | [`helm-kustomize.md`](11-ecosystem/helm-kustomize.md) | Helm charts vs Kustomize overlays, values, patches, rollbacks |
| 11 | Ecosystem & Automation | [`operators-crds.md`](11-ecosystem/operators-crds.md) | Extending the API with CRDs and the Operator reconciliation pattern |

---

## Why this repo exists

Kubernetes has a reputation for being complex. It is not — it is just **large**. Once
you break it into small pieces and always ask *"what problem does this object solve?"*,
it clicks. This repo is organized bottom-up: from the machines that run your workloads,
to the objects you declare, to the networking and storage that connect them, and finally
to the operational commands you'll run every day.

The central mental model everything hangs on:

> **Kubernetes is a control loop.** You declare a *desired state* (YAML). Kubernetes
> continuously compares it to the *actual state* and takes action to close the gap.
> This is the single idea behind Deployments, ReplicaSets, self-healing, and autoscaling.

---

## 10,000-foot Architecture Overview

```mermaid
graph TB
    subgraph User["👤 You / CI / CD"]
        kubectl["kubectl / API client"]
    end

    subgraph CP["🧠 Control Plane (Master)"]
        API["kube-apiserver<br/>(front door)"]
        ETCD[("etcd<br/>cluster state DB")]
        SCHED["kube-scheduler<br/>(placement)"]
        CM["kube-controller-manager<br/>(reconcile loops)"]
        CCM["cloud-controller-manager<br/>(LB / disks / nodes)"]
    end

    subgraph W1["⚙️ Worker Node 1"]
        K1["kubelet"]
        P1["kube-proxy"]
        CR1["container runtime<br/>(containerd)"]
        POD1["Pod A"]
        POD2["Pod B"]
    end

    subgraph W2["⚙️ Worker Node 2"]
        K2["kubelet"]
        P2["kube-proxy"]
        CR2["container runtime<br/>(containerd)"]
        POD3["Pod C"]
    end

    kubectl -->|"REST / HTTPS"| API
    API <-->|"read / write state"| ETCD
    SCHED -->|"watch unscheduled pods"| API
    CM -->|"watch & reconcile"| API
    CCM -->|"provision cloud infra"| API
    API -->|"assign pods"| K1
    API -->|"assign pods"| K2
    K1 --> CR1 --> POD1 & POD2
    K2 --> CR2 --> POD3
    P1 -.->|"network rules"| POD1
    P2 -.->|"network rules"| POD3
```

**The flow in one sentence:** you send YAML to the **API Server**, which persists your
desired state in **etcd**; the **Scheduler** picks a node; the node's **kubelet** tells
the **container runtime** to start the containers; **kube-proxy** wires up networking; and
the **controllers** watch forever to keep reality matching your declaration.

---

## The Factory Analogy (used throughout this repo)

| Kubernetes object | Factory equivalent |
|-------------------|--------------------|
| Container | A worker who knows one job |
| Pod | A workstation holding one (or a few) workers |
| Node | The factory floor providing power/space |
| Cluster | The entire factory (many floors) |
| Control Plane | The executive office making decisions |
| Deployment | The middle manager keeping workers staffed |
| Service | The receptionist with a permanent phone number |
| Ingress | The smart concierge at the building's front doors |
| ConfigMap / Secret | Sticky notes / locked briefcases handed to workers |
| Namespace | Separate rooms partitioning the factory |

---

## Prerequisites

### Knowledge
- Comfort with the Linux command line and YAML syntax.
- Basic container concepts (images, `docker build`, `docker run`).
- Understanding of HTTP, DNS, and TCP/IP fundamentals.

### Tools to install locally

| Tool | Purpose | Install check |
|------|---------|---------------|
| `kubectl` | The CLI that talks to any cluster | `kubectl version --client` |
| A local cluster | Practice safely | see below |
| `helm` (optional) | Package manager for K8s | `helm version` |

### Spin up a local cluster (pick one)

```bash
# Option A: kind (Kubernetes IN Docker) — fastest for CI-like setups
kind create cluster --name mastery

# Option B: minikube — great for a single-node dev cluster with addons
minikube start --nodes=2 --driver=docker

# Option C: k3d (lightweight k3s in Docker) — multi-node in seconds
k3d cluster create mastery --agents 2
```

### Verify your cluster is alive

```bash
kubectl cluster-info                 # API server + CoreDNS endpoints
kubectl get nodes -o wide            # all nodes Ready
kubectl get pods -n kube-system      # control-plane / system pods Running
```

Expected: every node shows `Ready`, and system pods (CoreDNS, kube-proxy, CNI) are `Running`.

---

## How to use this repo

1. **Read top-to-bottom** the first time — the sections build on each other.
2. **Apply every manifest** on your local cluster as you go.
3. **Break things on purpose** — delete a pod, scale to zero, apply a bad image tag —
   and use the [troubleshooting cheatsheet](07-troubleshooting/cheatsheet.md) to recover.
4. **Clean up** after each section:
   ```bash
   kubectl delete -f <manifest>.yaml
   # or nuke a whole practice namespace:
   kubectl delete namespace practice
   ```

---

## Conventions used in every file

- **Overview** — the *why* and *what*.
- **Diagram** — ASCII or Mermaid mapping component interactions.
- **Deep dive** — every field of the manifest explained.
- **Hands-on** — a complete, runnable YAML manifest.
- **Verify & troubleshoot** — the exact `kubectl` commands to confirm success and debug failure.

---

## Cloud mapping quick reference

| Kubernetes | AWS | Azure |
|-----------|-----|-------|
| Node | EC2 instance | VM |
| LoadBalancer Service | ELB / NLB / ALB | Azure Load Balancer |
| PersistentVolume | EBS / EFS | Managed Disk / Azure Files |
| Secret backend | Secrets Manager | Key Vault |
| ConfigMap backend | SSM Parameter Store | App Configuration |
| Namespace (soft) | — (logical) | Resource Group (logical) |
| Cluster Autoscaler | ASG | VMSS |

---

**License:** MIT — free to use, fork, and adapt for your own training material.
