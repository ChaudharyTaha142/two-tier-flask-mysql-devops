# Building and Pushing Docker Image

This guide explains how to build the Flask application image and push it to your Docker registry.

---

## Prerequisites

- Docker installed on your machine
- Docker Hub account (or any Docker registry)
- Git repository connected
- Docker logged in: `docker login`

---

## Building the Docker Image

### Option 1: Build with Docker Compose (Recommended for Local Development)

Docker Compose will automatically build the image when you run:

```bash
docker-compose up -d --build
```

This builds the image as `flaskapp:latest` and starts both MySQL and Flask containers.

---

### Option 2: Build Manually with Dockerfile

```bash
# Build the image with your tag
docker build -t <your-username>/flaskapp:latest .

# Example:
docker build -t chaudharytaha/flaskapp:latest .
```

---

### Option 3: Build Multi-Stage Optimized Image

For production, use the optimized Dockerfile:

```bash
docker build -f Dockerfile-multistage -t <your-username>/flaskapp:latest .
```

---

## Pushing to Docker Hub

### Step 1: Tag Your Image

```bash
docker tag flaskapp:latest <your-username>/flaskapp:latest

# Example:
docker tag flaskapp:latest chaudharytaha/flaskapp:latest
```

### Step 2: Push to Docker Hub

```bash
docker push <your-username>/flaskapp:latest

# Example:
docker push chaudharytaha/flaskapp:latest
```

---

## Using Your Image in Kubernetes

### Update the Image Reference

In Kubernetes manifests (`k8s/*.yml`), replace the placeholder:

```yaml
image: <YOUR_DOCKER_REGISTRY>/flaskapp:latest
```

With your actual image:

```yaml
image: chaudharytaha/flaskapp:latest
```

---

## Using Your Image in Docker Compose

The `docker-compose.yml` is already configured to build locally:

```yaml
flask-app:
  build:
    context: .
    dockerfile: Dockerfile
  image: flaskapp:latest
```

No changes needed—it builds and runs automatically!

---

## Complete Workflow Example

```bash
# 1. Build the image
docker build -t chaudharytaha/flaskapp:latest .

# 2. Test locally with Docker Compose
docker-compose up -d

# 3. Test the application
curl http://localhost:5000

# 4. Push to Docker Hub
docker push chaudharytaha/flaskapp:latest

# 5. Update k8s manifests with your image
# Edit: k8s/two-tier-app-deployment.yml
# Change: <YOUR_DOCKER_REGISTRY>/flaskapp:latest
# To: chaudharytaha/flaskapp:latest

# 6. Deploy to Kubernetes
kubectl apply -f k8s/

# 7. Verify deployment
kubectl get pods
```

---

## Pushing to Private Registry (Optional)

If using AWS ECR, GCP Container Registry, or Azure Container Registry:

```bash
# AWS ECR Example
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

docker tag flaskapp:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/flaskapp:latest

docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/flaskapp:latest
```

---

## Troubleshooting

### Image not found
```bash
# Verify the image exists
docker images | grep flaskapp

# Build it if missing
docker build -t flaskapp:latest .
```

### Push fails (not authenticated)
```bash
# Login to Docker
docker login

# Or for private registry
docker login <registry-url>
```

### Kubernetes can't pull image
```bash
# Make sure image name matches exactly in k8s manifests
kubectl describe pod <pod-name>  # Check Events section for pull errors

# Verify image is available
docker pull <your-username>/flaskapp:latest
```

---

## Best Practices

✅ **Always tag with version numbers in production**
```bash
docker build -t chaudharytaha/flaskapp:v1.0.0 .
```

✅ **Use specific base image versions**
```dockerfile
FROM python:3.9-slim  # Specify exact version, not 'latest'
```

✅ **Clean up old images**
```bash
docker image prune -a
```

✅ **Test locally before pushing**
```bash
docker-compose up -d
docker-compose down
```

---

## Author
Muhammad Taha Azhar - DevOps & Cloud Engineer
