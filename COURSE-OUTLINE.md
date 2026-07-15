# ZenPharma DevOps Course (Azure Edition) — Complete Outline

> End-to-end DevOps pipeline on Azure: from raw code to production-grade Kubernetes
> deployments with Terraform, Azure Pipelines, ArgoCD, and GitOps.

---

## AWS to Azure Service Mapping

| Concept | AWS (Original) | Azure (This Course) |
|---------|---------------|---------------------|
| Cloud Provider | AWS | Microsoft Azure |
| Source Control | GitHub (zenpharma org) | Azure Repos (azure-zenpharma org) |
| CI/CD | GitHub Actions | Azure Pipelines |
| Container Registry | ECR | ACR (Azure Container Registry) |
| Kubernetes | EKS | AKS (Azure Kubernetes Service) |
| Database | RDS PostgreSQL | Azure Database for PostgreSQL Flexible Server |
| Secrets | AWS Secrets Manager | Azure Key Vault |
| Networking | VPC + Subnets | VNet + Subnets |
| Load Balancer | AWS ALB Controller | NGINX Ingress Controller |
| IAM (Pod Identity) | IRSA (IAM Roles for Service Accounts) | Azure Workload Identity |
| IAM (CI/CD Auth) | GitHub OIDC Federation | Azure DevOps Service Connection (Service Principal) |
| Terraform State | S3 Bucket | Azure Storage Account (Blob Container) |
| State Locking | S3 native lockfile | Azure Blob lease locking |
| Infrastructure as Code | Terraform | Terraform |
| Deployment | Helm + ArgoCD | Helm + ArgoCD |
| GitOps | ArgoCD watching GitHub repo | ArgoCD watching Azure Repos |

---

## Azure DevOps Organization & Repositories

| Repo | Azure DevOps URL | Purpose |
|------|-----------------|---------|
| infra | `azure-zenpharma/infra` | Terraform modules + Python bootstrap scripts |
| frontend | `azure-zenpharma/frontend` | Pharma-UI (React + Nginx) |
| backend | `azure-zenpharma/backend` | 8 microservices (Java Spring Boot + Node.js) |
| gitops | `azure-zenpharma/gitops` | Helm charts, ArgoCD apps, env-specific values |

---

## Module 0 — Prerequisites

### 0.1 Accounts Required
- Azure account with an active subscription (free trial or pay-as-you-go)
- Azure DevOps account (free tier — up to 5 users)
- A terminal (macOS Terminal / iTerm2 / Windows WSL2)

### 0.2 Tools to Install on Your Local Machine

| Tool | Purpose | Install |
|------|---------|---------|
| **Azure CLI** | Interact with Azure from terminal | `brew install azure-cli` |
| **Terraform** (>= 1.11) | Infrastructure as Code | `brew install terraform` |
| **kubectl** | Kubernetes CLI | `brew install kubectl` |
| **Helm** (v3) | Kubernetes package manager | `brew install helm` |
| **Git** | Version control | `brew install git` |
| **Python 3** | Run bootstrap scripts | `brew install python3` |
| **Node.js 20** | Build frontend locally (optional) | `brew install node@20` |
| **Docker Desktop** | Build and test containers locally | https://docs.docker.com/desktop/ |
| **VS Code** | Code editor | https://code.visualstudio.com/ |
| **Azure DevOps CLI** | Interact with Azure DevOps | `az extension add --name azure-devops` |
| **yq** | YAML processor (used in CI pipelines) | `brew install yq` |

### 0.3 VS Code Extensions (Recommended)
- HashiCorp Terraform
- Kubernetes
- YAML
- Docker
- Azure Repos (Azure DevOps extension)
- GitLens

### 0.4 Verify Installations
```bash
az --version
terraform --version
kubectl version --client
helm version
git --version
python3 --version
docker --version
az devops -h
```

---

## Module 1 — Azure & Azure DevOps Foundation

### 1.1 Create and Configure Azure Credentials
- Create an Azure subscription (or use existing)
- Create a Service Principal for Terraform: `az ad sp create-for-rbac`
- Configure Azure CLI: `az login`
- Verify with `az account show`

> **Tag: `module-1.1-azure-credentials`** (no code change — document/verify only)

### 1.2 Create Azure DevOps Organization and Repositories
- Create Azure DevOps organization `azure-zenpharma`
- Create project `zenpharma` within the organization
- Create 4 repos: `infra`, `frontend`, `backend`, `gitops`
- Import application source code to `frontend` and `backend`

> **Tag all repos: `module-1.2-initial-code`**

### 1.3 Configure Passwordless Git Authentication (SSH)
- Generate SSH key: `ssh-keygen -t ed25519`
- Add public key to Azure DevOps (User Settings → SSH Public Keys)
- Test: `ssh -T git@ssh.dev.azure.com`
- Update repo remotes to use SSH

> **Tag: `module-1.3-ssh-auth`** (no code change — config only)

### 1.4 Create Azure Storage Account for Terraform State
- Create resource group: `zen-pharma-terraform-rg`
- Create storage account: `zenpharmatfstate<unique>`
- Create blob container: `tfstate`
- Enable versioning and encryption
- Explain why remote state matters

> **Tag `infra` repo: `module-1.4-storage-state`** (no code change — Azure resource only)

### 1.5 Add VNet Terraform Module
- Create folder structure: `modules/vnet/`, `envs/dev/`, `envs/qa/`, `envs/prod/`
- Add `backend.tf` — configure Azure Storage backend
- Add `providers.tf` — AzureRM provider with required version constraints
- Add `modules/vnet/` — VNet, subnets (public, private, database), NSGs
- Add `envs/dev/main.tf` — call the VNet module with dev-specific CIDR values
- Run `terraform init` and `terraform plan`

> **Tag `infra` repo: `module-1.5-vnet-module`**

### 1.6 Run Terraform Apply — VNet
- Review the plan output
- Run `terraform apply`
- Verify resources in Azure Portal (VNet, subnets, NSGs)
- Inspect the state file in Azure Storage

> **Tag `infra` repo: `module-1.6-vnet-applied`**

### 1.7 Add IAM Terraform Module
- Create `modules/iam/` with:
  - **Managed Identity for External Secrets Operator** — read secrets from Azure Key Vault
  - **Managed Identity for ArgoCD** — application controller
  - **Managed Identity for NGINX Ingress** — manage load balancers
  - **Service Principal for Azure Pipelines** — CI/CD authentication
- Configure Workload Identity Federation for AKS pods
- Run `terraform plan` and `terraform apply`

> **Tag `infra` repo: `module-1.7-iam-module`**

### 1.8 Add Remaining Terraform Modules
- **AKS module** (`modules/aks/`):
  - AKS cluster, system node pool, OIDC issuer for Workload Identity
  - Kubernetes provider config
- **ACR module** (`modules/acr/`):
  - Azure Container Registry (single registry, all images)
  - AKS integration for image pull
- **PostgreSQL module** (`modules/postgresql/`):
  - Azure Database for PostgreSQL Flexible Server
  - Private endpoint or VNet integration
  - Firewall rules allowing AKS subnet access
- **Key Vault module** (`modules/keyvault/`):
  - Store DB credentials, JWT secret
  - Access policies for Managed Identities
- Update `envs/dev/main.tf` to wire all modules together

> **Tag `infra` repo: `module-1.8-all-modules`**

### 1.9 Verify and Explore Infrastructure
- Verify in Azure Portal: VNet, AKS, PostgreSQL, ACR, Key Vault, Managed Identities
- Configure kubectl: `az aks get-credentials --resource-group pharma-dev-rg --name pharma-dev-aks`
- Run `kubectl get nodes`

> **Tag `infra` repo: `module-1.9-infra-verified`**

### 1.10 Destroy Infrastructure
- Run `terraform destroy`
- Verify all resources are gone

> *End of Module 1 — Destroy everything. We'll recreate via Azure Pipelines in Module 2.*

---

## Module 2 — Azure Pipelines for Terraform

### 2.1 Introduction to Azure Pipelines
- What are Azure Pipelines? (triggers, stages, jobs, steps, agents)
- YAML pipeline syntax walkthrough
- Triggers (`trigger`, `pr`, manual)

### 2.2 Create Terraform Azure Pipeline
- Add `azure-pipelines.yml` with 3 stages:
  - **Plan stage:** `terraform fmt -check`, `init`, `validate`, `plan`, publish plan artifact
  - **Apply stage:** downloads plan artifact, runs `terraform apply` (only on push to `main`)
  - **Destroy stage:** manual trigger with confirmation (parameter-based)
- Concurrency controls (exclusive lock), environment approval gates

> **Tag `infra` repo: `module-2.2-terraform-pipeline`**

### 2.3 Adding Service Connections and Variables
- Create Azure DevOps Service Connection (Azure Resource Manager)
- Add pipeline variables and variable groups:
  - `ARM_SUBSCRIPTION_ID`, `ARM_TENANT_ID`, `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`
  - `DEV_DB_PASSWORD`, `DEV_JWT_SECRET`
  - `TF_STATE_RG`, `TF_STATE_STORAGE`, `TF_STATE_CONTAINER`

> **Tag `infra` repo: `module-2.3-pipeline-variables`**

### 2.4 Enable Branch Policies and Approval Process
- Protect `main` branch: require PR, require minimum reviewers
- Create Azure DevOps Environment `dev` with approval gates
- Walk through the flow: PR → plan → review → approve → merge → apply

> **Tag `infra` repo: `module-2.4-branch-policies`**

### 2.5 Run Terraform Through Azure Pipelines
- Push code to trigger the pipeline
- Review the plan in Azure Pipelines
- Approve and apply

> **Tag `infra` repo: `module-2.5-infra-via-ci`**

### 2.6 Destroy Infrastructure via Azure Pipelines
- Use manual trigger with `action: destroy` parameter
- Approve in the `dev` environment gate
- Verify cleanup

> *End of Module 2 — Infrastructure is destroyed. Recreate it before Module 3.*

---

## Module 3 — Kubernetes Cluster Bootstrap

### 3.1 Recreate Infrastructure
- Re-run Terraform apply (via Azure Pipelines or locally)
- Configure kubectl: `az aks get-credentials --resource-group pharma-dev-rg --name pharma-dev-aks`
- Verify: `kubectl get nodes`

### 3.2 Add Bootstrap Scripts to the Infra Repo
- Copy 6 Python scripts into `scripts/` directory (same structure as AWS)
- Scripts adapted for Azure (Azure-specific commands, Key Vault, Workload Identity)

> **Tag `infra` repo: `module-3.2-bootstrap-scripts`**

### 3.3 Install Cluster Prerequisites
- Install **NGINX Ingress Controller** — watches Ingress resources → creates Azure Load Balancers
- Install **ArgoCD** — watches gitops repo → syncs Kubernetes state
- Install **External Secrets Operator** — watches ExternalSecret CRDs → syncs Azure Key Vault into K8s Secrets
- Configure Workload Identity for ESO

### 3.4 Bootstrap ArgoCD
- Create Azure DevOps PAT (read-only on gitops repo)
- Register gitops repo in ArgoCD
- Create `pharma` AppProject
- Access ArgoCD UI via port-forward

> **Tag `gitops` repo: `module-3.4-argocd-bootstrap`**

### 3.5 Setup External Secrets
- Create `dev` namespace
- Configure Workload Identity for ESO
- Create ClusterSecretStore pointing to Azure Key Vault
- Create ExternalSecrets for `db-credentials` and `jwt-secret`

### 3.6 Destroy Infrastructure (with pre-cleanup)

> *End of Module 3*

---

## Module 4 — Frontend: Docker & CI/CD Pipeline

### 4.1 Create Dockerfile for Pharma-UI
- Same multi-stage Dockerfile (identical to AWS version)
- Build and test locally

> **Tag `frontend` repo: `module-4.1-dockerfile`**

### 4.2 Protect Main Branch and Create Develop Branch
- Enable branch policies on `main` in Azure Repos
- Create `develop` branch

> **Tag `frontend` repo: `module-4.2-branching`**

### 4.3 Add Secrets to Azure Pipelines
- Create Service Connection for ACR access
- Add pipeline variable group with `GITOPS_TOKEN`, `SONAR_TOKEN`
- Configure SonarCloud integration

### 4.4 Create CI/CD Pipeline for Pharma-UI
- **PR checks** (runs on pull_request):
  - Lint, Unit Tests, SonarCloud, Build
- **CI/CD pipeline** (runs on push to `develop`/`release/*`):
  - Lint → Test → SonarCloud → Build → Docker Build → Trivy Scan → Push to ACR → Deploy DEV
- Image tag strategy: `sha-<7-char-git-sha>`
- ACR authentication via Service Principal or Managed Identity

### 4.5 Create QA Promotion Pipeline
- Manual trigger pipeline that reads DEV image tag and opens PR for QA

### 4.6 Create Production Promotion Pipeline
- Manual trigger pipeline that reads QA image tag and opens PR for PROD

> **Tag `frontend` repo: `module-4.4-ci-pipelines`**

---

## Module 5 — GitOps Repository

### 5.1 Create GitOps Repository Structure
- Same folder structure as AWS version
- ArgoCD apps, Helm charts, environment values

### 5.2 Add ArgoCD Configuration
- AppProject pointing to Azure Repos URL

### 5.3 Create Kubernetes Namespace Definitions

### 5.4 Add Database Initialization Script

### 5.5 Write Raw Kubernetes Manifests (Conceptual)

### 5.6 Convert to a Shared Helm Chart
- Same generic Helm chart templates
- Ingress annotations changed from ALB to NGINX

### 5.7 Add Pharma-UI Values File for Dev Environment
- ACR image repository URL instead of ECR
- NGINX Ingress annotations instead of ALB annotations

### 5.8 Add ArgoCD Application Manifest for Pharma-UI (Dev)

> **Tags: `module-5.1` through `module-5.8`**

---

## Module 6 — First Deployment (Pharma-UI on Dev)

### 6.1 Bootstrap ArgoCD (with Azure Repos PAT)
### 6.2 Setup External Secrets (from Key Vault)
### 6.3 Initialize Database Schemas (PostgreSQL Flexible Server)
### 6.4 Run Pharma-UI CI Pipeline (Azure Pipelines)
### 6.5 Deploy Pharma-UI via ArgoCD
### 6.6 Verify Deployment

> **Tags: `module-6.1` through `module-6.6`**

---

## Module 7 — Backend Microservices

### 7.1 Overview of Backend Architecture (same as AWS)
### 7.2 Create Dockerfiles (same as AWS)
### 7.3 Create Reusable Azure Pipeline Templates
### 7.4 Create Per-Service CI Pipelines
### 7.5 Create Backend Promotion Pipeline
### 7.6 Add Backend Values Files to GitOps Repo (ACR + NGINX Ingress)
### 7.7 Build and Deploy Backend Services
### 7.8 End-to-End Validation

> **Tags: `module-7.2` through `module-7.8`**

---

## Module 8 — Environment Promotion (Dev → QA → Prod)

### 8.1 Understanding the Promotion Flow (same concept, Azure Pipelines)
### 8.2 Add QA Environment Values and ArgoCD Apps
### 8.3 Add Prod Environment Values and ArgoCD Apps
### 8.4 Promote Pharma-UI from Dev → QA
### 8.5 Promote Pharma-UI from QA → Prod
### 8.6 Promote Backend Services
### 8.7 QA/Prod Terraform Infrastructure (If Multi-Cluster)

> **Tags: `module-8.2` through `module-8-promotion-complete`**

---

## Tagging Checklist

```bash
# Tagging command format
git tag -a <tag-name> -m "<description>"
git push origin <tag-name>
```

| Module | Tag Name | Repos to Tag |
|--------|----------|-------------|
| 1.2 | `module-1.2-initial-code` | infra, frontend, backend |
| 1.5 | `module-1.5-vnet-module` | infra |
| 1.6 | `module-1.6-vnet-applied` | infra |
| 1.7 | `module-1.7-iam-module` | infra |
| 1.8 | `module-1.8-all-modules` | infra |
| 1.9 | `module-1.9-infra-verified` | infra |
| 2.2 | `module-2.2-terraform-pipeline` | infra |
| 2.3 | `module-2.3-pipeline-variables` | infra |
| 2.4 | `module-2.4-branch-policies` | infra |
| 2.5 | `module-2.5-infra-via-ci` | infra |
| 3.2 | `module-3.2-bootstrap-scripts` | infra |
| 3.4 | `module-3.4-argocd-bootstrap` | gitops |
| 4.1 | `module-4.1-dockerfile` | frontend |
| 4.2 | `module-4.2-branching` | frontend |
| 4.4 | `module-4.4-ci-pipelines` | frontend |
| 5.1 | `module-5.1-repo-structure` | gitops |
| 5.2 | `module-5.2-argocd-config` | gitops |
| 5.3 | `module-5.3-namespaces` | gitops |
| 5.4 | `module-5.4-db-init` | gitops |
| 5.6 | `module-5.6-helm-chart` | gitops |
| 5.7 | `module-5.7-pharma-ui-values` | gitops |
| 5.8 | `module-5.8-pharma-ui-argocd-app` | gitops |
| 6.1 | `module-6.1-argocd-bootstrap` | infra |
| 6.2 | `module-6.2-external-secrets` | infra |
| 6.5 | `module-6.5-pharma-ui-deployed` | gitops |
| 6.6 | `module-6.6-first-deployment-verified` | all repos |
| 7.2 | `module-7.2-dockerfiles` | backend |
| 7.3 | `module-7.3-reusable-pipelines` | backend |
| 7.4 | `module-7.4-ci-pipelines` | backend |
| 7.5 | `module-7.5-promote-pipeline` | backend |
| 7.6 | `module-7.6-backend-values` | gitops |
| 7.8 | `module-7.8-full-stack-dev` | all repos |
| 8.2 | `module-8.2-qa-environment` | gitops |
| 8.3 | `module-8.3-prod-environment` | gitops |
| 8.7 | `module-8.7-multi-env-infra` | infra (if applicable) |
| 8 (end) | `module-8-promotion-complete` | all repos |

---

## Course Summary

By the end of this course, learners will have built:
- **Infrastructure as Code** — Terraform modules for VNet, AKS, PostgreSQL Flexible Server, ACR, Managed Identities, Key Vault
- **CI/CD Pipelines** — Azure Pipelines with lint, test, security scan, Docker build, ACR push, Trivy scanning
- **GitOps** — ArgoCD syncing Kubernetes state from an Azure Repos gitops repository
- **Secrets Management** — Azure Key Vault → External Secrets Operator → Kubernetes Secrets
- **Environment Promotion** — Dev (auto) → QA (PR approval) → Prod (manual dispatch + manual sync)
- **Security** — Service Principal authentication, Workload Identity, SonarCloud (SAST), Trivy, non-root containers, Key Vault RBAC
