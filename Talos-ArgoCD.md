## Install ArgoCD via Helm:

# 1. Create the namespace

```
kubectl create namespace argocd
```

# 2. Install using LoadBalancer for the server

```
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd \
  --namespace argocd \
  --set server.service.type=LoadBalancer
```

## 3. Retrieve your Admin Password:
ArgoCD generates a random password on first boot. Grab it with this:

```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

## 4. verify IP assignment

```
kubectl get svc argocd-server -n argocd
```

## 5. login
* * go to the webpage
* * log in with password
* *  then change password
