# Health Probes & Lifecycle Hooks

## Overview — the *Why* and *What*

A container being **Running** does not mean your application is **working**. The process can
be alive but deadlocked, or booted but not yet ready to serve traffic. Kubernetes closes this
gap with two mechanisms:

- **Probes** — automated health checks the kubelet runs against your container to decide
  whether to restart it, route traffic to it, or wait for it.
- **Lifecycle hooks** — code you run at defined moments (`postStart` right after the container
  starts, `preStop` right before it's killed) to warm up or drain gracefully.

Together they are what make **zero-downtime** deployments actually zero-downtime. Without a
readiness probe, a rolling update sends traffic to Pods that aren't ready and users see errors.

---

## Diagram — probes across the Pod lifecycle

```mermaid
graph LR
    START([Container starts]) --> SP{Startup Probe}
    SP -->|"not passed yet"| SP
    SP -->|"passed"| BOTH[Liveness + Readiness active]
    BOTH --> LP{Liveness Probe}
    BOTH --> RP{Readiness Probe}
    LP -->|"fails"| KILL["Kill & restart container"]
    LP -->|"passes"| BOTH
    RP -->|"fails"| REMOVE["Remove Pod from Service endpoints<br/>(no restart)"]
    RP -->|"passes"| SERVE["Pod receives traffic"]
    KILL --> START
```

**The critical distinction:**

| Probe | Question it answers | Failure action |
|---|---|---|
| **Startup** | "Has the app finished booting?" | Keep waiting; hold off liveness/readiness |
| **Liveness** | "Is the app frozen/deadlocked?" | **Restart** the container |
| **Readiness** | "Can the app serve traffic *right now*?" | **Remove from Service** (no restart) |

A frozen app fails *liveness* → restart. A busy-but-alive app fails *readiness* → traffic
paused until it recovers. Confusing these two is the most common probe mistake in production.

---

## Deep Dive — probe mechanisms and tuning

### The three probe handler types

Each probe uses exactly one handler:

1. **`httpGet`** — kubelet sends an HTTP GET to a path/port. Any `2xx`/`3xx` = success.
   Best for web services with a `/healthz` endpoint.
2. **`tcpSocket`** — kubelet opens a TCP connection to a port. Connects = success.
   Best for databases/brokers that don't speak HTTP.
3. **`exec`** — kubelet runs a command inside the container. Exit code `0` = success.
   Best for custom checks (e.g., `cat /tmp/ready`, a CLI health command).

### Tuning parameters (apply to every probe)

| Field | Meaning | Typical value |
|---|---|---|
| `initialDelaySeconds` | Wait this long before the *first* probe | `0`–`15` (prefer a startup probe instead) |
| `periodSeconds` | How often to probe | `10` |
| `timeoutSeconds` | Fail if no response within this window | `1`–`5` |
| `successThreshold` | Consecutive successes to be considered healthy | `1` (must be `1` for liveness/startup) |
| `failureThreshold` | Consecutive failures before acting | `3` |

**Startup probe budget:** an app that can take up to 5 minutes to boot needs
`failureThreshold × periodSeconds ≥ 300`, e.g. `failureThreshold: 30`, `periodSeconds: 10`.

### Lifecycle hooks

| Hook | When it runs | Common use |
|---|---|---|
| `postStart` | Immediately after the container is created (no guarantee it runs before the entrypoint) | Warm caches, register with a service |
| `preStop` | Immediately before the container receives `SIGTERM` | Drain connections, deregister from LB, `sleep` to let endpoints update |

The classic **graceful shutdown** pattern: a `preStop` `sleep 15` gives the Service/Ingress
time to stop routing new traffic to a terminating Pod *before* the app stops, eliminating the
brief window of connection-refused errors during rollouts.

---

## Hands-on — a Pod with all three probes and both hooks

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resilient-web
  namespace: default
  labels:
    app: resilient-web
spec:
  terminationGracePeriodSeconds: 40   # must exceed preStop sleep + drain time
  containers:
    - name: app
      image: nginx:1.27.3
      ports:
        - name: http
          containerPort: 80
      # STARTUP: gate liveness/readiness until the app has booted.
      # Allows up to 30 x 5s = 150s to start before being declared failed.
      startupProbe:
        httpGet:
          path: /
          port: http
        periodSeconds: 5
        failureThreshold: 30
      # LIVENESS: if the app freezes, restart it.
      livenessProbe:
        httpGet:
          path: /
          port: http
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3
      # READINESS: pause traffic while the app is not ready (no restart).
      readinessProbe:
        httpGet:
          path: /
          port: http
        periodSeconds: 10
        timeoutSeconds: 2
        successThreshold: 1
        failureThreshold: 3
      lifecycle:
        postStart:
          exec:
            command: ["/bin/sh", "-c", "echo 'container started' > /tmp/started"]
        preStop:
          # Sleep so the Service stops sending new traffic before shutdown.
          exec:
            command: ["/bin/sh", "-c", "sleep 15"]
      resources:
        requests:
          cpu: "50m"
          memory: "64Mi"
        limits:
          cpu: "200m"
          memory: "128Mi"
```

Deploy and watch the readiness gate in action:

```bash
kubectl apply -f resilient-web.yaml

# Watch STATUS and READY columns (READY shows 0/1 until readiness passes)
kubectl get pod resilient-web -w

# The Events section shows probe failures/successes and restarts
kubectl describe pod resilient-web
```

### `tcpSocket` and `exec` variants

```yaml
# For a database (no HTTP endpoint) — TCP handshake proves the port is open
livenessProbe:
  tcpSocket:
    port: 5432
  periodSeconds: 10
---
# For a custom app — a command's exit code proves health
readinessProbe:
  exec:
    command: ["/bin/sh", "-c", "test -f /var/run/app/ready"]
  periodSeconds: 5
```

---

## Verify & Troubleshoot

```bash
# See restart count — repeated restarts usually mean a bad LIVENESS probe
kubectl get pod resilient-web -o wide
# RESTARTS column climbing = liveness probe failing → container killed in a loop

# Events reveal the exact probe verdict
kubectl describe pod resilient-web | grep -A5 Events
#   "Liveness probe failed: HTTP probe failed with statuscode: 500"
#   "Readiness probe failed: dial tcp ... connection refused"

# Check whether the Pod is actually in a Service's endpoints
kubectl get endpoints my-service
# If a Pod is Running but missing here, its readiness probe is failing

# Test the health endpoint from inside the Pod to isolate app vs probe config
kubectl exec resilient-web -- wget -qO- http://localhost:80/
```

**Top production pitfalls:**

1. **Liveness probe too aggressive** → healthy-but-slow apps get killed in a restart loop.
   Use a **startup probe** to cover slow boots instead of a large `initialDelaySeconds`.
2. **Liveness and readiness pointing at the same heavy endpoint** → a slow dependency causes
   both traffic loss *and* restarts. Keep liveness cheap and local; readiness can check deps.
3. **No `preStop` + short grace period** → connection resets during every rollout. Add a
   `preStop` sleep and set `terminationGracePeriodSeconds` above it.
4. **Readiness that never recovers** → Pod is permanently pulled from the Service. Verify the
   probe actually flips back to success once the dependency is healthy.
