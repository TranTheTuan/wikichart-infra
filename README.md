# wikichart-infra

Helm chart that ArgoCD syncs to run Wikichart at https://wikichart.tonytran.xyz. The app code and its CI/CD live in the `timechart` repo.

## How a deploy happens

1. A push to `main` in `timechart` runs CD: it builds `22009988/wikichart:sha-<7>` (tests run inside the image build) and pushes it to Docker Hub.
2. CD then sets `image.tag` in `values.yaml` here and commits `chore: deploy wikichart sha-… (…)`.
3. ArgoCD sees the commit and rolls the Deployment.

## Roll back

Revert the last `chore: deploy` commit (or set `image.tag` to an earlier `sha-…`) and push. ArgoCD syncs the old image; every `sha-` tag stays on Docker Hub.

## Traffic

Cloudflare Tunnel route `wikichart.tonytran.xyz` → Service URL `http://192.168.1.200` (the Traefik LoadBalancer). Traefik routes by the Host header to this chart's Ingress (`ingress.className: traefik`).

## First-time setup

- `kubectl apply -f application.yaml` (or create it in the ArgoCD UI), once.
- `application.yaml` is not part of the chart (`.helmignore`).

## Check locally

```bash
helm lint .
helm template wikichart .
```
