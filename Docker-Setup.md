# 🐳 Docker Setup

This guide explains how to run SecureAuth using Docker.

Docker deployment provides a clean, isolated, and production-ready environment for SecureAuth.

---

# 🚀 Why Use Docker?

Benefits of using Docker:

* Easy deployment
* Consistent environments
* Simplified dependency management
* Portable deployments
* Isolation from host system

---

# 📋 Requirements

Before starting:

* Docker installed
* Docker daemon running

Verify installation:

```bash id="q7m2x5"
docker --version
```

---

# 📦 Clone Repository

```bash id="v3m8k1"
git clone https://github.com/AmitDas4321/SecureAuth.git

cd SecureAuth
```

---

# 🔐 Configure Environment Variables

Create a `.env` file.

Example:

```env id="x5m1q8"
# ===============================================
# SecureAuth - ENVIRONMENT CONFIGURATION
# ===============================================

APP_NAME="SecureAuth"
APP_URL="https://example.com"

# TEXTSNAP CONFIG
TEXTSNAP_INSTANCE_ID="YOUR_INSTANCE_ID"
TEXTSNAP_ACCESS_TOKEN="YOUR_ACCESS_TOKEN"

# FIREBASE CONFIG
FIREBASE_DATABASE_URL="YOUR_FIREBASE_DATABASE_URL"
FIREBASE_DATABASE_SECRET="YOUR_FIREBASE_DATABASE_SECRET"

# SECURITY CONFIG
JWT_SECRET="YOUR_SECRET_KEY"
ENCRYPTION_KEY="YOUR_ENCRYPTION_KEY"
```

---

# 🏗 Build Docker Image

Build the SecureAuth Docker image.

```bash id="m9v4k2"
docker build -t secureauth .
```

---

# ▶️ Run Docker Container

Run SecureAuth container.

```bash id="u2x7m5"
docker run -d \
-p 3000:3000 \
--env-file .env \
--name secureauth-app \
secureauth
```

---

# 🌐 Access Application

Open:

```txt id="r6m1v8"
http://localhost:3000
```

---

# 📦 Docker Commands

---

## View Running Containers

```bash id="k3v9q1"
docker ps
```

---

## Stop Container

```bash id="w7m2x4"
docker stop secureauth-app
```

---

## Start Container

```bash id="p5v8m1"
docker start secureauth-app
```

---

## Restart Container

```bash id="f1m7q9"
docker restart secureauth-app
```

---

## Remove Container

```bash id="z8v3k2"
docker rm -f secureauth-app
```

---

# 📜 View Logs

View application logs.

```bash id="t4m9x6"
docker logs secureauth-app
```

---

## Live Logs

```bash id="n2v7q5"
docker logs -f secureauth-app
```

---

# 🔄 Rebuild Container

After code updates:

```bash id="q6m1x8"
docker rm -f secureauth-app
```

```bash id="u9v3k1"
docker build -t secureauth .
```

```bash id="r5m8q4"
docker run -d \
-p 3000:3000 \
--env-file .env \
--name secureauth-app \
secureauth
```

---

# 🌍 Docker with Nginx

Recommended production architecture:

```txt id="x1m7v9"
Client
  ↓
Nginx Reverse Proxy
  ↓
Docker Container
  ↓
SecureAuth Application
```

---

# 🔒 HTTPS Recommendation

For production deployments:

* Use HTTPS
* Configure SSL certificates
* Use reverse proxy protection

---

# ⚡ Docker Compose (Optional)

Example `docker-compose.yml`

```yaml id="m4v8q2"
version: "3.9"

services:

  secureauth:

    build: .

    container_name: secureauth-app

    ports:

      - "3000:3000"

    env_file:

      - .env

    restart: unless-stopped
```

---

## Start with Docker Compose

```bash id="k8m2x7"
docker compose up -d
```

---

## Stop Compose Services

```bash id="v1q9m4"
docker compose down
```

---

# 🔥 Firewall Configuration

Allow required ports.

Example:

```bash id="t7m3x1"
sudo ufw allow 3000
```

Recommended:

```bash id="p2v8k5"
sudo ufw allow 80

sudo ufw allow 443
```

---

# ⚠️ Common Docker Issues

---

## Port Already In Use

Error:

```txt id="n5x1m7"
Bind for 0.0.0.0:3000 failed
```

Solution:

```bash id="q9v4k2"
lsof -i :3000
```

---

## Container Crashing

Check logs:

```bash id="m3x8q6"
docker logs secureauth-app
```

---

## Missing Environment Variables

Ensure `.env` exists.

---

## Build Failure

Clear Docker cache:

```bash id="u6m2v9"
docker builder prune
```

---

# 🛡️ Production Recommendations

For production environments:

* Use reverse proxy
* Enable HTTPS
* Restrict server access
* Monitor container logs
* Rotate secrets regularly

---

# 🔍 Verify Deployment

Test locally:

```bash id="r8v1m5"
curl http://127.0.0.1:3000
```

---

# ✅ Next Steps

Continue with:

* [[Deployment Guide]]
* [[Security Architecture]]
* [[Troubleshooting]]
* [[API Documentation]]

---

<p align="center">
  <b>Secure • Fast • Modern ⚡</b>
</p>
