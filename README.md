# k8s-2tier-mongo-stack

Minimal: MongoDB backend + Mongo Express UI on Kubernetes.

Quick run:

```powershell
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-config.yaml
kubectl apply -f mongo.yaml
kubectl apply -f webapp.yaml
```

Open:

```powershell
kubectl port-forward service/webapp-service 8081:80
# then visit http://localhost:8081
```

Demo credentials: admin / password (in `mongo-secret.yaml` base64). Replace before production.

Add a PVC for Mongo data in real deployments.
