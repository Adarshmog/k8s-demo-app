# Kubernetes Demo App

This repo contains simple Kubernetes manifests for deploying a demo app.

## Files
- `deployment.yaml` → Defines a Deployment with 2 replicas of our container.
- `service.yaml` → Exposes the Deployment as a NodePort service.

## How to Run in Minikube

1. Start Minikube:
   ```bash
   minikube start

2. Apply the manifests:

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

3. check resources:

kubectl get pods
kubectl get svc

4. Acess the app:

minikube service demo-app-service

This will open the app in your browser.


