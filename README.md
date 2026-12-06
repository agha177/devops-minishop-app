# MiniShop — End-to-End DevOps & Cloud Engineering Project

MiniShop is a containerized e-commerce application designed to demonstrate an end-to-end DevOps workflow, combining continuous integration, containerization, Kubernetes orchestration, GitOps, Infrastructure as Code, and AWS cloud infrastructure.

The project implements automated application delivery to a local Kubernetes development environment and provides a production-style infrastructure implementation targeting Amazon EKS.

## Project Repositories

The project follows a multi-repository architecture that separates application development, deployment configuration, and infrastructure management.

| Repository | Responsibility |
|---|---|
| [Application](https://github.com/agha177/devops-minishop-app) | Application source code, Dockerfiles and Jenkins CI pipeline |
| [GitOps](https://github.com/agha177/devops-minishop-gitops) | Kubernetes manifests, Kustomize overlays and Argo CD configuration |
| [Infrastructure](https://github.com/agha177/devops-minishop-infra) | Terraform modules, AWS infrastructure and operational automation |

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, NGINX |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| Continuous Integration | Jenkins |
| Container Orchestration | Kubernetes, Minikube, Amazon EKS |
| Continuous Delivery | Argo CD |
| Configuration Management | Kustomize |
| Infrastructure as Code | Terraform |
| Cloud Infrastructure | AWS |
| Version Control | Git, GitHub |
| Operating System | Ubuntu Linux |

## Application Architecture

MiniShop consists of three application components:

- **Frontend:** React application served through NGINX.
- **Backend:** REST API implemented using Node.js and Express.
- **Database:** PostgreSQL with persistent storage.

```mermaid
flowchart TD
    U[User] --> I[Ingress]
    I --> F[Frontend - React and NGINX]
    F -->|API requests| B[Backend - Node.js and Express]
    B --> D[(PostgreSQL)]
    D --- P[Persistent Volume]
```

The frontend communicates with the backend through an NGINX reverse proxy. The backend communicates with PostgreSQL using Kubernetes service discovery.

Application configuration is separated from container images using Kubernetes ConfigMaps and Secrets.

## Repository Structure

```text
devops-minishop-app/
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── Application configuration
├── backend/
│   ├── src/
│   ├── Dockerfile
│   └── Application configuration
├── Jenkinsfile
└── README.md
```

## Continuous Integration Pipeline

The Jenkins pipeline automatically detects changes pushed to the application repository, validates the source code, builds container images, publishes them to Amazon ECR, and updates the development GitOps configuration.

```mermaid
flowchart TD
    A[Developer pushes code] --> B[GitHub]
    B --> C[Jenkins SCM Polling]
    C --> D[Validate Backend]
    D --> E[Lint and Build Frontend]
    E --> F[Build Docker Images]
    F --> G[Push Images to Amazon ECR]
    G --> H[Update GitOps Repository]
    H --> I[Argo CD]
    I --> J[Minikube Development Environment]
```

### Pipeline Stages

1. Checkout application source code.
2. Generate an image tag using the Git commit SHA.
3. Validate backend JavaScript syntax.
4. Install frontend dependencies, run lint checks and build the application.
5. Build backend and frontend Docker images.
6. Authenticate with Amazon ECR and publish both images.
7. Update the development Kustomize overlay.
8. Commit and push deployment configuration changes to the GitOps repository.

Jenkins does not directly deploy application workloads to Kubernetes. Instead, it updates the desired state stored in Git, allowing Argo CD to manage deployment and reconciliation.

## Container Image Versioning

Container images are tagged using the short Git commit SHA.

```text
<AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/minishop-frontend:<GIT_SHA>

<AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/minishop-backend:<GIT_SHA>
```

This provides traceability between application source code, container images and deployment configuration.

## Deployment Environments

| Feature | Development | Production-style |
|---|---|---|
| Kubernetes platform | Minikube | Amazon EKS |
| Namespace | minishop-dev | minishop-prod |
| Frontend replicas | 1 | 2 |
| Backend replicas | 1 | 2 |
| Ingress | NGINX | AWS Application Load Balancer |
| Persistent storage | Minikube hostPath | Amazon EBS gp3 |
| Database | PostgreSQL StatefulSet | PostgreSQL StatefulSet |
| Argo CD synchronization | Automatic | Manual |
| Configuration | Kustomize dev overlay | Kustomize prod overlay |

The development environment supports automated continuous delivery, while the production-style environment uses controlled manual synchronization.

## GitOps Delivery Model

- Git is the source of truth for Kubernetes deployment configuration.
- Jenkins updates development image references after successful builds.
- Argo CD detects changes and reconciles the development environment.
- Automatic pruning and self-healing are configured for development.
- Production-style image promotion and synchronization are manually controlled.
- Application rollbacks are performed by reverting GitOps configuration changes.

## Security and Configuration

- Jenkins Credentials are used for AWS and GitHub authentication.
- AWS IAM permissions control access to Amazon ECR.
- Database credentials are provided through Kubernetes Secrets.
- Sensitive credentials are excluded from application source code.
- ECR image-pull credentials are refreshed using a systemd timer.
- Application configuration is managed independently of container images.

## Validation and Failure Recovery

The following scenarios were successfully tested in the development environment:

| Scenario | Observed Result |
|---|---|
| Application source code change | Jenkins automatically triggered a new pipeline |
| Successful pipeline | Container images were published to Amazon ECR |
| GitOps configuration update | Argo CD synchronized the updated application |
| Frontend syntax error | Pipeline failed before image publication and deployment |
| Invalid container image tag | New pod failed while the previous healthy frontend remained available during the observed checks |
| GitOps rollback | Application returned to a healthy synchronized state |
| Application update | PostgreSQL data remained available after deployment |
| GitOps resource pruning | Removed configuration was reconciled successfully |

## AWS Infrastructure

The accompanying infrastructure repository implements a modular Terraform configuration for:

- Amazon VPC with public and private subnets across two Availability Zones.
- Internet Gateway and NAT Gateway.
- AWS IAM roles and policies.
- Amazon EKS with managed worker nodes.
- EKS Pod Identity.
- Amazon EBS CSI driver.
- AWS Load Balancer Controller permissions.
- Amazon S3 remote Terraform state and state locking.
- Deployment, verification and destruction automation.

See the [Infrastructure Repository](https://github.com/agha177/devops-minishop-infra) for implementation
