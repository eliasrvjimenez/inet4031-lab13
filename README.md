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

## Kubernetes (optional)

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

# Getting Started (Docker Compose)

1. **Clone the repository** (if not already done):
   ```bash
   git clone <repository-url>
   cd inet4031-testlab12
   ```

2. **Create the environment file**:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and change the passwords to secure values:
   ```
   DB_ROOT_PASSWORD=your_secure_root_password
   DB_PASSWORD=your_secure_flask_password
   ```

3. **Build and start the stack**:
   ```bash
   docker compose up --build
   ```
   The first build may take 2-3 minutes. Wait for all services to show as "healthy".

4. **Verify the stack is running**:
   ```bash
   docker compose ps
   ```
   All three services (db, app, web) should show as "Up".

# Configuration

The `.env` file contains sensitive database credentials and must never be committed to version control. A `.env.example` template is provided as a reference.

**Required variables:**
- `DB_ROOT_PASSWORD`: Root password for MariaDB (change from default)
- `DB_NAME`: Database name (default: `ticketdb`)
- `DB_USER`: Database user for Flask app (default: `flaskuser`)
- `DB_PASSWORD`: Database password for Flask app (change from default)

The application uses these variables to:
1. Initialize the MariaDB container with a user and database
2. Connect the Flask app to the database
3. Seed sample IT support ticket data on first startup

All sensitive data should be environment-specific and never hardcoded in the repository.

# Verification (Docker)

Use the provided verification script to confirm all services are working correctly:

```bash
bash check-lab.sh
```

A passing run will show:
- `[PASS] db is healthy`
- `[PASS] app is healthy`
- `[PASS] web container is running`
- `[PASS] Flask /health endpoint responding`
- `[PASS] Tickets API responding`

You can also manually test the application:

```bash
# Check the tickets API
curl http://localhost/api/tickets

# Get health status
curl http://localhost/health

# Create a new ticket
curl -X POST http://localhost/api/tickets \
  -H "Content-Type: application/json" \
  -d '{"title": "Test Ticket", "description": "Testing the API"}'
```

Access the web interface at `http://localhost` in your browser.

# Kubernetes Deployment (optional)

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
kubectl create namespace ticketing
```

## 3) Create Secrets / ConfigMaps

Create a secret for DB credentials. You can do this from literals (for learning) or from a file.

Example (literals):

```bash
kubectl -n ticketing create secret generic mariadb-secret \
  --from-literal=DB_ROOT_PASSWORD='<change-me>' \
  --from-literal=DB_NAME='ticketdb' \
  --from-literal=DB_USER='flaskuser' \
  --from-literal=DB_PASSWORD='<change-me>'
```

Notes:
- In production you would manage secrets more carefully (sealed-secrets, external secret managers, RBAC, etc.).
- Do **not** commit real passwords to Git.

## 4) Deploy the database (MariaDB)

You will typically deploy MariaDB with persistent storage.

Checklist for your manifest(s):
- A **PVC** (e.g., `mariadb-pvc`) for `/var/lib/mysql`
- A **StatefulSet** (recommended) or Deployment that mounts the PVC
- A **Service** (ClusterIP) so the app can connect via DNS (e.g., `mariadb.ticketing.svc.cluster.local`)

Verify:

```bash
kubectl -n ticketing get pods
kubectl -n ticketing get pvc
kubectl -n ticketing get svc
```

## 5) Deploy the application tier (Flask API)

Checklist for your manifest(s):
- A Deployment for the Flask app
- Environment variables wired from the Secret
- A Service (ClusterIP) (e.g., `ticket-app`) exposing port 5000
- Readiness/liveness probes (at minimum, a `/health` probe if implemented)

Test internal connectivity:

```bash
kubectl -n ticketing get deploy,po,svc
kubectl -n ticketing port-forward svc/ticket-app 5000:5000
curl http://localhost:5000/health
```

## 6) Deploy the web tier (Apache reverse proxy)

Checklist for your manifest(s):
- A Deployment for Apache
- A Service that is reachable from outside the cluster:
  - **NodePort** (common for labs)
  - **LoadBalancer** (if your cluster supports it)
  - or an **Ingress** (more realistic)

Example: port-forward for quick testing:

```bash
kubectl -n ticketing port-forward svc/ticket-web 8080:80
curl http://localhost:8080/health
curl http://localhost:8080/api/tickets
```

## 7) Cleanup

```bash
kubectl delete namespace ticketing
```

# Feedback (Optional)

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that wasn't covered that you wish was? -->
