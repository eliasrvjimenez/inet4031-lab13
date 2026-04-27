# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

# Project Overview

This is a three-tier containerized application for managing IT support tickets. It consists of:
- **Web Tier**: Apache web server acting as a reverse proxy (port 80)
- **Application Tier**: Flask REST API server running on port 5000
- **Database Tier**: MariaDB relational database

The application provides endpoints to view, create, and manage IT support tickets with statuses (open, in_progress, resolved). Each service runs in its own container and communicates over a custom bridge network.

This lab includes **Docker Compose** instructions, and (optionally) **Kubernetes** deployment guidance for running the same three-tier stack on a Kubernetes cluster.

# Prerequisites

## Docker / Compose

- Docker Engine 20.10+ ([Installation Guide](https://docs.docker.com/engine/install/))
- Docker Compose 2.0+ ([Installation Guide](https://docs.docker.com/compose/install/))
- Git
- A text editor (VS Code, nano, vim, etc.)

**Note:** You may need to add your user to the docker group to run docker commands without `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

## Kubernetes

If you are completing the Kubernetes portion, you will also need:

- A Kubernetes cluster (choose one):
  - **Docker Desktop Kubernetes** (local)
  - **minikube** (local)
  - **kind** (local)
  - A managed cluster (EKS/GKE/AKS)
- `kubectl` installed and configured to talk to your cluster
- (Recommended) `kustomize` (built into modern `kubectl`) or Helm (only if your instructor requires it)

Verify access:

```bash
kubectl get nodes
```

# Kubernetes Deployment 

This section describes a standard Kubernetes approach for this three-tier stack.

Typical Kubernetes objects you will use:

- **Deployments** for stateless services (web + app)
- **Service** objects for stable networking (ClusterIP for internal, NodePort/LoadBalancer for external)
- **StatefulSet** (or Deployment) + **PersistentVolumeClaim (PVC)** for MariaDB persistence
- **ConfigMap** and/or **Secret** for configuration (database credentials should be a **Secret**)

## 1) Build and push images

Kubernetes needs images that are accessible to the cluster.

- If you are using Docker Desktop Kubernetes (often shares local Docker images): you may be able to build locally and reference images directly.
- If you are using **minikube** or **kind**, you may need to load images into the cluster or push them to a registry.

Example (generic) workflow:

```bash
# Build images (names are examples; use your actual image names/tags)
docker build -t <your-registry>/ticket-web:latest ./web
docker build -t <your-registry>/ticket-app:latest ./app

# Push to registry (skip if your cluster can access local images)
docker push <your-registry>/ticket-web:latest
docker push <your-registry>/ticket-app:latest
```

## 2) Create a namespace (recommended)

```bash
kubectl create namespace ticket-app
```

## 3) Create Secrets / ConfigMaps

Create a secret for DB credentials. You can do this from literals (for learning) or from a file.

Example (literals):

```bash
kubectl -n ticket-app create secret generic mariadb-secret \
  --from-literal=DB_ROOT_PASSWORD='<change-me>' \
  --from-literal=DB_NAME='ticketdb' \
  --from-literal=DB_USER='flaskuser' \
  --from-literal=DB_PASSWORD='<change-me>'
```

Notes:
- In production you would manage secrets more carefully (sealed-secrets, external secret managers, RBAC, etc.).
- Do **not** commit real passwords to Git.

## 4) Create Pods

To create all the pods at once, using the given configuration files, run:

```bash
kubectl apply -f k8s/
```

To watch the pods spin up, run:
```bash
kubectl get pods -n ticket-app -w
```
Once they all have a status of running, use `CTRL-C` to back out of the watch mode.

## 5) Cleanup

```bash
kubectl delete namespace ticket-app
```

# Feedback (Optional)

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that wasn't covered that you wish was? -->
