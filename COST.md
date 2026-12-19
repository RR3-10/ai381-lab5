# COST.md: what this deployment would cost on Azure

> **Before you submit:** these are estimates of pay-as-you-go list prices in **East US**.
> Open the Azure pricing calculator (azure.microsoft.com → Pricing calculator), add the same items,
> and replace each number with what the calculator shows today. Prices change and differ by region.

## What we are pricing

The same setup as on minikube: the churn API (2 to 6 replicas, 100m CPU / 256 Mi requested each),
Gateway/load balancer in front, and Prometheus + Grafana style monitoring.

## Option A: AKS (two small nodes)

| Item | Choice | Est. per month (USD) |
|---|---|---|
| AKS control plane | Free tier (Standard tier with uptime SLA would add ~$73) | $0 |
| Worker nodes | 2 × Standard_B2s (2 vCPU, 4 GiB), Linux, 730 h | ~$61 |
| Node OS disks | 2 × Standard SSD E10 (128 GiB) | ~$19 |
| Load balancer | Standard Load Balancer, ≤5 rules, little traffic | ~$19 |
| Public IP | 1 × Standard static IP | ~$4 |
| Monitoring | Azure Monitor managed Prometheus (~350 M samples) + ~5 GB container logs | ~$17 |
| **Total** | | **~$120 / month** |

The cluster costs this whether there is traffic or not: the nodes run 24/7.

## Option B: Azure Container Apps (consumption, scale to zero)

| Item | Choice | Est. per month (USD) |
|---|---|---|
| Compute | 0.5 vCPU / 1 GiB, active ~4 h/day, 0 replicas when idle (most of it fits in the monthly free grant of 180,000 vCPU-s and 360,000 GiB-s) | ~$1 |
| Requests | under 2 million/month (free grant) | $0 |
| Logs | Log Analytics, ~2 GB | ~$5 |
| **Total** | | **~$6 / month** |

If the app had to stay warm all month (2 replicas always on, no scale to zero), Container Apps would cost
about $65 / month, which is closer to AKS.

## When each choice wins

Container Apps wins for a single model API with bursty or low traffic: it scales to zero, so you pay
almost nothing while nobody calls it, and there is no cluster to patch. AKS wins when you run many services
or need what only Kubernetes gives you: Argo CD GitOps, custom HPA rules, service mesh, GPUs or a shared
Prometheus/Grafana stack, and at steady high traffic the fixed node price becomes cheaper per request.
The trade-off: AKS buys control and portability with a fixed monthly bill and more operations work.
Container Apps buys low cost and simplicity, but has cold starts after scaling to zero and fewer knobs.
