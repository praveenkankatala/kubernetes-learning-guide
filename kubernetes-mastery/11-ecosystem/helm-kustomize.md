# Package Management — Helm & Kustomize

## Overview — the *Why* and *What*

Raw YAML doesn't scale. The moment you need the same app in dev, staging, and prod — with
different replica counts, image tags, and resource limits — copy-pasting manifests becomes an
error-prone nightmare. Two tools solve this, with opposite philosophies:

- **Helm** — a **templating** package manager. You write templates with `{{ }}` placeholders
  and fill them from a `values.yaml`. Ships apps as versioned, shareable **charts**. Think
  `apt`/`npm`/Terraform modules for Kubernetes.
- **Kustomize** — a **template-free** overlay tool (built into `kubectl`). You keep plain,
  valid YAML as a **base** and layer environment-specific **patches** on top. No placeholders,
  no new templating language.

They're not mutually exclusive — many teams template a third-party app with Helm and customize
it further with Kustomize.

---

## Diagram — templating vs overlays

```mermaid
graph TB
    subgraph "Helm — one template, many value files"
        T["templates/*.yaml<br/>(with {{ .Values.x }})"] --> H{{"helm template / install"}}
        VD["values-dev.yaml"] --> H
        VP["values-prod.yaml"] --> H
        H --> RD["Dev manifests"]
        H --> RP["Prod manifests"]
    end
    subgraph "Kustomize — one base, many overlays"
        B["base/ (plain valid YAML)"] --> K{{"kubectl kustomize"}}
        OD["overlays/dev/ (patches)"] --> K
        OP["overlays/prod/ (patches)"] --> K
        K --> KD["Dev manifests"]
        K --> KP["Prod manifests"]
    end
```

**The trade-off:** Helm is more powerful (loops, conditionals, functions) but the templated
YAML isn't valid on its own. Kustomize keeps every file as real, apply-able YAML but can't do
logic — only structured overrides.

---

## Deep Dive — the pieces

### Helm chart structure

```
mychart/
├── Chart.yaml         # name, version, appVersion, dependencies (metadata)
├── values.yaml        # DEFAULT values (the "input form")
├── templates/         # the parameterized manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── _helpers.tpl   # reusable template snippets (named templates)
└── charts/            # vendored sub-chart dependencies
```

Key Helm mechanics:

- **`{{ .Values.replicaCount }}`** pulls from `values.yaml` (or a `-f override.yaml` / `--set`).
- **`{{ .Release.Name }}`, `{{ .Chart.Name }}`** are built-in objects.
- A **Release** is one installed instance of a chart; Helm tracks its **revision history**, so
  `helm rollback` restores a previous version atomically.
- **`helm template`** renders locally without touching the cluster (great for GitOps + review).

### Kustomize structure

```
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml     # lists resources + common labels
└── overlays/
    ├── dev/kustomization.yaml   # patches: replicas=1, dev image
    └── prod/kustomization.yaml  # patches: replicas=5, prod image, HPA
```

Key Kustomize mechanics: `patchesStrategicMerge` / `patches` (override fields), `images`
(swap tags without editing YAML), `configMapGenerator`/`secretGenerator` (auto-hash-suffixed
so rollouts trigger on config change), `commonLabels`, `namePrefix`/`nameSuffix`.

---

## Hands-on

### A minimal Helm chart

`Chart.yaml`:

```yaml
apiVersion: v2
name: web
description: A simple web app chart
type: application
version: 0.1.0            # chart version
appVersion: "1.27.3"     # app/image version
```

`values.yaml` (defaults):

```yaml
replicaCount: 2
image:
  repository: nginx
  tag: "1.27.3"
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

`templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
  labels:
    app: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-web
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-web
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
          resources:
{{ toYaml .Values.resources | indent 12 }}
```

Deploy per environment with different values:

```bash
helm install web-dev  ./web --set replicaCount=1
helm install web-prod ./web -f values-prod.yaml
helm list
helm upgrade web-prod ./web --set image.tag=1.27.4
helm rollback web-prod 1        # instant revert to revision 1
```

### The same app with Kustomize

`base/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
commonLabels:
  app: web
```

`overlays/prod/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
namespace: production
replicas:
  - name: web
    count: 5
images:
  - name: nginx
    newTag: "1.27.4"
patches:
  - patch: |-
      - op: add
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 512Mi
    target:
      kind: Deployment
      name: web
```

Render and apply (Kustomize is built into kubectl):

```bash
kubectl kustomize overlays/prod            # render to stdout to review
kubectl apply -k overlays/prod             # build + apply in one step
```

---

## Verify & Troubleshoot

```bash
# --- Helm ---
helm list -A                               # all releases across namespaces
helm status web-prod                        # release health + notes
helm get values web-prod                    # the values actually used
helm history web-prod                       # revisions available for rollback
helm template ./web -f values-prod.yaml     # render locally to debug templates
helm lint ./web                             # catch chart errors before install

# --- Kustomize ---
kubectl kustomize overlays/prod | kubectl apply --dry-run=server -f -
diff <(kubectl kustomize overlays/dev) <(kubectl kustomize overlays/prod)
```

**Common pitfalls:**

1. **Helm indentation bugs** → `{{ toYaml ... | indent N }}` with the wrong N breaks rendering.
   Always `helm template` before install.
2. **`--set` type surprises** → `--set foo=1.10` may be read as a number; quote when needed.
3. **Kustomize `configMapGenerator` hash changes** → editing generated config renames the
   ConfigMap (hash suffix) and triggers a rollout. That's a feature, but surprising the first
   time.
4. **Mixing tools blindly** → if you Helm-render then Kustomize-patch, target the *rendered*
   resource names, which may include the release prefix.
