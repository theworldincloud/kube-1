# Kubernetes Learning Plan

**Goal:** Learn Kubernetes well enough to contribute as a data infra engineer on a team that uses **K8s + Helm + Karpenter**.

**Approach:** Concepts + hands-on in parallel, with emphasis on data-infra-relevant patterns (Jobs, StatefulSets, storage, operators, node scheduling) over web-app patterns (heavy Ingress focus).

---

## Why Kubernetes exists

You have an app in a Docker container. Now imagine:

- The container crashes — who restarts it?
- Traffic spikes — who adds more copies?
- A server dies — who moves containers to another server?
- You deploy a new version — how do you do it without downtime?

**Kubernetes is the "who"** — an orchestrator that runs containers across many machines and keeps them running the way you declared.

## Core mental model

1. **You declare what you want** in YAML ("I want 3 copies of my web app on port 80")
2. **Kubernetes makes it true and keeps it true** — the *reconciliation loop*. If something drifts, K8s fixes it.

That's it. Everything else is vocabulary.

## The 7 essential building blocks

**Infrastructure side:**

- **Cluster** — a group of machines K8s manages
- **Node** — one machine (VM, EC2, or your laptop)
- **Control plane** — the "brain": API server, scheduler, controller manager
- **Worker node** — where your containers actually run

**Workload side:**

- **Pod** — smallest unit. Wraps 1+ containers that share network/storage. Usually 1 container per pod. *Pods are disposable.*
- **Deployment** — manages a set of identical pods. Handles rollouts, scaling, self-healing.
- **Service** — a stable network address for a set of pods.
- **Ingress** — routes external HTTP traffic into Services.

```
                    ┌─────────────────────────┐
                    │     Control Plane       │
                    │  (API, scheduler, etc)  │
                    └────────────┬────────────┘
                                 │ manages
        ┌────────────────────────┼────────────────────────┐
        ▼                        ▼                        ▼
   ┌─────────┐              ┌─────────┐              ┌─────────┐
   │ Node 1  │              │ Node 2  │              │ Node 3  │
   │ ┌─────┐ │              │ ┌─────┐ │              │ ┌─────┐ │
   │ │ Pod │ │              │ │ Pod │ │              │ │ Pod │ │
   │ └─────┘ │              │ └─────┘ │              │ └─────┘ │
   └─────────┘              └─────────┘              └─────────┘
        ▲                                                  ▲
        └──────────── Service (stable IP) ─────────────────┘
                              ▲
                              │
                        Ingress (HTTP)
                              ▲
                              │
                          [users]
```

---

## Web-app K8s vs. data-infra K8s

| Concept | Web app focus | Data infra focus |
|---|---|---|
| Workload type | Deployment (long-running) | **Job, CronJob, StatefulSet** |
| Storage | Stateless, no PVCs | **PersistentVolumes, PVCs, storage classes** |
| Networking | **Ingress, Service** heavy | Service for internal RPC; rarely Ingress |
| Scaling | HPA on CPU | **Resource requests/limits**, node selection |
| Node strategy | One pool fits all | **Taints/tolerations, node selectors** for GPU, memory, spot |
| How apps deploy | Helm chart | **Operators** (Spark, Strimzi, Airflow, Flink) + Helm |
| Failure mode | Pod crashes get restarted | OOMKilled jobs, stuck pods, PVC issues, scheduler can't fit pod |

---

## The roadmap

| # | Topic | Status | Notes |
|---|---|---|---|
| 1 | Mental model + 7 building blocks | ✅ Done | This doc |
| 2 | Hands-on: kind cluster + first deployment | ✅ Done | See log below |
| 3 | The 10 kubectl commands you'll actually use | ⏳ Next | Daily driver |
| 4 | Pod internals: lifecycle, restarts, probes, OOMKilled | | Debugging |
| 5 | Resource requests vs. limits (deep) | | Critical for data jobs |
| 6 | Jobs and CronJobs | | Batch workloads, backfills |
| 7 | StatefulSets, PVCs, StorageClasses | | Kafka, Postgres, Spark shuffle |
| 8 | ConfigMaps, Secrets, env wiring | | App config |
| 9 | Service + DNS (internal networking) | | How services talk |
| 10 | Helm — charts, values, releases, templating | | How everything gets installed |
| 11 | Operators & CRDs (Spark Operator, Strimzi, etc.) | | How data tools run on K8s |
| 12 | Node scheduling: nodeSelector, taints, tolerations, affinity | | Routing heavy workloads |
| 13 | Karpenter — node autoscaling, NodePools | | Your team uses it |
| 14 | Observability: logs, events, describe, common failures | | Debugging incidents |
| 15 | RBAC + ServiceAccounts + IRSA on EKS | | "Why can't this pod write to S3?" |

**Pace:** 2-3 modules per session → solid foundation in 5-7 sessions.

---

## Hands-on log

### Module 2 — first cluster + first deployment

**Tooling installed (Mac, via Homebrew):**

```sh
brew install colima docker            # Docker runtime (CLI-only, free)
brew services start colima            # Start daemon as background service
brew install kubectl kind helm        # K8s CLI, local cluster tool, package manager
```

**Verify Docker:**

```sh
docker ps                             # should print empty table headers
```

**Create local K8s cluster:**

```sh
kind create cluster --name learning   # creates 1-node cluster as a Docker container
kubectl cluster-info --context kind-learning
kubectl get nodes                     # 1 Ready node: learning-control-plane
kubectl get pods -A                   # 9 system pods (etcd, apiserver, scheduler, coredns, etc.)
```

**Deploy nginx (3 replicas):** see `manifests/01-nginx-deployment.yaml`

```sh
kubectl apply -f manifests/01-nginx-deployment.yaml
kubectl get deployments               # nginx 3/3
kubectl get pods                      # 3 nginx pods Running
```

**Demo self-healing — kill a pod, watch K8s recreate it:**

```sh
kubectl delete pod <pod-name>
kubectl get pods                      # still 3, but one has new name + low AGE
```

**Inspect a pod (debugging tool — read the Events at the bottom):**

```sh
kubectl describe pod <pod-name>
```

**Expose nginx with a Service:** see `manifests/02-nginx-service.yaml`

```sh
kubectl apply -f manifests/02-nginx-service.yaml
kubectl get svc                       # nginx ClusterIP 10.96.x.x
kubectl get endpoints nginx           # shows 3 pod IPs the Service routes to
```

**Hit it from browser (run in a second terminal — blocks):**

```sh
kubectl port-forward svc/nginx 8080:80
# then open http://localhost:8080 — "Welcome to nginx!"
```

**Concepts cemented:**

- Declarative model + reconciliation loop (proven by deleting a pod)
- Pod ↔ ReplicaSet ↔ Deployment hierarchy
- Label selectors are the universal "wiring" mechanism (Service → pods, Deployment → pods)
- Namespaces (`kube-system`, `default`, `local-path-storage`)
- ClusterIP service type (vs NodePort, LoadBalancer)
- Endpoints = the resolved label selector → real pod IPs
