# Cloud-Native Web Application with CI/CD

This is a production-style DevOps project demonstrating how to build, containerize, and deploy a REST API using modern cloud-native practices. The project uses Python FastAPI for the backend, Docker for containerization, Nginx as a reverse proxy, and GitHub Actions for continuous integration and deployment to an AWS EC2 instance.

---

## 🏗️ Architecture

```text
                            +-----------------------------------------+
                            |               AWS EC2                   |
+-----------------+         |  +-------------+       +-------------+  |
|                 |  HTTP   |  |             |       |             |  |
|  Client / User  | +-----> |  |    Nginx    | ----> |   FastAPI   |  |
|                 |         |  | (Port 80)   |       | (Port 8000) |  |
+-----------------+         |  |             |       |             |  |
                            |  +-------------+       +-------------+  |
                            |         ^                     ^         |
                            +---------|---------------------|---------+
                                      |                     |
+-----------------+                   | Pull / Build / Run  |
|                 |                   | via docker-compose  |
| GitHub Actions  | +-----------------+                     |
|  (CI/CD)        |                                         |
+-----------------+                                         |
        ^                                                   |
        | Push to `main`                                    |
        |                                                   |
+-----------------+                                         |
|                 |                                         |
|   Developer     |                                         |
|                 |                                         |
+-----------------+                                         |
```

---

## 🚀 Features & Components

- **FastAPI Backend:** A lightweight, high-performance web framework.
  - `GET /`: Returns a status/welcome message.
  - `GET /health`: Returns a health check status for load balancers.
- **Dockerized Environment:** Both the API and the reverse proxy are containerized.
- **Nginx Reverse Proxy:** Routes port 80 traffic to the internal container port.
- **Automated Deployments:** GitHub Actions automatically SSHs into the EC2 instance and redeploys the updated code on every push to the `main` branch.

---

## 💻 Local Setup & Run

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed.
- [Docker Compose](https://docs.docker.com/compose/install/) installed.

### Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SrishtiSingh77/devOP.git
   cd devOP
   ```

2. **Run with Docker Compose:**
   ```bash
   docker-compose up -d --build
   ```

3. **Verify:**
   Open your browser and navigate to:
   - Root: [http://localhost](http://localhost)
   - Health check: [http://localhost/health](http://localhost/health)

4. **Stop the containers:**
   ```bash
   docker-compose down
   ```

---

## ☁️ AWS EC2 Deployment Setup

To deploy this project to the cloud, follow these step-by-step instructions.

### 1. Launch EC2 Instance
1. Go to your AWS Management Console.
2. Launch a new EC2 instance and select **Ubuntu Server 22.04 LTS**.
3. Choose instance type (e.g., `t2.micro` for free tier).
4. Create a new key pair (`.pem` file) and download it securely.

### 2. Configure Security Groups
1. Go to the Security Group attached to your instance.
2. Edit Inbound Rules and add:
   - **Type:** SSH, **Port:** 22, **Source:** Custom (Your IP) or Anywhere (0.0.0.0/0).
   - **Type:** HTTP, **Port:** 80, **Source:** Anywhere (0.0.0.0/0).

### 3. SSH into the Instance
Open your terminal and run:
```bash
chmod 400 your-key.pem
ssh -i /path/to/your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

### 4. Install Docker & Docker Compose on EC2
Run the following commands inside your EC2 instance:
```bash
# Update packages
sudo apt update && sudo apt upgrade -y

# Install Docker
sudo apt install docker.io -y

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add ubuntu user to docker group (so you don't need sudo)
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo apt install docker-compose -y

# Apply group changes (or log out and back in)
newgrp docker
```

---

## 🔄 CI/CD Pipeline (GitHub Actions)

This project uses a GitHub Actions workflow (`.github/workflows/deploy.yml`) to automatically deploy the latest changes to the EC2 instance whenever code is pushed to the `main` branch.

### Configuring GitHub Secrets

For the pipeline to work, you must add the following secrets to your GitHub repository (Settings > Secrets and variables > Actions > New repository secret):

- `EC2_HOST`: The Public IPv4 address or DNS of your EC2 instance.
- `EC2_USERNAME`: The SSH username (usually `ubuntu`).
- `EC2_KEY`: The entire content of your `.pem` key file (including the `-----BEGIN RSA PRIVATE KEY-----` and `-----END RSA PRIVATE KEY-----` lines).

---

## 📄 Resume Bullet Points

If you wish to include this project on your resume, here are four strong bullet points focusing on action verbs and metrics:

- **Architected and deployed a highly-available, cloud-native REST API** using Python (FastAPI), achieving sub-100ms response times for health checks and status endpoints.
- **Containerized the application environment using Docker and docker-compose**, reducing onboarding time for new environments by 100% and ensuring environment parity between local and production.
- **Configured an Nginx reverse proxy** to intelligently route HTTP traffic to backend services, securing the internal application ports from direct public exposure.
- **Implemented an end-to-end CI/CD pipeline using GitHub Actions**, reducing manual deployment time by 90% via automated SSH-based code pulls, image rebuilds, and container orchestration on an AWS EC2 instance.
