# DaemonSets

## Overview — the *Why* and *What*

A **DaemonSet** ensures that **exactly one copy of a pod runs on every (matching) Node** in
the cluster. As you add nodes, the DaemonSet automatically places a pod on each new one; as
you remove nodes, the pod goes away with it.

Unlike a Deployment (where you say `replicas: 3` and the scheduler puts them wherever), a
DaemonSet has **no replica count** — the count *is* the number of eligible nodes.

You use DaemonSets for node-level infrastructure, not application workloads:

| Use case | Example |
|----------|---------|
| **Log collection** | Fluent Bit / Fluentd on every node, tailing container logs |
| **Monitoring** | Prometheus node-exporter / Datadog agent reading node metrics |
| **Networking** | CNI plugins (Calico, Cilium) programming the network on each node |
| **Storage** | CSI node drivers mounting volumes on each node |
| **Security** | Falco / vulnerability scanners inspecting each host |

Factory analogy: one smoke detector in every room — not "3 smoke detectors somewhere".

---

## Diagram — one pod per node, everywhere

```mermaid
graph TB
    DS["DaemonSet: node-exporter<br/>(no replica count)"]

    subgraph N1["Node 1"]
        A1["node-exporter pod"]
    end
    subgraph N2["Node 2"]
        A2["node-exporter pod"]
    end
    subgraph N3["Node 3 (added later)"]
        A3["node-exporter pod<br/>(auto-created)"]
    end

    DS -->|"one per node"| A1
    DS -->|"one per node"| A2
    DS -->|"auto on new node"| A3
```

```
   Add a node  ───►  DaemonSet notices  ───►  spawns a pod on it
   Remove node ───►  DaemonSet notices  ───►  pod is garbage-collected
```

---

## Deep Dive — the mechanics

### It is scheduled by the DaemonSet controller

DaemonSet pods bypass the normal "find the best node" logic — the controller creates a pod
targeted at each eligible node directly. This means a DaemonSet can even run on nodes that
are otherwise `NoSchedule`-tainted, **if** it tolerates the taint.

### Targeting a subset of nodes with `nodeSelector` / affinity

By default a DaemonSet runs on *all* nodes. Restrict it with a `nodeSelector` or
`affinity` — e.g. only run a GPU monitoring agent on GPU nodes:

```yaml
spec:
  template:
    spec:
      nodeSelector:
        hardware: gpu
```

### Tolerations — running on control-plane and tainted nodes

Infrastructure DaemonSets frequently must run *everywhere*, including control-plane nodes
and nodes under pressure. That requires **tolerations** for common taints:

```yaml
tolerations:
  - key: node-role.kubernetes.io/control-plane
    operator: Exists
    effect: NoSchedule
  - key: node.kubernetes.io/disk-pressure
    operator: Exists
    effect: NoSchedule
```

### Accessing the host — `hostPath`, `hostNetwork`, `hostPID`

Because DaemonSets monitor/serve the node itself, they commonly mount host paths and share
host namespaces:

- `hostPath` volume → read the node's `/var/log`, `/proc`, `/sys`.
- `hostNetwork: true` → use the node's network stack directly.
- `hostPID: true` → see all processes on the host.

These are powerful and dangerous — restrict with a SecurityContext and admission policy.

### Update strategy

- **`RollingUpdate` (default):** replace pods node-by-node, controlled by `maxUnavailable`
  (and optionally `maxSurge`).
- **`OnDelete`:** pods update only when you manually delete them.

---

## Hands-on — a node-metrics DaemonSet

A complete Prometheus `node-exporter`-style DaemonSet reading host metrics on every node.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1            # update one node at a time
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true            # expose metrics on the node's own IP
      hostPID: true                # see host processes for metrics
      # Run on EVERY node, including control-plane and pressured nodes:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
        - key: node.kubernetes.io/disk-pressure
          operator: Exists
          effect: NoSchedule
        - key: node.kubernetes.io/memory-pressure
          operator: Exists
          effect: NoSchedule
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534           # 'nobody'
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.8.2
          args:
            - --path.procfs=/host/proc
            - --path.sysfs=/host/sys
            - --path.rootfs=/host/root
            - --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($|/)
          ports:
            - name: metrics
              containerPort: 9100
              protocol: TCP
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
          volumeMounts:
            - name: proc
              mountPath: /host/proc
              readOnly: true
            - name: sys
              mountPath: /host/sys
              readOnly: true
            - name: root
              mountPath: /host/root
              readOnly: true
              mountPropagation: HostToContainer
      volumes:
        - name: proc
          hostPath:
            path: /proc
        - name: sys
          hostPath:
            path: /sys
        - name: root
          hostPath:
            path: /
```

### Deploy (create the namespace first)

```bash
kubectl create namespace monitoring
kubectl apply -f node-exporter-daemonset.yaml
```

---

## Verify & Troubleshoot

### Confirm one pod per node

```bash
kubectl get daemonset node-exporter -n monitoring
# DESIRED / CURRENT / READY / UP-TO-DATE / AVAILABLE should all equal your node count

kubectl get pods -n monitoring -o wide -l app=node-exporter
# one pod, each on a distinct NODE
```

The `DESIRED` number should equal the count of *schedulable, matching* nodes:

```bash
kubectl get nodes                       # compare node count to DESIRED
```

### Trigger a rolling update

```bash
kubectl set image daemonset/node-exporter node-exporter=prom/node-exporter:v1.8.3 -n monitoring
kubectl rollout status daemonset/node-exporter -n monitoring
kubectl rollout history daemonset/node-exporter -n monitoring
kubectl rollout undo daemonset/node-exporter -n monitoring      # rollback if needed
```

### Verify metrics are actually served

```bash
POD=$(kubectl get pod -n monitoring -l app=node-exporter -o jsonpath='{.items[0].metadata.name}')
kubectl port-forward -n monitoring pod/$POD 9100:9100
# in another terminal:
curl -s http://localhost:9100/metrics | head
```

### Inspect & debug

```bash
kubectl describe daemonset node-exporter -n monitoring     # events, scheduling info
kubectl logs -n monitoring -l app=node-exporter --tail=50
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| `DESIRED` < node count | Nodes are tainted and pods don't tolerate them | add matching `tolerations` |
| No pod on control-plane nodes | Missing control-plane toleration | add the `node-role.kubernetes.io/control-plane` toleration |
| Pod `CrashLoopBackOff` on hostPath mounts | Path doesn't exist / permission denied | verify `hostPath`, `readOnly`, and SecurityContext |
| DaemonSet pods evicted under pressure | Missing disk/memory-pressure tolerations | add `node.kubernetes.io/*-pressure` tolerations |
| Only some nodes get a pod | `nodeSelector`/affinity too narrow | widen the selector or label the intended nodes |

### Clean up

```bash
kubectl delete -f node-exporter-daemonset.yaml
kubectl delete namespace monitoring
```
