# Pod Security Standards (PSS)

## Overview — the *Why* and *What*

Most container images run as **root** by default. If an attacker breaks into a root container
with host access, they can often escape to the node. **Pod Security Standards** are three
predefined security profiles that constrain what a Pod is allowed to do, and the built-in
**Pod Security Admission (PSA)** controller enforces them per namespace.

PSS replaced the deprecated/removed **PodSecurityPolicy (PSP)**. It's enforced by simply
labeling a namespace — no extra controller to install.

The three profiles, from loose to strict:

| Profile | Intent | Allows |
|---|---|---|
| **Privileged** | Unrestricted | Everything (host namespaces, privileged containers, any capability) |
| **Baseline** | Minimally restrictive | Blocks known privilege escalations; permits most common apps |
| **Restricted** | Hardened best practice | Enforces non-root, dropped capabilities, seccomp, no privilege escalation |

---

## Diagram — profiles and enforcement modes

```mermaid
graph TB
    subgraph "Three profiles (increasing strictness)"
        P["Privileged<br/>(no restrictions)"] --> B["Baseline<br/>(block obvious escalations)"] --> R["Restricted<br/>(hardened, non-root)"]
    end
    subgraph "Three enforcement modes (per namespace label)"
        E["enforce<br/>(reject violating Pods)"]
        A["audit<br/>(allow, log to audit)"]
        W["warn<br/>(allow, warn the user)"]
    end
    NS["Namespace labels"] --> E
    NS --> A
    NS --> W
```

**Modes stack.** A single namespace can `enforce: baseline` (hard block) while
`warn: restricted` and `audit: restricted` (surface what you'd need to fix to graduate to the
stricter profile) — a graceful migration path.

---

## Deep Dive — what "Restricted" actually requires

To pass the **Restricted** profile, a Pod/container must set, among others:

- `securityContext.runAsNonRoot: true` — no running as UID 0.
- `securityContext.allowPrivilegeEscalation: false` — block `setuid`-style escalation.
- `securityContext.capabilities.drop: ["ALL"]` — drop all Linux capabilities (add back only
  `NET_BIND_SERVICE` if you truly need low ports).
- `securityContext.seccompProfile.type: RuntimeDefault` — apply the default syscall filter.
- No host namespaces (`hostNetwork`, `hostPID`, `hostIPC` must be false/unset).
- No `privileged: true`, no `hostPath` volumes.

### Enabling PSA on a namespace

Three label keys, each taking a profile value and an optional version pin:

```
pod-security.kubernetes.io/enforce: restricted
pod-security.kubernetes.io/enforce-version: latest
pod-security.kubernetes.io/warn: restricted
pod-security.kubernetes.io/audit: restricted
```

### `securityContext` at two levels

- **Pod-level** `spec.securityContext` — applies to all containers (e.g. `fsGroup`,
  `runAsNonRoot`).
- **Container-level** `spec.containers[].securityContext` — overrides for one container
  (e.g. `readOnlyRootFilesystem`, `capabilities`).

---

## Hands-on — a Restricted namespace and a compliant Pod

### Label the namespace to enforce Restricted

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: secure-apps
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

Or apply the labels imperatively to an existing namespace:

```bash
kubectl label namespace secure-apps \
  pod-security.kubernetes.io/enforce=restricted --overwrite
```

### A Pod that passes the Restricted profile

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hardened-app
  namespace: secure-apps
  labels:
    app: hardened-app
spec:
  securityContext:                    # Pod-level defaults
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: nginxinc/nginx-unprivileged:1.27.3  # image built to run as non-root
      ports:
        - containerPort: 8080         # unprivileged image listens on 8080, not 80
      securityContext:                # container-level hardening
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp             # writable scratch since rootfs is read-only
        - name: cache
          mountPath: /var/cache/nginx
        - name: run
          mountPath: /var/run
      resources:
        requests:
          cpu: "50m"
          memory: "64Mi"
        limits:
          cpu: "200m"
          memory: "128Mi"
  volumes:
    - name: tmp
      emptyDir: {}
    - name: cache
      emptyDir: {}
    - name: run
      emptyDir: {}
```

---

## Verify & Troubleshoot

```bash
# Applying a NON-compliant Pod to the Restricted namespace is rejected:
kubectl run root-pod --image=nginx -n secure-apps
#   Error: violates PodSecurity "restricted:latest":
#   allowPrivilegeEscalation != false, unrestricted capabilities,
#   runAsNonRoot != true, seccompProfile ...

# Confirm the namespace labels are set
kubectl get namespace secure-apps -o jsonpath='{.metadata.labels}' | tr ',' '\n'

# Dry-run to preview whether a manifest WOULD violate the profile (warn mode)
kubectl label namespace test pod-security.kubernetes.io/warn=restricted --overwrite
kubectl apply -f my-pod.yaml -n test   # warnings print without blocking

# Inspect a running Pod's effective security context
kubectl get pod hardened-app -n secure-apps -o jsonpath='{.spec.securityContext}'
kubectl get pod hardened-app -n secure-apps \
  -o jsonpath='{.spec.containers[0].securityContext}'
```

**Common pitfalls:**

1. **`readOnlyRootFilesystem: true` breaks apps that write to disk.** Mount `emptyDir` volumes
   at the exact paths the app writes (`/tmp`, cache, run dirs), as shown above.
2. **Image runs as root.** Many official images assume root. Use `-unprivileged` variants or
   rebuild with a non-root `USER`, and ensure the app listens on a port ≥ 1024.
3. **Enforcing Restricted cluster-wide overnight** breaks existing workloads. Roll out with
   `warn`/`audit` first, fix violations, then flip `enforce`.
4. **PSA is namespace-scoped only.** For fine-grained, resource-specific rules (e.g. "block
   `:latest` tags"), pair PSA with Kyverno/Gatekeeper (see `admission-controllers.md`).
