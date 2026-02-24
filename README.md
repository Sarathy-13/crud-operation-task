# MEAN Stack CRUD Application - DevOps Implementation

This repository contains a full-stack CRUD application built with the MEAN stack (MongoDB, Express, Angular 15, Node.js), fully containerized and deployed with a CI/CD pipeline.

## 🚀 Features

- **Full-Stack CRUD**: Manage tutorials with title, description, and status.
- **Containerization**: Dockerized Frontend and Backend.
- **Microservices Orchestration**: Managed via Docker Compose.
- **Reverse Proxy**: Nginx handles both static content and API routing.
- **CI/CD Pipeline**: Fully automated Build, Push, and Deploy via GitHub Actions.

---

## 🛠 Project Infrastructure

### 1. Containerization

The application is split into three main services:

- **Frontend**: Angular application built using a multi-stage Dockerfile and served by Nginx.
- **Backend**: Node.js/Express API that connects to MongoDB.
- **Database**: MongoDB official image for persistent data storage.

### 2. Nginx Reverse Proxy

Nginx acts as the entry point (Port 80) for the entire application:

- It serves the Angular static files.
- It proxies all `/api/` requests to the internal backend service.
- **Security**: The backend is not exposed to the public internet; it is only reachable internally by Nginx.

### 3. CI/CD Pipeline (GitHub Actions)

The pipeline (`.github/workflows/deploy.yml`) automates the entire lifecycle:

1. **Trigger**: Every push to the `main` branch.
2. **Build**: Builds high-performance Docker images for both services.
3. **Push**: Pushes built images to Docker Hub.
4. **Deploy**: SSHs into the Ubuntu VM, pulls the latest images, and restarts the containers automatically.

---

## 📋 Setup & Deployment Instructions

### Local Development

1. Clone the repository.
2. Run `docker-compose up --build`.
3. Access the app at `http://localhost:80`.

### Cloud Deployment (Ubuntu VM)

1. **Launch an Ubuntu instance**: Open ports **80** (Web) and **22** (SSH).
2. **Install Docker**:
   ```bash
   sudo apt update && sudo apt install -y docker.io docker-compose
   sudo usermod -aG docker $USER && newgrp docker
   ```
3. **Setup CI/CD Secrets**: In your GitHub Repository, go to **Settings > Secrets > Actions** and add:
   - `DOCKERHUB_USERNAME`: your_dockerhub_username
   - `DOCKERHUB_TOKEN`: your_dockerhub_personal_access_token
   - `VM_HOST`: your_vm_ip_address
   - `VM_USER`: ubuntu
   - `VM_SSH_KEY`: your_rsa_private_key_content

---

## 📸 Screenshots Showcase (Required)

![alt text](image-6.png)
![alt text](image-1.png)
![alt text](image.png)
![alt text](image-2.png)

- **CI/CD Execution**: Screenshot of the GitHub Actions "Build and Deploy" workflow passing.
- **Docker Hub**: Screenshot of your `mean-frontend` and `mean-backend` repositories on Docker Hub.
- **UI & Deployment**: Screenshot of the application running on your VM IP (`http://65.0.76.41`).
  ![alt text](image-5.png)
- **Nginx Setup**: Screenshot of the browser terminal/network tab showing successful API hits on Port 80.
  ![alt text](image-3.png)
  ![alt text](image-4.png)

---

## 📄 Configuration Files

- [Backend Dockerfile](backend/Dockerfile)
- [Frontend Dockerfile](frontend/Dockerfile)
- [Nginx Configuration](frontend/nginx.conf)
- [Docker Compose](docker-compose.yml)
- [CI/CD Workflow](.github/workflows/deploy.yml)
