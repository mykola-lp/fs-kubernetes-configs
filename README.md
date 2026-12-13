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

### PostgreSQL Secret

The PostgreSQL Secret is intentionally not stored in this repository. It must be created manually in each target Kubernetes cluster and namespace before deploying the corresponding Argo CD Application.

Required Secret:

- Name: `todo-postgres-secret`
- Keys: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`

Create a temporary environment file outside the repository:

```bash
umask 077
SECRET_FILE="$(mktemp)"
chmod 600 "$SECRET_FILE"
trap 'rm -f "$SECRET_FILE"' EXIT

"${EDITOR:-nano}" "$SECRET_FILE"
```

Add the following entries and replace the placeholder values:

```dotenv
POSTGRES_USER=<database-user>
POSTGRES_PASSWORD=<strong-password>
POSTGRES_DB=<database-name>
```

Create the Secret in the target cluster and namespace:

```bash
KUBE_CONTEXT="<target-context>"
NAMESPACE="staging"

kubectl --context "$KUBE_CONTEXT" create namespace "$NAMESPACE" \
  --dry-run=client -o yaml |
  kubectl --context "$KUBE_CONTEXT" apply -f -

kubectl create secret generic todo-postgres-secret \
  --namespace "$NAMESPACE" \
  --from-env-file="$SECRET_FILE" \
  --dry-run=client -o yaml |
  kubectl --context "$KUBE_CONTEXT" apply -f -

kubectl --context "$KUBE_CONTEXT" get secret todo-postgres-secret \
  --namespace "$NAMESPACE"
```

Repeat the process for each environment, using its target cluster context and namespace (`staging` or `production`).

Do not commit the environment file or Secret values to Git.

For an existing PostgreSQL database, the Secret values must match the credentials used when that database was initialized.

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
