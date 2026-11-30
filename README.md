# Kubernetes Deployment on Azure AKS

End-to-end deployment of a two-service Node.js application to **Azure Kubernetes Service**: the cluster is provisioned with **Terraform**, images are built and pushed to **Azure Container Registry**, and the app is released with a **Helm** chart.

**Stack:** Terraform (azurerm) · Azure AKS · Azure Container Registry · Helm · Kubernetes · Docker · Node.js / Express · Bash

## Architecture

```
            ┌──────────────── AKS cluster ────────────────┐
  client ─▶ │  frontend (Express, 2 replicas)             │
            │       │  HTTP  http://backend:5000           │
            │       ▼                                      │
            │  backend  (Express, 2 replicas)             │
            └──────────────────────────────────────────────┘
                     ▲ images pulled from ACR (acrpull role)
```

- **frontend** calls the **backend** through its Kubernetes Service name (`backend`), showing in-cluster service discovery.
- Both run as Deployments with 2 replicas behind `ClusterIP` Services; replica counts, images and ports are set in `deployment/values.yaml`.

## Repository layout

```
cluster/        # Terraform: resource group + AKS cluster (system-assigned identity)
application/    # frontend and backend source, Dockerfiles, docker-compose for local runs
deployment/     # Helm chart: Deployments and Services for both apps
acrtoaks.sh     # grants the AKS identity the acrpull role on the registry
script.sh       # build → push → helm upgrade --install → wait until all pods are Running
```

## Deploy

Prerequisites: Azure CLI (logged in), Terraform, Docker, kubectl, Helm, and an existing Azure Container Registry.

```bash
# 1. Provision the cluster
cd cluster
terraform init
terraform apply

# 2. Allow the cluster to pull from the registry
cd ..
./acrtoaks.sh

# 3. Build, push and release
./script.sh
```

`script.sh` builds both images, pushes them to ACR, fetches cluster credentials, runs `helm upgrade --install`, then polls until every pod is `Running`.

## Run locally

```bash
cd application
docker compose up --build
# frontend: http://localhost:3000
```

> Terraform state and `.terraform/` are git-ignored; never commit state files, they contain cluster credentials.
