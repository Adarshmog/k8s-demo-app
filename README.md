# Kubernetes Demo App

This repo contains simple Kubernetes manifests for deploying a demo app.

## Files
- `deployment.yaml` → Defines a Deployment with 2 replicas of our container.
- `service.yaml` → Exposes the Deployment as a NodePort service.

## How to Run in Minikube

1. Start Minikube:
   ```bash
   minikube start

