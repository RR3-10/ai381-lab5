# COST.md: what this deployment would cost on Azure

Prices: Azure pricing calculator, East US, pay-as-you-go, checked 19 Dec 2026.
Nodes come from the calculator; the load balancer, IP and monitoring lines are estimates.

## Option A: AKS (two small nodes, always on)

| Item | Choice | Per month (USD) |
|---|---|---|
| AKS cluster management | Standard tier, no-SLA option | $0 |
| Worker nodes | 2 × B2s v2 (2 vCPU, 8 GiB), Linux, 730 h | $121.47 |
| Load balancer | Standard, ≤5 rules, ~10 GB processed | ~$19 |
| Public IP | 1 × Standard static IP | ~$4 |
| Monitoring | Managed Prometheus (~350 M samples) + ~5 GB logs | ~$17 |
| **Total** | | **~$161 / month** |

The nodes run 24/7, so AKS costs this even when nobody calls the API.

## Option B: Azure Container Apps (consumption, scale to zero)

| Item | Choice | Per month (USD) |
|---|---|---|
| Compute | 0.5 vCPU / 1 GiB, active ~4 h/day, 0 replicas when idle (mostly inside the free grant) | ~$1 |
| Requests | under 2 million (free grant) | $0 |
| Logs | Log Analytics, ~2 GB | ~$5 |
| **Total** | | **~$6 / month** |

If it had to stay warm (2 replicas always on), Container Apps would be about $65 / month.

## When each choice wins

Container Apps wins for one model API with low or bursty traffic: it scales to zero, so you pay almost
nothing while idle, and there is no cluster to patch. AKS wins when you run many services or need
Kubernetes features (Argo CD GitOps, HPA rules, a shared Prometheus/Grafana), and at steady high traffic
its fixed price becomes cheaper per request. The trade-off: AKS buys control and portability with a fixed
bill and more operations work; Container Apps is cheap and simple but has cold starts and fewer knobs.
