# Two-Tier Flask & MySQL Application with Docker, Kubernetes, and Jenkins CI/CD

## Overview

This project demonstrates deployment of a production-style two-tier web
application using Flask and MySQL. The application allows users to
submit messages through a web interface, which are stored and retrieved
from a MySQL database.

The project showcases DevOps practices including containerization,
Kubernetes orchestration, persistent storage, and CI/CD automation using
Jenkins.

------------------------------------------------------------------------

## Architecture

The application follows a two-tier architecture:

-   Frontend & Backend: Flask (Python)
-   Database: MySQL
-   Containerization: Docker
-   Orchestration: Kubernetes
-   CI/CD: Jenkins

Application flow:

User → Flask Web Application → MySQL Database

------------------------------------------------------------------------

## Project Structure

two-tier-flask-app/ │ ├── templates/ │ ├── app.py │ └── index.html │ ├──
k8s/ │ ├── mysql-deployment.yml │ ├── mysql-svc.yml │ ├── mysql-pv.yml │
├── mysql-pvc.yml │ ├── two-tier-app-deployment.yml │ └──
two-tier-app-svc.yml │ ├── docker-compose.yml ├── Dockerfile ├──
Dockerfile-multistage ├── Jenkinsfile ├── Makefile ├── message.sql ├──
requirements.txt └── README.md

------------------------------------------------------------------------

## Features

-   Two-tier architecture (Flask + MySQL)
-   Docker containerization with optimized multi-stage build
-   Kubernetes deployment with Persistent Volume and Persistent Volume
    Claim
-   MySQL persistent storage configuration
-   Jenkins CI/CD pipeline integration
-   Production-style deployment structure

------------------------------------------------------------------------

## Running with Docker Compose

Build and run the application:

docker-compose up -d --build

Access the application:

http://localhost:5000

Stop the application:

docker-compose down

------------------------------------------------------------------------

## Running on Kubernetes

Apply MySQL resources:

kubectl apply -f k8s/mysql-pv.yml kubectl apply -f k8s/mysql-pvc.yml
kubectl apply -f k8s/mysql-deployment.yml kubectl apply -f
k8s/mysql-svc.yml

Deploy Flask application:

kubectl apply -f k8s/two-tier-app-deployment.yml kubectl apply -f
k8s/two-tier-app-svc.yml

Check deployment status:

kubectl get pods kubectl get svc

------------------------------------------------------------------------

## CI/CD Pipeline

The Jenkins pipeline automates:

-   Docker image build
-   Container deployment
-   Kubernetes deployment

Pipeline configuration is defined in:

Jenkinsfile

------------------------------------------------------------------------

## Technologies Used

-   Python (Flask)
-   MySQL
-   Docker
-   Kubernetes
-   Jenkins
-   HTML, CSS

------------------------------------------------------------------------

## DevOps Concepts Demonstrated

-   Containerization using Docker
-   Kubernetes orchestration and service exposure
-   Persistent storage using PV and PVC
-   Infrastructure automation using CI/CD pipeline
-   Production-style deployment workflow

------------------------------------------------------------------------

## Author

Muhammad Taha Azhar\
DevOps & Cloud Engineer\
GitHub: https://github.com/ChaudharyTaha142
