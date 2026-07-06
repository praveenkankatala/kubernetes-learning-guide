# The Control Plane (Master Node)

## Overview — the *Why* and *What*

The **Control Plane** is the brain of a Kubernetes cluster. It does **not** run your
application workloads. Its entire job is to make global decisions about the cluster
(scheduling, scaling, healing) and to detect and respond to events (a pod crashed, a
node died, you asked for one more replica).

Everything the Control Plane does is a variation on one theme — the **reconciliation
loop**:

> Compare **desired state** (what you declared, stored in etcd) against **actual state**
> (what is really running). If they differ, take action to close the gap. Repeat forever.

In the factory analogy the Control Plane is the executive office: it never touches a
machine on the floor itself, but it decides who works where, notices when someone is
absent, and dispatches replacements.

---

## Diagram — Control Plane component interactions

```mermaid
graph LR
    subgraph Clients
        U["kubectl / CI / controllers"]
    end

    subgraph ControlPlane["Control Plane"]
        direction TB
        API["kube-apiserver<br/>(the ONLY front door)"]
        ETCD[("etcd<br/>key-value store<br/>source of truth")]
        SCHED["kube-scheduler<br/>decides WHERE pods run"]
        CM["kube-controller-manager<br/>node / replicaset / job / endpoint<br/>controllers"]
        CCM["cloud-controller-manager<br/>cloud LBs, routes, node lifecycle"]
    end

    subgraph Workers
        KUBELET["kubelet (on every node)"]
    end

    U -->|"1. apply YAML (REST)"| API
    API <-->|"2. persist / read"| ETCD
    SCHED -->|"3. watch pods with no node"| API
    SCHED -->|"4. bind pod → node"| API
    CM -->|"5. watch & reconcile objects"| API
    CCM -->|"6. provision cloud resources"| API
    API -->|"7. dispatch pod spec"| KUBELET
    KUBELET -->|"8. report status"| API
```

**Request lifecycle (create a Deployment):**

```
kubectl apply
   │
   ▼
kube-apiserver ── authn ── authz ── admission ── validate
   │                                                │
   │  (write desired state)                         │
   ▼                                                ▼
 etcd  ◄──────────────────────────── controllers watch for change
   │                                                │
   │  Deployment controller creates ReplicaSet      │
   │  ReplicaSet controller creates Pod objects      │
   ▼                                                ▼
 scheduler sees unscheduled Pods ──► binds each Pod to a Node
   │
   ▼
 kubelet on that Node pulls image & starts container
```

---

## Deep Dive — each component field by field

### 1. `kube-apiserver` — the front door

The API Server is the **only** component anything talks to directly. `kubectl`,
controllers, the scheduler, the kubelet — all of them go through the API Server. It is
stateless and horizontally scalable (you can run several replicas behind a load balancer).

Every request passes through three gates before it is persisted:

1. **Authentication** — *who are you?* (client certs, bearer tokens, OIDC — e.g. AWS IAM,
   Azure AD). Kubernetes has **no built-in human user database**; it delegates to an
   external identity provider.
2. **Authorization** — *are you allowed?* (RBAC checks the verbs/resources you're allowed).
3. **Admission control** — *should this be modified or rejected?* Mutating admission
   webhooks can inject sidecars/defaults; validating webhooks (e.g. OPA Gatekeeper,
   Kyverno) can reject non-compliant objects.

Only after all three does the object get written to etcd.

### 2. `etcd` — the memory / the vault

`etcd` is a distributed, strongly-consistent key-value database. It stores the **entire
state** of the cluster: every object's spec and status. It is the single source of truth.

- Consistency is guaranteed via the **Raft** consensus algorithm.
- Runs as an odd-numbered cluster (3, 5, 7 members) so a quorum survives node loss.
- **If etcd is lost and unbacked, the cluster is effectively destroyed.** Back it up.

Key operational rule: everything else is disposable and can be recreated — *except* etcd.

### 3. `kube-scheduler` — the dispatcher

When a Pod object exists but has no node assigned (`spec.nodeName` empty), the Scheduler
picks the best node. It works in two phases:

- **Filtering (predicates):** eliminate nodes that can't run the pod — not enough
  CPU/memory, taints not tolerated, node selectors unmet, volume zone mismatch.
- **Scoring (priorities):** rank the remaining nodes — spread pods across nodes, prefer
  nodes with the image already cached, honor affinity/anti-affinity — then bind to the
  highest score.

The Scheduler only *decides*; the kubelet does the actual starting.

### 4. `kube-controller-manager` — the supervisor

A single binary running many independent control loops. Each loop watches a resource and
reconciles it. Key controllers:

- **Node controller** — notices nodes that stopped heartbeating and marks them NotReady.
- **ReplicaSet controller** — keeps the exact replica count of pods.
- **Deployment controller** — manages ReplicaSets for rolling updates/rollbacks.
- **Job / CronJob controller** — runs pods to completion / on a schedule.
- **Endpoints / EndpointSlice controller** — keeps Service→Pod IP mappings current.
- **ServiceAccount & Token controllers** — provision default service accounts and tokens.

### 5. `cloud-controller-manager` — the cloud bridge

Isolates cloud-provider-specific logic. When you create a `type: LoadBalancer` Service,
the CCM calls AWS/Azure/GCP to provision a real load balancer. It also manages node
lifecycle (deletes the node object when the cloud VM is terminated) and configures
network routes.

---

## Hands-on — inspect a real control plane

There is no YAML you "deploy" to create the control plane on a managed cluster (EKS/AKS/GKE
run it for you). On a self-managed cluster (kubeadm/kind), the components run as **static
pods** in the `kube-system` namespace. Below is the *actual* static pod manifest shape for
the API server so you can read every flag — this is what kubeadm writes to
`/etc/kubernetes/manifests/kube-apiserver.yaml` on the control-plane node.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
  labels:
    component: kube-apiserver
    tier: control-plane
spec:
  priorityClassName: system-node-critical
  hostNetwork: true                     # runs on the host's network namespace
  containers:
    - name: kube-apiserver
      image: registry.k8s.io/kube-apiserver:v1.30.0
      command:
        - kube-apiserver
        - --advertise-address=10.0.0.10          # IP other components reach it on
        - --allow-privileged=true
        - --authorization-mode=Node,RBAC          # enable RBAC + node authorizer
        - --enable-admission-plugins=NodeRestriction
        - --etcd-servers=https://127.0.0.1:2379   # where etcd lives
        - --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
        - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
        - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
        - --service-cluster-ip-range=10.96.0.0/12 # virtual IP range for Services
        - --secure-port=6443                       # HTTPS port clients hit
        - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
        - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
        - --client-ca-file=/etc/kubernetes/pki/ca.crt
        - --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt
      livenessProbe:
        httpGet:
          host: 10.0.0.10
          path: /livez                             # is the API server alive?
          port: 6443
          scheme: HTTPS
        initialDelaySeconds: 10
        periodSeconds: 10
        timeoutSeconds: 15
      readinessProbe:
        httpGet:
          host: 10.0.0.10
          path: /readyz                            # ready to serve traffic?
          port: 6443
          scheme: HTTPS
      resources:
        requests:
          cpu: 250m
      volumeMounts:
        - name: k8s-certs
          mountPath: /etc/kubernetes/pki
          readOnly: true
  volumes:
    - name: k8s-certs
      hostPath:
        path: /etc/kubernetes/pki
        type: DirectoryOrCreate
```

**Field notes:** `hostNetwork: true` means it uses the node's IP directly (it *is* the
network gateway). `/livez` and `/readyz` are the API server's own health endpoints.
`--service-cluster-ip-range` is the pool of virtual IPs handed to Services (see
[services.md](../04-networking/services.md)). `--authorization-mode=Node,RBAC` is what
makes RBAC work.

---

## Verify & Troubleshoot

### Health checks

```bash
# Overall cluster / control-plane endpoints
kubectl cluster-info

# Component health (legacy but still handy on kubeadm clusters)
kubectl get componentstatuses            # a.k.a. `kubectl get cs`

# Are the control-plane static pods running?
kubectl get pods -n kube-system -l tier=control-plane -o wide

# Hit the API server health endpoints directly
kubectl get --raw='/livez?verbose'
kubectl get --raw='/readyz?verbose'
```

### Inspect etcd health (self-managed clusters)

```bash
# Exec into the etcd static pod and query membership
kubectl -n kube-system exec -it etcd-<control-plane-node> -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    endpoint health
```

### Back up etcd (do this before any upgrade)

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-snapshot-$(date +%F).db
```

### Logs

```bash
# API server logs
kubectl -n kube-system logs kube-apiserver-<node-name>

# Scheduler / controller-manager logs
kubectl -n kube-system logs kube-scheduler-<node-name>
kubectl -n kube-system logs kube-controller-manager-<node-name>
```

### Common failure modes

| Symptom | Likely cause | First move |
|---------|--------------|------------|
| `kubectl` hangs / `connection refused` | API server down or wrong kubeconfig context | `kubectl config current-context`; check `kube-apiserver` static pod |
| Everything "works" but nothing schedules | Scheduler crashed | `kubectl -n kube-system get pods` → check scheduler; read its logs |
| Pods created but never replaced when deleted | controller-manager down | check `kube-controller-manager` pod + logs |
| `type: LoadBalancer` stuck `<pending>` | cloud-controller-manager missing/misconfigured | check CCM logs; verify cloud IAM permissions |
| Random data loss / rollbacks fail | etcd unhealthy or unbacked | `etcdctl endpoint health`; restore from snapshot |
