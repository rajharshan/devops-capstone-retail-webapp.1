# 🚀 DevOps Capstone Retail Web Application

A cloud-native microservices retail application deployed using Docker, Kubernetes, Terraform, and GitHub Actions CI/CD.

## 🧱 Architecture
- Frontend Service (Node.js)
- Product Service
- Cart Service
- Kubernetes Orchestration
- Terraform Infrastructure as Code
- CI/CD using GitHub Actions

## ⚙️ Tech Stack
- Node.js
- Docker
- Kubernetes
- Terraform
- GitHub Actions
- AWS Ready

## 🚀 Deployment
```bash
docker build .
kubectl apply -f k8s/
terraform init
terraform apply

Commit & push:

```bash
git add README.md
git commit -m "Updated professional README"
git push
===================================================================================================================================================================================
🔷 1. High-Level Architecture Flow
Your system follows a cloud-native microservices architecture.
👤 User (Browser)
        │
        ▼
🌐 Frontend Service (Node.js)
        │
        ├────────► 📦 Product Service
        │
        └────────► 🛒 Cart Service
                     │
                     ▼
            Kubernetes Cluster (K8s)
                     │
                     ▼
           Docker Containers (Pods)
                     │
                     ▼
        Terraform → Infrastructure Setup
                     │
                     ▼
        GitHub Actions → CI/CD Pipeline
===================================================================================================================================================================================
🔷 2. Component Explanation
🌐 Frontend Service
Entry point for users
Runs Node.js app
Sends API requests to backend services
Exposed using Kubernetes Service
====================================================================================================================================================================================
📦 Product Service
Handles product listing
Product APIs
Independent microservice container
====================================================================================================================================================================================
🛒 Cart Service
Manages user cart operations
Communicates internally inside cluster
Scalable independently
====================================================================================================================================================================================
🐳 Docker Layer
Each service has:
Dockerfile
Containerized runtime
Portable deployment
👉 Containers = same app runs anywhere.
====================================================================================================================================================================================
☸️ Kubernetes Layer
Kubernetes manages:
Deployments → running pods
Services → networking
Scaling → multiple replicas
Self-healing pods
Your folders:
k8s/
 ├─ frontend-deployment.yaml
 ├─ cart-deployment.yaml
 └─ product-deployment.yaml
====================================================================================================================================================================================
🏗️ Terraform (Infrastructure as Code)
Terraform automates:
Cloud infrastructure creation
Cluster provisioning (AWS/GCP ready)
Reproducible environments
terraform/main.tf
====================================================================================================================================================================================
🔁 GitHub Actions (CI/CD)
Pipeline automatically:
Code pushed to GitHub
CI workflow runs
Builds containers
Ready for deployment
.github/workflows/ci.yml
====================================================================================================================================================================================
## 👨‍💻 Author

Harshan Raj  
GitHub: https://github.com/rajharshan
