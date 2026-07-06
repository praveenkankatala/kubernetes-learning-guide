# Advanced Scheduling

## Overview — the *Why* and *What*

By default the `kube-scheduler` places a Pod on any node with enough free CPU/memory. In
production that's not good enough. You need to:

- Reserve expensive GPU nodes for workloads that actually need GPUs.
- Keep the three replicas of a database on **three different** nodes so one machine failure
  can't take the whole database down.
- Co-locate a cache next to the app that uses it to cut network latency.
- Push system agents onto every node while keeping user apps off dedicated nodes.

Advanced scheduling gives you four tools to control placement precisely: **nodeSelector**,
**node affinity**, **pod (anti-)affinity**, and **taints & tolerations**, plus
**topology spread constraints** for even distribution.

---

## Diagram — the four placement controls

```mermaid
graph TB
    subgraph "Node repels Pods"
        T["Taint on Node<br/>(a bouncer)"] -.->|"only Pods with matching Toleration enter"| TOL["Toleration on Pod<br/>(a VIP pass)"]
    end
    subgraph "Pod is attracted to Nodes"
        NA["Node Affinity<br/>(Pod prefers/requires node labels)"]
        NS["nodeSelector<br/>(simple hard match)"]
    end
    subgraph "Pod placement relative to other Pods"
        PA["Pod Affinity<br/>(schedule NEAR matching Pods)"]
        PAA["Pod Anti-Affinity<br/>(schedule AWAY from matching Pods)"]
    end
    subgraph "Even distribution"
        TSC["topologySpreadConstraints<br/>(balance across zones/nodes)"]
    end
```

**Direction of the rule matters:**

- **Taints** = the **node** pushes Pods away (opt-out unless tolerated).
- **Affinity** = the **Pod** is pulled toward nodes/other Pods (opt-in).

---

## Deep Dive — each mechanism

### 1. `nodeSelector` — the simplest hard match

A single map of labels a node must have. Node lacks the label → Pod never schedules there.
Only supports exact equality. It's the older, blunter tool; node affinity supersedes it.

### 2. Node Affinity — expressive node matching

Two flavors, both under `spec.affinity.nodeAffinity`:

- `requiredDuringSchedulingIgnoredDuringExecution` — **hard** rule. No matching node ⇒ Pod
  stays `Pending`.
- `preferredDuringSchedulingIgnoredDuringExecution` — **soft** rule with a `weight` (1–100).
  Scheduler tries to honor it but will place the Pod elsewhere if needed.

The `IgnoredDuringExecution` suffix means: if a node's labels change *after* the Pod is
already running, the Pod is **not** evicted. Operators support values `In`, `NotIn`, `Exists`,
`DoesNotExist`, `Gt`, `Lt`.

### 3. Pod Affinity & Anti-Affinity — placement relative to other Pods

Under `spec.affinity.podAffinity` / `podAntiAffinity`. Each rule needs a **`topologyKey`** —
the node label that defines the "domain" (e.g., `kubernetes.io/hostname` for per-node,
`topology.kubernetes.io/zone` for per-zone).

- **Pod affinity:** "schedule me in the same domain as Pods matching this label."
  Use for latency-sensitive co-location (frontend + cache).
- **Pod anti-affinity:** "do NOT schedule me in a domain that already has a Pod matching this
  label." Use for high availability (spread replicas across nodes/zones).

Both support the same hard/soft `required...`/`preferred...` variants.

### 4. Taints & Tolerations — nodes that repel Pods

A **taint** on a node has a `key`, `value`, and `effect`:

| Effect | Behavior |
|---|---|
| `NoSchedule` | New Pods without a matching toleration are **not** scheduled here |
| `PreferNoSchedule` | Scheduler *tries* to avoid the node, but may use it if needed |
| `NoExecute` | As above, **plus** evicts already-running Pods that don't tolerate it |

A **toleration** on a Pod lets it "put up with" a matching taint. Tolerating a taint does
**not** force the Pod onto the node — it only removes the repulsion. Pair with node affinity if
you want to *both* allow and attract.

### 5. Topology Spread Constraints — even distribution

`spec.topologySpreadConstraints` balances Pods across a topology domain by capping the
`maxSkew` (the allowed imbalance between the most- and least-populated domains). This is the
modern, declarative way to spread replicas evenly across zones without hand-writing
anti-affinity for every case.

---

## Hands-on — combining all controls

### Taint a node, then tolerate + target it (dedicated GPU nodes)

```bash
# Reserve a node for GPU workloads: repel everything else
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule

# Label it so Pods can also be attracted to it
kubectl label nodes gpu-node-1 hardware=gpu
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-trainer
spec:
  # Toleration removes the repulsion from the taint...
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"
  # ...and node affinity actively steers the Pod onto GPU hardware.
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: hardware
                operator: In
                values: ["gpu"]
  containers:
    - name: trainer
      image: nginx:1.27.3   # stand-in image; replace with your GPU workload
      resources:
        requests:
          cpu: "500m"
          memory: "512Mi"
```

### High-availability web tier: spread replicas across nodes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-ha
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-ha
  template:
    metadata:
      labels:
        app: web-ha
    spec:
      affinity:
        podAntiAffinity:
          # HARD rule: never put two web-ha Pods on the same node.
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: web-ha
              topologyKey: kubernetes.io/hostname
      # Also spread evenly across availability zones, tolerating skew of 1.
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: web-ha
      containers:
        - name: nginx
          image: nginx:1.27.3
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
```

### Co-location: schedule an app near its cache (pod affinity)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      affinity:
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 80
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: redis-cache
                topologyKey: kubernetes.io/hostname
      containers:
        - name: frontend
          image: nginx:1.27.3
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
```

---

## Verify & Troubleshoot

```bash
# See which node each Pod landed on (confirm spread / co-location worked)
kubectl get pods -o wide

# A Pod stuck Pending? The scheduler tells you exactly why in Events:
kubectl describe pod gpu-trainer | grep -A10 Events
#   "0/5 nodes are available: 3 node(s) had untolerated taint {dedicated: gpu},
#    2 node(s) didn't match Pod's node affinity/selector."

# Inspect a node's taints and labels
kubectl describe node gpu-node-1 | grep -E "Taints|Labels" -A5
kubectl get nodes --show-labels

# Remove a taint (note the trailing minus)
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule-

# Remove a label (trailing minus)
kubectl label nodes gpu-node-1 hardware-
```

**Common pitfalls:**

1. **Anti-affinity + too few nodes** → replicas can't all be placed and sit `Pending`. With a
   `required` per-node anti-affinity you need at least as many nodes as replicas.
2. **Toleration without affinity** → Pod *may* land on the special node but isn't *steered*
   there; other nodes are still valid. Add node affinity to force it.
3. **Wrong `topologyKey`** → using `hostname` when you meant `zone` (or a label nodes don't
   have) makes the rule silently ineffective or unschedulable.
4. **`whenUnsatisfiable: DoNotSchedule`** is strict; use `ScheduleAnyway` for a soft spread.
