# Kubernetes Starter Stack: MongoDB + Mongo Express

This project deploys a small 2-tier application on Kubernetes:

- A MongoDB database (backend)
- A Mongo Express web UI (frontend/admin UI)

It is a good beginner setup because it teaches core Kubernetes building blocks in one simple flow.

## What You Built

### 1) Secret for sensitive data
File: mongo-secret.yaml

- Resource type: Secret
- Name: dotfile-secret
- Stores:
  - mongo-user
  - mongo-password

Why it matters:

- Secrets keep credentials out of plain-text app manifests.
- Kubernetes injects these values into containers as environment variables.

Important note:

- Secret values are base64-encoded, not encrypted by default.
- Base64 only obfuscates text. Real security also needs cluster-level protections.

### 2) ConfigMap for non-sensitive config
File: mongo-config.yaml

- Resource type: ConfigMap
- Name: game-demo
- Stores:
  - mongo-url: mongo-service

Why it matters:

- ConfigMaps separate configuration from container images.
- You can change app config without rebuilding images.

### 3) MongoDB Deployment + Service
File: mongo.yaml

Contains two resources:

1. Deployment (mongo-deployment)
   - Runs 3 replicas of mongo:5.0
   - Exposes container port 27017
   - Reads root username/password from Secret

2. Service (mongo-service)
   - Type: ClusterIP (internal only)
   - Stable DNS name for pods: mongo-service
   - Port mapping: 27017 -> 27017

Why it matters:

- Deployment gives self-healing and scaling.
- Service provides stable networking and load-balancing to pods.

### 4) Web App Deployment + Service
File: webapp.yaml

Contains two resources:

1. Deployment (webapp-deployment)
   - Runs 2 replicas of mongo-express
   - Exposes container port 8081
   - Reads:
     - Mongo host from ConfigMap
     - Mongo username/password from Secret

2. Service (webapp-service)
   - Type: NodePort
   - Exposes app externally through a node port
   - Port mapping: 80 -> 8081

Why it matters:

- Shows how one app consumes both Secret and ConfigMap.
- Demonstrates internal service-to-service communication.

## Architecture

User Browser
    |
    v
webapp-service (NodePort)
    |
    v
webapp-deployment (mongo-express pods)
    |
    | uses config: mongo-url=mongo-service
    | uses secret: mongo-user, mongo-password
    v
mongo-service (ClusterIP)
    |
    v
mongo-deployment (mongo pods)

## How to Run (Docker Desktop Kubernetes)

## Prerequisites

- Docker Desktop installed
- Kubernetes enabled in Docker Desktop settings
- kubectl installed (already present on your machine)

## Step 1: Verify cluster connection

Run:

```powershell
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl cluster-info
```

If this fails, Kubernetes is not fully started in Docker Desktop yet.

## Step 2: Apply resources in order

```powershell
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-config.yaml
kubectl apply -f mongo.yaml
kubectl apply -f webapp.yaml
```

## Step 3: Check status

```powershell
kubectl get pods
kubectl get svc
kubectl get deployments
```

Wait until all pods are Running/Ready.

## Step 4: Open the web app

Option A (NodePort):

1. Run `kubectl get svc webapp-service`
2. Find the NodePort value (for example 30080)
3. Open: `http://localhost:<NodePort>`

Option B (recommended for local dev, always reliable):

```powershell
kubectl port-forward service/webapp-service 8081:80
```

Then open:

- http://localhost:8081

## What Is Important to Learn From This Project

1. Kubernetes object responsibilities
   - Deployment: desired app state and pod replicas
   - Service: stable networking and discovery
   - ConfigMap: non-secret runtime config
   - Secret: sensitive values

2. Label selectors are critical
   - Services route traffic using labels.
   - If labels/selectors do not match, the service has no endpoints.

3. Service names act as internal DNS
   - Your web app connects to Mongo using mongo-service, not pod IP.

4. Decoupling config from images
   - You can reuse the same image in many environments by swapping ConfigMap/Secret values.

5. Replica behavior and resilience
   - If a pod crashes, Deployment recreates it.
   - More replicas increase availability.

6. Local cluster troubleshooting basics
   - Context must exist (`kubectl config current-context`)
   - Cluster must be reachable (`kubectl cluster-info`)
   - Pod health from `kubectl get pods` and `kubectl describe pod <name>`

## Common Troubleshooting

### Error: failed to download openapi / localhost:8080 refused

Cause:

- No active Kubernetes context, or Docker Desktop Kubernetes not running.

Fix:

```powershell
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl cluster-info
```

### Web app opens but cannot connect to Mongo

Check:

```powershell
kubectl get pods
kubectl get svc
kubectl describe pod -l app=webapp
kubectl logs -l app=webapp
```

Usually this is due to incorrect credentials, service name mismatch, or Mongo pod not ready.

## Suggested Next Improvements

- Replace placeholder Secret values with real credentials.
- Add PersistentVolume/PersistentVolumeClaim for Mongo data durability.
- Add readiness/liveness probes.
- Pin image versions instead of `latest`.
- Reduce Mongo replicas to 1 unless running a proper replica set design.

## Quick Cleanup

```powershell
kubectl delete -f webapp.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-config.yaml
kubectl delete -f mongo-secret.yaml
```
