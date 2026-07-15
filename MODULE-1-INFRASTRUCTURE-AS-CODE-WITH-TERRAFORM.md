# Module 1 — Infrastructure as Code with Terraform

> Set up Azure credentials, configure Azure DevOps repositories, and provision the entire Azure infrastructure (VNet, AKS, PostgreSQL Flexible Server, ACR, Managed Identities, Key Vault) using Terraform.
> Estimated time: 2–3 hours.

---

## 1.1 Create and Configure Azure Credentials

We need a Service Principal with programmatic access so that both the Azure CLI and Terraform can interact with your Azure subscription.

### Step 1: Sign In to Azure

Open your terminal and run:

```bash
az login
```

This opens a browser window. Sign in with your Azure account. Once authenticated, the CLI will display your subscriptions.

**Expected output:**

```json
[
  {
    "cloudName": "AzureCloud",
    "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "isDefault": true,
    "name": "My Azure Subscription",
    "state": "Enabled",
    "tenantId": "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy",
    "user": {
      "name": "you@example.com",
      "type": "user"
    }
  }
]
```

Note down your **Subscription ID** (the `id` field) and **Tenant ID** — you will need them throughout this course.

### Step 2: Set the Active Subscription

If you have multiple subscriptions, set the one you want to use:

```bash
az account set --subscription "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

### Step 3: Create a Service Principal for Terraform

A Service Principal is Azure's equivalent of an AWS IAM user with programmatic access. We create one with the **Contributor** role scoped to our subscription:

```bash
az ad sp create-for-rbac \
  --name "terraform-admin" \
  --role Contributor \
  --scopes /subscriptions/<your-subscription-id>
```

**Expected output:**

```json
{
  "appId": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
  "displayName": "terraform-admin",
  "password": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  "tenant": "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"
}
```

> **IMPORTANT:** Copy all four values immediately — the `password` (client secret) is only shown once. If you lose it, you'll need to create a new credential.

> **Note:** In production, you would use least-privilege custom roles. For this course, **Contributor** at the subscription level simplifies setup. Contributor can create and manage all Azure resources but cannot manage role assignments (that requires **Owner** or **User Access Administrator**).

### Step 4: Grant Additional Permissions for IAM Operations

Terraform needs to create Managed Identities, role assignments, and Azure AD applications. The **Contributor** role alone is insufficient for these operations. We need to add **User Access Administrator** and **Application Administrator** permissions:

```bash
# User Access Administrator — allows Terraform to create role assignments
az role assignment create \
  --assignee "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa" \
  --role "User Access Administrator" \
  --scope /subscriptions/<your-subscription-id>
```

> **Why two roles?** **Contributor** lets Terraform create resources (VNets, AKS clusters, databases). **User Access Administrator** lets Terraform assign roles to Managed Identities (e.g., giving the ESO identity access to Key Vault). Without both, the `terraform apply` in step 1.8 would fail on role assignment resources.

### Step 5: Set Environment Variables for Terraform

Terraform reads these environment variables to authenticate with Azure. Add them to your shell profile (`~/.zshrc` or `~/.bashrc`) so they persist across terminal sessions:

```bash
export ARM_CLIENT_ID="aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"       # appId from Step 3
export ARM_CLIENT_SECRET="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"    # password from Step 3
export ARM_TENANT_ID="yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"       # tenant from Step 3
export ARM_SUBSCRIPTION_ID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" # your subscription ID
```

Then reload your shell:

```bash
source ~/.zshrc   # or source ~/.bashrc
```

### Step 6: Verify

```bash
az account show
```

**Expected output:**

```json
{
  "environmentName": "AzureCloud",
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "isDefault": true,
  "name": "My Azure Subscription",
  "state": "Enabled",
  "tenantId": "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy",
  "user": {
    "name": "you@example.com",
    "type": "user"
  }
}
```

Also verify the Service Principal can authenticate:

```bash
az login --service-principal \
  -u $ARM_CLIENT_ID \
  -p $ARM_CLIENT_SECRET \
  --tenant $ARM_TENANT_ID
```

**Expected output:**

```json
[
  {
    "cloudName": "AzureCloud",
    "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "isDefault": true,
    "name": "My Azure Subscription",
    "tenantId": "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"
  }
]
```

> **No tag needed** — this step has no code changes.

---

## 1.2 Azure DevOps Organization and Repositories

The developers have already committed the source code for all microservices. In this Azure edition, we use **Azure DevOps** instead of GitHub for source control and CI/CD.

### Step 1: Create an Azure DevOps Organization

1. Go to https://dev.azure.com/
2. Sign in with your Microsoft account (the same one you use for Azure)
3. Click **New organization**
4. Enter organization name: `azure-zenpharma` (or your preferred name — org names must be unique within Azure DevOps)
5. Select your preferred region (e.g., **East US**)
6. Complete the CAPTCHA and click **Continue**

Your organization URL will be: `https://dev.azure.com/azure-zenpharma`

### Step 2: Create a Project

1. In your new organization, click **New Project**
2. Project name: `zenpharma`
3. Description: `ZenPharma DevOps Course — Azure Edition`
4. Visibility: **Private**
5. Version control: **Git**
6. Work item process: **Basic** (or Agile — doesn't matter for this course)
7. Click **Create**

### Step 3: Create the Repositories

Azure DevOps creates a default `zenpharma` repo with the project. We need 4 repos: `infra`, `frontend`, `backend`, `gitops`. We'll delete the default repo and create our own.

**Using Azure DevOps CLI:**

```bash
# Install the Azure DevOps CLI extension (if not already installed)
az extension add --name azure-devops

# Set the default organization and project
az devops configure --defaults organization=https://dev.azure.com/azure-zenpharma project=zenpharma

# Create the 4 repositories
az repos create --name infra
az repos create --name frontend
az repos create --name backend
az repos create --name gitops
```

**Or via the Azure DevOps Web UI:**

1. Go to your project → **Repos** → **Files**
2. Click the repo dropdown at the top → **Manage repositories**
3. Click **Create** for each: `infra`, `frontend`, `backend`, `gitops`
4. Optionally delete the default `zenpharma` repo (it's empty and unused)

### Step 4: Import Application Source Code

The frontend and backend source code is the same as the AWS version. Import it from the existing repositories:

**Option A: Import from GitHub (Recommended)**

1. Go to **Repos** → select the `frontend` repo
2. Click **Import** (on the empty repo page)
3. Source type: **Git**
4. Clone URL: `https://github.com/zenpharma/frontend.git`
5. Click **Import**
6. Repeat for `backend`: import from `https://github.com/zenpharma/backend.git`

**Option B: Push from Local**

If you already have the code locally from the AWS course:

```bash
cd ~/devops/zenpharma/frontend
git remote add azure git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/frontend
git push azure main

cd ~/devops/zenpharma/backend
git remote add azure git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/backend
git push azure main
```

### Step 5: Clone All Repositories

```bash
mkdir -p ~/devops/azure-zenpharma
cd ~/devops/azure-zenpharma

# Clone all 4 repos (using SSH — configure SSH in step 1.3 first)
git clone git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/infra
git clone git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/frontend
git clone git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/backend
git clone git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/gitops
```

> **Note:** If SSH is not yet configured (next step), use HTTPS temporarily:
> ```bash
> git clone https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/infra
> ```

Your directory should now look like:

```
~/devops/azure-zenpharma/
├── infra/          ← empty (we add Terraform code starting in step 1.5)
├── frontend/       ← contains React app source code (imported)
├── backend/        ← contains 8 microservice directories (imported)
└── gitops/         ← empty (we build this in Module 5)
```

> **Important:** At this stage, the frontend and backend repos contain **only source code** — no Dockerfiles, no `azure-pipelines.yml`. We add those in later modules.

> **Tag `infra` and `gitops` repos: `module-1.2-initial-code`**
> ```bash
> cd ~/devops/azure-zenpharma/infra
> git tag -a module-1.2-initial-code -m "Module 1.2: Initial repo structure"
> git push origin module-1.2-initial-code
>
> cd ~/devops/azure-zenpharma/gitops
> git tag -a module-1.2-initial-code -m "Module 1.2: Initial repo structure"
> git push origin module-1.2-initial-code
> ```

---

## 1.3 Configure Passwordless Git Authentication (SSH)

To manage these repositories (push, pull, clone), we need to add our SSH public key to our Azure DevOps account. This lets Git authenticate without prompting for a username and password every time.

### Step 1: Check for Existing SSH Keys

```bash
ls -la ~/.ssh/
```

If you see files like `id_ed25519` and `id_ed25519.pub`, you already have an SSH key — skip to Step 3.

### Step 2: Generate a New SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

When prompted:
- **File location:** Press Enter to accept the default (`~/.ssh/id_ed25519`)
- **Passphrase:** Press Enter for no passphrase (simplest option for this course)

This creates two files:
- `~/.ssh/id_ed25519` — your **private key** (never share this)
- `~/.ssh/id_ed25519.pub` — your **public key** (this is what we give to Azure DevOps)

### Step 3: Copy the Public Key

**macOS:**
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

**Linux:**
```bash
cat ~/.ssh/id_ed25519.pub
# Select and copy the entire output
```

**Windows (PowerShell):**
```powershell
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard
```

### Step 4: Add the Public Key to Azure DevOps

1. Go to https://dev.azure.com/azure-zenpharma
2. Click your **profile icon** (top right) → **Security**
3. In the left sidebar, click **SSH public keys**
4. Click **New Key**
5. Description: `My MacBook` (or any descriptive name for your machine)
6. Paste the public key into the **Key Data** field
7. Click **Save**

> **How does this work?** When you `git push`, Git sends your private key's signature to Azure DevOps. Azure DevOps checks it against the public key you just added. If they match, you're authenticated — no password needed.

### Step 5: Test the Connection

```bash
ssh -T git@ssh.dev.azure.com
```

**Expected output:**

```
remote: Shell access is not supported.
shell request failed on channel 0
```

> **This is the expected success message for Azure DevOps.** Unlike GitHub (which says "Hi username!"), Azure DevOps returns a "shell access not supported" message. As long as you don't see "Permission denied (publickey)", your SSH key is working correctly.

### Step 6: Update Repository Remotes to SSH (If Needed)

If you cloned repos with HTTPS earlier, update them to use SSH:

```bash
cd ~/devops/azure-zenpharma/infra
git remote set-url origin git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/infra

cd ~/devops/azure-zenpharma/frontend
git remote set-url origin git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/frontend

cd ~/devops/azure-zenpharma/backend
git remote set-url origin git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/backend

cd ~/devops/azure-zenpharma/gitops
git remote set-url origin git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/gitops
```

**Verify each remote:**

```bash
cd ~/devops/azure-zenpharma/infra
git remote -v
# Expected:
# origin  git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/infra (fetch)
# origin  git@ssh.dev.azure.com:v3/azure-zenpharma/zenpharma/infra (push)
```

> **No tag needed** — this step has no code changes.

---

## 1.4 Create Azure Storage Account for Terraform State

Terraform stores the state of your infrastructure in a **state file**. By default, this is stored locally on your machine. For team collaboration and CI/CD, we store it in Azure Blob Storage.

### Step 1: Create a Resource Group

A resource group is a logical container for related Azure resources. We create a dedicated one for the Terraform state storage:

```bash
az group create \
  --name zen-pharma-terraform-rg \
  --location eastus
```

**Expected output:**

```json
{
  "id": "/subscriptions/.../resourceGroups/zen-pharma-terraform-rg",
  "location": "eastus",
  "name": "zen-pharma-terraform-rg",
  "properties": {
    "provisioningState": "Succeeded"
  }
}
```

### Step 2: Create a Storage Account

Replace `<unique>` with a unique suffix (storage account names must be globally unique, lowercase, 3-24 characters, no hyphens):

```bash
az storage account create \
  --name zenpharmatfstate<unique> \
  --resource-group zen-pharma-terraform-rg \
  --location eastus \
  --sku Standard_LRS \
  --encryption-services blob \
  --min-tls-version TLS1_2 \
  --allow-blob-public-access false
```

> **Note:** Use `Standard_LRS` (Locally Redundant Storage) for the state file. This is the cheapest option and sufficient for a state file. For production critical state, consider `Standard_GRS` (Geo-Redundant Storage) for cross-region replication.

**Expected output (abridged):**

```json
{
  "name": "zenpharmatfstate<unique>",
  "provisioningState": "Succeeded",
  "primaryEndpoints": {
    "blob": "https://zenpharmatfstate<unique>.blob.core.windows.net/"
  }
}
```

### Step 3: Create a Blob Container

```bash
az storage container create \
  --name tfstate \
  --account-name zenpharmatfstate<unique>
```

**Expected output:**

```json
{
  "created": true
}
```

### Step 4: Enable Blob Versioning

Versioning protects you from accidental state file corruption — you can always roll back to a previous version.

```bash
az storage account blob-service-properties update \
  --account-name zenpharmatfstate<unique> \
  --resource-group zen-pharma-terraform-rg \
  --enable-versioning true
```

### Step 5: Verify

```bash
# Check the storage account exists
az storage account show \
  --name zenpharmatfstate<unique> \
  --resource-group zen-pharma-terraform-rg \
  --query '{name:name, provisioningState:provisioningState, location:location}'
```

**Expected output:**

```json
{
  "name": "zenpharmatfstate<unique>",
  "provisioningState": "Succeeded",
  "location": "eastus"
}
```

```bash
# Check the container exists
az storage container list \
  --account-name zenpharmatfstate<unique> \
  --query '[].name'
```

**Expected output:**

```json
[
  "tfstate"
]
```

```bash
# Check versioning is enabled
az storage account blob-service-properties show \
  --account-name zenpharmatfstate<unique> \
  --resource-group zen-pharma-terraform-rg \
  --query 'isVersioningEnabled'
```

**Expected output:**

```
true
```

### Step 6: Verify in Azure Portal (GUI)

1. Go to https://portal.azure.com/
2. Navigate to **Resource groups** → `zen-pharma-terraform-rg`
3. Click on the storage account `zenpharmatfstate<unique>`
4. In the left sidebar, click **Containers** — you should see `tfstate`
5. Click **Data protection** → **Blob versioning** should say **Enabled**
6. Click **Configuration** → **Allow Blob anonymous access** should say **Disabled**

> **Why Azure Blob Storage for state?**
> - **Team collaboration:** Multiple people can work on the same infrastructure
> - **State locking:** Azure Blob Storage uses blob leases to prevent two people from running Terraform at the same time
> - **Versioning:** Roll back if the state gets corrupted
> - **Encryption:** Blob Storage encrypts all data at rest with AES-256 by default
> - **No public access:** Anonymous blob access is disabled — only authenticated requests are accepted

> **Azure vs AWS state comparison:**
> | Feature | AWS (S3) | Azure (Blob Storage) |
> |---------|---------|---------------------|
> | State file storage | S3 Bucket | Storage Account + Container |
> | Locking mechanism | S3 native lockfile (`.tflock`) | Blob lease locking |
> | Encryption | SSE-S3 (AES-256) | Azure Storage encryption (AES-256, on by default) |
> | Versioning | S3 Versioning | Blob Versioning |

> **No tag needed** — this is an Azure resource, no code change yet.

---

## 1.5 Add VNet Terraform Module

Now we start writing Terraform code. We'll create the folder structure and add the VNet module first. A VNet (Virtual Network) is Azure's equivalent of an AWS VPC.

### Step 1: Create the Folder Structure

```bash
cd ~/devops/azure-zenpharma/infra

# Create module directories
mkdir -p modules/vnet

# Create environment directories
mkdir -p envs/dev
mkdir -p envs/qa
mkdir -p envs/prod
```

Your directory should now look like:

```
infra/
├── .gitignore
├── README.md
├── envs/
│   ├── dev/        ← we'll add files here
│   ├── qa/         ← empty for now
│   └── prod/       ← empty for now
└── modules/
    └── vnet/       ← we'll add files here
```

### Step 2: Create the .gitignore

Make sure your `.gitignore` prevents committing state files, lock files, and sensitive data. Open `~/devops/azure-zenpharma/infra/.gitignore` in VS Code and replace its contents:

```bash
code ~/devops/azure-zenpharma/infra/.gitignore
```

```gitignore
# Terraform state — NEVER commit state files
**/*.tfstate
**/*.tfstate.*
**/.terraform/
**/.terraform.lock.hcl

# Terraform plan output
*.tfplan
*.tfplan.json

# Sensitive variable files
*.tfvars
*.tfvars.json
!example.tfvars

# Crash logs
crash.log
crash.*.log

# Override files (local developer overrides)
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Terraform CLI config
.terraformrc
terraform.rc

# OS files
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
```

### Step 3: Create the VNet Module

**File: `modules/vnet/variables.tf`**

```bash
code ~/devops/azure-zenpharma/infra/modules/vnet/variables.tf
```

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "vnet_cidr" {
  description = "CIDR block for the Virtual Network"
  type        = string
  default     = "10.0.0.0/16"
}

variable "aks_subnet_cidr" {
  description = "CIDR block for the AKS subnet"
  type        = string
}

variable "db_subnet_cidr" {
  description = "CIDR block for the database subnet (PostgreSQL)"
  type        = string
}

variable "public_subnet_cidr" {
  description = "CIDR block for the public subnet (load balancers, bastion)"
  type        = string
}
```

> **What are CIDR blocks?**
> A CIDR block like `10.0.0.0/16` defines a range of IP addresses. The `/16` means the first 16 bits are fixed, giving us 65,536 addresses. We split this range into smaller subnets:
> - **AKS subnet** (`10.0.1.0/24`) — for Kubernetes nodes (256 addresses)
> - **Database subnet** (`10.0.2.0/24`) — for PostgreSQL Flexible Server (requires delegated subnet)
> - **Public subnet** (`10.0.3.0/24`) — for resources needing internet access (load balancers)

> **Azure vs AWS subnetting:**
> In AWS, you typically create 2 subnets per type (one per AZ) for high availability. In Azure, a single subnet can span all availability zones within a region. AKS handles zone distribution automatically via its node pool configuration. This means we need fewer subnets.

**File: `modules/vnet/main.tf`**

```bash
code ~/devops/azure-zenpharma/infra/modules/vnet/main.tf
```

```hcl
# ─── Resource Group ───────────────────────────────────────────────────────────
# All resources for this environment live in one resource group

resource "azurerm_resource_group" "main" {
  name     = "${var.project}-${var.env}-rg"
  location = var.location

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

# ─── Virtual Network ─────────────────────────────────────────────────────────
# Azure equivalent of an AWS VPC

resource "azurerm_virtual_network" "main" {
  name                = "${var.project}-${var.env}-vnet"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  address_space       = [var.vnet_cidr]

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

# ─── AKS Subnet ──────────────────────────────────────────────────────────────
# Kubernetes nodes and pods run in this subnet

resource "azurerm_subnet" "aks" {
  name                 = "${var.project}-${var.env}-aks-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.aks_subnet_cidr]
}

# ─── Database Subnet ─────────────────────────────────────────────────────────
# PostgreSQL Flexible Server requires a delegated subnet — no other resources
# can be deployed in this subnet

resource "azurerm_subnet" "db" {
  name                 = "${var.project}-${var.env}-db-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.db_subnet_cidr]

  delegation {
    name = "postgresql-delegation"

    service_delegation {
      name = "Microsoft.DBforPostgreSQL/flexibleServers"
      actions = [
        "Microsoft.Network/virtualNetworks/subnets/join/action",
      ]
    }
  }
}

# ─── Public Subnet ───────────────────────────────────────────────────────────
# For load balancers, bastion hosts, or other public-facing resources

resource "azurerm_subnet" "public" {
  name                 = "${var.project}-${var.env}-public-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.public_subnet_cidr]
}

# ─── Network Security Groups ─────────────────────────────────────────────────
# NSGs are Azure's equivalent of AWS Security Groups — stateful firewalls

resource "azurerm_network_security_group" "aks" {
  name                = "${var.project}-${var.env}-aks-nsg"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  # Allow all outbound traffic (AKS needs to pull images, connect to API server, etc.)
  security_rule {
    name                       = "AllowAllOutbound"
    priority                   = 100
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

resource "azurerm_subnet_network_security_group_association" "aks" {
  subnet_id                 = azurerm_subnet.aks.id
  network_security_group_id = azurerm_network_security_group.aks.id
}

resource "azurerm_network_security_group" "db" {
  name                = "${var.project}-${var.env}-db-nsg"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  # Allow PostgreSQL traffic from AKS subnet only
  security_rule {
    name                       = "AllowPostgresFromAKS"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "5432"
    source_address_prefix      = var.aks_subnet_cidr
    destination_address_prefix = "*"
  }

  # Deny all other inbound traffic
  security_rule {
    name                       = "DenyAllInbound"
    priority                   = 200
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

resource "azurerm_subnet_network_security_group_association" "db" {
  subnet_id                 = azurerm_subnet.db.id
  network_security_group_id = azurerm_network_security_group.db.id
}
```

> **Key decisions explained:**
> - **Resource Group** — Every Azure resource must belong to a resource group. We create one per environment (`pharma-dev-rg`, `pharma-qa-rg`, etc.) to keep things organized and enable easy cleanup.
> - **Subnet Delegation** — PostgreSQL Flexible Server requires a **delegated subnet**. This means Azure reserves the subnet exclusively for PostgreSQL — no other resources can be placed there. This is why we need a separate `db-subnet`.
> - **NSGs (Network Security Groups)** — Azure's stateful firewall rules. We restrict the database subnet to only accept PostgreSQL traffic (port 5432) from the AKS subnet. All other inbound traffic is denied.
> - **Single subnet per purpose** — Unlike AWS where you need 2 subnets (one per AZ) for high availability, Azure subnets span all availability zones in a region. AKS handles zone distribution automatically.

**File: `modules/vnet/outputs.tf`**

```bash
code ~/devops/azure-zenpharma/infra/modules/vnet/outputs.tf
```

```hcl
output "resource_group_name" {
  description = "Name of the resource group"
  value       = azurerm_resource_group.main.name
}

output "resource_group_id" {
  description = "ID of the resource group"
  value       = azurerm_resource_group.main.id
}

output "vnet_id" {
  description = "ID of the Virtual Network"
  value       = azurerm_virtual_network.main.id
}

output "vnet_name" {
  description = "Name of the Virtual Network"
  value       = azurerm_virtual_network.main.name
}

output "aks_subnet_id" {
  description = "ID of the AKS subnet"
  value       = azurerm_subnet.aks.id
}

output "db_subnet_id" {
  description = "ID of the database subnet"
  value       = azurerm_subnet.db.id
}

output "public_subnet_id" {
  description = "ID of the public subnet"
  value       = azurerm_subnet.public.id
}

output "location" {
  description = "Azure region where resources are deployed"
  value       = azurerm_resource_group.main.location
}
```

### Step 4: Create the Dev Environment Configuration

**File: `envs/dev/backend.tf`** — Tells Terraform where to store state

```bash
code ~/devops/azure-zenpharma/infra/envs/dev/backend.tf
```

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "zen-pharma-terraform-rg"
    storage_account_name = "zenpharmatfstate<unique>"  # Replace with your storage account name
    container_name       = "tfstate"
    key                  = "envs/dev/terraform.tfstate"
  }
}
```

> **How does state locking work with Azure?**
> Azure Blob Storage uses **blob leases** for locking. When `terraform apply` starts, it acquires a lease on the state blob. If someone else tries to run `terraform apply` at the same time, they get an error saying the blob is already leased. The lease is automatically released when the operation completes. Unlike AWS S3 (which uses a `.tflock` file), Azure uses the built-in blob lease mechanism — no additional configuration needed.

**File: `envs/dev/providers.tf`** — Configures the AzureRM provider

```bash
code ~/devops/azure-zenpharma/infra/envs/dev/providers.tf
```

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}

  subscription_id = var.subscription_id
}
```

> **Why the empty `features {}` block?** The AzureRM provider requires a `features {}` block even if you don't configure any feature flags. This is a design choice by HashiCorp to make feature toggles explicit. Common feature flags include `key_vault { purge_soft_delete_on_destroy = true }` (we'll add this later) and `resource_group { prevent_deletion_if_contains_resources = false }`.

**File: `envs/dev/variables.tf`**

```bash
code ~/devops/azure-zenpharma/infra/envs/dev/variables.tf
```

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}
```

**File: `envs/dev/outputs.tf`** — Empty for now

```bash
code ~/devops/azure-zenpharma/infra/envs/dev/outputs.tf
```

```hcl
# Outputs will be added as we add more modules
```

**File: `envs/dev/main.tf`** — Calls the VNet module with dev-specific values

```bash
code ~/devops/azure-zenpharma/infra/envs/dev/main.tf
```

```hcl
locals {
  project  = "pharma"
  env      = "dev"
  location = "eastus"
}

module "vnet" {
  source = "../../modules/vnet"

  project            = local.project
  env                = local.env
  location           = local.location
  vnet_cidr          = "10.0.0.0/16"
  aks_subnet_cidr    = "10.0.1.0/24"
  db_subnet_cidr     = "10.0.2.0/24"
  public_subnet_cidr = "10.0.3.0/24"
}
```

> **Why `locals` instead of `variables`?**
> These values (project name, env name, location) are fixed per environment and should never be overridden from the outside. `locals` makes them constants. `variables` are for values that change between runs (like database passwords) or that differ per deployment (like subscription IDs).

### Step 5: Verify Your File Structure

```bash
find ~/devops/azure-zenpharma/infra -type f -name "*.tf" | sort
```

**Expected output:**

```
envs/dev/backend.tf
envs/dev/main.tf
envs/dev/outputs.tf
envs/dev/providers.tf
envs/dev/variables.tf
modules/vnet/main.tf
modules/vnet/outputs.tf
modules/vnet/variables.tf
```

### Step 6: Commit and Push

```bash
cd ~/devops/azure-zenpharma/infra
git add .
git commit -m "feat: add VNet terraform module and dev environment config"
git push origin main
```

> **Tag `infra` repo: `module-1.5-vnet-module`**
> ```bash
> git tag -a module-1.5-vnet-module -m "Module 1.5: VNet Terraform module with dev environment"
> git push origin module-1.5-vnet-module
> ```

---

## 1.6 Run Terraform Plan and Apply — VNet

### Step 1: Initialize Terraform

```bash
cd ~/devops/azure-zenpharma/infra/envs/dev
terraform init
```

**What `terraform init` does:**
- Downloads the AzureRM provider plugin
- Configures the Azure Blob Storage backend for state storage
- Creates a `.terraform/` directory (ignored by `.gitignore`)

**Expected output (last few lines):**

```
Terraform has been successfully initialized!
```

### Step 2: Create the tfvars File

We need to pass the subscription ID. Create a `terraform.tfvars` file:

```bash
cat > ~/devops/azure-zenpharma/infra/envs/dev/terraform.tfvars << 'EOF'
subscription_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
EOF
```

> **IMPORTANT:** This file is already in `.gitignore` (`*.tfvars`) so it won't be committed. Replace the subscription ID with your actual value.

### Step 3: Validate the Configuration

```bash
terraform validate
```

**Expected output:**

```
Success! The configuration is valid.
```

### Step 4: Run Terraform Plan

```bash
terraform plan
```

This shows you what Terraform **will** create without actually creating anything. Review the output carefully.

**Expected output (summary):**

```
Plan: 9 to add, 0 to change, 0 to destroy.
```

> **What are the 9 resources?**
> 1. Resource Group (`pharma-dev-rg`)
> 2. Virtual Network (`pharma-dev-vnet`)
> 3. AKS Subnet (`pharma-dev-aks-subnet`)
> 4. Database Subnet (`pharma-dev-db-subnet`)
> 5. Public Subnet (`pharma-dev-public-subnet`)
> 6. AKS NSG (`pharma-dev-aks-nsg`)
> 7. Database NSG (`pharma-dev-db-nsg`)
> 8. AKS subnet-to-NSG association
> 9. Database subnet-to-NSG association

### Step 5: Run Terraform Apply

```bash
terraform apply
```

Terraform will show the plan again and ask for confirmation:

```
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes
```

Type `yes` and press Enter.

**This will take 1-2 minutes.**

**Expected output (last few lines):**

```
Apply complete! Resources: 9 added, 0 changed, 0 destroyed.
```

### Step 6: Verify in Azure Portal

1. Go to https://portal.azure.com/
2. Navigate to **Resource groups** → you should see `pharma-dev-rg`
3. Click on `pharma-dev-rg` — you should see these resources:
   - `pharma-dev-vnet` (Virtual network)
   - `pharma-dev-aks-nsg` (Network security group)
   - `pharma-dev-db-nsg` (Network security group)
4. Click on `pharma-dev-vnet` → **Subnets** — you should see:
   - `pharma-dev-aks-subnet` (10.0.1.0/24)
   - `pharma-dev-db-subnet` (10.0.2.0/24) — with PostgreSQL delegation
   - `pharma-dev-public-subnet` (10.0.3.0/24)

### Step 7: Inspect the State File in Azure Storage

1. Go to https://portal.azure.com/
2. Navigate to **Resource groups** → `zen-pharma-terraform-rg`
3. Click on the storage account `zenpharmatfstate<unique>`
4. Click **Containers** → `tfstate`
5. Navigate to `envs/dev/`
6. You should see `terraform.tfstate` — this is your state file
7. Click on it → **Versions** tab — you should see at least one version

---

## 1.7 Add IAM Terraform Module

The IAM module creates Managed Identities and role assignments that allow Kubernetes workloads to access Azure services without storing any static credentials. This pattern is called **Azure Workload Identity**.

### Understanding Azure Workload Identity

> **Problem:** Pods running in AKS need to access Azure services (Key Vault, ACR, etc.). We could put client secrets inside the pods, but that's insecure and hard to manage.
>
> **Solution: Azure Workload Identity**
> 1. AKS creates an **OIDC issuer** (a trusted identity source) — similar to EKS OIDC
> 2. We create **User-Assigned Managed Identities** and bind them to Kubernetes service accounts via **Federated Identity Credentials**
> 3. When a pod starts with that service account, Azure Workload Identity automatically gives it a token for the linked Managed Identity
> 4. No static credentials needed — tokens are short-lived and rotate automatically
>
> **AWS vs Azure terminology:**
> | AWS | Azure |
> |-----|-------|
> | IRSA (IAM Roles for Service Accounts) | Azure Workload Identity |
> | IAM Role | User-Assigned Managed Identity |
> | OIDC Provider (per EKS cluster) | OIDC Issuer (per AKS cluster) |
> | Trust Policy (Condition on OIDC sub) | Federated Identity Credential |
> | IAM Policy | Azure Role Assignment |

### Step 1: Create the IAM Module Directory

```bash
cd ~/devops/azure-zenpharma/infra
mkdir -p modules/iam
```

### Step 2: Create the IAM Module Variables

**File: `modules/iam/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
}

variable "aks_oidc_issuer_url" {
  description = "OIDC issuer URL of the AKS cluster"
  type        = string
}

variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}
```

### Step 3: Create the IAM Module — Managed Identities and Federated Credentials

**File: `modules/iam/main.tf`**

This file creates Managed Identities for Kubernetes workloads and a Service Principal for Azure Pipelines CI/CD:

```hcl
# ─── External Secrets Operator (ESO) Managed Identity ─────────────────────────
# Allows ESO to read secrets from Azure Key Vault using Workload Identity

resource "azurerm_user_assigned_identity" "eso" {
  name                = "${var.project}-${var.env}-eso-identity"
  location            = var.location
  resource_group_name = var.resource_group_name

  tags = {
    Project   = var.project
    Env       = var.env
    Component = "external-secrets-operator"
    ManagedBy = "terraform"
  }
}

# Federated credential — links the ESO Kubernetes service account to this Managed Identity
# When a pod with the service account "external-secrets" in namespace "external-secrets"
# requests a token, Azure will issue one for this Managed Identity
resource "azurerm_federated_identity_credential" "eso" {
  name                = "${var.project}-${var.env}-eso-federated-cred"
  resource_group_name = var.resource_group_name
  parent_id           = azurerm_user_assigned_identity.eso.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = var.aks_oidc_issuer_url
  subject             = "system:serviceaccount:external-secrets:external-secrets"
}

# ─── ArgoCD Managed Identity ─────────────────────────────────────────────────
# ArgoCD application controller identity — for future use (e.g., accessing ACR)

resource "azurerm_user_assigned_identity" "argocd" {
  name                = "${var.project}-${var.env}-argocd-identity"
  location            = var.location
  resource_group_name = var.resource_group_name

  tags = {
    Project   = var.project
    Env       = var.env
    Component = "argocd"
    ManagedBy = "terraform"
  }
}

resource "azurerm_federated_identity_credential" "argocd" {
  name                = "${var.project}-${var.env}-argocd-federated-cred"
  resource_group_name = var.resource_group_name
  parent_id           = azurerm_user_assigned_identity.argocd.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = var.aks_oidc_issuer_url
  subject             = "system:serviceaccount:argocd:argocd-application-controller"
}

# ─── NGINX Ingress Controller Managed Identity ───────────────────────────────
# Allows NGINX Ingress to manage Azure Load Balancers

resource "azurerm_user_assigned_identity" "nginx_ingress" {
  name                = "${var.project}-${var.env}-nginx-identity"
  location            = var.location
  resource_group_name = var.resource_group_name

  tags = {
    Project   = var.project
    Env       = var.env
    Component = "nginx-ingress"
    ManagedBy = "terraform"
  }
}

resource "azurerm_federated_identity_credential" "nginx_ingress" {
  name                = "${var.project}-${var.env}-nginx-federated-cred"
  resource_group_name = var.resource_group_name
  parent_id           = azurerm_user_assigned_identity.nginx_ingress.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = var.aks_oidc_issuer_url
  subject             = "system:serviceaccount:ingress-nginx:ingress-nginx"
}

# ─── Azure Pipelines Service Principal ────────────────────────────────────────
#
# Unlike GitHub Actions (which uses OIDC federation per workflow run),
# Azure Pipelines uses a Service Connection backed by a Service Principal.
# This Service Principal needs permissions to:
#   - Push images to ACR
#   - Read AKS cluster info
#   - Update gitops repo (via Azure DevOps PAT, not this SP)
#
# NOTE: In this course, we use the same "terraform-admin" Service Principal
# for both Terraform and Azure Pipelines. In production, you would create
# a separate Service Principal with least-privilege permissions for CI/CD.

# ─── Role Assignment: Network Contributor for NGINX ──────────────────────────
# NGINX Ingress needs to manage load balancer resources in the resource group

resource "azurerm_role_assignment" "nginx_network_contributor" {
  scope                = "/subscriptions/${var.subscription_id}/resourceGroups/${var.resource_group_name}"
  role_definition_name = "Network Contributor"
  principal_id         = azurerm_user_assigned_identity.nginx_ingress.principal_id
}
```

> **Why Managed Identities instead of Service Principals for workloads?**
> - **No credential management** — Managed Identities have no client secrets to rotate
> - **Azure-native** — The identity lifecycle is managed by Azure
> - **Workload Identity integration** — Works seamlessly with AKS OIDC via Federated Identity Credentials
> - **Service Principals** are still used for CI/CD (Azure Pipelines) because they run outside Azure infrastructure

> **AWS vs Azure: How OIDC federation differs**
> In AWS, you create an **OIDC Provider** resource and reference it in IAM role trust policies with `sts:AssumeRoleWithWebIdentity`. In Azure, the AKS cluster **is** the OIDC issuer, and you create a **Federated Identity Credential** resource that links the Kubernetes service account to the Managed Identity. Same concept, different mechanism.

### Step 4: Create the IAM Module Outputs

**File: `modules/iam/outputs.tf`**

```hcl
output "eso_identity_id" {
  description = "ID of the ESO Managed Identity"
  value       = azurerm_user_assigned_identity.eso.id
}

output "eso_identity_client_id" {
  description = "Client ID of the ESO Managed Identity"
  value       = azurerm_user_assigned_identity.eso.client_id
}

output "eso_identity_principal_id" {
  description = "Principal ID of the ESO Managed Identity (for role assignments)"
  value       = azurerm_user_assigned_identity.eso.principal_id
}

output "argocd_identity_client_id" {
  description = "Client ID of the ArgoCD Managed Identity"
  value       = azurerm_user_assigned_identity.argocd.client_id
}

output "nginx_identity_client_id" {
  description = "Client ID of the NGINX Ingress Managed Identity"
  value       = azurerm_user_assigned_identity.nginx_ingress.client_id
}
```

### Step 5: Note on Dependencies

We cannot add the IAM module to `envs/dev/main.tf` yet because it depends on AKS (it needs the OIDC issuer URL). We'll wire it up in Step 1.8 when we add all remaining modules together.

### Step 6: Commit and Push

```bash
cd ~/devops/azure-zenpharma/infra
git add modules/iam/
git commit -m "feat: add IAM terraform module with Managed Identities and Workload Identity"
git push origin main
```

> **Tag `infra` repo: `module-1.7-iam-module`**
> ```bash
> git tag -a module-1.7-iam-module -m "Module 1.7: IAM module with Managed Identities and Federated Credentials"
> git push origin module-1.7-iam-module
> ```

---

## 1.8 Add Remaining Terraform Modules (AKS, ACR, PostgreSQL, Key Vault)

Now we add the remaining 4 modules and wire everything together in `envs/dev/main.tf`.

### Step 1: Create the AKS Module

```bash
mkdir -p ~/devops/azure-zenpharma/infra/modules/aks
```

**File: `modules/aks/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
}

variable "aks_subnet_id" {
  description = "Subnet ID for AKS nodes"
  type        = string
}

variable "kubernetes_version" {
  description = "Kubernetes version for the AKS cluster"
  type        = string
  default     = "1.31"
}

variable "vm_size" {
  description = "VM size for the default node pool"
  type        = string
  default     = "Standard_B2s"
}

variable "min_count" {
  description = "Minimum number of nodes in the default node pool"
  type        = number
  default     = 2
}

variable "max_count" {
  description = "Maximum number of nodes in the default node pool"
  type        = number
  default     = 3
}
```

**File: `modules/aks/main.tf`**

```hcl
resource "azurerm_kubernetes_cluster" "main" {
  name                = "${var.project}-${var.env}-aks"
  location            = var.location
  resource_group_name = var.resource_group_name
  dns_prefix          = "${var.project}-${var.env}"
  kubernetes_version  = var.kubernetes_version

  # ─── Default Node Pool ──────────────────────────────────────────────────────
  default_node_pool {
    name                = "default"
    vm_size             = var.vm_size
    auto_scaling_enabled = true
    min_count           = var.min_count
    max_count           = var.max_count
    vnet_subnet_id      = var.aks_subnet_id
    os_disk_size_gb     = 30

    # Spread nodes across availability zones for HA
    zones = ["1", "2", "3"]
  }

  # ─── Cluster Identity ──────────────────────────────────────────────────────
  # SystemAssigned identity — AKS creates and manages its own identity
  # This identity is used by AKS to manage Azure resources (load balancers, disks, etc.)
  identity {
    type = "SystemAssigned"
  }

  # ─── OIDC and Workload Identity ─────────────────────────────────────────────
  # Enable OIDC issuer so we can create Federated Identity Credentials
  # Enable Workload Identity so pods can authenticate with Azure AD
  oidc_issuer_enabled       = true
  workload_identity_enabled = true

  # ─── Network Profile ───────────────────────────────────────────────────────
  # Azure CNI assigns VNet IP addresses directly to pods
  network_profile {
    network_plugin = "azure"
    service_cidr   = "10.1.0.0/16"
    dns_service_ip = "10.1.0.10"
  }

  # ─── Azure Policy (optional) ───────────────────────────────────────────────
  azure_policy_enabled = false

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}
```

> **Key decisions explained:**
> - **`identity { type = "SystemAssigned" }`** — AKS creates its own Managed Identity to manage Azure resources. This is simpler than pre-creating an identity.
> - **`oidc_issuer_enabled = true`** — Creates the OIDC issuer that powers Azure Workload Identity (equivalent to EKS `enable_irsa`)
> - **`workload_identity_enabled = true`** — Installs the Workload Identity webhook that injects tokens into pods
> - **`network_plugin = "azure"` (Azure CNI)** — Assigns VNet IP addresses directly to pods. This means pods can communicate with other VNet resources (like PostgreSQL) without NAT. The alternative `kubenet` uses a separate pod CIDR with NAT, which is simpler but adds network overhead.
> - **`Standard_B2s`** — A burstable VM with 2 vCPUs and 4 GB RAM. Cheapest option suitable for dev. Costs approximately $0.042/hour (~$30/month per node).
> - **`zones = ["1", "2", "3"]`** — Distributes nodes across all 3 availability zones for high availability.
> - **`service_cidr = "10.1.0.0/16"`** — A separate CIDR range for Kubernetes Services (ClusterIP). Must not overlap with the VNet CIDR (10.0.0.0/16).

**File: `modules/aks/outputs.tf`**

```hcl
output "cluster_name" {
  description = "Name of the AKS cluster"
  value       = azurerm_kubernetes_cluster.main.name
}

output "cluster_id" {
  description = "ID of the AKS cluster"
  value       = azurerm_kubernetes_cluster.main.id
}

output "kube_config_raw" {
  description = "Raw Kubernetes config for the AKS cluster"
  value       = azurerm_kubernetes_cluster.main.kube_config_raw
  sensitive   = true
}

output "kube_config_host" {
  description = "Kubernetes API server host"
  value       = azurerm_kubernetes_cluster.main.kube_config[0].host
}

output "kube_config_client_certificate" {
  description = "Client certificate for Kubernetes auth"
  value       = azurerm_kubernetes_cluster.main.kube_config[0].client_certificate
  sensitive   = true
}

output "kube_config_client_key" {
  description = "Client key for Kubernetes auth"
  value       = azurerm_kubernetes_cluster.main.kube_config[0].client_key
  sensitive   = true
}

output "kube_config_cluster_ca_certificate" {
  description = "Cluster CA certificate"
  value       = azurerm_kubernetes_cluster.main.kube_config[0].cluster_ca_certificate
  sensitive   = true
}

output "oidc_issuer_url" {
  description = "OIDC issuer URL for Workload Identity"
  value       = azurerm_kubernetes_cluster.main.oidc_issuer_url
}

output "kubelet_identity_object_id" {
  description = "Object ID of the kubelet managed identity (for ACR pull)"
  value       = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
}

output "node_resource_group" {
  description = "Name of the auto-created node resource group (MC_*)"
  value       = azurerm_kubernetes_cluster.main.node_resource_group
}
```

---

### Step 2: Create the ACR Module

```bash
mkdir -p ~/devops/azure-zenpharma/infra/modules/acr
```

**File: `modules/acr/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
}

variable "aks_kubelet_identity_object_id" {
  description = "Object ID of the AKS kubelet managed identity (for AcrPull role)"
  type        = string
}
```

**File: `modules/acr/main.tf`**

```hcl
# ─── Azure Container Registry ────────────────────────────────────────────────
# Single registry for all container images. Unlike ECR (which creates separate
# repos), ACR uses repository paths within a single registry:
#   acr.azurecr.io/pharma-ui:sha-abc1234
#   acr.azurecr.io/api-gateway:sha-abc1234
#
# No need to pre-create repositories — they are created automatically on first push.

resource "azurerm_container_registry" "main" {
  name                = "${var.project}${var.env}acr"   # Must be globally unique, alphanumeric only
  location            = var.location
  resource_group_name = var.resource_group_name
  sku                 = "Standard"
  admin_enabled       = false                           # Use RBAC instead of admin credentials

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

# ─── AcrPull Role Assignment ─────────────────────────────────────────────────
# Allow AKS nodes to pull images from this ACR. The kubelet Managed Identity
# needs the "AcrPull" role on the registry.

resource "azurerm_role_assignment" "aks_acr_pull" {
  scope                = azurerm_container_registry.main.id
  role_definition_name = "AcrPull"
  principal_id         = var.aks_kubelet_identity_object_id
}
```

> **Key decisions explained:**
> - **`Standard` SKU** — Provides 100 GB storage and sufficient throughput for dev/qa. `Premium` adds geo-replication and private endpoints (for production). `Basic` is too limited (10 GB storage).
> - **`admin_enabled = false`** — We use RBAC (role assignments) instead of the admin username/password. This is the Azure-recommended approach. Admin credentials are shared secrets — RBAC gives each identity its own permissions.
> - **No per-service repos** — Unlike AWS ECR (where you create a separate repository for each microservice), ACR automatically creates repositories on first `docker push`. Repositories are just path segments within the registry URL.
> - **AcrPull role** — This is a built-in Azure role that allows pulling images from ACR. We assign it to the AKS kubelet identity so nodes can pull images without explicit docker login.

> **ECR vs ACR comparison:**
> | Feature | AWS ECR | Azure ACR |
> |---------|---------|-----------|
> | Registry scope | One repo per image | Single registry, auto-created repos |
> | Pre-creation required | Yes (`aws_ecr_repository`) | No — repos created on first push |
> | Auth mechanism | `ecr:GetAuthorizationToken` | `AcrPull` / `AcrPush` roles |
> | Lifecycle policies | Per repo | Per registry (retention policies) |
> | Image scanning | Built-in (scan on push) | Microsoft Defender for Containers |

**File: `modules/acr/outputs.tf`**

```hcl
output "acr_id" {
  description = "ID of the Azure Container Registry"
  value       = azurerm_container_registry.main.id
}

output "acr_name" {
  description = "Name of the Azure Container Registry"
  value       = azurerm_container_registry.main.name
}

output "acr_login_server" {
  description = "Login server URL for the ACR (e.g., pharmadevacr.azurecr.io)"
  value       = azurerm_container_registry.main.login_server
}
```

---

### Step 3: Create the PostgreSQL Module

```bash
mkdir -p ~/devops/azure-zenpharma/infra/modules/postgresql
```

**File: `modules/postgresql/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
}

variable "db_subnet_id" {
  description = "Subnet ID for PostgreSQL private access (must have PostgreSQL delegation)"
  type        = string
}

variable "vnet_id" {
  description = "Virtual Network ID for private DNS zone link"
  type        = string
}

variable "db_name" {
  description = "Name of the database to create"
  type        = string
  default     = "pharmadb"
}

variable "admin_username" {
  description = "Administrator username for PostgreSQL"
  type        = string
}

variable "admin_password" {
  description = "Administrator password for PostgreSQL"
  type        = string
  sensitive   = true
}

variable "sku_name" {
  description = "SKU name for the PostgreSQL Flexible Server"
  type        = string
  default     = "B_Standard_B1ms"
}

variable "storage_mb" {
  description = "Storage size in MB"
  type        = number
  default     = 32768    # 32 GB
}

variable "postgresql_version" {
  description = "PostgreSQL major version"
  type        = string
  default     = "16"
}
```

**File: `modules/postgresql/main.tf`**

```hcl
# ─── Private DNS Zone ────────────────────────────────────────────────────────
# PostgreSQL Flexible Server uses private DNS for VNet-integrated access.
# This creates a DNS zone like "pharma-dev.private.postgres.database.azure.com"
# so that pods in the AKS VNet can resolve the server hostname.

resource "azurerm_private_dns_zone" "postgresql" {
  name                = "${var.project}-${var.env}.private.postgres.database.azure.com"
  resource_group_name = var.resource_group_name

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

# Link the private DNS zone to our VNet so resources in the VNet can resolve it
resource "azurerm_private_dns_zone_virtual_network_link" "postgresql" {
  name                  = "${var.project}-${var.env}-pg-dns-link"
  resource_group_name   = var.resource_group_name
  private_dns_zone_name = azurerm_private_dns_zone.postgresql.name
  virtual_network_id    = var.vnet_id
  registration_enabled  = false

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

# ─── PostgreSQL Flexible Server ───────────────────────────────────────────────
# Azure's managed PostgreSQL service. Flexible Server is the recommended
# deployment option (replacing Single Server which is deprecated).

resource "azurerm_postgresql_flexible_server" "main" {
  name                          = "${var.project}-${var.env}-postgres"
  location                      = var.location
  resource_group_name           = var.resource_group_name
  administrator_login           = var.admin_username
  administrator_password        = var.admin_password
  version                       = var.postgresql_version
  sku_name                      = var.sku_name
  storage_mb                    = var.storage_mb
  backup_retention_days         = 7
  geo_redundant_backup_enabled  = false

  # ─── VNet Integration ──────────────────────────────────────────────────────
  # Deploy the server into the delegated subnet for private-only access
  delegated_subnet_id = var.db_subnet_id
  private_dns_zone_id = azurerm_private_dns_zone.postgresql.id

  # ─── Security ──────────────────────────────────────────────────────────────
  public_network_access_enabled = false    # No public internet access

  zone = "1"   # Deploy in availability zone 1

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }

  depends_on = [
    azurerm_private_dns_zone_virtual_network_link.postgresql
  ]
}

# ─── Database ─────────────────────────────────────────────────────────────────
# Create the application database within the server

resource "azurerm_postgresql_flexible_server_database" "main" {
  name      = var.db_name
  server_id = azurerm_postgresql_flexible_server.main.id
  charset   = "UTF8"
  collation = "en_US.utf8"
}
```

> **Key decisions explained:**
> - **Flexible Server** — This is Azure's current-generation managed PostgreSQL. "Single Server" is deprecated. Flexible Server supports VNet integration, zone redundancy, and flexible compute/storage scaling.
> - **`B_Standard_B1ms`** — A burstable SKU with 1 vCPU and 2 GB RAM. The cheapest option for dev (~$13/month). Upgrade to `GP_Standard_D2s_v3` (2 vCPUs, 8 GB RAM) for production.
> - **VNet integration via delegated subnet** — The server is deployed directly into our VNet. Only resources within the VNet (AKS pods) can reach it. No public endpoint exists.
> - **Private DNS zone** — Required for VNet-integrated Flexible Servers. Pods in the VNet resolve the server's hostname via this private DNS zone.
> - **`public_network_access_enabled = false`** — The database is only accessible from within the VNet (via AKS pods). No public internet access.
> - **No firewall rules needed** — With VNet integration, network access is controlled by the delegated subnet and NSG. No additional firewall rules are required (unlike the non-VNet-integrated deployment where you'd use `azurerm_postgresql_flexible_server_firewall_rule`).

> **RDS vs PostgreSQL Flexible Server comparison:**
> | Feature | AWS RDS | Azure PostgreSQL Flexible Server |
> |---------|---------|----------------------------------|
> | Networking | Security Group + DB Subnet Group | Delegated Subnet + Private DNS Zone |
> | Private access | VPC-only (no public endpoint) | VNet integration (delegated subnet) |
> | Firewall | Security Group rules | NSG + optional firewall rules |
> | Cheapest dev SKU | `db.t3.micro` (~$15/mo) | `B_Standard_B1ms` (~$13/mo) |
> | HA option | Multi-AZ | Zone-redundant HA |

**File: `modules/postgresql/outputs.tf`**

```hcl
output "server_fqdn" {
  description = "Fully qualified domain name of the PostgreSQL server"
  value       = azurerm_postgresql_flexible_server.main.fqdn
}

output "server_name" {
  description = "Name of the PostgreSQL server"
  value       = azurerm_postgresql_flexible_server.main.name
}

output "database_name" {
  description = "Name of the database"
  value       = azurerm_postgresql_flexible_server_database.main.name
}

output "server_id" {
  description = "ID of the PostgreSQL server"
  value       = azurerm_postgresql_flexible_server.main.id
}
```

---

### Step 4: Create the Key Vault Module

```bash
mkdir -p ~/devops/azure-zenpharma/infra/modules/keyvault
```

**File: `modules/keyvault/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
}

variable "tenant_id" {
  description = "Azure AD tenant ID"
  type        = string
}

variable "eso_identity_principal_id" {
  description = "Principal ID of the ESO Managed Identity (for Key Vault access)"
  type        = string
}

variable "db_username" {
  description = "Database username to store in Key Vault"
  type        = string
  sensitive   = true
}

variable "db_password" {
  description = "Database password to store in Key Vault"
  type        = string
  sensitive   = true
}

variable "db_host" {
  description = "PostgreSQL server FQDN to store in Key Vault"
  type        = string
}

variable "jwt_secret" {
  description = "JWT signing secret to store in Key Vault"
  type        = string
  sensitive   = true
}
```

**File: `modules/keyvault/main.tf`**

```hcl
# ─── Data Source: Current Azure Client ────────────────────────────────────────
# Get the current client's object ID so we can grant ourselves access to Key Vault

data "azurerm_client_config" "current" {}

# ─── Key Vault ────────────────────────────────────────────────────────────────
# Azure Key Vault is the equivalent of AWS Secrets Manager.
# We use RBAC authorization (not access policies) for fine-grained control.

resource "azurerm_key_vault" "main" {
  name                       = "${var.project}-${var.env}-kv"
  location                   = var.location
  resource_group_name        = var.resource_group_name
  tenant_id                  = var.tenant_id
  sku_name                   = "standard"
  soft_delete_retention_days = 7
  purge_protection_enabled   = false    # Set to true in production

  # Use RBAC instead of access policies — more granular and consistent with Azure IAM
  enable_rbac_authorization = true

  tags = {
    Project   = var.project
    Env       = var.env
    ManagedBy = "terraform"
  }
}

# ─── Role Assignment: Terraform Admin (Key Vault Administrator) ──────────────
# Grant the Terraform Service Principal full access to manage secrets
# This is needed so Terraform can create/update secrets in Key Vault

resource "azurerm_role_assignment" "terraform_kv_admin" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Administrator"
  principal_id         = data.azurerm_client_config.current.object_id
}

# ─── Role Assignment: ESO Identity (Key Vault Secrets User) ──────────────────
# Grant the External Secrets Operator identity read-only access to secrets
# "Key Vault Secrets User" allows reading secret values but not managing them

resource "azurerm_role_assignment" "eso_kv_secrets_user" {
  scope                = azurerm_key_vault.main.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = var.eso_identity_principal_id
}

# ─── Secrets ──────────────────────────────────────────────────────────────────
# Store application secrets in Key Vault. External Secrets Operator will
# sync these into Kubernetes Secrets.

resource "azurerm_key_vault_secret" "db_username" {
  name         = "db-username"
  value        = var.db_username
  key_vault_id = azurerm_key_vault.main.id

  tags = {
    Project = var.project
    Env     = var.env
  }

  depends_on = [
    azurerm_role_assignment.terraform_kv_admin
  ]
}

resource "azurerm_key_vault_secret" "db_password" {
  name         = "db-password"
  value        = var.db_password
  key_vault_id = azurerm_key_vault.main.id

  tags = {
    Project = var.project
    Env     = var.env
  }

  depends_on = [
    azurerm_role_assignment.terraform_kv_admin
  ]
}

resource "azurerm_key_vault_secret" "db_host" {
  name         = "db-host"
  value        = var.db_host
  key_vault_id = azurerm_key_vault.main.id

  tags = {
    Project = var.project
    Env     = var.env
  }

  depends_on = [
    azurerm_role_assignment.terraform_kv_admin
  ]
}

resource "azurerm_key_vault_secret" "jwt_secret" {
  name         = "jwt-secret"
  value        = var.jwt_secret
  key_vault_id = azurerm_key_vault.main.id

  tags = {
    Project = var.project
    Env     = var.env
  }

  depends_on = [
    azurerm_role_assignment.terraform_kv_admin
  ]
}
```

> **How does this connect to Kubernetes?**
> 1. Terraform creates secrets in Azure Key Vault (this module)
> 2. External Secrets Operator (installed in Module 3) watches for `ExternalSecret` CRDs in Kubernetes
> 3. ESO reads from Azure Key Vault using its Managed Identity with Workload Identity (created in Module 1.7)
> 4. ESO creates regular Kubernetes `Secret` objects that pods can consume
> 5. **Result:** Secrets are managed in one place (Key Vault), automatically synced to Kubernetes

> **Key decisions explained:**
> - **RBAC authorization (`enable_rbac_authorization = true`)** — Modern approach. Uses Azure role assignments instead of Key Vault access policies. More consistent with how Azure manages permissions across all services.
> - **`purge_protection_enabled = false`** — Allows immediate deletion for dev environments. In production, set to `true` so deleted secrets are retained and recoverable.
> - **Separate secrets (not JSON)** — Unlike AWS Secrets Manager (where we stored a JSON blob with username, password, host), Key Vault stores individual secrets. This is the Key Vault convention and works better with External Secrets Operator's `key` property mapping.
> - **`depends_on` on role assignments** — Terraform must wait for the Key Vault Administrator role assignment to propagate before it can create secrets. Without this, you may get "access denied" errors.

> **Secrets Manager vs Key Vault comparison:**
> | Feature | AWS Secrets Manager | Azure Key Vault |
> |---------|--------------------|--------------   |
> | Secret format | JSON blob (one secret = multiple key-value pairs) | Individual secrets (one key = one value) |
> | Auth model | IAM Policies | RBAC or Access Policies |
> | Soft delete | `recovery_window_in_days` | `soft_delete_retention_days` |
> | Rotation | Built-in Lambda rotation | Manual or Azure Function |
> | Integration | ESO reads via IRSA role | ESO reads via Workload Identity |

**File: `modules/keyvault/outputs.tf`**

```hcl
output "key_vault_id" {
  description = "ID of the Key Vault"
  value       = azurerm_key_vault.main.id
}

output "key_vault_name" {
  description = "Name of the Key Vault"
  value       = azurerm_key_vault.main.name
}

output "key_vault_uri" {
  description = "URI of the Key Vault"
  value       = azurerm_key_vault.main.vault_uri
}
```

---

### Step 5: Wire Everything Together in `envs/dev/main.tf`

Now update the dev environment to use all 6 modules. The order matters because of dependencies.

**File: `envs/dev/main.tf`** — Replace the entire file:

```hcl
locals {
  project  = "pharma"
  env      = "dev"
  location = "eastus"
}

data "azurerm_client_config" "current" {}

# ─── 1. VNet Module ──────────────────────────────────────────────────────────
# Creates: Resource Group, VNet, Subnets (AKS, DB, Public), NSGs

module "vnet" {
  source = "../../modules/vnet"

  project            = local.project
  env                = local.env
  location           = local.location
  vnet_cidr          = "10.0.0.0/16"
  aks_subnet_cidr    = "10.0.1.0/24"
  db_subnet_cidr     = "10.0.2.0/24"
  public_subnet_cidr = "10.0.3.0/24"
}

# ─── 2. AKS Module ───────────────────────────────────────────────────────────
# Creates: AKS Cluster with OIDC issuer and Workload Identity
# Depends on: VNet (needs aks_subnet_id)

module "aks" {
  source = "../../modules/aks"

  project             = local.project
  env                 = local.env
  location            = local.location
  resource_group_name = module.vnet.resource_group_name
  aks_subnet_id       = module.vnet.aks_subnet_id
  kubernetes_version  = "1.31"
  vm_size             = "Standard_B2s"
  min_count           = 2
  max_count           = 3
}

# ─── 3. ACR Module ───────────────────────────────────────────────────────────
# Creates: Azure Container Registry + AcrPull role for AKS
# Depends on: AKS (needs kubelet_identity_object_id)

module "acr" {
  source = "../../modules/acr"

  project                        = local.project
  env                            = local.env
  location                       = local.location
  resource_group_name            = module.vnet.resource_group_name
  aks_kubelet_identity_object_id = module.aks.kubelet_identity_object_id
}

# ─── 4. PostgreSQL Module ────────────────────────────────────────────────────
# Creates: PostgreSQL Flexible Server + Database + Private DNS
# Depends on: VNet (needs db_subnet_id and vnet_id)

module "postgresql" {
  source = "../../modules/postgresql"

  project             = local.project
  env                 = local.env
  location            = local.location
  resource_group_name = module.vnet.resource_group_name
  db_subnet_id        = module.vnet.db_subnet_id
  vnet_id             = module.vnet.vnet_id
  admin_username      = "pharmaadmin"
  admin_password      = var.db_password
}

# ─── 5. IAM Module ───────────────────────────────────────────────────────────
# Creates: Managed Identities + Federated Credentials for Workload Identity
# Depends on: AKS (needs oidc_issuer_url)

module "iam" {
  source = "../../modules/iam"

  project             = local.project
  env                 = local.env
  location            = local.location
  resource_group_name = module.vnet.resource_group_name
  aks_oidc_issuer_url = module.aks.oidc_issuer_url
  subscription_id     = var.subscription_id
}

# ─── 6. Key Vault Module ─────────────────────────────────────────────────────
# Creates: Key Vault + Secrets (db-credentials, jwt-secret) + RBAC for ESO
# Depends on: IAM (needs eso_identity_principal_id), PostgreSQL (needs server FQDN)

module "keyvault" {
  source = "../../modules/keyvault"

  project                   = local.project
  env                       = local.env
  location                  = local.location
  resource_group_name       = module.vnet.resource_group_name
  tenant_id                 = data.azurerm_client_config.current.tenant_id
  eso_identity_principal_id = module.iam.eso_identity_principal_id
  db_username               = "pharmaadmin"
  db_password               = var.db_password
  db_host                   = module.postgresql.server_fqdn
  jwt_secret                = var.jwt_secret
}
```

> **Dependency chain (Terraform figures this out automatically from the variable references):**
> ```
> VNet (no dependencies — runs first)
>   ├── AKS (needs VNet: aks_subnet_id)
>   │     ├── ACR (needs AKS: kubelet_identity_object_id)
>   │     └── IAM (needs AKS: oidc_issuer_url)
>   │           └── Key Vault (needs IAM: eso_identity_principal_id)
>   └── PostgreSQL (needs VNet: db_subnet_id, vnet_id)
>         └── Key Vault (needs PostgreSQL: server_fqdn)
> ```
>
> Terraform processes this automatically. `ACR` and `PostgreSQL` can run in parallel since they don't depend on each other. `Key Vault` waits for both `IAM` and `PostgreSQL` to complete.

### Step 6: Update `envs/dev/providers.tf`

We need to add the `azuread` provider for managing Azure AD resources:

**File: `envs/dev/providers.tf`** — Replace the entire file:

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    azuread = {
      source  = "hashicorp/azuread"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy = true   # Allow full deletion in dev
    }
    resource_group {
      prevent_deletion_if_contains_resources = false   # Allow terraform destroy to work
    }
  }

  subscription_id = var.subscription_id
}

provider "azuread" {}
```

> **What changed from step 1.5?**
> - Added `azuread` provider — needed for Managed Identity and Federated Credential resources
> - Added `features.key_vault` — ensures Key Vault and its secrets are fully deleted on `terraform destroy` (not just soft-deleted)
> - Added `features.resource_group` — allows `terraform destroy` to delete the resource group even if it contains resources

### Step 7: Update `envs/dev/variables.tf`

**File: `envs/dev/variables.tf`** — Replace the entire file:

```hcl
variable "subscription_id" {
  description = "Azure Subscription ID"
  type        = string
}

variable "db_password" {
  description = "Administrator password for the PostgreSQL Flexible Server"
  type        = string
  sensitive   = true
}

variable "jwt_secret" {
  description = "JWT signing secret for the application"
  type        = string
  sensitive   = true
}
```

### Step 8: Update `envs/dev/outputs.tf`

**File: `envs/dev/outputs.tf`** — Replace the entire file:

```hcl
output "resource_group_name" {
  description = "Resource group name"
  value       = module.vnet.resource_group_name
}

output "aks_cluster_name" {
  description = "AKS cluster name"
  value       = module.aks.cluster_name
}

output "acr_login_server" {
  description = "ACR login server URL"
  value       = module.acr.acr_login_server
}

output "postgresql_fqdn" {
  description = "PostgreSQL server FQDN"
  value       = module.postgresql.server_fqdn
}

output "key_vault_name" {
  description = "Key Vault name"
  value       = module.keyvault.key_vault_name
}

output "oidc_issuer_url" {
  description = "AKS OIDC issuer URL for Workload Identity"
  value       = module.aks.oidc_issuer_url
}

output "eso_identity_client_id" {
  description = "Client ID of the ESO Managed Identity (needed for ESO Helm values)"
  value       = module.iam.eso_identity_client_id
}
```

### Step 9: Verify Your Final File Structure

```bash
find ~/devops/azure-zenpharma/infra -type f -name "*.tf" | sort
```

**Expected output:**

```
envs/dev/backend.tf
envs/dev/main.tf
envs/dev/outputs.tf
envs/dev/providers.tf
envs/dev/variables.tf
modules/acr/main.tf
modules/acr/outputs.tf
modules/acr/variables.tf
modules/aks/main.tf
modules/aks/outputs.tf
modules/aks/variables.tf
modules/iam/main.tf
modules/iam/outputs.tf
modules/iam/variables.tf
modules/keyvault/main.tf
modules/keyvault/outputs.tf
modules/keyvault/variables.tf
modules/postgresql/main.tf
modules/postgresql/outputs.tf
modules/postgresql/variables.tf
modules/vnet/main.tf
modules/vnet/outputs.tf
modules/vnet/variables.tf
```

### Step 10: Commit and Push

```bash
cd ~/devops/azure-zenpharma/infra
git add .
git commit -m "feat: add AKS, ACR, PostgreSQL, Key Vault modules and wire dev environment"
git push origin main
```

> **Tag `infra` repo: `module-1.8-all-modules`**
> ```bash
> git tag -a module-1.8-all-modules -m "Module 1.8: All Terraform modules (VNet, AKS, ACR, PostgreSQL, IAM, Key Vault)"
> git push origin module-1.8-all-modules
> ```

---

## 1.9 Apply All Infrastructure and Verify

### Step 1: Re-initialize Terraform

Since we added new modules and providers, we need to re-run init:

```bash
cd ~/devops/azure-zenpharma/infra/envs/dev
terraform init
```

### Step 2: Update the tfvars File

We need to add the sensitive variables. Update the `terraform.tfvars` file:

```bash
cat > ~/devops/azure-zenpharma/infra/envs/dev/terraform.tfvars << 'EOF'
subscription_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
db_password     = "Passw0rd2025!Pharma"
jwt_secret      = "zen-pharma-jwt-s3cret-k3y-2025-xtra"
EOF
```

> **Why `terraform.tfvars`?** Terraform automatically loads files named exactly `terraform.tfvars` or `*.auto.tfvars` without needing a `-var-file` flag. Any other name (like `dev.tfvars`) requires you to pass `-var-file="dev.tfvars"` every time.

> **IMPORTANT:** This file contains secrets. It's already in `.gitignore` (`*.tfvars`) so it won't be committed. Never commit secrets to Git.

### Step 3: Run Terraform Plan

```bash
terraform plan
```

Review the plan output. You should see a significant number of resources to create.

**Expected output (summary):**

```
Plan: ~30 to add, 0 to change, 0 to destroy.
```

### Step 4: Run Terraform Apply

```bash
terraform apply
```

Type `yes` when prompted.

**This will take 15-25 minutes** — AKS cluster creation takes the longest (~10-15 minutes), followed by PostgreSQL Flexible Server (~5-10 minutes).

**Expected output (last few lines):**

```
Apply complete! Resources: XX added, 0 changed, 0 destroyed.

Outputs:

aks_cluster_name    = "pharma-dev-aks"
acr_login_server    = "pharmadevacr.azurecr.io"
eso_identity_client_id = "cccccccc-cccc-cccc-cccc-cccccccccccc"
key_vault_name      = "pharma-dev-kv"
oidc_issuer_url     = "https://eastus.oic.prod-aks.azure.com/..."
postgresql_fqdn     = "pharma-dev-postgres.postgres.database.azure.com"
resource_group_name = "pharma-dev-rg"
```

### Step 5: Configure kubectl

```bash
az aks get-credentials \
  --resource-group pharma-dev-rg \
  --name pharma-dev-aks
```

**Expected output:**

```
Merged "pharma-dev-aks" as current context in /Users/your-user/.kube/config
```

### Step 6: Verify Cluster Access

```bash
kubectl get nodes
```

**Expected output:**

```
NAME                                STATUS   ROLES    AGE   VERSION
aks-default-xxxxx-vmss000000        Ready    <none>   5m    v1.31.x
aks-default-xxxxx-vmss000001        Ready    <none>   5m    v1.31.x
```

You should see 2 nodes (matching `min_count = 2`). The autoscaler will add a 3rd node when needed.

### Step 7: Verify in Azure Portal

**Resource Group:**
1. Go to https://portal.azure.com/
2. Navigate to **Resource groups** → `pharma-dev-rg`
3. You should see all resources: VNet, AKS cluster, PostgreSQL server, ACR, Key Vault, Managed Identities

**AKS:**
1. Click on `pharma-dev-aks`
2. Check **Node pools** → `default` should show 2 nodes running
3. Check **Properties** → **OIDC Issuer URL** should be populated
4. Check **Properties** → **Workload Identity** should say **Enabled**

**ACR:**
1. Navigate to **Resource groups** → `pharma-dev-rg`
2. Click on `pharmadevacr` (the Container Registry)
3. Click **Repositories** — it should be empty (no images pushed yet)
4. Click **Access control (IAM)** → **Role assignments** — you should see `AcrPull` assigned to the AKS kubelet identity

**PostgreSQL:**
1. Click on `pharma-dev-postgres`
2. Check **Overview** → Status should be **Ready**
3. Check **Networking** → **Private access** should show the delegated subnet
4. Check **Databases** → you should see `pharmadb`

**Key Vault:**
1. Click on `pharma-dev-kv`
2. Click **Secrets** — you should see 4 secrets:
   - `db-username`
   - `db-password`
   - `db-host`
   - `jwt-secret`
3. Click **Access control (IAM)** → **Role assignments** — you should see:
   - `Key Vault Administrator` for the Terraform Service Principal
   - `Key Vault Secrets User` for the ESO Managed Identity

**Managed Identities:**
1. Search for **Managed Identities** in the Azure Portal search bar
2. Filter by resource group `pharma-dev-rg`
3. You should see:
   - `pharma-dev-eso-identity`
   - `pharma-dev-argocd-identity`
   - `pharma-dev-nginx-identity`

> **Tag `infra` repo: `module-1.9-infra-verified`**
> ```bash
> cd ~/devops/azure-zenpharma/infra
> git tag -a module-1.9-infra-verified -m "Module 1.9: All infrastructure verified in Azure Portal"
> git push origin module-1.9-infra-verified
> ```

---

## 1.10 Destroy Infrastructure

At the end of Module 1, we have only run Terraform — no Helm charts, no ArgoCD, no Kubernetes workloads have been deployed yet. The destroy is straightforward.

### Step 1: Run Terraform Destroy

```bash
cd ~/devops/azure-zenpharma/infra/envs/dev
terraform destroy
```

Type `yes` when prompted.

**This will take 10-15 minutes** — AKS clusters and PostgreSQL Flexible Servers are the slowest to delete.

**Expected output:**

```
Destroy complete! Resources: XX destroyed.
```

### Step 2: Verify Cleanup

```bash
# Check no AKS clusters remain
az aks list --query '[].name' -o tsv

# Check no PostgreSQL servers remain
az postgres flexible-server list --query '[].name' -o tsv

# Check the resource group is gone
az group show --name pharma-dev-rg 2>&1 | grep "not found" || echo "Resource group still exists"
```

All should return empty results or "not found".

### Step 3: Verify in Azure Portal

1. Go to https://portal.azure.com/
2. Navigate to **Resource groups**
3. `pharma-dev-rg` should be gone
4. `zen-pharma-terraform-rg` should still exist (this is the Terraform state storage — we keep it)

> **Note:** In later modules (after Helm charts and ArgoCD are installed), the destroy process requires extra pre-cleanup steps (removing Kubernetes resources that create Azure Load Balancers, etc.). That is covered in Module 3.6.

> **End of Module 1.** Infrastructure is destroyed. In Module 2, we'll recreate it through Azure Pipelines instead of running Terraform locally.

---

## Module 1 Summary

| What We Built | Azure Service | AWS Equivalent |
|--------------|---------------|----------------|
| **Azure Credentials** | Service Principal with Contributor + User Access Administrator | IAM user with AdministratorAccess |
| **Azure DevOps Setup** | Organization + Project + 4 repos + SSH auth | GitHub org + 4 repos + SSH auth |
| **Blob Storage Backend** | Storage Account + Container for Terraform state | S3 bucket for Terraform state |
| **VNet Module** | VNet, 3 subnets (AKS, DB, Public), 2 NSGs | VPC, 6 subnets (2 per type), NAT Gateway |
| **AKS Module** | Managed Kubernetes cluster with 2 nodes, OIDC + Workload Identity | EKS cluster with 3 nodes, IRSA |
| **ACR Module** | Single container registry with AcrPull role | 9 ECR repositories |
| **PostgreSQL Module** | Flexible Server with VNet integration + Private DNS | RDS PostgreSQL in private subnet |
| **IAM Module** | 3 Managed Identities + Federated Credentials | 3 IRSA roles + GitHub OIDC federation |
| **Key Vault Module** | Key Vault with RBAC + 4 secrets | Secrets Manager with 2 JSON secrets |

| Tag | Repos |
|-----|-------|
| `module-1.2-initial-code` | infra, frontend, backend |
| `module-1.5-vnet-module` | infra |
| `module-1.7-iam-module` | infra |
| `module-1.8-all-modules` | infra |
| `module-1.9-infra-verified` | infra |

> **Next:** [Module 2 — Automating Terraform with Azure Pipelines](MODULE-2-AUTOMATING-TERRAFORM-WITH-AZURE-PIPELINES.md)
