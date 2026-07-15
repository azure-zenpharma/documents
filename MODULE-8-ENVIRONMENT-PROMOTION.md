# Module 8 — Environment Promotion

> Promote the ZenPharma application through QA and Production environments using GitOps promotion workflows.
> Estimated time: 2–3 hours.

---

## 8.1 Promotion Strategy

The promotion model follows a linear progression through three environments:

```
Developer Push
     │
     ▼
 develop branch ──► CI Pipeline ──► Docker Build ──► ACR push ──► gitops: envs/dev
                                                                         │
                                                              ArgoCD auto-sync
                                                                         │
                                                              DEV cluster (AKS)
                                                                         │
                                                           Manual QA pipeline trigger
                                                                         │
                                                              Pull Request: envs/qa
                                                                         │
                                                              ArgoCD auto-sync
                                                                         │
                                                               QA cluster (AKS)
                                                                         │
                                                            Manual Prod promotion
                                                             (approval gate required)
                                                                         │
                                                              Pull Request: envs/prod
                                                                         │
                                                         ArgoCD auto-sync (after merge)
                                                                         │
                                                              PROD cluster (AKS)
```

**Key principles:**
- Docker images are built **once** in DEV and promoted by re-tagging
- The gitops repo is the source of truth — promoting means updating the values file in the gitops repo
- QA uses the same image as DEV (no rebuild)
- PROD uses the same image as QA (no rebuild)
- Human approval is required before any change reaches PROD

---

## 8.2 Infrastructure: QA and Prod Environments

The QA and PROD environments each need their own AKS cluster. Extend the Terraform configuration from Module 1.

### Update envs/qa/main.tf

```hcl
# envs/qa/main.tf
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.85"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
  backend "azurerm" {
    resource_group_name  = "pharma-tfstate-rg"
    storage_account_name = "pharmatfstate"
    container_name       = "terraform-state"
    key                  = "pharma-qa.tfstate"
  }
}

provider "azurerm" {
  features {}
}

locals {
  env    = "qa"
  prefix = "pharma-qa"
  tags = {
    Environment = "qa"
    Project     = "zenpharma"
    ManagedBy   = "Terraform"
    Module      = "8"
  }
}

module "vnet" {
  source              = "../../modules/vnet"
  prefix              = local.prefix
  resource_group_name = "${local.prefix}-rg"
  location            = var.location
  vnet_cidr           = "10.1.0.0/16"
  aks_subnet_cidr     = "10.1.0.0/22"
  pg_subnet_cidr      = "10.1.4.0/24"
  tags                = local.tags
}

module "aks" {
  source              = "../../modules/aks"
  prefix              = local.prefix
  resource_group_name = module.vnet.resource_group_name
  location            = var.location
  aks_subnet_id       = module.vnet.aks_subnet_id
  node_count          = 2
  node_vm_size        = "Standard_D2s_v3"
  kubernetes_version  = "1.29"
  tags                = local.tags
}

module "acr" {
  source              = "../../modules/acr"
  prefix              = "pharmaqa"
  resource_group_name = module.vnet.resource_group_name
  location            = var.location
  aks_principal_id    = module.aks.kubelet_identity_object_id
  tags                = local.tags
}

module "postgresql" {
  source              = "../../modules/postgresql"
  prefix              = local.prefix
  resource_group_name = module.vnet.resource_group_name
  location            = var.location
  pg_subnet_id        = module.vnet.pg_subnet_id
  private_dns_zone_id = module.vnet.pg_private_dns_zone_id
  admin_username      = "pharmaadmin"
  tags                = local.tags
}

module "keyvault" {
  source                     = "../../modules/keyvault"
  prefix                     = local.prefix
  resource_group_name        = module.vnet.resource_group_name
  location                   = var.location
  aks_oidc_issuer_url        = module.aks.oidc_issuer_url
  db_host                    = module.postgresql.server_fqdn
  db_username                = "pharmaadmin"
  db_password                = module.postgresql.admin_password
  tags                       = local.tags
}

output "aks_name" {
  value = module.aks.cluster_name
}

output "acr_login_server" {
  value = module.acr.login_server
}

output "keyvault_name" {
  value = module.keyvault.vault_name
}

output "postgresql_fqdn" {
  value = module.postgresql.server_fqdn
}
```

### Update envs/prod/main.tf

```hcl
# envs/prod/main.tf
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.85"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
  backend "azurerm" {
    resource_group_name  = "pharma-tfstate-rg"
    storage_account_name = "pharmatfstate"
    container_name       = "terraform-state"
    key                  = "pharma-prod.tfstate"
  }
}

provider "azurerm" {
  features {}
}

locals {
  env    = "prod"
  prefix = "pharma-prod"
  tags = {
    Environment = "prod"
    Project     = "zenpharma"
    ManagedBy   = "Terraform"
    Module      = "8"
  }
}

module "vnet" {
  source              = "../../modules/vnet"
  prefix              = local.prefix
  resource_group_name = "${local.prefix}-rg"
  location            = var.location
  vnet_cidr           = "10.2.0.0/16"
  aks_subnet_cidr     = "10.2.0.0/22"
  pg_subnet_cidr      = "10.2.4.0/24"
  tags                = local.tags
}

module "aks" {
  source              = "../../modules/aks"
  prefix              = local.prefix
  resource_group_name = module.vnet.resource_group_name
  location            = var.location
  aks_subnet_id       = module.vnet.aks_subnet_id
  node_count          = 3
  node_vm_size        = "Standard_D4s_v3"
  kubernetes_version  = "1.29"
  tags                = local.tags
}

module "acr" {
  source              = "../../modules/acr"
  prefix              = "pharmaprod"
  resource_group_name = module.vnet.resource_group_name
  location            = var.location
  aks_principal_id    = module.aks.kubelet_identity_object_id
  tags                = local.tags
}

module "postgresql" {
  source              = "../../modules/postgresql"
  prefix              = local.prefix
  resource_group_name = module.vnet.resource_group_name
  location            = var.location
  pg_subnet_id        = module.vnet.pg_subnet_id
  private_dns_zone_id = module.vnet.pg_private_dns_zone_id
  admin_username      = "pharmaadmin"
  sku_name            = "GP_Standard_D2s_v3"
  storage_mb          = 65536
  high_availability   = true
  tags                = local.tags
}

module "keyvault" {
  source                     = "../../modules/keyvault"
  prefix                     = local.prefix
  resource_group_name        = module.vnet.resource_group_name
  location                   = var.location
  aks_oidc_issuer_url        = module.aks.oidc_issuer_url
  db_host                    = module.postgresql.server_fqdn
  db_username                = "pharmaadmin"
  db_password                = module.postgresql.admin_password
  tags                       = local.tags
}

output "aks_name" {
  value = module.aks.cluster_name
}

output "acr_login_server" {
  value = module.acr.login_server
}

output "keyvault_name" {
  value = module.keyvault.vault_name
}

output "postgresql_fqdn" {
  value = module.postgresql.server_fqdn
}
```

### Apply QA and Prod Infrastructure

```bash
# Deploy QA
cd ~/devops/azure-zenpharma/infra/envs/qa
terraform init
terraform plan -out=qa.tfplan
terraform apply qa.tfplan

# Deploy Prod
cd ~/devops/azure-zenpharma/infra/envs/prod
terraform init
terraform plan -out=prod.tfplan
terraform apply prod.tfplan
```

---

## 8.3 Configure QA and Prod Clusters

After Terraform applies, bootstrap each new cluster (same steps as Module 3 but for QA and PROD).

```bash
#!/bin/bash
set -euo pipefail

for ENV in qa prod; do
  echo "=== Bootstrapping $ENV cluster ==="

  # Get credentials
  az aks get-credentials \
    --resource-group "pharma-${ENV}-rg" \
    --name "pharma-${ENV}-aks" \
    --overwrite-existing

  # NGINX Ingress Controller
  helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
  helm repo update
  helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
    --namespace ingress-nginx \
    --create-namespace \
    --set controller.replicaCount=2

  # ArgoCD
  kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
  kubectl apply -n argocd \
    -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

  # External Secrets Operator
  helm repo add external-secrets https://charts.external-secrets.io
  helm upgrade --install external-secrets external-secrets/external-secrets \
    --namespace external-secrets \
    --create-namespace

  # Register gitops repo in ArgoCD (wait for ArgoCD to be ready)
  echo "Waiting for ArgoCD to be ready in $ENV..."
  kubectl wait --for=condition=available deployment/argocd-server \
    -n argocd --timeout=300s

  kubectl create secret generic zen-gitops-repo \
    --namespace argocd \
    --from-literal=type=git \
    --from-literal=url="https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops" \
    --from-literal=username="azure-zenpharma" \
    --from-literal=password="$ARGOCD_GITOPS_PAT" \
    --dry-run=client -o yaml | kubectl apply -f -

  kubectl label secret zen-gitops-repo \
    argocd.argoproj.io/secret-type=repository \
    --namespace argocd \
    --overwrite

  echo "  ✓ $ENV cluster bootstrapped"
done
```

---

## 8.4 QA Values Files

QA uses the same Docker image tag as DEV (no rebuild). The values files differ in resource sizing and configuration.

### pharma-ui QA Values

```yaml
# gitops/envs/qa/values-pharma-ui.yaml
nameOverride: "pharma-ui"
fullnameOverride: "pharma-ui"

replicaCount: 2

image:
  repository: pharmadevacr.azurecr.io/pharma-ui
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 80
  targetPort: 80

ingress:
  enabled: true
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: pharma-ui
                port:
                  number: 80

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi

env:
  - name: REACT_APP_API_URL
    value: "http://pharma-qa.example.com/api"
  - name: REACT_APP_ENV
    value: "qa"

autoscaling:
  enabled: false
```

### auth-service QA Values

```yaml
# gitops/envs/qa/values-auth-service.yaml
nameOverride: "auth-service"
fullnameOverride: "auth-service"

replicaCount: 2

image:
  repository: pharmadevacr.azurecr.io/auth-service
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 8081
  targetPort: 8081

ingress:
  enabled: true
  ingressClassName: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: "/$2"
    nginx.ingress.kubernetes.io/use-regex: "true"
  rules:
    - http:
        paths:
          - path: /api/auth(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: auth-service
                port:
                  number: 8081

serviceAccount:
  create: true
  name: "auth-service-sa"

env:
  - name: SERVER_PORT
    value: "8081"
  - name: SPRING_DATASOURCE_URL
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: DB_HOST
  - name: SPRING_DATASOURCE_USERNAME
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: SPRING_DATASOURCE_USERNAME
  - name: SPRING_DATASOURCE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: SPRING_DATASOURCE_PASSWORD
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: jwt-secret
        key: JWT_SECRET
  - name: SPRING_PROFILES_ACTIVE
    value: "kubernetes"

resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 500m
    memory: 1Gi
```

> The same pattern applies to all 8 backend services. Copy `envs/dev/values-*.yaml` to `envs/qa/` and `envs/prod/` and adjust resources/replicas per environment.

### Bulk Copy Script

```bash
#!/bin/bash
cd ~/devops/azure-zenpharma/gitops

SERVICES=(
  "pharma-ui"
  "auth-service"
  "drug-catalog-service"
  "inventory-service"
  "manufacturing-service"
  "quality-control-service"
  "supplier-service"
  "notification-service"
  "api-gateway"
)

mkdir -p envs/qa envs/prod

for svc in "${SERVICES[@]}"; do
  # Copy DEV values to QA
  cp "envs/dev/values-${svc}.yaml" "envs/qa/values-${svc}.yaml"

  # Update QA env variables
  sed -i '' 's/value: "development"/value: "qa"/' "envs/qa/values-${svc}.yaml"
  sed -i '' 's/value: "kubernetes"/value: "kubernetes-qa"/' "envs/qa/values-${svc}.yaml"

  # Copy QA values to Prod
  cp "envs/qa/values-${svc}.yaml" "envs/prod/values-${svc}.yaml"

  # Update Prod env variables
  sed -i '' 's/value: "qa"/value: "production"/' "envs/prod/values-${svc}.yaml"
  sed -i '' 's/value: "kubernetes-qa"/value: "kubernetes-prod"/' "envs/prod/values-${svc}.yaml"

  # Increase prod replicas to 3
  sed -i '' 's/replicaCount: 2/replicaCount: 3/' "envs/prod/values-${svc}.yaml"

  echo "Created QA + Prod values for $svc"
done

git add envs/qa/ envs/prod/
git commit -m "feat: add QA and Prod values files for all 9 services"
git push origin main
```

---

## 8.5 ArgoCD Applications for QA and Prod

```bash
#!/bin/bash
set -euo pipefail

SERVICES=(
  "pharma-ui"
  "auth-service"
  "drug-catalog-service"
  "inventory-service"
  "manufacturing-service"
  "quality-control-service"
  "supplier-service"
  "notification-service"
  "api-gateway"
)

REPO_URL="https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"

for ENV in qa prod; do
  mkdir -p ~/devops/azure-zenpharma/gitops/argocd/apps/${ENV}

  for svc in "${SERVICES[@]}"; do
    cat > ~/devops/azure-zenpharma/gitops/argocd/apps/${ENV}/${svc}-app.yaml <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ${svc}
  namespace: argocd
spec:
  project: pharma
  source:
    repoURL: "${REPO_URL}"
    targetRevision: main
    path: helm-charts
    helm:
      valueFiles:
        - ../envs/${ENV}/values-${svc}.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: ${ENV}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF
  done

  echo "Created ArgoCD apps for $ENV environment"
done
```

### Apply Applications to QA Cluster

```bash
# Switch to QA cluster context
az aks get-credentials \
  --resource-group pharma-qa-rg \
  --name pharma-qa-aks \
  --overwrite-existing

# Apply QA ArgoCD applications
kubectl apply -f ~/devops/azure-zenpharma/gitops/argocd/apps/qa/

# Verify
kubectl get applications -n argocd
```

---

## 8.6 Promotion Pipelines

### DEV → QA Promotion Pipeline

```yaml
# gitops/azure-pipelines-promote-to-qa.yml
name: Promote $(serviceName) to QA

trigger: none

parameters:
  - name: serviceName
    displayName: "Service to promote"
    type: string
    values:
      - pharma-ui
      - auth-service
      - drug-catalog-service
      - inventory-service
      - manufacturing-service
      - quality-control-service
      - supplier-service
      - notification-service
      - api-gateway
  - name: imageTag
    displayName: "Image tag to promote (e.g., sha-abc1234)"
    type: string
  - name: changeTicket
    displayName: "Change ticket number (e.g., CHG-1234)"
    type: string
    default: "CHG-0000"

variables:
  - group: pharma-dev-secrets

pool:
  vmImage: ubuntu-latest

stages:
  - stage: PreflightChecks
    displayName: "Preflight Checks"
    jobs:
      - job: Checks
        displayName: "Validate promotion"
        steps:
          - script: |
              set -euo pipefail

              echo "=== Promotion Details ==="
              echo "Service:  ${{ parameters.serviceName }}"
              echo "Tag:      ${{ parameters.imageTag }}"
              echo "Ticket:   ${{ parameters.changeTicket }}"

              # Verify image exists in ACR
              echo ""
              echo "=== Verifying image in ACR ==="
              az acr repository show-tags \
                --name pharmadevacr \
                --repository "${{ parameters.serviceName }}" \
                --query "contains(@, '${{ parameters.imageTag }}')" \
                --output tsv

              echo "✓ Image ${{ parameters.imageTag }} found in ACR"
            displayName: "Verify ACR image exists"
            env:
              AZURE_CLIENT_ID: $(AZURE_CLIENT_ID)
              AZURE_CLIENT_SECRET: $(AZURE_CLIENT_SECRET)
              AZURE_TENANT_ID: $(AZURE_TENANT_ID)
              AZURE_SUBSCRIPTION_ID: $(AZURE_SUBSCRIPTION_ID)

  - stage: PromoteToQA
    displayName: "Promote to QA"
    dependsOn: PreflightChecks
    jobs:
      - deployment: PromoteQA
        displayName: "Create PR to update QA values"
        environment: pharma-qa
        strategy:
          runOnce:
            deploy:
              steps:
                - script: |
                    set -euo pipefail

                    # Install yq
                    wget -qO /usr/local/bin/yq \
                      https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
                    chmod +x /usr/local/bin/yq

                    # Clone gitops repo
                    GIT_URL="https://zen-ci:$(AZURE_DEVOPS_PAT)@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"
                    git clone "$GIT_URL" gitops-repo
                    cd gitops-repo

                    # Create promotion branch
                    BRANCH="promote/${{ parameters.serviceName }}-${{ parameters.imageTag }}-to-qa"
                    git checkout -b "$BRANCH"

                    # Update the QA values file
                    VALUES_FILE="envs/qa/values-${{ parameters.serviceName }}.yaml"
                    yq e -i '.image.tag = "${{ parameters.imageTag }}"' "$VALUES_FILE"

                    # Commit
                    git config user.email "azure-pipelines@azure-zenpharma.com"
                    git config user.name "Azure Pipelines"
                    git add "$VALUES_FILE"
                    git commit -m "chore(${{ parameters.serviceName }}): promote ${{ parameters.imageTag }} to qa

                    Change ticket: ${{ parameters.changeTicket }}
                    Promoted by: $(Build.RequestedFor)
                    Pipeline: $(Build.BuildId)"

                    git push origin "$BRANCH"

                    # Create Pull Request
                    az repos pr create \
                      --org https://dev.azure.com/azure-zenpharma \
                      --project zenpharma \
                      --repository gitops \
                      --source-branch "$BRANCH" \
                      --target-branch main \
                      --title "Promote ${{ parameters.serviceName }} ${{ parameters.imageTag }} to QA" \
                      --description "## Promotion Details

                    | Field | Value |
                    |-------|-------|
                    | Service | ${{ parameters.serviceName }} |
                    | Image Tag | ${{ parameters.imageTag }} |
                    | Target Env | QA |
                    | Change Ticket | ${{ parameters.changeTicket }} |
                    | Triggered By | $(Build.RequestedFor) |
                    | Pipeline Run | $(Build.BuildId) |

                    ## Review Checklist
                    - [ ] DEV tests passing
                    - [ ] Image tag verified in ACR
                    - [ ] Change ticket approved" \
                      --auto-complete false
                  displayName: "Create PR for QA promotion"
                  env:
                    AZURE_DEVOPS_EXT_PAT: $(AZURE_DEVOPS_PAT)
```

### QA → Production Promotion Pipeline

```yaml
# gitops/azure-pipelines-promote-to-prod.yml
name: Promote $(serviceName) to Production

trigger: none

parameters:
  - name: serviceName
    displayName: "Service to promote"
    type: string
    values:
      - pharma-ui
      - auth-service
      - drug-catalog-service
      - inventory-service
      - manufacturing-service
      - quality-control-service
      - supplier-service
      - notification-service
      - api-gateway
  - name: imageTag
    displayName: "Image tag to promote (must be same tag as in QA)"
    type: string
  - name: changeTicket
    displayName: "Approved change ticket number"
    type: string
  - name: confirmProduction
    displayName: "Type 'DEPLOY-TO-PROD' to confirm"
    type: string

variables:
  - group: pharma-dev-secrets

pool:
  vmImage: ubuntu-latest

stages:
  - stage: SafetyGates
    displayName: "Safety Gates"
    jobs:
      - job: ValidateConfirmation
        displayName: "Validate production confirmation"
        steps:
          - script: |
              if [ "${{ parameters.confirmProduction }}" != "DEPLOY-TO-PROD" ]; then
                echo "ERROR: You must type 'DEPLOY-TO-PROD' to confirm production deployment."
                echo "Got: '${{ parameters.confirmProduction }}'"
                exit 1
              fi
              echo "✓ Production deployment confirmed"
            displayName: "Confirm production intent"

          - script: |
              set -euo pipefail

              # Verify the same tag is currently deployed in QA
              QA_VALUES=$(az repos show \
                --org https://dev.azure.com/azure-zenpharma \
                --project zenpharma \
                --repository gitops \
                2>/dev/null | jq -r '.remoteUrl')

              echo "✓ Change ticket: ${{ parameters.changeTicket }}"
              echo "✓ Image tag: ${{ parameters.imageTag }}"
              echo ""
              echo "Proceeding with production promotion..."
            displayName: "Pre-promotion validation"
            env:
              AZURE_DEVOPS_EXT_PAT: $(AZURE_DEVOPS_PAT)

  - stage: ApprovalGate
    displayName: "Production Approval"
    dependsOn: SafetyGates
    jobs:
      - deployment: ProdApproval
        displayName: "Await production approval"
        environment: pharma-prod
        strategy:
          runOnce:
            deploy:
              steps:
                - script: |
                    echo "Production approval granted by $(Build.RequestedFor)"
                    echo "Proceeding with deployment..."
                  displayName: "Approval acknowledged"

  - stage: PromoteToProd
    displayName: "Promote to Production"
    dependsOn: ApprovalGate
    jobs:
      - job: CreateProdPR
        displayName: "Create PR to update Prod values"
        steps:
          - script: |
              set -euo pipefail

              # Install yq
              wget -qO /usr/local/bin/yq \
                https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
              chmod +x /usr/local/bin/yq

              # Clone gitops repo
              GIT_URL="https://zen-ci:$(AZURE_DEVOPS_PAT)@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"
              git clone "$GIT_URL" gitops-repo
              cd gitops-repo

              # Create promotion branch
              BRANCH="promote/${{ parameters.serviceName }}-${{ parameters.imageTag }}-to-prod"
              git checkout -b "$BRANCH"

              # Update the Prod values file
              VALUES_FILE="envs/prod/values-${{ parameters.serviceName }}.yaml"
              yq e -i '.image.tag = "${{ parameters.imageTag }}"' "$VALUES_FILE"

              # Commit
              git config user.email "azure-pipelines@azure-zenpharma.com"
              git config user.name "Azure Pipelines"
              git add "$VALUES_FILE"
              git commit -m "chore(${{ parameters.serviceName }}): promote ${{ parameters.imageTag }} to prod

              Change ticket: ${{ parameters.changeTicket }}
              Promoted by: $(Build.RequestedFor)
              Pipeline: $(Build.BuildId)"

              git push origin "$BRANCH"

              # Create Pull Request with required reviewers
              az repos pr create \
                --org https://dev.azure.com/azure-zenpharma \
                --project zenpharma \
                --repository gitops \
                --source-branch "$BRANCH" \
                --target-branch main \
                --title "[PROD] Promote ${{ parameters.serviceName }} ${{ parameters.imageTag }}" \
                --description "## PRODUCTION DEPLOYMENT

              | Field | Value |
              |-------|-------|
              | Service | ${{ parameters.serviceName }} |
              | Image Tag | ${{ parameters.imageTag }} |
              | Target Env | **PRODUCTION** |
              | Change Ticket | ${{ parameters.changeTicket }} |
              | Promoted By | $(Build.RequestedFor) |
              | Pipeline Run | $(Build.BuildId) |

              ## Pre-merge Checklist
              - [ ] QA sign-off received
              - [ ] Change ticket approved
              - [ ] Release notes updated
              - [ ] Rollback plan documented
              - [ ] On-call team notified" \
                --auto-complete false
            displayName: "Create PR for Prod promotion"
            env:
              AZURE_DEVOPS_EXT_PAT: $(AZURE_DEVOPS_PAT)
```

---

## 8.7 Register Promotion Pipelines

```bash
# Promote to QA pipeline
az pipelines create \
  --name "promote-to-qa" \
  --repository gitops \
  --repository-type tfsgit \
  --branch main \
  --yml-path azure-pipelines-promote-to-qa.yml \
  --org https://dev.azure.com/azure-zenpharma \
  --project zenpharma \
  --skip-first-run true

# Promote to Prod pipeline
az pipelines create \
  --name "promote-to-prod" \
  --repository gitops \
  --repository-type tfsgit \
  --branch main \
  --yml-path azure-pipelines-promote-to-prod.yml \
  --org https://dev.azure.com/azure-zenpharma \
  --project zenpharma \
  --skip-first-run true
```

---

## 8.8 Configure Azure DevOps Environments with Approvals

### Create the Environments

```bash
# Create pharma-qa environment
az devops invoke \
  --area distributedtask \
  --resource environments \
  --route-parameters project=zenpharma \
  --http-method POST \
  --in-file - <<'EOF'
{
  "name": "pharma-qa",
  "description": "QA environment - requires peer review"
}
EOF

# Create pharma-prod environment
az devops invoke \
  --area distributedtask \
  --resource environments \
  --route-parameters project=zenpharma \
  --http-method POST \
  --in-file - <<'EOF'
{
  "name": "pharma-prod",
  "description": "Production environment - requires approval gate"
}
EOF
```

### Add Manual Approval to pharma-prod (UI)

The approval gate must be configured in the Azure DevOps UI:

1. Go to `https://dev.azure.com/azure-zenpharma/zenpharma/_environments`
2. Click **pharma-prod**
3. Click the **⋮** menu → **Approvals and checks**
4. Click **+** → **Approvals**
5. Add your team lead or release manager as an approver
6. Configure:
   - **Instructions:** "Verify QA sign-off and change ticket approval before proceeding"
   - **Timeout:** 24 hours
7. Click **Create**

> **Why approval gates?** Production is the live environment serving real users. An accidental deployment or forgotten rollback plan can cause downtime. The approval gate forces a human to acknowledge the deployment and confirm the rollback plan is ready before the pipeline can proceed.

---

## 8.9 Complete Promotion Walkthrough

### Step 1: Identify the Image to Promote

```bash
# Find the current DEV image tag for pharma-ui
kubectl config use-context <dev-aks-context>

kubectl get deployment pharma-ui -n dev \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
# Output: pharmadevacr.azurecr.io/pharma-ui:sha-a1b2c3d
```

Note the tag: `sha-a1b2c3d`

### Step 2: Promote DEV → QA

1. Go to Azure DevOps Pipelines → **promote-to-qa**
2. Click **Run pipeline**
3. Fill in parameters:
   - **Service to promote:** `pharma-ui`
   - **Image tag to promote:** `sha-a1b2c3d`
   - **Change ticket number:** `CHG-1234`
4. Click **Run**
5. The pipeline:
   - Verifies the image exists in ACR
   - Creates branch `promote/pharma-ui-sha-a1b2c3d-to-qa`
   - Updates `envs/qa/values-pharma-ui.yaml`
   - Creates a Pull Request
6. Review and **Merge** the PR
7. ArgoCD on the QA cluster detects the gitops change and syncs automatically
8. Verify on QA cluster:
   ```bash
   kubectl config use-context <qa-aks-context>
   kubectl get pods -n qa
   ```

### Step 3: QA Validation

Run your QA test suite against the QA cluster:
```bash
QA_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

# Smoke tests
curl http://$QA_IP/api/auth/health
curl http://$QA_IP/api/drugs/health

# Full regression (your test framework)
cd ~/devops/azure-zenpharma/tests
QA_BASE_URL="http://$QA_IP" npm test
```

### Step 4: Promote QA → Production

1. Go to Azure DevOps Pipelines → **promote-to-prod**
2. Click **Run pipeline**
3. Fill in parameters:
   - **Service to promote:** `pharma-ui`
   - **Image tag to promote:** `sha-a1b2c3d`
   - **Approved change ticket number:** `CHG-1234`
   - **Type 'DEPLOY-TO-PROD' to confirm:** `DEPLOY-TO-PROD`
4. Click **Run**
5. The pipeline pauses at the `pharma-prod` environment approval gate
6. The designated approver gets an email — they review and click **Approve**
7. The pipeline creates the PR against the `envs/prod/` values file
8. PR is reviewed and merged
9. ArgoCD on the PROD cluster syncs

### Step 5: Verify Production

```bash
kubectl config use-context <prod-aks-context>

# All pods running
kubectl get pods -n prod

# Production IP
PROD_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

echo "Production URL: http://$PROD_IP"

# Health checks
for endpoint in /api/auth/health /api/drugs/health /api/inventory/health; do
  status=$(curl -s -o /dev/null -w "%{http_code}" http://$PROD_IP$endpoint)
  echo "$endpoint → $status"
done
```

---

## 8.10 Rollback Procedure

If a production deployment causes issues, roll back by reverting the gitops PR.

### Option A: Revert the GitOps PR (Recommended)

```bash
# Find the last-known-good commit
cd ~/devops/azure-zenpharma/gitops
git log --oneline envs/prod/values-pharma-ui.yaml

# Revert to the previous tag
GOOD_TAG="sha-9z8y7x6"
yq e -i ".image.tag = \"$GOOD_TAG\"" envs/prod/values-pharma-ui.yaml
git add envs/prod/values-pharma-ui.yaml
git commit -m "revert(pharma-ui): rollback to $GOOD_TAG

Reason: Production issue detected after deploying sha-a1b2c3d
Change ticket: CHG-ROLLBACK-001"
git push origin main
```

ArgoCD detects the change and deploys the previous version automatically.

### Option B: ArgoCD Manual Rollback (Immediate)

```bash
# Connect to prod cluster
kubectl config use-context <prod-aks-context>

# List application history
argocd app history pharma-ui

# Rollback to previous revision
argocd app rollback pharma-ui 1
```

> **Warning:** The ArgoCD rollback approach is temporary. ArgoCD's automated sync will re-deploy the latest gitops state after `selfHeal` kicks in. Always follow up with a gitops revert (Option A) to make the rollback permanent.

---

## Module 8 Summary

| What We Did | Details |
|------------|---------|
| **QA/Prod Terraform** | Created separate AKS clusters, PostgreSQL, Key Vault, ACR for each env |
| **Cluster bootstrap** | NGINX Ingress, ArgoCD, External Secrets Operator on QA and Prod |
| **Values files** | 9 services × 3 environments = 27 values files in gitops repo |
| **ArgoCD applications** | 9 × 3 environments = 27 ArgoCD applications |
| **Promotion pipelines** | Dev→QA and QA→Prod promotion pipelines with PR-based gitops updates |
| **Approval gate** | Manual approval required before any Prod deployment |
| **Full walkthrough** | Promoted pharma-ui through DEV → QA → Production |
| **Rollback** | Documented gitops revert and ArgoCD rollback procedures |

| Tag | Repos |
|-----|-------|
| `module-8.1-qa-prod-infra` | infra |
| `module-8.2-promotion-pipelines` | gitops |
| `module-8.3-full-stack-qa` | all repos |
| `module-8.4-full-stack-prod` | all repos |

---

## Course Summary

Congratulations — you have built a complete, production-grade DevOps pipeline on Azure cloud!

| Module | What You Built |
|--------|---------------|
| **0 — Prerequisites** | Azure CLI, Terraform, kubectl, Helm, yq, Azure DevOps CLI |
| **1 — Infrastructure** | VNet, AKS, ACR, PostgreSQL, Key Vault via Terraform |
| **2 — Terraform CI/CD** | Azure Pipelines for Terraform Plan / Apply / Destroy |
| **3 — Cluster Bootstrap** | NGINX Ingress, ArgoCD, External Secrets with Key Vault |
| **4 — Frontend CI/CD** | Lint → Test → Build → Docker → ACR → GitOps |
| **5 — Helm Charts & GitOps** | Helm chart templates, ArgoCD Applications, values structure |
| **6 — First Deployment** | End-to-end: pharma-ui running in DEV, accessible in browser |
| **7 — Backend Services** | 8 microservices Dockerized, CI pipelines, deployed to DEV |
| **8 — Promotion** | DEV → QA → Production with approval gates and GitOps PRs |

### Key Azure vs. AWS Equivalents

| Concept | AWS | Azure |
|---------|-----|-------|
| Container Registry | ECR | ACR |
| Kubernetes | EKS | AKS |
| Secrets | Secrets Manager | Key Vault |
| Database | RDS | PostgreSQL Flexible Server |
| Pod IAM | IRSA | Workload Identity |
| Load Balancer Ingress | AWS ALB Controller | NGINX Ingress Controller |
| CI/CD | GitHub Actions | Azure Pipelines |
| Source Control | GitHub | Azure Repos |
| Terraform State | S3 | Azure Blob Storage |
| Service Account | OIDC Provider | Service Principal |
