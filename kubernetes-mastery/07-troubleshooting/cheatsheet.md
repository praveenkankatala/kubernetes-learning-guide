# The Kubernetes Cheatsheet & Troubleshooting Guide

The steering wheel of the cluster is `kubectl`. This file is the topic-wise command
reference plus a systematic debugging methodology. Keep it open in a second tab.

---

## The Golden Debugging Flow

When *anything* is broken, follow the traffic and the object graph. `kubectl describe` at
each hop tells you where the chain snaps.

```mermaid
graph TB
    START(["Something is broken"]) --> Q1{"Is the object even there?"}
    Q1 -->|"no"| A1["kubectl get all -A<br/>check namespace / typo"]
    Q1 -->|"yes"| Q2{"Pod Running & Ready?"}
    Q2 -->|"Pending"| A2["describe pod → Events<br/>scheduling / image / quota"]
    Q2 -->|"CrashLoopBackOff"| A3["logs --previous<br/>fix app / command"]
    Q2 -->|"ImagePullBackOff"| A4["describe pod<br/>fix tag / imagePullSecrets"]
    Q2 -->|"Running but not Ready"| A5["describe pod<br/>readiness probe"]
    Q2 -->|"Running & Ready"| Q3{"Reachable via Service?"}
    Q3 -->|"no endpoints"| A6["get endpoints<br/>selector vs labels"]
    Q3 -->|"endpoints ok"| Q4{"Reachable via Ingress?"}
    Q4 -->|"502 / 404"| A7["describe ingress<br/>controller logs"]
    Q4 -->|"ok"| DONE(["It works 🎉"])
```

**The mantra:** `Internet → Ingress → Service → Endpoints → Pod → Container`. Walk it in
order; `describe` each step.

```
kubectl describe <kind> <name>     # ← your #1 tool: read the Events section first
kubectl logs <pod> [-c container]  # ← your #2 tool: what did the app actually say
kubectl get events --sort-by=.lastTimestamp   # ← cluster-wide recent activity
```

---

## 1. Cluster Information & Context

```bash
kubectl config get-contexts                          # list clusters you can reach
kubectl config current-context                       # which one am I on?
kubectl config use-context <context-name>            # switch cluster
kubectl config set-context --current --namespace=<ns> # set default namespace
kubectl cluster-info                                 # API + DNS endpoints
kubectl cluster-info dump                            # everything (huge; for deep debug)
kubectl get nodes -o wide                            # nodes, IPs, versions, OS
kubectl api-resources                                # every resource kind + shortname
kubectl api-versions                                 # available API groups/versions
kubectl version                                      # client + server versions
kubectl explain deployment.spec.strategy             # inline docs for any field
```

## 2. Pod Management

```bash
kubectl get pods                                     # current namespace
kubectl get pods -A                                  # all namespaces
kubectl get pods -o wide                             # + node, IP
kubectl get pods --show-labels                       # labels column
kubectl get pods -w                                  # watch live
kubectl run nginx --image=nginx                      # imperative pod
kubectl run tmp --image=busybox -it --rm --restart=Never -- sh   # throwaway debug pod
kubectl describe pod <pod>                            # events, probes, restarts (READ FIRST)
kubectl delete pod <pod>
kubectl delete pod <pod> --grace-period=0 --force    # force-remove a stuck pod
kubectl get pod <pod> -o yaml                        # full spec + status
```

## 3. Deployments & Scaling

```bash
kubectl get deploy                                   # READY/UP-TO-DATE/AVAILABLE
kubectl scale deploy/<name> --replicas=5
kubectl edit deploy/<name>                           # live-edit
kubectl set image deploy/<name> <container>=<image>:<tag>   # trigger rolling update
kubectl rollout status deploy/<name>                 # block until rollout done
kubectl rollout history deploy/<name>                # list revisions
kubectl rollout history deploy/<name> --revision=2   # inspect one
kubectl rollout undo deploy/<name>                   # roll back to previous
kubectl rollout undo deploy/<name> --to-revision=2   # roll back to specific
kubectl rollout restart deploy/<name>                # rolling restart (re-read config)
kubectl rollout pause deploy/<name>                  # batch edits...
kubectl rollout resume deploy/<name>                 # ...then one rollout
kubectl autoscale deploy/<name> --min=3 --max=10 --cpu-percent=70   # create HPA
kubectl get hpa                                       # autoscaler status
```

## 4. Networking: Services & Ingress

```bash
kubectl get svc                                      # types, cluster/external IPs, ports
kubectl expose deploy/<name> --port=80 --target-port=8080 --type=NodePort
kubectl get endpoints <svc>                          # pod IPs behind a Service
kubectl get endpointslices                           # newer endpoint model
kubectl get ingress                                  # a.k.a. `kubectl get ing`
kubectl describe ingress <name>                      # rules, TLS, backend health
kubectl get networkpolicy                            # a.k.a. `kubectl get netpol`
# DNS + connectivity test from inside the cluster:
kubectl run neterr --image=nicolaka/netshoot -it --rm -- bash
#   then: nslookup <svc>.<ns>.svc.cluster.local ; curl -v <svc>:80
```

## 5. Storage: Volumes & Claims

```bash
kubectl get pv                                       # cluster-scoped volumes
kubectl get pvc                                      # namespaced claims + STATUS
kubectl get storageclass                             # a.k.a. `kubectl get sc` (note default)
kubectl describe pvc <name>                           # provisioning/binding events
kubectl patch pvc <name> -p '{"spec":{"resources":{"requests":{"storage":"10Gi"}}}}'  # expand
```

## 6. ConfigMaps & Secrets

```bash
kubectl get cm                                        # ConfigMaps
kubectl get cm <name> -o yaml
kubectl create cm <name> --from-literal=KEY=value --from-file=./file.conf
kubectl get secrets
kubectl describe secret <name>                        # keys only, not values
kubectl create secret generic <name> --from-literal=password=12345
kubectl create secret tls <name> --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred --docker-server=... --docker-username=... --docker-password=...
# decode:
kubectl get secret <name> -o jsonpath='{.data.password}' | base64 --decode; echo
```

## 7. Scheduling: Nodes, Labels, Taints, Annotations

```bash
kubectl label node <node> disktype=ssd               # add label
kubectl label node <node> disktype-                  # remove label (trailing -)
kubectl label pods -l app=web team=payments          # bulk-label matching pods
kubectl annotate pod <pod> owner=platform-team        # add annotation
kubectl taint node <node> key=value:NoSchedule       # repel pods
kubectl taint node <node> key:NoSchedule-            # remove taint
kubectl cordon <node>                                # mark unschedulable
kubectl uncordon <node>                              # re-enable scheduling
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data   # evict for maintenance
```

## 8. RBAC: Roles & Permissions

```bash
kubectl get sa                                        # service accounts
kubectl get roles,rolebindings,clusterroles,clusterrolebindings
kubectl auth can-i create pods                        # can *I* do this?
kubectl auth can-i list secrets --as=system:serviceaccount:default:my-sa   # can a SA?
kubectl auth can-i '*' '*' --all-namespaces           # am I cluster-admin?
kubectl create role reader --verb=get,list,watch --resource=pods
kubectl create rolebinding sarah-reader --role=reader --user=sarah
```

## 9. Troubleshooting & Debugging (the senior skills)

```bash
kubectl logs <pod>                                    # stdout/stderr
kubectl logs <pod> -c <container>                     # specific container
kubectl logs <pod> -f                                 # follow (tail -f)
kubectl logs <pod> --previous                         # last CRASHED instance's logs
kubectl logs -l app=web --tail=50 --all-containers    # across all matching pods
kubectl exec -it <pod> -- /bin/bash                   # shell in (or sh)
kubectl exec -it <pod> -c <container> -- sh            # into a specific container
kubectl debug <pod> -it --image=busybox --target=<container>   # ephemeral debug container
kubectl debug node/<node> -it --image=ubuntu           # debug a node
kubectl port-forward <pod> 8080:80                     # local:remote
kubectl port-forward svc/<svc> 8080:80                 # forward to a Service
kubectl cp <pod>:/remote/path ./local/path             # copy out
kubectl cp ./local/path <pod>:/remote/path             # copy in
kubectl top node                                       # node CPU/mem (needs metrics-server)
kubectl top pod                                        # pod CPU/mem
kubectl get events --sort-by=.lastTimestamp            # recent cluster events
kubectl get events --field-selector type=Warning       # only warnings
```

## 10. Helm

```bash
helm repo add <name> <url>                             # add a chart repo
helm repo update                                       # refresh indexes
helm search hub <keyword>                              # search Artifact Hub
helm search repo <keyword>                              # search added repos
helm install <release> <chart>                          # install
helm install <release> <chart> -f values.yaml           # with custom values
helm upgrade <release> <chart> -f values.yaml           # upgrade
helm upgrade --install <release> <chart>                # install-or-upgrade
helm list -A                                            # releases in all namespaces
helm status <release>                                   # current state
helm history <release>                                  # revision history
helm rollback <release> <revision>                      # roll back
helm uninstall <release>                                # remove
helm template <chart>                                   # render YAML locally (no install)
```

## 11. Output Formatting & jq-style queries

```bash
kubectl get all -n <ns>                                 # everything in a namespace
kubectl get pod <name> -o yaml                          # YAML
kubectl get pod <name> -o json                          # JSON
kubectl get pods -o wide                                # extra columns
kubectl get pods -o name                                # just names (for scripting)
kubectl get pods -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get svc <name> -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
kubectl get pods --sort-by=.metadata.creationTimestamp
kubectl get pods --field-selector status.phase=Running
```

## 12. Apply / Diff / Dry-run / Delete

```bash
kubectl apply -f manifest.yaml                          # declarative create/update
kubectl apply -f ./dir/                                 # a whole directory
kubectl apply -k ./overlays/prod/                       # Kustomize overlay
kubectl diff -f manifest.yaml                           # preview changes before applying
kubectl apply -f manifest.yaml --dry-run=server         # validate without persisting
kubectl create -f manifest.yaml --dry-run=client -o yaml # generate/scaffold YAML
kubectl delete -f manifest.yaml                         # delete what the file declares
kubectl replace --force -f manifest.yaml                # delete+recreate (for immutable fields)
```

---

## Symptom → Cause → Fix (master table)

| Symptom | Likely cause | First command | Fix |
|---------|--------------|---------------|-----|
| Pod `Pending` | No node fits / quota full / no PV | `kubectl describe pod` (Events) | lower requests, free capacity, fix StorageClass |
| `ImagePullBackOff` | Bad tag / private registry auth | `kubectl describe pod` | fix image tag; add `imagePullSecrets` |
| `CrashLoopBackOff` | App exits on start | `kubectl logs <pod> --previous` | fix command/config/app bug |
| `CreateContainerConfigError` | Missing ConfigMap/Secret/key | `kubectl describe pod` | create the object; fix names |
| `READY 1/2`, never ready | Readiness probe failing | `kubectl describe pod` | fix probe path/port; check app health |
| `OOMKilled` | Exceeded memory limit | `kubectl describe pod` | raise `limits.memory` / fix leak |
| `Evicted` | Node disk/memory pressure | `kubectl describe node` | free resources; set requests/limits |
| Service unreachable, `endpoints <none>` | Selector ≠ pod labels, or not Ready | `kubectl get endpoints <svc>` | align labels; fix readiness |
| `LoadBalancer` `<pending>` | No cloud provider/CCM | `kubectl describe svc` | use NodePort locally; check CCM/IAM on cloud |
| Ingress `404 default backend` | No matching rule / wrong ingressClass | `kubectl describe ingress` | fix host/path; set `ingressClassName` |
| Ingress `502` | Backend has no ready endpoints | `kubectl get endpoints <svc>` | fix pod readiness / `targetPort` |
| NetworkPolicy not enforced | CNI doesn't support policy (Flannel) | check CNI | switch to Calico/Cilium |
| PVC stuck `Pending` | No default SC / no matching PV | `kubectl describe pvc` | set `storageClassName`; provision PV |
| Node `NotReady` | kubelet/CNI down, partition | `kubectl describe node`; `journalctl -u kubelet` | restart kubelet; fix CNI/network |
| `kubectl` hangs | API server down / wrong context | `kubectl config current-context` | fix kubeconfig; check control plane |
| Deployment rollout stuck | New pods never Ready | `kubectl rollout status`; `describe` | `rollout undo`; fix image/probe |

---

## Productivity setup (mention in interviews)

```bash
# Shell aliases + completion — standard for live troubleshooting
alias k=kubectl
source <(kubectl completion bash)         # or zsh
complete -o default -F __start_kubectl k

# Pin a namespace so you can drop -n everywhere
kubectl config set-context --current --namespace=<ns>

# Handy tools worth installing:
#   kubectx / kubens  — fast context & namespace switching
#   k9s               — terminal UI for the whole cluster
#   stern             — multi-pod log tailing
#   kubectl-neat      — strip clutter from `get -o yaml`
```

---

## One-liners you'll reach for constantly

```bash
# Everything wrong in the cluster, right now:
kubectl get pods -A | grep -Ev 'Running|Completed'

# Most recent warning events:
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail -20

# Which pods are hammering CPU/memory:
kubectl top pods -A --sort-by=cpu | head
kubectl top pods -A --sort-by=memory | head

# What image is actually running:
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'

# Restart every deployment in a namespace (e.g. after a config change):
kubectl rollout restart deployment -n <ns>
```
