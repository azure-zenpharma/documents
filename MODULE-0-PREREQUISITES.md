# Module 0 — Prerequisites

> **Estimated time:** 30-45 minutes
>
> Before diving into the ZenPharma DevOps course, you need to set up your
> accounts, install the required tools, and prepare your local workspace. This
> module walks you through every step so that Modules 1-8 run without
> environment-related surprises.

---

## Table of Contents

| Section | Topic |
|---------|-------|
| [0.1](#01-accounts-required) | Accounts Required |
| [0.2](#02-install-required-tools) | Install Required Tools |
| [0.3](#03-vs-code-extensions) | VS Code Extensions |
| [0.4](#04-create-project-directory) | Create Project Directory |
| [0.5](#05-final-verification) | Final Verification |

---

## 0.1 Accounts Required

You need two accounts before you begin. Both offer free tiers that are
sufficient to get started, but the Azure account **will incur charges** once
you provision cloud resources.

### Azure Account with Active Subscription

| Detail | Value |
|--------|-------|
| Sign-up URL | <https://azure.microsoft.com/free/> |
| Free trial credit | $200 for 30 days (new accounts) |
| Required tier | Pay-As-You-Go or free trial |

> **Cost warning:** The resources we create in this course (AKS cluster,
> Azure Database for PostgreSQL Flexible Server, Azure Container Registry,
> Key Vault, Load Balancer, etc.) cost approximately **$5-10 per day** when
> running. Always destroy your infrastructure at the end of each session if
> you want to minimize costs. Each module ends with a destroy step for
> exactly this reason.

**Sign-up steps:**

1. Go to <https://azure.microsoft.com/free/> and click **Start free**.
2. Sign in with a Microsoft account (or create one).
3. Complete the identity verification (phone + credit card).
4. Once the subscription is active, verify it in the Azure Portal under
   **Subscriptions**. You should see a subscription with status **Active**.

**Verify from the terminal (after installing Azure CLI in section 0.2):**

```bash
az login
az account show --query '{subscriptionId:id, name:name, state:state}' -o table
```

Expected output:

```
SubscriptionId                        Name                State
------------------------------------  ------------------  -------
xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  Azure subscription  Enabled
```

---

### Azure DevOps Account

| Detail | Value |
|--------|-------|
| Sign-up URL | <https://dev.azure.com/> |
| Free tier | Up to **5 users** with Basic plan |
| Included | Unlimited private repos, 1 free Microsoft-hosted parallel job (1,800 minutes/month) |

Azure DevOps provides Azure Repos (Git hosting), Azure Pipelines (CI/CD),
Azure Boards, Azure Artifacts, and Azure Test Plans. For this course we use
**Repos** and **Pipelines** extensively.

**Sign-up steps:**

1. Go to <https://dev.azure.com/> and sign in with the **same Microsoft
   account** you used for your Azure subscription.
2. Create a new organization. You can name it anything (e.g.,
   `azure-zenpharma` or `yourname-zenpharma`).
3. Create a project named `zenpharma` within the organization. Select
   **Git** as the version control and **Agile** as the work item process.

> **Tip:** The free tier includes one Microsoft-hosted parallel job with
> 1,800 CI/CD minutes per month. This is enough for the course. If you
> exceed it, you can request additional free parallelism at
> <https://aka.ms/azpipelines-parallelism-request>.

---

### Summary of Required Accounts

| Account | URL | Cost |
|---------|-----|------|
| Azure (cloud resources) | <https://azure.microsoft.com/free/> | ~$5-10/day when resources are running |
| Azure DevOps (repos + pipelines) | <https://dev.azure.com/> | Free (up to 5 users, 1,800 CI/CD min/month) |

---

## 0.2 Install Required Tools

All builds, Docker image creation, and container scanning happen inside
**Azure Pipelines**. You do **not** need Docker, Node.js, Java, or Maven
installed locally. The tools below are everything you need on your
workstation.

---

### Azure CLI

The Azure CLI (`az`) is your primary interface for managing Azure resources
from the terminal. Every module uses it.

| Platform | Command |
|----------|---------|
| **macOS** | `brew install azure-cli` |
| **Linux (Debian/Ubuntu)** | `curl -sL https://aka.ms/InstallAzureCLIDeb \| sudo bash` |
| **Linux (RHEL/Fedora)** | `sudo dnf install azure-cli` |
| **Windows** | `winget install Microsoft.AzureCLI` |

**Verify:**

```bash
az --version
```

Expected output (version numbers may differ):

```
azure-cli                         2.67.0
...
```

> **Minimum version:** 2.50.0 or later.

---

### Terraform (>= 1.11)

Terraform provisions all Azure infrastructure in this course: VNets, AKS
clusters, PostgreSQL databases, Key Vaults, and more.

| Platform | Command |
|----------|---------|
| **macOS** | `brew install terraform` |
| **Linux** | Download from <https://developer.hashicorp.com/terraform/install> and place the binary in your `$PATH`, or use: |
| | `sudo apt-get update && sudo apt-get install -y gnupg software-properties-common` |
| | `wget -O- https://apt.releases.hashicorp.com/gpg \| sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg` |
| | `echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \| sudo tee /etc/apt/sources.list.d/hashicorp.list` |
| | `sudo apt update && sudo apt install terraform` |
| **Windows** | `winget install HashiCorp.Terraform` |

**Verify:**

```bash
terraform --version
```

Expected output:

```
Terraform v1.11.x
on darwin_arm64
```

> **Important:** Version must be **1.11 or higher**. Older versions may not
> support features used in the course Terraform modules.

---

### kubectl

`kubectl` is the Kubernetes command-line tool. You use it to inspect
clusters, view pods, check logs, and debug deployments.

| Platform | Command |
|----------|---------|
| **macOS** | `brew install kubectl` |
| **Linux** | `curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"` |
| | `sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl` |
| **Windows** | `winget install Kubernetes.kubectl` |

**Verify:**

```bash
kubectl version --client
```

Expected output:

```
Client Version: v1.31.x
Kustomize Version: v5.x.x
```

---

### Helm v3

Helm is the package manager for Kubernetes. We use it to install NGINX
Ingress Controller, ArgoCD, and External Secrets Operator into AKS.

| Platform | Command |
|----------|---------|
| **macOS** | `brew install helm` |
| **Linux** | `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \| bash` |
| **Windows** | `winget install Helm.Helm` |

**Verify:**

```bash
helm version
```

Expected output:

```
version.BuildInfo{Version:"v3.16.x", ...}
```

> **Note:** Ensure you have Helm **v3**. Helm v2 (Tiller-based) is
> deprecated and will not work with the charts used in this course.

---

### Git

Git is required for cloning repositories, creating branches, and pushing
code to Azure Repos.

| Platform | Command |
|----------|---------|
| **macOS** | `brew install git` (or use the Xcode Command Line Tools version) |
| **Linux (Debian/Ubuntu)** | `sudo apt install git` |
| **Linux (RHEL/Fedora)** | `sudo dnf install git` |
| **Windows** | `winget install Git.Git` |

**Verify:**

```bash
git --version
```

Expected output:

```
git version 2.47.x
```

---

### Python 3

Python is used to run the bootstrap scripts in the `infra` repo (Module 3).
These scripts automate ArgoCD configuration, External Secrets setup, and
database initialization.

| Platform | Command |
|----------|---------|
| **macOS** | `brew install python3` |
| **Linux (Debian/Ubuntu)** | `sudo apt install python3 python3-pip python3-venv` |
| **Linux (RHEL/Fedora)** | `sudo dnf install python3 python3-pip` |
| **Windows** | `winget install Python.Python.3.12` |

**Verify:**

```bash
python3 --version
```

Expected output:

```
Python 3.12.x
```

> **Minimum version:** Python 3.9 or later.

---

### Azure DevOps CLI Extension

The Azure DevOps CLI extension adds `az devops` and `az pipelines` commands
to the Azure CLI. We use it to create pipelines, manage service connections,
and configure branch policies from the terminal.

> **Prerequisite:** Azure CLI must be installed first (see above).

| Platform | Command (same for all) |
|----------|------------------------|
| **macOS / Linux / Windows** | `az extension add --name azure-devops` |

**Verify:**

```bash
az devops -h
```

Expected output:

```
Group
    az devops : Manage Azure DevOps organization level operations.
        ...
Subgroups:
    admin           : Manage administration operations.
    extension       : Manage extensions.
    project         : Manage team projects.
    ...
```

**Configure the default organization (optional but recommended):**

```bash
az devops configure --defaults \
  organization=https://dev.azure.com/<your-org-name> \
  project=zenpharma
```

This saves you from passing `--org` and `--project` on every command.

---

### yq

`yq` is a lightweight YAML processor. The CI pipelines and bootstrap
scripts use it to read and modify YAML files (for example, updating image
tags in Helm values files during deployments).

| Platform | Command |
|----------|---------|
| **macOS** | `brew install yq` |
| **Linux** | `sudo wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 && sudo chmod +x /usr/local/bin/yq` |
| **Windows** | `winget install MikeFarah.yq` |

**Verify:**

```bash
yq --version
```

Expected output:

```
yq (https://github.com/mikefarah/yq/) version v4.44.x
```

> **Note:** Make sure you install **mikefarah/yq** (Go-based), not the
> Python-based `yq` wrapper. They have different syntax.

---

### Tools Summary

| Tool | Minimum Version | Purpose in This Course |
|------|-----------------|------------------------|
| Azure CLI | 2.50+ | Manage Azure resources, authenticate, configure AKS |
| Terraform | 1.11+ | Provision all infrastructure (VNet, AKS, PostgreSQL, ACR, Key Vault) |
| kubectl | 1.28+ | Interact with AKS clusters |
| Helm | 3.x | Install NGINX Ingress, ArgoCD, External Secrets Operator |
| Git | 2.30+ | Version control, push to Azure Repos |
| Python 3 | 3.9+ | Run bootstrap scripts (ArgoCD, ESO, DB init) |
| Azure DevOps CLI | latest | Create pipelines, manage service connections, branch policies |
| yq | 4.x | Read/modify YAML in CI pipelines and scripts |

> **What you do NOT need locally:** Docker, Node.js, Java, Maven. All
> container builds and application compilation happen inside Azure Pipelines
> using Microsoft-hosted agents.

---

## 0.3 VS Code Extensions

VS Code is the recommended editor for this course. Install the following
extensions to get syntax highlighting, validation, and productivity features
for the technologies we use.

| Extension | Marketplace ID | Purpose |
|-----------|---------------|---------|
| **HashiCorp Terraform** | `hashicorp.terraform` | Syntax highlighting, auto-complete, and validation for `.tf` files |
| **Kubernetes** | `ms-kubernetes-tools.vscode-kubernetes-tools` | Cluster explorer, manifest validation, Helm template preview |
| **YAML** | `redhat.vscode-yaml` | Schema validation for Azure Pipelines YAML, Helm values, K8s manifests |
| **Docker** | `ms-azuretools.vscode-docker` | Dockerfile syntax, image explorer (useful for reviewing Dockerfiles) |
| **Azure Repos** | `ms-vsts.team` | Connect VS Code to Azure DevOps repos, view PRs and work items |
| **GitLens** | `eamodio.gitlens` | Rich Git history, blame annotations, branch comparison |

**Install all extensions from the terminal:**

```bash
code --install-extension hashicorp.terraform
code --install-extension ms-kubernetes-tools.vscode-kubernetes-tools
code --install-extension redhat.vscode-yaml
code --install-extension ms-azuretools.vscode-docker
code --install-extension ms-vsts.team
code --install-extension eamodio.gitlens
```

**Verify installed extensions:**

```bash
code --list-extensions | grep -E "hashicorp|kubernetes|vscode-yaml|vscode-docker|ms-vsts|gitlens"
```

Expected output:

```
eamodio.gitlens
hashicorp.terraform
ms-azuretools.vscode-docker
ms-kubernetes-tools.vscode-kubernetes-tools
ms-vsts.team
redhat.vscode-yaml
```

> **Optional but helpful:** If you prefer a different editor (Vim, IntelliJ,
> etc.), that is perfectly fine. The course does not depend on VS Code
> features. However, the Terraform and YAML extensions significantly reduce
> syntax errors when writing HCL and pipeline YAML.

---

## 0.4 Create Project Directory

Create the following directory structure on your local machine. This mirrors
the four Azure DevOps repositories you will work with throughout the course.

```
~/devops/azure-zenpharma/
├── infra/        # Terraform modules + Python bootstrap scripts
├── frontend/     # Pharma-UI (React + Nginx)
├── backend/      # 8 microservices (Java Spring Boot + Node.js)
└── gitops/       # Helm charts, ArgoCD apps, env-specific values
```

**Create the directories:**

```bash
mkdir -p ~/devops/azure-zenpharma/{infra,frontend,backend,gitops}
```

**Verify the structure:**

```bash
tree ~/devops/azure-zenpharma/ -L 1
```

Expected output:

```
/Users/<your-username>/devops/azure-zenpharma/
├── infra
├── frontend
├── backend
└── gitops

4 directories, 0 files
```

> If you do not have `tree` installed, use `ls -la ~/devops/azure-zenpharma/`
> instead.

Each directory will become a separate Git repository linked to its
corresponding Azure DevOps repo. In Module 1, you will initialize these
repos and configure their remotes.

---

## 0.5 Final Verification

Run the script below to verify that every required tool is installed and
meets the minimum version requirements. Copy the entire block and paste it
into your terminal.

```bash
#!/usr/bin/env bash
#
# ZenPharma DevOps Course (Azure Edition) — Prerequisites Checker
# Run this script to verify all required tools are installed.
#

set -euo pipefail

GREEN='\033[0;32m'
RED='\033[0;31m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

PASS=0
FAIL=0
WARN=0

check_command() {
  local name="$1"
  local command="$2"
  local min_version="${3:-}"

  if eval "$command" &>/dev/null; then
    local version
    version=$(eval "$command" 2>&1 | head -1)
    printf "${GREEN}[PASS]${NC} %-25s %s\n" "$name" "$version"
    PASS=$((PASS + 1))
  else
    printf "${RED}[FAIL]${NC} %-25s not found\n" "$name"
    FAIL=$((FAIL + 1))
  fi
}

check_extension() {
  local name="$1"
  local ext_id="$2"

  if code --list-extensions 2>/dev/null | grep -qi "$ext_id"; then
    printf "${GREEN}[PASS]${NC} %-25s installed\n" "VS Code: $name"
    PASS=$((PASS + 1))
  else
    printf "${YELLOW}[WARN]${NC} %-25s not installed (optional)\n" "VS Code: $name"
    WARN=$((WARN + 1))
  fi
}

check_directory() {
  local dir="$1"

  if [ -d "$dir" ]; then
    printf "${GREEN}[PASS]${NC} %-25s exists\n" "$dir"
    PASS=$((PASS + 1))
  else
    printf "${RED}[FAIL]${NC} %-25s not found\n" "$dir"
    FAIL=$((FAIL + 1))
  fi
}

echo ""
echo "============================================================"
echo "  ZenPharma DevOps Course — Prerequisites Check"
echo "  Azure Edition"
echo "============================================================"
echo ""

# ── CLI Tools ──────────────────────────────────────────────────
echo "── CLI Tools ──────────────────────────────────────────────"
echo ""

check_command "Azure CLI"           "az --version"
check_command "Terraform"           "terraform --version"
check_command "kubectl"             "kubectl version --client"
check_command "Helm"                "helm version --short"
check_command "Git"                 "git --version"
check_command "Python 3"            "python3 --version"
check_command "Azure DevOps CLI"    "az devops -h"
check_command "yq"                  "yq --version"

echo ""

# ── VS Code Extensions (optional) ─────────────────────────────
echo "── VS Code Extensions ─────────────────────────────────────"
echo ""

if command -v code &>/dev/null; then
  check_extension "Terraform"       "hashicorp.terraform"
  check_extension "Kubernetes"      "ms-kubernetes-tools.vscode-kubernetes-tools"
  check_extension "YAML"            "redhat.vscode-yaml"
  check_extension "Docker"          "ms-azuretools.vscode-docker"
  check_extension "Azure Repos"     "ms-vsts.team"
  check_extension "GitLens"         "eamodio.gitlens"
else
  printf "${YELLOW}[WARN]${NC} VS Code CLI ('code') not found — skipping extension checks\n"
  WARN=$((WARN + 1))
fi

echo ""

# ── Project Directory ─────────────────────────────────────────
echo "── Project Directory ──────────────────────────────────────"
echo ""

check_directory "$HOME/devops/azure-zenpharma"
check_directory "$HOME/devops/azure-zenpharma/infra"
check_directory "$HOME/devops/azure-zenpharma/frontend"
check_directory "$HOME/devops/azure-zenpharma/backend"
check_directory "$HOME/devops/azure-zenpharma/gitops"

echo ""

# ── Azure Authentication ──────────────────────────────────────
echo "── Azure Authentication ───────────────────────────────────"
echo ""

if az account show &>/dev/null; then
  local_sub=$(az account show --query 'name' -o tsv 2>/dev/null)
  printf "${GREEN}[PASS]${NC} %-25s logged in (subscription: %s)\n" "Azure Login" "$local_sub"
  PASS=$((PASS + 1))
else
  printf "${YELLOW}[WARN]${NC} %-25s not logged in (run 'az login' when ready)\n" "Azure Login"
  WARN=$((WARN + 1))
fi

echo ""

# ── Summary ────────────────────────────────────────────────────
echo "============================================================"
printf "  Results:  ${GREEN}%d passed${NC}" "$PASS"
if [ "$WARN" -gt 0 ]; then
  printf "  |  ${YELLOW}%d warnings${NC}" "$WARN"
fi
if [ "$FAIL" -gt 0 ]; then
  printf "  |  ${RED}%d failed${NC}" "$FAIL"
fi
echo ""
echo "============================================================"
echo ""

if [ "$FAIL" -gt 0 ]; then
  printf "${RED}Some required tools are missing. Please install them before proceeding to Module 1.${NC}\n"
  exit 1
elif [ "$WARN" -gt 0 ]; then
  printf "${YELLOW}All required tools are installed. Warnings are for optional items.${NC}\n"
  printf "You are ready to begin Module 1!\n"
else
  printf "${GREEN}Everything looks great! You are ready to begin Module 1.${NC}\n"
fi
```

**To run the verification script:**

```bash
# Option 1: Copy-paste the script directly into your terminal

# Option 2: Save it to a file and run it
curl -o ~/check-prereqs.sh <script-url-if-hosted>
chmod +x ~/check-prereqs.sh
~/check-prereqs.sh

# Option 3: Save manually
pbpaste > ~/check-prereqs.sh   # macOS (after copying the script)
chmod +x ~/check-prereqs.sh
~/check-prereqs.sh
```

**Expected output (all passing):**

```
============================================================
  ZenPharma DevOps Course — Prerequisites Check
  Azure Edition
============================================================

── CLI Tools ──────────────────────────────────────────────
[PASS] Azure CLI                 azure-cli  2.67.0
[PASS] Terraform                 Terraform v1.11.2
[PASS] kubectl                   Client Version: v1.31.4
[PASS] Helm                      v3.16.3+gd506314
[PASS] Git                       git version 2.47.1
[PASS] Python 3                  Python 3.12.8
[PASS] Azure DevOps CLI          Group
[PASS] yq                        yq (https://github.com/mikefarah/yq/) version v4.44.6

── VS Code Extensions ─────────────────────────────────────
[PASS] VS Code: Terraform        installed
[PASS] VS Code: Kubernetes       installed
[PASS] VS Code: YAML             installed
[PASS] VS Code: Docker           installed
[PASS] VS Code: Azure Repos      installed
[PASS] VS Code: GitLens          installed

── Project Directory ──────────────────────────────────────
[PASS] ~/devops/azure-zenpharma  exists
[PASS] ~/devops/azure-zenpharma/infra exists
[PASS] ~/devops/azure-zenpharma/frontend exists
[PASS] ~/devops/azure-zenpharma/backend exists
[PASS] ~/devops/azure-zenpharma/gitops exists

── Azure Authentication ───────────────────────────────────
[PASS] Azure Login               logged in (subscription: Azure subscription)

============================================================
  Results:  20 passed
============================================================

Everything looks great! You are ready to begin Module 1.
```

---

## Troubleshooting

### "az: command not found" after installing Azure CLI

On Linux, you may need to restart your shell or source your profile:

```bash
source ~/.bashrc   # or ~/.zshrc
```

On macOS with Homebrew, ensure `/opt/homebrew/bin` is in your `$PATH`.

### Terraform version is below 1.11

If you installed Terraform via a package manager and got an older version,
download the binary directly:

```bash
# macOS (Apple Silicon)
curl -LO https://releases.hashicorp.com/terraform/1.11.2/terraform_1.11.2_darwin_arm64.zip
unzip terraform_1.11.2_darwin_arm64.zip
sudo mv terraform /usr/local/bin/

# Linux (amd64)
curl -LO https://releases.hashicorp.com/terraform/1.11.2/terraform_1.11.2_linux_amd64.zip
unzip terraform_1.11.2_linux_amd64.zip
sudo mv terraform /usr/local/bin/
```

### "az devops: command not found" after adding the extension

The Azure DevOps extension is an Azure CLI extension, not a standalone tool.
Make sure you run it as a subcommand of `az`:

```bash
# Correct
az devops -h

# Wrong
devops -h
```

If the extension fails to install, try upgrading the Azure CLI first:

```bash
az upgrade
az extension add --name azure-devops
```

### Wrong `yq` installed (Python-based instead of Go-based)

The Python-based `yq` (installed via `pip install yq`) has different syntax
from the Go-based `yq` by Mike Farah. Check which one you have:

```bash
yq --version
```

- If the output mentions `https://github.com/mikefarah/yq/` — you have the
  correct version.
- If the output mentions `kislyuk` or `jq` — you have the Python wrapper.
  Uninstall it and install the Go version:

```bash
pip uninstall yq
brew install yq          # macOS
# or download from https://github.com/mikefarah/yq/releases
```

### Azure free trial expired

If your $200 free trial credit has expired, you need to convert to a
Pay-As-You-Go subscription:

1. Go to the Azure Portal -> **Subscriptions**.
2. Click on your expired trial subscription.
3. Click **Upgrade** to convert to Pay-As-You-Go.

Remember to destroy resources at the end of each session to control costs.

---

## What's Next?

Once every check passes, you are ready for **Module 1 — Azure & Azure DevOps
Foundation**, where you will:

1. Create your Azure Service Principal for Terraform.
2. Set up the Azure DevOps organization and repositories.
3. Configure SSH authentication for Azure Repos.
4. Create the Azure Storage Account for Terraform remote state.
5. Write and apply your first Terraform module (VNet).

Proceed to [Module 1](MODULE-1-AZURE-DEVOPS-FOUNDATION.md).
