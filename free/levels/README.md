# 7 levels of Kubernetes: the full list

From The Deploy Lab reel "7 levels of Kubernetes". Free. Each level fixes what broke the level before.

| Level | What you run | What it fixes | What breaks next |
|---|---|---|---|
| 1 | One container (`docker run`) | "Works on my machine" | The laptop sleeps, the app is down |
| 2 | Docker Compose | Starts app, database and cache together | Everything is on one machine |
| 3 | A Kubernetes cluster + a Deployment | Keeps N copies running, replaces crashed pods | Pods change IPs; nothing outside can reach them |
| 4 | Service + Ingress | One stable address; HTTP traffic from the internet | Fixed replica count can't follow traffic |
| 5 | Autoscaling (HPA + Cluster Autoscaler or Karpenter) | More pods when busy, more nodes when pods don't fit | People change prod by hand and nobody knows what's running |
| 6 | GitOps (Argo CD or Flux) | Git is the truth; the cluster is synced to it | One cluster, one region: a region outage takes you down |
| 7 | A fleet: many clusters, many regions | A region dies, traffic moves to another | (You're at the top. Now it's about cost and people.) |

## Try each level

1. `docker run -p 8080:80 nginx`
2. `docker compose up -d` with a `compose.yaml` listing app, db and cache
3. `kind create cluster` then `kubectl create deployment web --image=nginx --replicas=3` and `kubectl delete pod <one-pod>`: watch a new one appear with `kubectl get pods -w`
4. `kubectl expose deployment web --port=80` then an Ingress (ingress-nginx or your cloud's controller)
5. `kubectl autoscale deployment web --cpu-percent=60 --min=3 --max=10` (needs metrics-server); nodes: Cluster Autoscaler or Karpenter on your cloud
6. Install Argo CD, point an `Application` at a Git repo folder, change the YAML in Git, watch it sync
7. Two clusters in two regions behind global DNS or a global load balancer; fleet tools: Argo CD ApplicationSets, Cluster API, or your cloud's fleet manager

## Learn more (official docs)

- Kubernetes basics: https://kubernetes.io/docs/tutorials/kubernetes-basics/
- Horizontal Pod Autoscaling: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
- Argo CD getting started: https://argo-cd.readthedocs.io/en/stable/getting_started/

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
