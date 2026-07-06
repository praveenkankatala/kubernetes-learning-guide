# Pods

## Overview — the *Why* and *What*

A **Pod** is the smallest deployable unit in Kubernetes. It is a *wrapper* (an envelope)
around one or more containers. Kubernetes never manages a bare container — it only ever
manages Pods.

Why does the Pod exist at all if Docker already runs containers? Because sometimes two
containers are so tightly coupled they must share the same network and storage and always
live on the same machine. The Pod is the unit that guarantees co-location and shared
context.

Every Pod provides its containers with:

- **A shared network namespace** — one IP address for the whole Pod. Containers inside talk
  to each other over `localhost`.
- **Shared storage** — volumes mounted into the Pod are visible to all its containers.
- **A shared lifecycle** — the containers are scheduled, started, and (usually) terminated
  together.

> **The golden rule of Pods: they are mortal.** A Pod is never healed in place. If it dies,
> the record is thrown away and a brand-new Pod (new IP, new name) is created to replace it.
> That is why you almost never create Pods directly — you use a
> [Deployment](../03-workloads/deployments.md), StatefulSet, or DaemonSet to manage them.

---

## Diagram — anatomy of a Pod

```mermaid
graph TB
    subgraph Node["Worker Node"]
        subgraph Pod["Pod  (IP: 10.244.1.7)"]
            direction LR
            C1["main container<br/>web server :80"]
            C2["sidecar container<br/>log shipper"]
            VOL[("shared volume<br/>emptyDir")]
        end
    end

    C1 <-->|"localhost:80"| C2
    C1 -->|"write logs"| VOL
    C2 -->|"read logs"| VOL
```

```
  ┌────────────────── Pod (single shared IP) ──────────────────┐
  │                                                            │
  │   [ container: app ]  ◄── localhost ──►  [ container: sidecar ] │
  │          │                                     │           │
  │          └────────► shared volume  ◄───────────┘           │
  │                                                            │
  └────────────────────────────────────────────────────────────┘
        │  network namespace shared  │  storage shared  │
```

---

## Deep Dive — the multi-container patterns

Most Pods are **single-container** (a 1:1 wrapper). Multi-container Pods exist for a few
well-known patterns where a helper must share the main container's network/disk:

| Pattern | What the helper does | Example |
|---------|----------------------|---------|
| **Sidecar** | Extends/augments the main app | Log shipper reading the app's logs from a shared volume |
| **Ambassador** | Proxies the app's outbound connections | Local proxy that handles DB sharding/retries |
| **Adapter** | Normalizes the app's output for the outside | Reformats metrics into a Prometheus-friendly shape |
| **Init container** | Runs to completion *before* app containers start | Wait for a DB, run migrations, fetch config |

**Init containers** run sequentially and must each exit successfully before the next runs
and before the main containers start. They are perfect for "do this setup first" tasks.

---

## Deep Dive — the Pod Lifecycle

### Part 1: The 5 Pod **Phases** (the `STATUS` column)

| Phase | Meaning | What's happening |
|-------|---------|------------------|
| `Pending` | Accepted but not running yet | Scheduler is placing it, or the node is pulling the image. Stuck here forever = no node has room, or image can't be pulled. |
| `Running` | Bound to a node, at least one container started | Note: "Running" ≠ "healthy". Probes decide health. |
| `Succeeded` | All containers exited 0 on purpose | Typical for Jobs, not long-running servers. Not restarted. |
| `Failed` | All containers terminated, ≥1 with non-zero exit | Crash, OOM, or node hardware failure. |
| `Unknown` | Control plane lost contact | Usually the node lost network to the API server. |

### Part 2: Container **States** (inside the Pod)

Each container is in one of: **Waiting** (pulling image / mounting secret),
**Running** (executing), or **Terminated** (finished or crashed).

The **restart policy** governs what happens on exit:

- `Always` (default) — restart the container whenever it stops.
- `OnFailure` — restart only on non-zero exit (common for Jobs).
- `Never` — never restart.

Repeated crashes produce the familiar `CrashLoopBackOff` state — the kubelet keeps
restarting with exponential backoff.

### Part 3: **Probes** (health checks)

A container being "Running" doesn't mean your app works — it might be frozen or still
warming up. Three probe types solve this:

```mermaid
graph LR
    START(["container starts"]) --> SP{"Startup Probe<br/>booted yet?"}
    SP -->|"pass"| LP{"Liveness Probe<br/>frozen?"}
    SP -->|"fail (still booting)"| SP
    LP -->|"fail"| KILL["kill & restart container"]
    LP -->|"pass"| RP{"Readiness Probe<br/>ready for traffic?"}
    RP -->|"fail"| REMOVE["remove from Service endpoints<br/>(don't kill)"]
    RP -->|"pass"| SERVE["receive traffic"]
```

| Probe | Question | On failure |
|-------|----------|------------|
| **Startup** | Has the app finished booting? | Hold off other probes; if it never passes, kill & restart. Protects slow-starting apps. |
| **Liveness** | Is the app frozen/deadlocked? | **Kill and restart** the container. |
| **Readiness** | Can the app take traffic *right now*? | **Remove from Service** endpoints (do NOT kill) until it passes again. |

Probe mechanisms: `httpGet`, `tcpSocket`, `exec` (run a command; exit 0 = pass), and
`grpc`.

---

## Hands-on — a complete, production-shaped Pod

This manifest shows an init container, a main app, a sidecar, all three probe types,
resource requests/limits, a shared volume, and a security context. Every field is annotated.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
  namespace: default
  labels:
    app: web
    tier: frontend
spec:
  # RestartPolicy for the whole pod. Always = long-running server.
  restartPolicy: Always

  # Pod-level security hardening (applies to all containers unless overridden)
  securityContext:
    runAsNonRoot: true          # refuse to run as root
    runAsUser: 1000             # run as UID 1000
    fsGroup: 2000               # group that owns mounted volumes

  # Init containers run to completion, in order, BEFORE app containers start.
  initContainers:
    - name: wait-for-config
      image: busybox:1.36
      command: ["sh", "-c", "echo 'startup config ready' > /work/ready.txt"]
      volumeMounts:
        - name: shared-data
          mountPath: /work

  containers:
    # ---- Main application container ----
    - name: web
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
      resources:
        requests:                # guaranteed minimum (scheduler reserves this)
          cpu: "100m"
          memory: "128Mi"
        limits:                  # hard cap (exceeding memory => OOMKilled)
          cpu: "500m"
          memory: "256Mi"
      startupProbe:              # give slow boots up to 30s (6 * 5s) before other probes
        httpGet:
          path: /
          port: http
        failureThreshold: 6
        periodSeconds: 5
      livenessProbe:             # frozen? restart it
        httpGet:
          path: /
          port: http
        initialDelaySeconds: 10
        periodSeconds: 10
        failureThreshold: 3
      readinessProbe:            # ready for traffic? gate the Service
        httpGet:
          path: /
          port: http
        initialDelaySeconds: 5
        periodSeconds: 5
      volumeMounts:
        - name: shared-data
          mountPath: /usr/share/nginx/html/data

    # ---- Sidecar container: reads shared volume ----
    - name: log-sidecar
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /data/ready.txt"]
      resources:
        requests:
          cpu: "50m"
          memory: "64Mi"
        limits:
          cpu: "100m"
          memory: "128Mi"
      volumeMounts:
        - name: shared-data
          mountPath: /data

  volumes:
    - name: shared-data
      emptyDir: {}               # temporary volume, shared by all containers in the pod
```

### Deploy

```bash
kubectl apply -f web-with-sidecar.yaml
```

---

## Verify & Troubleshoot

### Confirm it's healthy

```bash
kubectl get pod web-with-sidecar -o wide          # STATUS should be Running, READY 2/2
kubectl get pod web-with-sidecar -o wide -w        # watch it come up live
```

### Inspect everything

```bash
kubectl describe pod web-with-sidecar              # events, probe results, restart counts
kubectl get pod web-with-sidecar -o yaml           # full spec + status
```

### Logs (per container — a multi-container pod needs `-c`)

```bash
kubectl logs web-with-sidecar -c web
kubectl logs web-with-sidecar -c log-sidecar -f    # follow
kubectl logs web-with-sidecar -c web --previous    # logs from the last crashed instance
```

### Exec in / port-forward for hands-on debugging

```bash
kubectl exec -it web-with-sidecar -c web -- sh     # shell into the main container
kubectl port-forward pod/web-with-sidecar 8080:80  # then curl http://localhost:8080
```

### Ephemeral debug container (when the image has no shell)

```bash
kubectl debug web-with-sidecar -it --image=busybox --target=web
```

### Reading the failure

| Symptom | Meaning | Fix |
|---------|---------|-----|
| Stuck `Pending` | No node fits, or image pulling | `describe pod` → Events; lower requests / fix node capacity |
| `ImagePullBackOff` | Bad image name/tag or missing registry creds | fix tag; add `imagePullSecrets` |
| `CrashLoopBackOff` | Container starts then exits repeatedly | `logs --previous`; fix the app / command |
| `READY 1/2` never reaches 2/2 | A container's readiness probe failing | `describe pod`; check probe path/port |
| `OOMKilled` in describe | Container exceeded its memory limit | raise `resources.limits.memory` or fix the leak |
| `CreateContainerConfigError` | Missing ConfigMap/Secret referenced | create the missing object; check names |

### Clean up

```bash
kubectl delete -f web-with-sidecar.yaml
# force-delete a stuck pod
kubectl delete pod web-with-sidecar --grace-period=0 --force
```
