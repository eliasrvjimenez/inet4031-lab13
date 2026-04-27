# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

# Project Overview

This is a three-tier containerized application for managing IT support tickets. It consists of:
- **Web Tier**: Apache web server acting as a reverse proxy (port 80)
- **Application Tier**: Flask REST API server running on port 5000
- **Database Tier**: MariaDB relational database

The application provides endpoints to view, create, and manage IT support tickets with statuses (open, in_progress, resolved). Each service runs in its own container and communicates over a custom bridge network. Users interact with the system through HTTP requests to the web server, which proxies requests to the Flask API backend.

# Prerequisites

- Docker Engine 20.10+ ([Installation Guide](https://docs.docker.com/engine/install/))
- Docker Compose 2.0+ ([Installation Guide](https://docs.docker.com/compose/install/))
- Git
- A text editor (VS Code, nano, vim, etc.)

**Note:** You may need to add your user to the docker group to run docker commands without `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

# Getting Started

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

# Verification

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

# Feedback (Optional)

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that we missed that you'd love for us to touch on! This will help us improve the INET 4031 lab experience. We appreciate everything we can get!  -->
