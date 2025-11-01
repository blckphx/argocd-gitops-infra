# GitOps with Argo CD (Infra Repo)

Declarative delivery using Argo CD with app-of-apps. This infra repo manages environments (staging, prod) and syncs manifests to the cluster.

## Quickstart (local demo)
```bash
# Create cluster and install Argo CD
kind create cluster --name gitops
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Port-forward Argo CD UI
kubectl -n argocd port-forward svc/argocd-server 8080:443

# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo

# Bootstrap app-of-apps
kubectl apply -n argocd -f apps/root-application.yaml
```

## Repo Layout
```
apps/
  root-application.yaml
environments/
  base/
    kustomization.yaml
    namespace.yaml
  staging/
    kustomization.yaml
  prod/
    kustomization.yaml
```

## Notes
- Add real apps under `environments/base/` (Deployments/Services/Charts) and reference them from the kustomization.
- Promote changes via PRs from `staging` to `prod` for a proper GitOps flow.

