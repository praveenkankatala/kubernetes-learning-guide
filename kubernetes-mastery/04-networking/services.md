# Services

## Overview — the *Why* and *What*

A **Service** gives a set of Pods a **stable, permanent network identity**. Pods are mortal —
when they're recreated they get new IP addresses. If your frontend talked directly to a
backend pod's IP, the connection would break the moment that pod was replaced.

A Service solves this with:

- **A stable virtual IP (ClusterIP)** and a **stable DNS name** that never change.
- **Automatic load balancing** across all healthy pods behind it.
- **Automatic membership** via [labels & selectors](../02-core-concepts/labels-selectors.md):
  any pod matching the selector is added; any that dies is removed — no manual IP tracking.

Factory analogy: the receptionist with a permanent phone number who routes your call to
whichever worker is currently available.

---

## Diagram — Service in front of mortal pods

```mermaid
graph LR
    CLIENT["client pod"]
    subgraph SVC["Service: backend<br/>ClusterIP 10.96.0.20<br/>DNS: backend.default.svc.cluster.local"]
        VIP["stable virtual IP"]
    end
    EP["EndpointSlice<br/>(current healthy pod IPs)"]
    P1["pod 10.244.1.5 ✅"]
    P2["pod 10.244.2.7 ✅"]
    P3["pod 10.244.1.9 ❌ (not ready)"]

    CLIENT -->|"backend:80"| VIP
    VIP -->|"kube-proxy load-balances"| EP
    EP --> P1 & P2
    EP -.->|"excluded: failing readiness"| P3
```

**How membership stays current:** the endpoints/EndpointSlice controller watches pods
matching the Service selector *and passing readiness*, and keeps the endpoint list live.
`kube-proxy` on each node turns that list into iptables/IPVS rules.

---

## Deep Dive — the four Service types

```
   ClusterIP     ──►  internal only (default)
   NodePort      ──►  ClusterIP + a fixed port on every node (30000-32767)
   LoadBalancer  ──►  NodePort + a real cloud load balancer with a public IP
   ExternalName  ──►  a CNAME alias to an external DNS name (no proxying)
```

### 1. `ClusterIP` (default) — internal only

A virtual IP reachable **only from inside the cluster**. Use it for pod-to-pod
communication — e.g. frontend → backend, backend → database. Not exposed externally.

### 2. `NodePort` — the back door

Builds on ClusterIP and also opens a **static port (30000–32767)** on **every** node's IP.
Hit `<any-node-IP>:<nodePort>` to reach the app. Great for quick testing or on-prem setups;
rarely the front door in production cloud environments.

### 3. `LoadBalancer` — the public front door

Builds on NodePort and asks the **cloud provider** (via the cloud-controller-manager) to
provision a real external load balancer (AWS NLB/ALB, Azure LB, GCP LB) with a public IP.
The most common way to expose a single service to the internet. Note: one LoadBalancer per
Service gets expensive — that's what [Ingress](ingress.md) solves.

### 4. `ExternalName` — a DNS alias

Maps a Service name to an external DNS name via a CNAME. No proxying, no selector — just
lets in-cluster apps use a stable internal name (`payments-db`) for an external endpoint
(`prod.rds.amazonaws.com`).

### Bonus: **Headless Service** (`clusterIP: None`)

No virtual IP and no load balancing — DNS returns the pod IPs directly (one A record per
pod). Required by [StatefulSets](../03-workloads/statefulsets.md) for stable per-pod DNS.

### `port` vs `targetPort` vs `nodePort`

| Field | Meaning |
|-------|---------|
| `port` | The port the **Service** listens on (what clients connect to) |
| `targetPort` | The port on the **pod/container** traffic is forwarded to |
| `nodePort` | (NodePort/LoadBalancer only) the port opened on each **node** |

---

## Deep Dive — NetworkPolicies (locking down Service traffic)

By default Kubernetes is wide open: **any pod can talk to any pod**. A **NetworkPolicy** is a
pod-level firewall (like an AWS Security Group) that restricts who may talk to whom, using
labels — not IPs.

Key rules:

- A NetworkPolicy **only affects pods it selects** (`spec.podSelector`).
- The moment a pod is selected by *any* policy, it flips to **default-deny** for the
  direction(s) specified — only explicitly allowed traffic passes.
- **`Ingress`** rules control inbound; **`Egress`** rules control outbound.
- ⚠️ **You need a CNI that enforces policy** (Calico, Cilium). Plain **Flannel ignores
  NetworkPolicy** — the YAML applies but nothing blocks traffic.

The production best practice is a **default-deny-all** policy per namespace, then explicit
allow rules.

---

## Hands-on — a ClusterIP + NodePort + LoadBalancer + a NetworkPolicy

```yaml
# ---------------------------------------------------------------
# The backend Deployment these Services will target
# ---------------------------------------------------------------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: default
  labels:
    app: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
        tier: api
    spec:
      containers:
        - name: app
          image: hashicorp/http-echo:1.0
          args: ["-text=hello from backend", "-listen=:5678"]
          ports:
            - containerPort: 5678
          readinessProbe:
            httpGet:
              path: /
              port: 5678
            initialDelaySeconds: 3
            periodSeconds: 5
---
# ---------------------------------------------------------------
# 1. ClusterIP — internal access only (default type)
# ---------------------------------------------------------------
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      port: 80            # clients call backend:80
      targetPort: 5678    # forwarded to the pod's :5678
---
# ---------------------------------------------------------------
# 2. NodePort — reachable at <nodeIP>:30080
# ---------------------------------------------------------------
apiVersion: v1
kind: Service
metadata:
  name: backend-nodeport
  namespace: default
spec:
  type: NodePort
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 5678
      nodePort: 30080     # optional; omit to let K8s pick 30000-32767
---
# ---------------------------------------------------------------
# 3. LoadBalancer — cloud provisions a public LB (needs a cloud provider)
# ---------------------------------------------------------------
apiVersion: v1
kind: Service
metadata:
  name: backend-lb
  namespace: default
spec:
  type: LoadBalancer
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 5678
---
# ---------------------------------------------------------------
# 4. NetworkPolicy — only pods labeled tier=frontend may reach the backend
# ---------------------------------------------------------------
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-frontend
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: backend         # this policy guards the backend pods
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              tier: frontend   # ONLY frontend pods allowed in
      ports:
        - protocol: TCP
          port: 5678
```

### Deploy

```bash
kubectl apply -f services-and-policy.yaml
```

---

## Verify & Troubleshoot

### List and inspect Services

```bash
kubectl get svc                                   # types, cluster-IPs, external-IPs, ports
kubectl describe svc backend                       # selector + endpoints
kubectl get endpoints backend                      # actual pod IPs behind the Service
kubectl get endpointslices -l kubernetes.io/service-name=backend
```

If `endpoints` shows `<none>`, the selector matches no *ready* pods — check labels and
readiness probes.

### Test each Service type

```bash
# ClusterIP (from inside the cluster)
kubectl run -it --rm curl --image=curlimages/curl --restart=Never -- \
  curl -s http://backend.default.svc.cluster.local

# NodePort (from your machine, using a node IP)
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s http://$NODE_IP:30080

# LoadBalancer (wait for EXTERNAL-IP to populate — cloud only)
kubectl get svc backend-lb -w
curl -s http://<EXTERNAL-IP>

# Any Service via port-forward (works everywhere)
kubectl port-forward svc/backend 8080:80
curl -s http://localhost:8080
```

### Verify DNS resolution inside the cluster

```bash
kubectl run -it --rm dns --image=busybox:1.36 --restart=Never -- \
  nslookup backend.default.svc.cluster.local
```

### Test the NetworkPolicy

```bash
# A pod WITHOUT tier=frontend should be BLOCKED:
kubectl run -it --rm blocked --image=curlimages/curl --restart=Never -- \
  curl -m 5 -s http://backend.default.svc.cluster.local     # times out / fails

# A pod WITH tier=frontend should be ALLOWED:
kubectl run -it --rm allowed --image=curlimages/curl --restart=Never \
  --labels="tier=frontend" -- \
  curl -m 5 -s http://backend.default.svc.cluster.local     # succeeds
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| `endpoints <none>` / connection refused | Selector matches no pods, or pods not Ready | compare svc selector vs pod labels; fix readiness probe |
| `LoadBalancer` stuck `<pending>` EXTERNAL-IP | No cloud provider / CCM (e.g. local cluster) | use NodePort/port-forward locally; on cloud, check CCM + IAM |
| NodePort unreachable | Firewall/security group blocks 30000-32767 | open the port range on the node's firewall/SG |
| NetworkPolicy "does nothing" | CNI doesn't enforce policy (Flannel) | switch to Calico/Cilium |
| `targetPort` mismatch → 502/timeout | Service `targetPort` ≠ container port | align `targetPort` with the container's listening port |
| Wrong pods getting traffic | Selector too broad | add discriminating labels (`tier`, `version`) |

### Clean up

```bash
kubectl delete -f services-and-policy.yaml
```
