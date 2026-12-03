# DevOps CI/CD Pipeline with Terraform, AWS & Kubernetes

End-to-end containerized CI/CD and Infrastructure-as-Code project provisioning AWS pipeline resources with Terraform, building Docker images, and deploying workloads to Kubernetes with Bitnami Sealed Secrets.

## Architecture Overview

```mermaid
flowchart LR
    Dev[Developer Push] --> GHA[GitHub Actions / DevSecOps]
    TF[Terraform IaC] --> S3[S3 Artifact Bucket - Encrypted & Versioned]
    TF --> IAM[IAM Roles]
    TF --> CP[AWS CodePipeline / CodeBuild / CodeDeploy]
    Docker[Multi-env Dockerfile & Compose] --> K8s[Kubernetes Deployment - 3 Replicas]
    SS[setup-sealed-secrets.sh] --> K8s
```

## Key Features
- **Infrastructure as Code (`terraform/`)**: Provisions an encrypted, versioned, public-access-blocked S3 artifact bucket and least-privilege IAM roles using AWS provider `~> 5.0`.
- **Kubernetes Deployment (`k8s/deployment.yaml`)**: Configures a 3-replica deployment with resource requests/limits, `/health` liveness probes, `/ready` readiness probes, security context hardening, and secret injection (`app-secrets`).
- **Secret Management (`setup-sealed-secrets.sh`)**: Automates setup for encrypting Kubernetes secrets safely before committing manifests.
- **AWS & Local Automation**: Includes `Dockerfile`, `docker-compose.yml`, `buildspec.yml`, `appspec.yml`, lifecycle scripts (`scripts/`), and `.github/workflows/devsecops-pipeline.yml`.

## Repository Structure
```text
├── .github/workflows/   # CI/CD DevSecOps workflow
├── k8s/                 # Kubernetes deployment manifest
├── scripts/             # CodeDeploy lifecycle hook scripts
├── terraform/           # AWS IaC (main.tf, variables.tf, outputs.tf)
├── Dockerfile           # Container image definition
├── docker-compose.yml   # Local container orchestration
├── buildspec.yml        # AWS CodeBuild build specification
├── appspec.yml          # AWS CodeDeploy application specification
└── setup-sealed-secrets.sh
```

## Getting Started

### Local Container Setup
```bash
docker compose up --build
```

### Provision AWS Infrastructure
```bash
cd terraform
terraform init
terraform plan
terraform apply
```

### Deploy to Kubernetes
```bash
./setup-sealed-secrets.sh
kubectl apply -f k8s/deployment.yaml
```
