# eks-sockshop-devops
EKS Sock Shop Deployment with Terraform and Jenkins CI/CD

## 📦 Project Overview
This project demonstrates a complete DevOps workflow by deploying the Sock Shop microservices application on Amazon EKS (Elastic Kubernetes Service). It includes:
- Infrastructure as Code (IaC) using Terraform
- Application Deployment using Kubernetes manifests
- CI/CD Pipeline using Jenkins

## ✅ Prerequisites
- AWS Account with permissions for EKS, EC2, VPC, IAM, and ECR
- Installed tools:
  - AWS CLI
  - Terraform
  - kubectl
  - eksctl
  - Docker
  - Jenkins
- GitHub account for source code repository

## 🚀 Setup Instructions
### 1. Provision EKS Cluster with Terraform
```bash
git clone https://github.com/<your-username>/eks-sockshop-devops.git
cd eks-sockshop-devops/terraform
terraform init
terraform plan
terraform apply -auto-approve
aws eks update-kubeconfig --name dev-cluster --region <region>
kubectl get nodes

2. Deploy Sock Shop on EKS
cd ../k8s
kubectl apply -f complete-demo.yaml
kubectl get pods -n sock-shop
kubectl get svc -n sock-shop

Access the app via LoadBalancer DNS.

🔄 CI/CD Pipeline

Jenkins pipeline automates:

Docker build
Push to ECR
Deploy to EKS

📂 Deliverables

terraform/ → EKS infrastructure scripts
k8s/ → Sock Shop Kubernetes manifests
jenkins/ → Jenkins pipeline configuration
