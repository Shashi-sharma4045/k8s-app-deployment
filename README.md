# Kubernetes Deployment

Project 4 of my **90 Days DevOps Challenge**: deploys the CI/CD app from Project 3 onto a Kubernetes cluster with health checks, autoscaling, and an ingress for external access.

## What's in here

| File | Purpose |
|---|---|
| `namespace.yaml` | dedicated `shashi-devops` namespace |
| `configmap.yaml` | app environment variables (`NODE_ENV`, `PORT`) |
| `deployment.yaml` | 2 replicas, rolling updates, resource limits, readiness/liveness probes on `/health` |
| `service.yaml` | ClusterIP service exposing the pods internally on port 80 |
| `ingress.yaml` | routes external traffic in via nginx ingress controller |
| `hpa.yaml` | autoscales 2→6 replicas based on CPU/memory usage |
| `kustomization.yaml` | applies everything together in the right order |

## Prerequisites

- A running cluster (minikube, kind, k3s, or a cloud cluster) with `kubectl` configured
- An nginx ingress controller installed (`minikube addons enable ingress` if using minikube)
- The app image from Project 3 built and either loaded into the cluster or pushed to a registry

## Deploy

**Option A — kustomize (recommended, applies everything in order):**

```bash
kubectl apply -k manifests/
```

**Option B — apply files individually:**

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
kubectl apply -f manifests/hpa.yaml
kubectl apply -f manifests/ingress.yaml
```

## Verify

```bash
kubectl get pods -n shashi-devops
kubectl get svc -n shashi-devops
kubectl get hpa -n shashi-devops
kubectl logs -n shashi-devops -l app=devops-app
```

Port-forward to test without ingress:

```bash
kubectl port-forward -n shashi-devops svc/devops-app-service 8080:80
curl http://localhost:8080/health
```

## Using a local image (minikube/kind)

If the image isn't in a registry yet:

```bash
# minikube
eval $(minikube docker-env)
docker build -t shashi-devops-cicd-project:latest ../..   # path to the Project 3 Dockerfile

# kind
kind load docker-image shashi-devops-cicd-project:latest
```

## Scaling

The HPA handles this automatically, but to scale manually:

```bash
kubectl scale deployment devops-app -n shashi-devops --replicas=4
```

## Tear down

```bash
kubectl delete -k manifests/
```

---
Built by Shashi as part of the 90 Days DevOps Challenge.
