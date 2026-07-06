# Ingress

## Overview — the *Why* and *What*

An **Ingress** provides **Layer-7 (HTTP/HTTPS) routing** into your cluster through a
**single entry point**. It solves an expensive problem: without it, every service you expose
publicly needs its own `type: LoadBalancer` Service — and each of those provisions a
separate (billable) cloud load balancer with its own IP.

With Ingress you get **one** load balancer / IP, and route by **hostname** and **URL path**
to many backend Services:

```
mywebsite.com/         → web-service
mywebsite.com/blog     → blog-service
mywebsite.com/store    → store-service
api.mywebsite.com/     → api-service
```

Factory analogy: the smart concierge at the building's single front door who reads where
you're going and sends you to the right department — instead of the building having a
separate street entrance for every department.

Cloud analogy: path/host-based routing on **one** AWS ALB or Azure Application Gateway,
instead of many L4 load balancers.

---

## Diagram — Ingress: rulebook + engine

```mermaid
graph TB
    USER["🌐 Internet user"]
    LB["Cloud L4 LoadBalancer<br/>(single public IP)"]

    subgraph Cluster
        IC["Ingress Controller Pod<br/>(NGINX / Traefik / ALB) — the ENGINE"]
        IR["Ingress Resource<br/>(YAML routing rules) — the RULEBOOK"]

        subgraph Backends
            S1["Service: web (ClusterIP)"]
            S2["Service: blog (ClusterIP)"]
            S3["Service: store (ClusterIP)"]
        end
    end

    USER --> LB --> IC
    IC -->|"reads & watches"| IR
    IC -->|"/ → web"| S1
    IC -->|"/blog → blog"| S2
    IC -->|"/store → store"| S3
```

**Two halves, both required:**

1. **Ingress Resource (the rulebook):** the YAML you write. Pure routing rules, no compute.
2. **Ingress Controller (the engine):** software running as a pod that *reads* the rulebook
   and *physically* routes traffic. **Kubernetes ships no controller by default** — if you
   apply Ingress YAML without a controller installed, nothing happens.

---

## Deep Dive — the mechanics

### The controller lifecycle

1. You install a controller (e.g. NGINX Ingress) — it runs as pods, usually in its own
   namespace (`ingress-nginx`).
2. The controller is exposed via a `type: LoadBalancer` Service → one public IP.
3. The controller **watches** the API server for Ingress resources.
4. When you create/change an Ingress, the controller translates it into its native config
   (e.g. an `nginx.conf`) and hot-reloads — no dropped connections.
5. Traffic flows: Internet → cloud LB → controller pod → backend ClusterIP Service → pod.

### `IngressClass` — which controller handles this Ingress

A cluster can run multiple controllers. `IngressClass` (or the legacy
`kubernetes.io/ingress.class` annotation) tells Kubernetes which one owns a given Ingress.
Set `spec.ingressClassName: nginx` on the Ingress.

### Path types

| `pathType` | Behavior |
|------------|----------|
| `Prefix` | Matches based on URL path prefix split by `/` (e.g. `/blog` matches `/blog/post`) |
| `Exact` | Matches the exact path only |
| `ImplementationSpecific` | Up to the controller (e.g. NGINX regex) |

### TLS termination

Ingress is the natural place to terminate HTTPS. You store the cert as a
[Secret of type `kubernetes.io/tls`](../06-configuration/configmaps-secrets.md) and reference
it in `spec.tls`. The controller decrypts at the edge; internal traffic to pods stays plain
HTTP, keeping your app code simple and offloading crypto from every pod.

Pair with **cert-manager** to auto-issue/renew Let's Encrypt certificates.

### Controller flavors

| Type | Examples | Notes |
|------|----------|-------|
| In-cluster reverse proxy | NGINX, Traefik, HAProxy | Cloud-agnostic; runs as pods; industry default is NGINX |
| Cloud-native | AWS Load Balancer Controller, Azure AGIC, GKE Ingress | Provisions a real cloud ALB/App Gateway; deep WAF/ACM integration |

---

## Hands-on — install NGINX + a host/path-routed, TLS-enabled Ingress

### Step 1: Install the NGINX Ingress Controller

```bash
# Official manifest install (works on kind/minikube/cloud)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

# Or via Helm
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# Wait for it to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

### Step 2: Backends + a TLS Secret + the Ingress

```yaml
# ---------------------------------------------------------------
# Two backend apps, each with a ClusterIP Service
# ---------------------------------------------------------------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: default
spec:
  replicas: 2
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=WEB root", "-listen=:5678"]
          ports: [{ containerPort: 5678 }]
---
apiVersion: v1
kind: Service
metadata: { name: web, namespace: default }
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 5678 }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blog
  namespace: default
spec:
  replicas: 2
  selector: { matchLabels: { app: blog } }
  template:
    metadata: { labels: { app: blog } }
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=BLOG section", "-listen=:5678"]
          ports: [{ containerPort: 5678 }]
---
apiVersion: v1
kind: Service
metadata: { name: blog, namespace: default }
spec:
  selector: { app: blog }
  ports: [{ port: 80, targetPort: 5678 }]
---
# ---------------------------------------------------------------
# TLS Secret (self-signed for demo — see commands to generate it)
# ---------------------------------------------------------------
# (created imperatively below; shown here for completeness of the flow)
# ---------------------------------------------------------------
# The Ingress: host + path routing + TLS
# ---------------------------------------------------------------
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: site-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /   # strip matched prefix
spec:
  ingressClassName: nginx                            # which controller handles this
  tls:
    - hosts:
        - mywebsite.local
      secretName: mywebsite-tls                      # the kubernetes.io/tls Secret
  rules:
    - host: mywebsite.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
          - path: /blog
            pathType: Prefix
            backend:
              service:
                name: blog
                port:
                  number: 80
```

### Step 3: Create the TLS Secret and apply

```bash
# Generate a self-signed cert for the demo host
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=mywebsite.local/O=mywebsite.local"

kubectl create secret tls mywebsite-tls --cert=tls.crt --key=tls.key

kubectl apply -f ingress-demo.yaml
```

---

## Verify & Troubleshoot

### Confirm the Ingress and its address

```bash
kubectl get ingress                                  # ADDRESS should populate (LB IP)
kubectl describe ingress site-ingress                 # rules, TLS, events, backend health
kubectl get svc -n ingress-nginx                      # controller's LoadBalancer EXTERNAL-IP
```

### Test routing (map the host locally first)

```bash
# Get the ingress entry point
INGRESS_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# Route by Host header without editing /etc/hosts:
curl -sk https://mywebsite.local/       --resolve mywebsite.local:443:$INGRESS_IP   # → WEB root
curl -sk https://mywebsite.local/blog   --resolve mywebsite.local:443:$INGRESS_IP   # → BLOG section
curl -s  http://mywebsite.local/        --resolve mywebsite.local:80:$INGRESS_IP    # HTTP
```

### Inspect the controller

```bash
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller --tail=100
# See the generated nginx.conf:
CTRL=$(kubectl get pod -n ingress-nginx -l app.kubernetes.io/component=controller -o name | head -1)
kubectl exec -n ingress-nginx $CTRL -- cat /etc/nginx/nginx.conf | grep -A5 mywebsite
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| Ingress `ADDRESS` empty forever | No controller installed, or its LB is `<pending>` | install controller; on local clusters use NodePort/port-forward |
| `404 default backend` | No rule matched host/path, or wrong `ingressClassName` | check `host`, `pathType`, and that `ingressClassName` matches the installed controller |
| `502 Bad Gateway` | Backend Service has no ready endpoints | `kubectl get endpoints <svc>`; fix pod readiness/targetPort |
| TLS warning / wrong cert | Secret missing, wrong type, or host mismatch | ensure `kubernetes.io/tls` Secret exists and `tls.hosts` matches the request host |
| `/blog` returns web content | `rewrite-target` / `pathType` misconfigured | verify `pathType: Prefix` and the rewrite annotation |
| Multiple Ingresses conflict | Two controllers both claim the Ingress | set explicit `ingressClassName` per Ingress |

### Clean up

```bash
kubectl delete -f ingress-demo.yaml
kubectl delete secret mywebsite-tls
# optionally remove the controller
helm uninstall ingress-nginx -n ingress-nginx
```
