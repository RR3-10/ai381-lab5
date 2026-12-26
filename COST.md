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

# Lab 6: what serving the LLM costs

Model: `qwen2.5:3b` served by Ollama on the CPU, measured with `python -m llm.benchmark` on 26 Dec 2026.
The cloud-size run is the image built by GitHub Actions (`ghcr.io/rr3-10/ai381-lab5-llm:927b04b`), run on my
laptop limited to 2 vCPU and 4 GiB (Option B). No cloud resources were used.

| Where | Concurrency | TTFT median (s) | TTFT worst (s) | Tokens/s | $ per 1M tokens |
|---|---|---|---|---|---|
| Laptop, CPU, no limits | 1 | 0.13 | 0.16 | 9.1 | n/a |
| Laptop, CPU, no limits | 4 | 15.28 | 16.70 | 13.1 | n/a |
| Cloud size, 2 vCPU, 4 GiB | 1 | 0.60 | 0.78 | 2.1 | 28.49 |
| Cloud size, 2 vCPU, 4 GiB | 4 | 73.86 | 76.98 | 2.7 | 22.12 |

TTFT is the time to first token.

## How the cost is calculated

Cost per 1M tokens = price per hour ÷ (tokens per second × 3600) × 1,000,000.
The price is $0.216 per hour: the Azure Container Apps price for 2 vCPU and 4 GiB while running, as given in the
lab. Example: 0.216 ÷ (2.7 × 3600) × 1,000,000 ≈ $22. The benchmark uses the unrounded speed, so it prints 22.12.

Four users cost less per token than one because the hour costs the same but produces more tokens. The price is
the wait: the server handles 2 requests at a time and the others queue, so the first token takes about 74 seconds.

## Cold start

The container answered after 3.2 seconds with the image already downloaded, and after about 305 seconds when it
also had to download the image. The model then still has to load into memory before the first answer. Scale to zero
costs nothing while idle, but the first user after an idle period pays with this wait.

## Own server or hosted API

| Option | Price |
|---|---|
| This server, always on (730 h) | about $158 per month, at most about 7M tokens at 2.7 tokens/s |
| Hosted small model (GPT-4o mini, listed price) | $0.15 per 1M input tokens, $0.60 per 1M output tokens |

A hosted API is cheaper at this size: our server would need about 100 tokens per second, all day, to match $0.60 per
1M tokens, and it reaches 2.7. Running our own server makes sense when the data must stay with us, or when a GPU
kept busy by steady traffic brings the cost per token down.
