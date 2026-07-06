# Metrics & Logging Architecture

## Overview — the *Why* and *What*

You can't operate what you can't see. Kubernetes gives you basic, short-lived data
(`kubectl top`, `kubectl logs`) but stores **no long-term history** and draws **no graphs**.
Production observability is built from two pillars plus a third for traces:

- **Metrics** — numeric time-series (CPU, memory, request rate, error rate). The de-facto stack
  is **Prometheus** (collection + storage) + **Grafana** (dashboards).
- **Logs** — text records from apps and system components. Centralized with an **EFK**
  (Elasticsearch + Fluent Bit/Fluentd + Kibana) or **LGTM** (Loki + Grafana, plus Tempo/Mimir)
  stack.
- **Traces** — request flow across services (Tempo/Jaeger). The "T" in LGTM.

The "three pillars of observability" are metrics, logs, and traces.

---

## Diagram — the observability data flow

```mermaid
graph TB
    subgraph "Sources"
        NODE["Node (kubelet / cAdvisor)"]
        APP["App Pods (/metrics endpoint)"]
        KSM["kube-state-metrics<br/>(object state)"]
        LOGS["Container stdout/stderr"]
    end
    subgraph "Metrics pipeline"
        PROM["Prometheus<br/>(scrape + TSDB)"]
        ALERT["Alertmanager<br/>(routing, paging)"]
    end
    subgraph "Logging pipeline"
        AGENT["Fluent Bit / Promtail<br/>(DaemonSet on every node)"]
        STORE["Loki / Elasticsearch"]
    end
    GRAF["Grafana<br/>(dashboards for BOTH)"]

    NODE --> PROM
    APP --> PROM
    KSM --> PROM
    PROM --> ALERT
    PROM --> GRAF
    LOGS --> AGENT --> STORE --> GRAF
```

**Two distinct pipelines, one pane of glass:** Prometheus *pulls* metrics on a schedule; a
log agent *pushes* logs it tails from each node. Grafana visualizes both.

---

## Deep Dive — the components

### Metrics side

| Component | Role |
|---|---|
| **metrics-server** | Lightweight, in-memory. Powers `kubectl top` and the HPA. **Not** long-term storage. |
| **cAdvisor** | Built into the kubelet; exposes per-container CPU/memory/network. |
| **Prometheus** | Scrapes `/metrics` endpoints on an interval, stores in its time-series DB, evaluates alert rules. Pull-based. |
| **kube-state-metrics** | Exposes the *state of objects* (desired vs ready replicas, Pod phase, restart counts) as metrics — complements cAdvisor's *resource* metrics. |
| **node-exporter** | Per-node OS metrics (disk, filesystem, load). Runs as a DaemonSet. |
| **Alertmanager** | Deduplicates, groups, and routes Prometheus alerts to PagerDuty/Slack/email. |
| **Grafana** | Dashboards and queries over Prometheus (and Loki/Elasticsearch). |

**PromQL** is the query language. Example: 95th-percentile request latency, or
`sum(rate(container_cpu_usage_seconds_total[5m])) by (pod)`.

### Logging side

| Component | Role |
|---|---|
| **Fluent Bit / Fluentd** | Log collector/forwarder, deployed as a DaemonSet so it tails every node's container logs. Fluent Bit is the lightweight option. |
| **Promtail** | Loki's log agent (label-based, Prometheus-style). |
| **Elasticsearch / Loki** | The searchable store. Elasticsearch indexes full text; Loki indexes only labels (cheaper, pairs natively with Grafana). |
| **Kibana / Grafana** | The UI for searching and visualizing logs. |

**Why a DaemonSet for the agent?** Logs are written to each node's filesystem
(`/var/log/containers/`). One agent per node tails them all — see `03-workloads/daemonsets.md`.

---

## Hands-on — install and use the stacks

### metrics-server (required for `kubectl top` and HPA)

```bash
kubectl apply -f \
  https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# On local clusters (kind/minikube) you may need to allow insecure kubelet TLS:
kubectl patch deployment metrics-server -n kube-system --type=json -p \
  '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

### The kube-prometheus-stack (Prometheus + Grafana + Alertmanager, via Helm)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace
```

### A ServiceMonitor telling Prometheus to scrape your app

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: monitoring
  labels:
    release: monitoring          # must match the Prometheus 'ruleSelector' release label
spec:
  selector:
    matchLabels:
      app: my-app                # selects the Service exposing /metrics
  endpoints:
    - port: http                 # named port on the Service
      path: /metrics
      interval: 30s
```

### Loki + Promtail for logs (LGTM-lite, via Helm)

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  -n logging --create-namespace \
  --set promtail.enabled=true \
  --set grafana.enabled=false     # reuse the Grafana from kube-prometheus-stack
```

### A sample PrometheusRule (alert on Pods stuck restarting)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: pod-crashloop
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: pod.rules
      rules:
        - alert: PodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total[10m]) > 0
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "Pod {{ $labels.pod }} is crash-looping"
```

---

## Verify & Troubleshoot

```bash
# Metrics-server working? These should return data, not "error: metrics not available"
kubectl top nodes
kubectl top pods -A

# Reach Grafana locally (default kube-prometheus-stack service name)
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
# Default creds: admin / (kubectl get secret monitoring-grafana -o jsonpath='{.data.admin-password}' | base64 -d)

# Reach the Prometheus UI to run PromQL and check scrape targets
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
# In the UI: Status → Targets shows what's being scraped and any scrape errors

# Is Promtail tailing logs on every node?
kubectl get daemonset -n logging
kubectl logs -n logging ds/loki-promtail | tail -20
```

**Common pitfalls:**

1. **`kubectl top` returns "metrics not available"** → metrics-server not installed or failing
   kubelet TLS on local clusters (add `--kubelet-insecure-tls`).
2. **ServiceMonitor ignored** → its label doesn't match the Prometheus `serviceMonitorSelector`
   (usually the Helm `release` label). Check Prometheus → Targets.
3. **Log storage fills disk** → set retention on Loki/Elasticsearch; unbounded logs are a
   top cause of node disk pressure.
4. **Cardinality explosion** → high-cardinality labels (user IDs, request IDs) in metrics blow
   up Prometheus memory. Keep labels bounded.
