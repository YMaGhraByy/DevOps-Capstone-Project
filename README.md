# DevOps Capstone Project – Task API on AWS EKS
#Made BY YOUSSEF MAGHRABY
A complete DevOps project demonstrating containerization, Infrastructure as Code, Kubernetes deployment, security scanning, and automated CI/CD using GitHub Actions.

## Project Overview

This project deploys a Node.js REST API to Amazon EKS using Docker, Terraform, Amazon ECR, and GitHub Actions.

The infrastructure is provisioned using Terraform, while the CI/CD pipeline automates testing, Docker image building, security scanning, image publishing, and Kubernetes deployment.

## Architecture

```mermaid
flowchart TD
    A["Developer"] --> B["GitHub Repository"]
    B --> C["GitHub Actions"]
    C --> D["Unit Tests"]
    C --> E["Dockerfile Lint"]
    D --> F["Build Docker Image"]
    E --> F
    F --> G["Trivy Security Scan"]
    G --> H["Amazon ECR"]
    H --> I["Deploy to Amazon EKS"]
    I --> J["Kubernetes Deployment"]
    J --> K["Two Application Pods"]
    K --> L["Kubernetes LoadBalancer"]
    L --> M["Users"]
    T["Terraform"] --> N["AWS VPC and Networking"]
    T --> O["Amazon EKS"]
    T --> H
    T --> P["IAM and OIDC"]
```

## Technology Stack

- **Application:** Node.js, Express.js
- **Containerization:** Docker, Multi-stage Dockerfile
- **Container Registry:** Amazon ECR
- **Orchestration:** Kubernetes, Amazon EKS
- **Infrastructure as Code:** Terraform
- **CI/CD:** GitHub Actions
- **Authentication:** GitHub OIDC and AWS IAM
- **Security:** Trivy, Hadolint, non-root containers
- **Cloud Provider:** AWS

## AWS Infrastructure

The infrastructure includes:

- Amazon VPC across two Availability Zones.
- Public and private subnets.
- Internet Gateway and NAT Gateway.
- Amazon EKS managed Kubernetes cluster.
- Managed EC2 worker node group.
- Amazon ECR repository.
- IAM roles and GitHub OIDC identity provider.
- S3 remote Terraform state with versioning and encryption.

**AWS Region:** eu-north-1

## CI/CD Pipeline

The GitHub Actions workflow consists of four main stages:

1. **Unit Tests**
   - Install Node.js dependencies.
   - Execute application tests.

2. **Dockerfile Lint**
   - Validate Dockerfile using Hadolint.

3. **Build, Scan and Push**
   - Build the Docker image.
   - Run container health checks.
   - Verify non-root execution.
   - Scan the image using Trivy.
   - Push the image to Amazon ECR.

4. **Deploy to EKS**
   - Authenticate with AWS using OIDC.
   - Configure kubectl.
   - Deploy Kubernetes manifests.
   - Verify rollout status.
   - Run an external LoadBalancer smoke test.

Image tags include the Git commit SHA and GitHub workflow run identifiers to support immutable ECR tags.

## Security Implementation

- GitHub OIDC authentication instead of long-lived AWS access keys.
- Namespace-scoped EKS deployment permissions for the GitHub deployment role.
- Immutable ECR image tags.
- Trivy vulnerability scanning.
- Non-root Docker container execution.
- Kubernetes security context:
  - Read-only root filesystem.
  - Privilege escalation disabled.
  - Linux capabilities dropped.
  - RuntimeDefault seccomp profile.
- Kubernetes readiness and liveness probes.
- Terraform state encryption and versioning.

## Kubernetes Deployment

The application is deployed with two replicas in the `task-api` namespace.

Health endpoints:

- `/healthz`
- `/readyz`
- `/metrics`

Application endpoint:

- `/api/tasks`

The Kubernetes Service uses an AWS LoadBalancer to expose the application externally.

## Repository Structure

```text
DevOps-Capstone-Project/
├── .github/
│   └── workflows/
│       ├── app-cicd.yml
│       └── terraform.yml
├── app/
│   ├── src/
│   ├── test/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── package.json
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-configmap.yaml
│   ├── 02-deployment.yaml
│   └── 03-service.yaml
├── terraform/
│   ├── bootstrap/
│   └── infra/
└── README.md
```

## Deployment Verification

The deployment was successfully tested:

- Unit tests passed.
- Dockerfile lint passed.
- Trivy scan passed with no HIGH or CRITICAL findings in the tested image.
- Docker image successfully pushed to ECR.
- Two Kubernetes Pods reached Running and Ready status.
- External LoadBalancer health check returned `{"status":"ok"}`.
- Application endpoint returned the deployed version and production environment.
- CI/CD deployment succeeded using namespace-scoped EKS permissions.

## Important Cost Considerations

AWS resources such as EKS, EC2 worker nodes, NAT Gateway, and LoadBalancer may incur ongoing charges.

Review and remove development infrastructure when it is no longer needed.

**Important:** Preserve the Terraform bootstrap resources and remote state bucket until the infrastructure is safely decommissioned and the state is no longer required.

## Learning Outcomes

This project demonstrates practical experience with:

- Linux and application containerization.
- Docker image optimization and security.
- Terraform infrastructure provisioning.
- AWS networking and IAM.
- Kubernetes deployments and services.
- GitHub Actions CI/CD automation.
- OIDC-based cloud authentication.
- Container vulnerability scanning.
- Infrastructure and deployment troubleshooting.

---

**Project:** DevOps Capstone – Task API  
**Repository:** [YMaGhraByy/DevOps-Capstone-Project](https://github.com/YMaGhraByy/DevOps-Capstone-Project)