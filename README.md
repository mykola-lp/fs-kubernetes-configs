# fs-kubernetes-configs

Dedicated GitOps configuration repository for [`mykola-lp/fs-kubernetes`](https://github.com/mykola-lp/fs-kubernetes) (Exercise 4.10: The project, the grande finale).

## Structure

- `base/` — shared Kubernetes manifests (`todo-app`, `todo-backend`, `postgres`, `broadcaster`, `todo-cronjob`, `postgres-backup`).
- `overlays/staging-k3d/` — local `k3d` staging (`namespace: staging`, `local-path`, `LOG_ONLY=true`, no DB backup).
- `overlays/staging-gke/` — remote GKE staging (`namespace: staging`, `standard-rwo`, `LOG_ONLY=true`, no DB backup).
- `overlays/production-k3d/` — local `k3d` production (`namespace: production`, `local-path`).
- `overlays/production-gke/` — remote GKE production (`namespace: production`, `standard-rwo`, includes `postgres-backup` CronJob).
- `argocd/` — Argo CD `Application` manifests for each environment.

## Usage

### Local (`k3d`)
```bash
kubectl apply -n argocd -f argocd/staging-k3d.yaml
kubectl apply -n argocd -f argocd/production-k3d.yaml
```

### Remote (`GKE`)
```bash
kubectl apply -n argocd -f argocd/staging-gke.yaml
kubectl apply -n argocd -f argocd/production-gke.yaml
```
