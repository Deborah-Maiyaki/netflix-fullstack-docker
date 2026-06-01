# Netflix Clone — Dockerized Full-Stack Deployment

# Project Summary

A full-stack Netflix clone deployed using Docker, AWS ECR, and Nginx reverse proxy with HTTPS enabled via Let's Encrypt. The system runs a React frontend, Spring Boot backend, and MongoDB database, fully containerized and deployed on an Ubuntu EC2 server with CI/CD automation via GitHub Actions.

The project demonstrates production-style deployment, container orchestration, secure routing, and automated image deployment pipelines.

**Live URL:** https://deborahpod11.online

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Nginx (inside container) |
| Backend | Java 17, Spring Boot |
| Containerization | Docker, Docker Compose |
| Image Registry | AWS Elastic Container Registry (ECR) |
| Reverse Proxy | Nginx (host-level) |
| SSL/TLS | Certbot + Let's Encrypt |
| Database | MongoDB Atlas |
| Server OS | Ubuntu 24 (Linux) |

---

## Architecture Overview

```
Browser (HTTPS)
     │
     ▼
Nginx (host) ── Let's Encrypt SSL ── deborahpod11.online
     │
     ├── /       ──▶ Frontend container  (Nginx serving React on port 80)
     │
     └── /api/   ──▶ Backend container   (Spring Boot :8080)
                          │
                          ▼
                    MongoDB Atlas
                    (SRV URI via env var)

AWS ECR stores both Docker images and the host pulls them on deploy.
Both containers share a Docker bridge network (dev-net).
```

---

## Project Structure

```
.
├── netflix-frontend/
│   ├── Dockerfile
│   └── src/api/axiosConfig.js     # baseURL set to /api
├── netflix-backend/
│   ├── Dockerfile
│   └── target/*.jar
├── .github/
│   └── workflows/
│       └── ecr-deploy.yml         # CI/CD: builds and pushes images to ECR on every push to main
└── docker-compose.yaml
```

---

## Dockerfiles

### Frontend (`netflix-frontend/Dockerfile`)

Multi-stage build: Node compiles the React app, then Nginx serves the static output. The final image contains no Node.js or source code — only compiled static files and a web server.

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Backend (`netflix-backend/Dockerfile`)

```dockerfile
FROM openjdk:17-jdk-alpine
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

---

## Docker Compose

```yaml
version: '3.8'
services:
  frontend:
    image: <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/netflix-frontend:latest
    ports:
      - "3000:80"
    networks:
      - dev-net

  backend:
    image: <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/netflix-backend:latest
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATA_MONGODB_URI=<YOUR_MONGODB_SRV_URI>
    networks:
      - dev-net

networks:
  dev-net:
    driver: bridge
```

> Replace `<AWS_ACCOUNT_ID>` and `<YOUR_MONGODB_SRV_URI>` with your values. Never commit real credentials to version control — use a `.env` file (added to `.gitignore`) or AWS Secrets Manager.

---

## Nginx Reverse Proxy Config

Located at `/etc/nginx/sites-available/default` on the host. Nginx acts as the single HTTPS entry point and routes traffic to the correct container by URL path.

```nginx
server {
    server_name deborahpod11.online;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

SSL was added by Certbot, which automatically rewrites this config to add the HTTPS listener and HTTP-to-HTTPS redirect:

```bash
sudo certbot --nginx -d deborahpod11.online
```

---

## CI/CD Pipeline

A GitHub Actions workflow (`.github/workflows/ecr-deploy.yml`) automates the build and push process on every push to `main`.

```yaml
name: Build and Push to ECR

on:
  push:
    branches:
      - main

env:
  AWS_REGION: us-east-1
  ECR_REGISTRY: <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Log in to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and push frontend image
        run: |
          docker build -t $ECR_REGISTRY/netflix-frontend:latest ./netflix-frontend
          docker push $ECR_REGISTRY/netflix-frontend:latest

      - name: Build and push backend image
        run: |
          docker build -t $ECR_REGISTRY/netflix-backend:latest ./netflix-backend
          docker push $ECR_REGISTRY/netflix-backend:latest
```

> Add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as secrets in your GitHub repository under **Settings → Secrets and variables → Actions**.

---

## Deployment Guide

### Prerequisites

- Ubuntu Linux server (EC2 or any VPS)
- A registered domain with an A record pointing to the server's public IP
- AWS account with ECR repositories created for `netflix-frontend` and `netflix-backend`

### 1. Server setup

```bash
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
# Log out and back in for group permissions to take effect

# Install Docker Compose
sudo apt install docker-compose-v2 -y

# Install Nginx
sudo apt install nginx -y
```

### 2. Authenticate with ECR

```bash
sudo apt install awscli -y
aws configure   # enter Access Key, Secret Key, region (us-east-1)

aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin \
    <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
```

### 3. Build, tag, and push images (manual)

```bash
# Frontend
docker build -t netflix-frontend ./netflix-frontend
docker tag netflix-frontend:latest \
  <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/netflix-frontend:latest
docker push \
  <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/netflix-frontend:latest

# Backend
docker build -t netflix-backend ./netflix-backend
docker tag netflix-backend:latest \
  <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/netflix-backend:latest
docker push \
  <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/netflix-backend:latest
```

### 4. Configure Nginx and SSL

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d deborahpod11.online
```

### 5. Run the application

```bash
docker compose up -d --force-recreate
```

---

## Security Considerations

- HTTPS enforced via Let's Encrypt — Certbot auto-renews certificates every 90 days
- Backend port (8080) is not publicly exposed; all traffic enters through Nginx
- Credentials passed as environment variables — never hardcoded or committed to version control
- EC2 security group should allow inbound traffic on ports 80, 443, and 22 only

---

## Key Decisions & Lessons Learned

**Multi-stage Docker build (frontend)**
The Node.js build toolchain is used only during compilation. The final image ships only the compiled static files, keeping it small and clean.

**Mixed content fix**
When the site moved to HTTPS, browsers blocked API calls that targeted an HTTP endpoint directly. The fix was to route all API traffic through Nginx using a `/api/` path prefix — so the browser always communicates with one HTTPS origin and Nginx handles forwarding internally.

**Reverse proxy design**
A single Nginx entry point handles HTTPS termination and routes requests by path (`/` → frontend, `/api/` → backend). This simplifies the client configuration and avoids exposing container ports to the internet.

**Container networking**
Both services share a Docker bridge network (`dev-net`), allowing internal communication without public exposure.

---

## Future Improvements

- Auto-deploy to EC2 after image push (extend CI/CD pipeline with SSH deploy step)
- Add centralised logging (CloudWatch or ELK stack)
- Multi-instance deployment behind an AWS Application Load Balancer

---

## Author

**Deborah Maiyaki** — [GitHub](https://github.com/Deborah-Maiyaki) · [LinkedIn](https://www.linkedin.com/in/deborahmaiyaki/)
