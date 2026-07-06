# ConfigMaps & Secrets

## Overview — the *Why* and *What*

The golden rule of container config: **never hardcode configuration or credentials into your
image**. If the database URL differs between dev and prod, hardcoding it forces you to build
two images — defeating the "build once, run anywhere" promise of containers.

Kubernetes decouples config from code with two objects:

| Object | Holds | Cloud equivalent |
|--------|-------|------------------|
| **ConfigMap** | Non-sensitive config (URLs, feature flags, whole config files) | AWS SSM Parameter Store |
| **Secret** | Sensitive data (passwords, API keys, TLS certs, registry creds) | AWS Secrets Manager / Azure Key Vault |

From the pod's perspective they're used **identically** — injected as environment variables
or mounted as files. The difference is intent, handling, and access control.

---

## Diagram — injecting config into a pod

```mermaid
graph LR
    subgraph Stored["Stored in etcd"]
        CM["ConfigMap<br/>LOG_LEVEL=debug<br/>app.conf (file)"]
        SEC["Secret<br/>DB_PASSWORD=•••<br/>tls.crt / tls.key"]
    end

    subgraph Pod
        C["container"]
        ENV["env vars:<br/>LOG_LEVEL, DB_PASSWORD"]
        FILES["mounted files:<br/>/etc/app/app.conf<br/>/etc/tls/tls.crt"]
    end

    CM -->|"as env var"| ENV
    SEC -->|"as env var"| ENV
    CM -->|"as volume file"| FILES
    SEC -->|"as volume file (tmpfs/RAM)"| FILES
    ENV --> C
    FILES --> C
```

**Two injection methods:**

- **Environment variables** — best for short key/value settings. Simple, but env vars are
  **not** auto-updated if the ConfigMap/Secret changes (pod restart required).
- **Mounted volume (files)** — best for whole config files or certs. **Volume-mounted values
  *do* auto-update** in the container (with a short delay) when the source changes — no
  restart needed (though the app must re-read the file).

---

## Deep Dive — ConfigMaps

A ConfigMap is a map of key→value pairs (values can be short strings or entire file
contents). Common uses: env vars (`LOG_LEVEL=debug`), endpoints
(`DB_HOST=db.internal`), and config files (`nginx.conf`, `settings.json`).

Ways to populate it: `--from-literal`, `--from-file`, `--from-env-file`, or declarative YAML
`data:` (UTF-8 text) / `binaryData:` (base64 binary).

## Deep Dive — Secrets

A Secret holds a **small** amount of sensitive data. Built-in **types** tell Kubernetes how
to handle it:

| Type | Purpose |
|------|---------|
| `Opaque` | Default; arbitrary key/value (passwords, tokens) |
| `kubernetes.io/tls` | A cert/key pair (`tls.crt` + `tls.key`) for Ingress/HTTPS |
| `kubernetes.io/dockerconfigjson` | Registry credentials for pulling private images |
| `kubernetes.io/service-account-token` | A token for a pod to call the Kubernetes API |
| `kubernetes.io/basic-auth`, `.../ssh-auth` | Basic-auth creds / SSH private keys |

### ⚠️ The critical security caveat: Secrets are **not encrypted by default**

A standard Secret is only **base64-encoded** — that is *encoding*, not *encryption*. Anyone
who can read the Secret object can decode it in seconds. Secrets are still safer than
ConfigMaps/hardcoding because:

- **RBAC** can forbid viewing Secrets while allowing ConfigMaps.
- They don't accidentally land in Git alongside code.
- Mounted as volumes, they live in **tmpfs (RAM)**, never touching the node's disk.

For real protection, do one or more of:

1. **Encryption at rest** — enable etcd encryption (`EncryptionConfiguration`) so Secrets are
   encrypted in the datastore.
2. **External secret managers** — pull from AWS Secrets Manager / HashiCorp Vault / Azure Key
   Vault via the **Secrets Store CSI Driver** or **External Secrets Operator**, so Kubernetes
   never persists the raw secret.
3. **RBAC least privilege** — tightly restrict who/what can `get`/`list` Secrets.

---

## Hands-on — ConfigMap + Secret consumed both ways

```yaml
# ---------------------------------------------------------------
# 1. ConfigMap: short values + a whole config file
# ---------------------------------------------------------------
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
data:
  LOG_LEVEL: "debug"                       # simple key/value
  DB_HOST: "db.default.svc.cluster.local"
  app.properties: |                        # an entire file, mounted later
    server.port=8080
    cache.enabled=true
    cache.ttl=300
---
# ---------------------------------------------------------------
# 2. Secret (Opaque): base64 is applied automatically with stringData
# ---------------------------------------------------------------
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
  namespace: default
type: Opaque
stringData:                                # stringData = plaintext in, K8s base64-encodes
  DB_PASSWORD: "S3cr3t-P@ss"
  API_KEY: "ak_live_1234567890"
---
# ---------------------------------------------------------------
# 3. Pod consuming BOTH env-vars and file mounts
# ---------------------------------------------------------------
apiVersion: v1
kind: Pod
metadata:
  name: configured-app
  namespace: default
spec:
  containers:
    - name: app
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          echo "LOG_LEVEL=$LOG_LEVEL DB_HOST=$DB_HOST";
          echo "DB_PASSWORD is set: $( [ -n "$DB_PASSWORD" ] && echo yes )";
          echo "--- mounted config file ---"; cat /etc/config/app.properties;
          echo "--- mounted secret file ---"; ls -l /etc/secret;
          sleep 3600
      env:
        # Single key from a ConfigMap as an env var
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: DB_HOST
        # Single key from a Secret as an env var
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: DB_PASSWORD
      # Pull ALL keys from a ConfigMap/Secret at once:
      envFrom:
        - secretRef:
            name: app-secret               # injects API_KEY (and DB_PASSWORD) too
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config            # app.properties appears here as a file
          readOnly: true
        - name: secret-vol
          mountPath: /etc/secret            # secret keys appear as files (tmpfs)
          readOnly: true
  volumes:
    - name: config-vol
      configMap:
        name: app-config
        items:
          - key: app.properties
            path: app.properties
    - name: secret-vol
      secret:
        secretName: app-secret
        defaultMode: 0400                   # read-only to owner
---
# ---------------------------------------------------------------
# 4. A TLS Secret (used by Ingress) — created imperatively below,
#    shown here for the manifest shape
# ---------------------------------------------------------------
# apiVersion: v1
# kind: Secret
# metadata: { name: mywebsite-tls }
# type: kubernetes.io/tls
# data: { tls.crt: <base64>, tls.key: <base64> }
```

### Deploy (declarative + imperative examples)

```bash
kubectl apply -f config-demo.yaml

# Imperative equivalents you'll use in practice:
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-file=app.properties=./app.properties

kubectl create secret generic app-secret \
  --from-literal=DB_PASSWORD='S3cr3t-P@ss' \
  --from-literal=API_KEY='ak_live_1234567890'

# TLS secret (used by Ingress)
kubectl create secret tls mywebsite-tls --cert=tls.crt --key=tls.key

# Private registry secret (for imagePullSecrets)
kubectl create secret docker-registry regcred \
  --docker-server=<registry> --docker-username=<user> \
  --docker-password=<pass> --docker-email=<email>
```

---

## Verify & Troubleshoot

### Inspect

```bash
kubectl get configmap app-config -o yaml
kubectl describe configmap app-config

kubectl get secret app-secret
kubectl describe secret app-secret            # shows keys + byte counts, NOT values
```

### Decode a Secret value (base64)

```bash
kubectl get secret app-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 --decode; echo
# All keys at once:
kubectl get secret app-secret -o go-template='{{range $k,$v := .data}}{{$k}}={{$v | base64decode}}{{"\n"}}{{end}}'
```

### Confirm the pod actually received them

```bash
kubectl logs configured-app                                   # our demo prints them
kubectl exec configured-app -- printenv | grep -E 'LOG_LEVEL|DB_HOST|DB_PASSWORD|API_KEY'
kubectl exec configured-app -- cat /etc/config/app.properties
kubectl exec configured-app -- ls -l /etc/secret
```

### Update config and roll it out

```bash
# Volume-mounted values auto-refresh (seconds). Env-var values need a restart:
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=info --from-file=app.properties=./app.properties \
  --dry-run=client -o yaml | kubectl apply -f -

# Force pods to pick up new ENV values:
kubectl rollout restart deployment/<name>
```

### Common failure modes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| Pod `CreateContainerConfigError` | Referenced ConfigMap/Secret or key doesn't exist | create it; check exact `name`/`key` (case-sensitive) |
| Env var empty in container | `optional: true` on a missing key, or wrong key name | verify the key exists in the source object |
| Config change didn't take effect | Injected as env var (not a volume) | `kubectl rollout restart` the workload |
| Secret value looks garbled | You're seeing base64, not plaintext | `base64 --decode` it |
| `ImagePullBackOff` on private image | Missing/incorrect `imagePullSecrets` | create a `docker-registry` secret and reference it in the pod spec |
| Anyone can read prod passwords | Secrets unencrypted + loose RBAC | enable etcd encryption / external manager; tighten RBAC |

### Clean up

```bash
kubectl delete -f config-demo.yaml
kubectl delete secret mywebsite-tls regcred --ignore-not-found
```
