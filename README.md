# eks-sockshop-devops
EKS Sock Shop Deployment with Terraform and Jenkins CI/CD

📦 Project Overview
This project demonstrates a complete DevOps workflow by deploying the Sock Shop microservices application on Amazon EKS (Elastic Kubernetes Service). It includes:

Infrastructure as Code (IaC) using Terraform to provision EKS cluster, VPC, subnets, and node groups.
Application Deployment using Kubernetes manifests for Sock Shop microservices.
CI/CD Pipeline using Jenkins to automate:

Docker image build
Push to Amazon ECR
Deployment to EKS


✅ Prerequisites
AWS Account with permissions for EKS, EC2, VPC, IAM, and ECR

Installed tools:

AWS CLI (aws configure)
Terraform (terraform -v)
kubectl (kubectl version)
eksctl (eksctl version)
Docker (docker -v)
Jenkins (local or EC2)


GitHub account for source code repository


🚀 Setup Instructions

1. Provision EKS Cluster with Terraform
 (a)Clone the repository:
    git clone https://github.com/prateekgithub>/eks-sockshop-devops.git
    cd eks-sockshop-devops/terraform
   
(b) Initialize Terraform:
    terraform init
    terraform plan
    terraform apply -auto-approve

(c) Configure kubectl
    aws eks update-kubeconfig --name dev-cluster --region <region>
    kubectl get nodes

 2. Deploy Sock Shop on EKS
    
    (a) Navigate to k8s/ folder:
        cd ../k8s
    
    (b) Apply manifests:
        kubectl apply -f complete-demo.yaml

    (c) Verify :
    
        kubectl get pods -n sock-shop
        kubectl get svc -n sock-shop

    (d) Access the app via LoadBalancer DNS.


  3. Configure Jenkins CI/CD

  Install Jenkins and required plugins:

    Git
    Pipeline
    Kubernetes CLI
    AWS Credentials


Create a Jenkins pipeline using jenkins/Jenkinsfile:

Stages:

Checkout code
Build Docker image
Push to ECR
Deploy to EKS using kubectl

Example snippet

pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { git 'https://github.com/<your-repo>.git' }
    }
    stage('Build & Push') {
      steps {
        sh 'docker build -t <ecr-repo>:latest .'
        sh 'docker push <ecr-repo>:latest'
      }
    }
    stage('Deploy to EKS') {
      steps { sh 'kubectl apply -f k8s/complete-demo.yaml' }
    }
  }
}

✅ Deliverables

terraform/ → EKS infrastructure scripts
k8s/ → Sock Shop Kubernetes manifests
jenkins/ → Jenkins pipeline configuration
README.md → Documentation






