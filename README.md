# Two-Tier Flask & MySQL Application | Docker, Kubernetes, Jenkins CI/CD

## Overview

This project demonstrates deployment of a production-style two-tier application using Flask and MySQL with Docker containerization, Kubernetes orchestration, and Jenkins CI/CD automation.

The application allows users to submit messages via a web interface, which are stored and retrieved from a MySQL database.

This project highlights real-world DevOps practices including containerization, orchestration, persistent storage, and automated deployment workflows.

---

## Architecture

**Frontend & Backend:** Flask (Python)  
**Database:** MySQL  
**Containerization:** Docker  
**Orchestration:** Kubernetes  
**CI/CD:** Jenkins  

**Flow:**

```
User → Flask Application → MySQL Database
```

---

## Key Features

- ✅ Two-tier application architecture
- ✅ Docker containerization with multi-stage builds
- ✅ Kubernetes deployment with Persistent Volume and Persistent Volume Claim
- ✅ MySQL persistent storage configuration
- ✅ Jenkins CI/CD pipeline for automated build and deployment
- ✅ Production-style deployment configuration
- ✅ Service discovery and networking
- ✅ ConfigMaps and Secrets management

---

## Prerequisites

Before you begin, ensure you have installed:

- Docker & Docker Compose
- Kubernetes (kubectl, minikube, or cloud-based cluster)
- Jenkins (for CI/CD pipeline execution)
- Git

---

## Building Your Own Docker Image

This project is ready for you to build and use with your own Docker image! 

**See [BUILD.md](BUILD.md) for complete instructions on:**
- Building the Docker image locally
- Pushing to Docker Hub or your registry
- Updating Kubernetes manifests with your image

**Quick Start:**
```bash
# Build the image
docker build -t <your-username>/flaskapp:latest .

# Push to Docker Hub
docker push <your-username>/flaskapp:latest

# Update k8s manifests and deploy
kubectl apply -f k8s/
```

---

## Running the Application using Docker Compose

### Build and Start Containers

```bash
docker-compose up -d --build
```

### Access Application

```
http://localhost:5000
```

### Stop Containers

```bash
docker-compose down
```

---

## Kubernetes Deployment

### Apply MySQL Resources

```bash
kubectl apply -f k8s/mysql-pv.yml
kubectl apply -f k8s/mysql-pvc.yml
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/mysql-svc.yml
```

### Deploy Flask Application

```bash
kubectl apply -f k8s/two-tier-app-deployment.yml
kubectl apply -f k8s/two-tier-app-svc.yml
```

### Verify Deployment

```bash
kubectl get pods
kubectl get svc
kubectl get pvc
kubectl get pv
```

### Access Application on Kubernetes

```bash
# Port forward to Flask service
kubectl port-forward svc/two-tier-app-svc 5000:5000

# Access application
http://localhost:5000
```

---

## Running Without Docker Compose (Manual Docker Networking)

### Create Docker Network

```bash
docker network create twotier
```

### Build Flask Image

```bash
docker build -t flaskapp .
```

### Start MySQL Container

```bash
docker run -d \
    --name mysql \
    -v mysql-data:/var/lib/mysql \
    --network=twotier \
    -e MYSQL_DATABASE=mydb \
    -e MYSQL_ROOT_PASSWORD=admin \
    -p 3306:3306 \
    mysql:5.7
```

### Start Flask Application Container

```bash
docker run -d \
    --name flaskapp \
    --network=twotier \
    -e MYSQL_HOST=mysql \
    -e MYSQL_USER=root \
    -e MYSQL_PASSWORD=admin \
    -e MYSQL_DB=mydb \
    -p 5000:5000 \
    flaskapp:latest
```

---

## CI/CD Pipeline

Jenkins pipeline automates:

- Docker image build
- Container deployment
- Kubernetes deployment
- Artifact management

**Pipeline Configuration:** See [Jenkinsfile](Jenkinsfile)

---

## Project Structure

```
.
├── docker-compose.yml              # Docker Compose orchestration
├── Dockerfile                       # Flask application container
├── Dockerfile-multistage           # Multi-stage optimized build
├── Jenkinsfile                     # CI/CD pipeline configuration
├── Makefile                        # Build automation
├── requirements.txt                # Python dependencies
├── message.sql                     # Database initialization
├── k8s/                            # Kubernetes manifests
│   ├── mysql-deployment.yml
│   ├── mysql-pv.yml
│   ├── mysql-pvc.yml
│   ├── mysql-svc.yml
│   ├── two-tier-app-deployment.yml
│   ├── two-tier-app-pod.yml
│   └── two-tier-app-svc.yml
├── eks-manifests/                  # EKS-specific manifests
│   ├── mysql-configmap.yml
│   ├── mysql-deployment.yml
│   ├── mysql-secrets.yml
│   ├── mysql-svc.yml
│   ├── two-tier-app-deployment.yml
│   └── two-tier-app-svc.yml
└── templates/                      # Flask application files
    ├── app.py
    └── index.html
```

---

## Technologies Used

- **Python** - Flask web framework
- **MySQL** - Relational database
- **Docker** - Containerization platform
- **Kubernetes** - Container orchestration
- **Jenkins** - CI/CD automation
- **HTML/CSS** - Frontend styling

---

## DevOps Concepts Demonstrated

- Containerization and image optimization
- Kubernetes orchestration and service discovery
- Persistent storage management
- CI/CD pipeline automation
- Infrastructure-as-Code (IaC)
- Secret and ConfigMap management
- Multi-environment deployments (Docker Compose, Kubernetes, EKS)
- Production deployment workflow

---

## Best Practices Implemented

- Multi-stage Docker builds for optimized image size
- Health checks for container and Kubernetes liveness/readiness probes
- Persistent volumes for stateful data
- Service-to-service communication via DNS
- Secrets management for sensitive data
- Scalable and reproducible deployments
- Clear separation of environments (development, staging, production)

---

## Notes

- Replace placeholder values (usernames, passwords, hosts) with actual configuration
- Ensure proper RBAC and network policies in production Kubernetes clusters
- Implement proper secret management solutions (HashiCorp Vault, AWS Secrets Manager, etc.)
- Monitor and log container/pod activities using ELK stack, Prometheus, or similar
- Use private Docker registries for production deployments

---

## Author

**Muhammad Taha Azhar**  
DevOps & Cloud Engineer  
GitHub: [@ChaudharyTaha142](https://github.com/ChaudharyTaha142)

---

## License

This project is open source and available for educational and commercial use.

```

