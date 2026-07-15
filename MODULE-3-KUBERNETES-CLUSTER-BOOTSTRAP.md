# Module 3 — Kubernetes Cluster Bootstrap

> Recreate infrastructure and install cluster prerequisites: NGINX Ingress Controller, ArgoCD, and External Secrets Operator.
> Estimated time: 1.5–2 hours.

---

## 3.1 Recreate Infrastructure

At the end of Module 2, we destroyed all Azure infrastructure to avoid unnecessary costs. Now we need it back. This section brings the AKS cluster, VNet, PostgreSQL Flexible Server, ACR, Managed Identities, and Key Vault resources back online.

> **Why did we destroy and recreate?**
> - **Cost savings:** An AKS cluster incurs costs for the underlying VM Scale Set nodes (the AKS control plane itself is free). Leaving nodes running between course sessions wastes money.
> - **Clean state:** Recreating from scratch proves that our Terraform code is fully reproducible. If you can destroy and recreate without manual fixes, your infrastructure-as-code is truly declarative.
> - **Course progression:** Module 1 taught local Terraform. Module 2 taught CI/CD-driven Terraform via Azure Pipelines. Now we start fresh to focus on what runs *inside* the cluster.

### Step 1: Re-Run Terraform Apply

You have two options — pick whichever you used in Module 2.

**Option A: Azure Pipelines (recommended)**

1. Go to your `infra` repository in Azure DevOps
2. Click **Pipelines** in the left sidebar
3. Select the **Terraform Infrastructure** pipeline
4. Click **Run pipeline**
5. Select the `main` branch, ensure `action` is set to `apply`
6. Click **Run** → Approve in the `dev` environment gate
7. Wait for the pipeline to complete (10–15 minutes)

**Option B: Local Terraform**

```bash
cd ~/devops/zenpharma/infra/envs/dev
terraform init
terraform plan
terraform apply
```

Type `yes` when prompted. This takes 10–15 minutes.

### Step 2: Configure kubectl

Once infrastructure is up, point your local `kubectl` at the new cluster:

```bash
az aks get-credentials --resource-group pharma-dev-rg --name pharma-dev-aks
```

> **What does this command do?**
> It adds a new context to your `~/.kube/config` file. This context tells `kubectl` how to authenticate with the AKS cluster using your Azure AD credentials. Every `kubectl` command you run after this will target the AKS cluster. Unlike AWS EKS (which uses an IAM authenticator binary), AKS integrates directly with Azure AD — `az aks get-credentials` configures everything in one step.

### Step 3: Verify

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                                STATUS   ROLES    AGE   VERSION
aks-system-xxxxx-vmss000000        Ready    <none>   5m    v1.30.x
aks-system-xxxxx-vmss000001        Ready    <none>   5m    v1.30.x
aks-system-xxxxx-vmss000002        Ready    <none>   5m    v1.30.x
```

You should see 2–3 nodes in `Ready` status. AKS node names follow the pattern `aks-<nodepool>-<id>-vmss<index>`. If the nodes show `NotReady`, wait a few minutes — they are still bootstrapping.

> **No tag needed** — this step has no code changes.

---

## 3.2 Add Bootstrap Scripts to the Infra Repo

The infra repo needs a set of Python scripts that automate cluster setup tasks (installing Helm charts, configuring ArgoCD, setting up External Secrets). These scripts are provided as part of the course materials.

### Step 1: Create the Scripts Directory

```bash
cd ~/devops/zenpharma/infra
git checkout -b feat/bootstrap-scripts
mkdir -p scripts
```

### Step 2: Copy the Scripts

Copy all 6 scripts from the course reference materials into your infra repo:

```bash
cp /path/to/course-materials/scripts/01_install_prerequisites.py scripts/
cp /path/to/course-materials/scripts/02_bootstrap_argocd.py scripts/
cp /path/to/course-materials/scripts/03_setup_external_secrets.py scripts/
cp /path/to/course-materials/scripts/04_run_pipeline.py scripts/
cp /path/to/course-materials/scripts/05_deploy_services.py scripts/
cp /path/to/course-materials/scripts/06_verify_deployment.py scripts/
```

> **Note:** Replace `/path/to/course-materials/scripts/` with the actual location where the course instructor has provided these files. They may be available as a downloadable zip or in a shared repository.

### Step 3: Verify and Push

```bash
ls scripts/
# Expected: 01_install_prerequisites.py  02_bootstrap_argocd.py  03_setup_external_secrets.py
#           04_run_pipeline.py  05_deploy_services.py  06_verify_deployment.py

cd ~/devops/zenpharma/infra
git add scripts
git commit -m "Adding bootstrap scripts"
git push origin feat/bootstrap-scripts
```

Raise a pull request in Azure Repos to merge changes onto main. As we are doing changes outside of `envs/dev` and `modules/`, it will not trigger the Terraform pipeline.

> **Tag `infra` repo: `module-3.2-bootstrap-scripts`**
> ```bash
> cd ~/devops/zenpharma/infra
> git tag -a module-3.2-bootstrap-scripts -m "Module 3.2: Add bootstrap scripts to infra repo"
> git push origin module-3.2-bootstrap-scripts
> ```

### Understanding the Bootstrap Scripts

Now let's understand what each script does. There are 6 scripts, each handling a distinct stage of cluster setup:

| # | Script | Purpose | Run in This Module? |
|---|--------|---------|---------------------|
| 1 | `01_install_prerequisites.py` | Installs NGINX Ingress Controller, ArgoCD, External Secrets Operator via Helm | Yes |
| 2 | `02_bootstrap_argocd.py` | Registers the gitops repo in ArgoCD, creates the pharma AppProject | Yes |
| 3 | `03_setup_external_secrets.py` | Creates ClusterSecretStore and ExternalSecret resources for secret syncing | Yes |
| 4 | `04_run_pipeline.py` | Triggers Azure Pipelines CI pipelines to build Docker images | No (Module 4+) |
| 5 | `05_deploy_services.py` | Creates ArgoCD Application resources to deploy services | No (Module 5+) |
| 6 | `06_verify_deployment.py` | Runs health checks on all deployed services | No (Module 5+) |

> **Why are there 6 separate scripts instead of one big script?**
> - **Sequential dependencies:** Each script depends on the previous one completing. You cannot register a repo in ArgoCD (script 02) until ArgoCD is installed (script 01). You cannot deploy services (script 05) until images are built (script 04).
> - **Partial re-runs:** If script 03 fails, you can fix the issue and re-run just script 03. You don't need to reinstall ArgoCD.
> - **Course modularity:** We teach cluster setup (scripts 01–03) separately from application deployment (scripts 04–06). Students can checkpoint their progress between scripts.

### Script Dependency Chain

```
01_install_prerequisites.py     ← Helm charts: NGINX Ingress, ArgoCD, ESO
         │
         ▼
02_bootstrap_argocd.py          ← Registers gitops repo, creates AppProject
         │
         ▼
03_setup_external_secrets.py    ← Creates ClusterSecretStore, ExternalSecrets
         │
         ▼
04_run_pipeline.py              ← Triggers CI builds (Docker images → ACR)
         │
         ▼
05_deploy_services.py           ← Creates ArgoCD Applications
         │
         ▼
06_verify_deployment.py         ← Health checks everything
```

In this module, we run scripts **01, 02, and 03**. By the end, the cluster will have all the "plumbing" in place — but no applications deployed yet.

> **No tag needed** — this is conceptual context.

---

## 3.3 Install Cluster Prerequisites

This section installs three critical Kubernetes add-ons using Helm charts. We will walk through each installation manually first so you understand every command, then introduce the script that automates all of it.

### Understanding What We're Installing

| Tool | Problem It Solves |
|------|------------------|
| **NGINX Ingress Controller** | Kubernetes `Ingress` resources need to become real Azure Load Balancers that route external traffic to pods |
| **ArgoCD** | Kubernetes manifests in your gitops repo need to be automatically synced to the cluster |
| **External Secrets Operator** | Secrets stored in Azure Key Vault need to appear as native Kubernetes Secrets |

### Step 1: Add Helm Repositories

Before installing any charts, you need to register the Helm repositories that host them:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add external-secrets https://charts.external-secrets.io
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

> **What is a Helm chart?**
> A Helm chart is a package of pre-configured Kubernetes manifests. Instead of writing dozens of YAML files for Deployments, Services, ServiceAccounts, RBAC rules, etc., you install a chart with a single command. The chart author handles the complexity; you just provide configuration values (like load balancer annotations or Key Vault URLs).

### Step 2: Install NGINX Ingress Controller (Manual)

```bash
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz \
  --wait --timeout 5m
```

**What each flag does:**

- `--namespace ingress-nginx` — installs the controller in its own namespace, keeping it isolated from application workloads.
- `--create-namespace` — creates the namespace if it does not exist.
- `controller.service.annotations."service.beta.kubernetes.io/azure-load-balancer-health-probe-request-path"=/healthz` — tells the Azure Load Balancer to check `/healthz` for health probes. Without this, the LB defaults to checking TCP connectivity, which may not accurately reflect the controller's readiness.
- `--wait --timeout 5m` — Helm waits up to 5 minutes for all pods to reach `Running` before returning.

> **NGINX Ingress Controller vs AWS ALB Controller — what's the difference?**
>
> In the AWS version of this course, we installed the **AWS Load Balancer Controller**. That controller watches for `Ingress` resources and calls the AWS API to create Application Load Balancers (ALBs). It requires IRSA (IAM Roles for Service Accounts) to get AWS permissions to create those load balancers.
>
> On Azure, we use the **NGINX Ingress Controller** instead. The architecture is fundamentally different:
>
> | Aspect | AWS ALB Controller | NGINX Ingress Controller (Azure) |
> |--------|-------------------|----------------------------------|
> | **How it works** | Watches `Ingress` resources, calls AWS API to create ALBs | Runs NGINX inside a pod, acts as a reverse proxy |
> | **Load Balancer creation** | Controller creates ALBs via AWS API (requires IAM permissions) | AKS automatically creates an Azure Load Balancer when the NGINX Service of type `LoadBalancer` is created |
> | **IAM/Identity needed** | Yes — IRSA role required for the controller | No — AKS handles LB creation natively via the cloud provider integration |
> | **Traffic flow** | Client → ALB → Pod (ALB routes directly) | Client → Azure LB → NGINX Pod → Application Pod |
> | **IngressClass** | `alb` | `nginx` |
>
> **Why doesn't Azure need an IAM role for the ingress controller?**
> When you install the NGINX Ingress Controller, it creates a Kubernetes `Service` of type `LoadBalancer`. AKS has a built-in cloud-controller-manager that watches for `LoadBalancer` services and automatically provisions an Azure Load Balancer in your resource group. This is a native AKS feature — no additional identity or permissions are needed. The NGINX pod itself is just a reverse proxy; it does not call any Azure APIs.

Verify the controller is running:

```bash
kubectl get pods -n ingress-nginx
```

**Expected output:**
```
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
```

Verify the Azure Load Balancer was created by checking the external IP:

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

**Expected output:**
```
NAME                       TYPE           CLUSTER-IP     EXTERNAL-IP     PORT(S)                      AGE
ingress-nginx-controller   LoadBalancer   10.0.xxx.xxx   20.xx.xx.xx     80:3xxxx/TCP,443:3xxxx/TCP   2m
```

The `EXTERNAL-IP` column should show a public IP address. If it shows `<pending>`, wait a minute — Azure is provisioning the load balancer. This IP is the entry point for all ingress traffic to your cluster.

### Step 3: Install ArgoCD (Manual)

```bash
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --wait --timeout 10m
```

After installation, retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Save this password** — you will need it in the next section.

> **What is ArgoCD?**
> ArgoCD is a GitOps continuous delivery tool. It watches a Git repository (your `gitops` repo) and continuously compares the desired state (YAML files in the repo) with the actual state (what is running in the cluster). If they differ, ArgoCD syncs the cluster to match the repo. This means deploying is as simple as merging a PR — no `kubectl apply` needed.
>
> ArgoCD is cloud-agnostic. The installation is identical on AWS EKS and Azure AKS — it runs entirely inside Kubernetes and does not interact with cloud provider APIs.

### Step 4: Install External Secrets Operator (Manual)

```bash
helm upgrade --install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace \
  --set installCRDs=true \
  --wait --timeout 5m
```

> **What is the External Secrets Operator (ESO)?**
> ESO watches for `ExternalSecret` custom resources in your cluster. Each `ExternalSecret` says "fetch key X from Azure Key Vault and create a Kubernetes Secret with that value." ESO does the fetching automatically, refreshing on a schedule (we use `1h`). This way, no one needs to manually create Kubernetes Secrets or copy passwords around — Terraform puts secrets into Azure Key Vault, and ESO syncs them into the cluster.
>
> Like ArgoCD, the ESO Helm chart installation is identical across cloud providers. The difference is in the *provider configuration* — which we set up in section 3.5 using a `ClusterSecretStore` that points to Azure Key Vault instead of AWS Secrets Manager.

### Verify All Three Installations

```bash
kubectl get pods -n ingress-nginx
kubectl get pods -n argocd
kubectl get pods -n external-secrets
```

**Expected output (NGINX Ingress Controller):**
```
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
```

**Expected output (ArgoCD):**
```
NAME                                               READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          3m
argocd-applicationset-controller-xxxxxxxxxx-xxxxx  1/1     Running   0          3m
argocd-dex-server-xxxxxxxxxx-xxxxx                 1/1     Running   0          3m
argocd-notifications-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          3m
argocd-redis-xxxxxxxxxx-xxxxx                      1/1     Running   0          3m
argocd-repo-server-xxxxxxxxxx-xxxxx                1/1     Running   0          3m
argocd-server-xxxxxxxxxx-xxxxx                     1/1     Running   0          3m
```

**Expected output (External Secrets Operator):**
```
NAME                                                READY   STATUS    RESTARTS   AGE
external-secrets-xxxxxxxxxx-xxxxx                   1/1     Running   0          2m
external-secrets-cert-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
external-secrets-webhook-xxxxxxxxxx-xxxxx           1/1     Running   0          2m
```

All pods should show `Running` with `1/1` ready. If any pod shows `CrashLoopBackOff` or `Error`, check its logs:

```bash
kubectl logs <pod-name> -n <namespace>
```

### Step 5: The Automated Way — Using the Script

> **Why use a script?** In the steps above, you ran each command manually. This is great for learning, but in practice you'd run these commands every time you recreate the cluster (which we do between modules). The `01_install_prerequisites.py` script automates all of the above — Helm repos, NGINX Ingress, ArgoCD, ESO — in a single run with input prompts and verification built in.

```bash
cd ~/devops/zenpharma
python3 infra/scripts/01_install_prerequisites.py
```

The script will ask you for 2 values:

| Input | Default / How to Find |
|-------|----------------------|
| **AKS cluster name** | `pharma-dev-aks` |
| **Resource group** | `pharma-dev-rg` |

> **Notice how much simpler this is compared to AWS?** The AWS version required 4 inputs (cluster name, region, VPC ID, ALB role ARN) because the ALB Controller needs cloud-specific configuration. The NGINX Ingress Controller does not need any Azure-specific values — AKS handles load balancer creation natively. The script also displays the ArgoCD admin password and runs pod verification automatically.

---

## 3.4 Bootstrap ArgoCD

ArgoCD is installed and running, but it doesn't know where to look for Kubernetes manifests. We need to:

1. Register the gitops repository so ArgoCD can clone it
2. Create the `pharma` AppProject so ArgoCD knows which namespaces and repos are allowed

### Understanding What We Need to Configure

ArgoCD uses two key concepts here:

- **Repository registration:** ArgoCD needs credentials to clone your private `gitops` repo in Azure Repos. You provide these via a labeled Kubernetes Secret in the `argocd` namespace.
- **AppProject:** A security boundary that defines which repos ArgoCD can pull from and which namespaces it can deploy to.

### Step 1: Create an Azure DevOps Personal Access Token (PAT)

ArgoCD needs read access to your private `gitops` repository. You provide this via an Azure DevOps Personal Access Token.

**How to create a PAT:**

1. Go to https://dev.azure.com/azure-zenpharma
2. Click the **User Settings** icon (person with gear) in the top-right corner
3. Select **Personal access tokens**
4. Click **+ New Token**
5. **Name:** `argocd-gitops-read`
6. **Organization:** `azure-zenpharma`
7. **Expiration:** 90 days (or your preference)
8. **Scopes:** Click **Custom defined**, then:
   - Under **Code**, check **Read**
   - This gives ArgoCD read-only access to repositories in the `zenpharma` project
9. Click **Create**
10. **IMPORTANT:** Copy the token immediately — you will not see it again

> **Azure DevOps PAT vs GitHub Fine-Grained Token — key differences:**
> - **Scope granularity:** GitHub fine-grained tokens can be scoped to a single repository. Azure DevOps PATs are scoped to an organization and project — you cannot limit a PAT to a single repo.
> - **Authentication method:** Both are used as password substitutes in HTTPS Git URLs. ArgoCD uses them the same way.
> - **URL format:** Azure Repos URLs include the organization name in the URL itself: `https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops`. This is different from GitHub's simpler `https://github.com/org/repo.git` format.

### Step 2: Register the GitOps Repository in ArgoCD (Manual)

Create a Kubernetes Secret containing the repository URL and credentials, then label it so ArgoCD recognizes it:

```bash
# Create the secret with repo credentials
kubectl create secret generic zen-gitops-repo \
  --namespace argocd \
  --from-literal=type=git \
  --from-literal=url=https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops \
  --from-literal=username=azure-zenpharma \
  --from-literal=password=<your-pat-token> \
  --dry-run=client -o yaml | kubectl apply -f -

# Label it so ArgoCD recognizes it as a repository
kubectl label secret zen-gitops-repo \
  argocd.argoproj.io/secret-type=repository \
  --namespace argocd \
  --overwrite
```

> **Why store credentials in a Kubernetes Secret?**
> ArgoCD reads repository credentials from labeled Secrets in its namespace. This is ArgoCD's native credential management mechanism. The Secret contains the PAT token, which ArgoCD uses to clone the private repository. The `--dry-run=client -o yaml | kubectl apply` pattern is an idempotent upsert — it works whether the Secret exists or not.

> **Why is `username` set to `azure-zenpharma`?**
> For Azure DevOps HTTPS Git authentication, the username can be any non-empty string — Azure DevOps ignores it and authenticates solely via the PAT token in the password field. By convention, we use the organization name. Some teams use a literal string like `pat` or their email address — all work equally well.

### Step 3: Create the pharma AppProject (Manual)

The AppProject defines what ArgoCD is allowed to do — which repos it can pull from and which namespaces it can deploy to. We haven't created this file in the gitops repo yet (that comes in Module 5), so let's apply it directly:

First, create the directory in your gitops repo:

```bash
mkdir -p ~/devops/zenpharma/gitops/argocd/projects
```

Create `~/devops/zenpharma/gitops/argocd/projects/pharma-project.yaml` with this content:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: pharma
  namespace: argocd
spec:
  description: Pharma microservices project

  sourceRepos:
    - "https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"

  destinations:
    - server: https://kubernetes.default.svc
      namespace: dev
    - server: https://kubernetes.default.svc
      namespace: qa
    - server: https://kubernetes.default.svc
      namespace: prod

  clusterResourceWhitelist:
    - group: "*"
      kind: "*"

  namespaceResourceWhitelist:
    - group: "*"
      kind: "*"
```

Now apply it:

```bash
kubectl apply -f ~/devops/zenpharma/gitops/argocd/projects/pharma-project.yaml
```

> **Note:** You may see a warning: `prefer a domain-qualified finalizer name`. This is harmless — Kubernetes is suggesting a naming convention, not reporting an error. The AppProject works fine.

**What this manifest does:**

- **`sourceRepos`** — ArgoCD can only pull from your gitops repo in Azure Repos. It cannot deploy from any other repository. Note the Azure DevOps URL format: `https://<org>@dev.azure.com/<org>/<project>/_git/<repo>`.
- **`destinations`** — ArgoCD can only deploy to `dev`, `qa`, and `prod` namespaces. It cannot touch `kube-system` or other critical namespaces.
- **`clusterResourceWhitelist`** and **`namespaceResourceWhitelist`** — Which Kubernetes resource types ArgoCD can create. `"*"` means all types.

> **Why an AppProject instead of using the default project?**
> - **Security boundary:** The `pharma` project restricts which repositories and namespaces ArgoCD Applications can use. An Application in this project cannot deploy to `kube-system` or pull from an unauthorized repo.
> - **Multi-tenancy:** In a shared cluster, each team gets their own AppProject with its own permissions. This prevents one team from accidentally deploying into another team's namespace.

Commit this file to the gitops repo via a feature branch and pull request:

```bash
cd ~/devops/zenpharma/gitops
git checkout -b feat/argocd-project
git add argocd/projects/pharma-project.yaml
git commit -m "feat: add ArgoCD pharma AppProject"
git push origin feat/argocd-project
```

Then create a pull request in Azure Repos. You can do this from the Azure DevOps web UI or using the Azure CLI:

```bash
az repos pr create \
  --organization https://dev.azure.com/azure-zenpharma \
  --project zenpharma \
  --repository gitops \
  --source-branch feat/argocd-project \
  --target-branch main \
  --title "feat: add ArgoCD pharma AppProject"
```

After review, complete (merge) the pull request:

```bash
az repos pr update \
  --organization https://dev.azure.com/azure-zenpharma \
  --project zenpharma \
  --id <pr-id> \
  --status completed
```

### Step 4: Access the ArgoCD UI

Open a port-forward to the ArgoCD server:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Then open your browser to: **https://localhost:8080**

> **Note:** Your browser will show a certificate warning because ArgoCD uses a self-signed TLS certificate. Click "Advanced" -> "Proceed to localhost" (or equivalent in your browser).

Log in with:
- **Username:** `admin`
- **Password:** The password displayed by `01_install_prerequisites.py` (from the previous section)

If you lost the password, retrieve it with:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

Once logged in, you should see:
- The ArgoCD dashboard with no applications yet
- Under **Settings -> Repositories**: your gitops repo listed with a green connection status
- Under **Settings -> Projects**: the `pharma` project

### Step 5: The Automated Way — Using the Script

> **Why use a script?** The manual steps above are straightforward, but the script packages them into a single run with input prompts, validation, and error handling. It does the same things: registers the repo as a labeled Secret and applies the AppProject manifest.

```bash
cd ~/devops/zenpharma
python3 infra/scripts/02_bootstrap_argocd.py
```

The script asks for 4 inputs:

| Input | What to Enter |
|-------|--------------|
| **Target environment** | Choose `dev` (option 1) |
| **GitOps repo URL** | `https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops` |
| **Azure DevOps username** | `azure-zenpharma` (or any non-empty string) |
| **Azure DevOps PAT token** | The token you created in Step 1 (input is hidden) |

> **Tag `gitops` repo: `module-3.4-argocd-bootstrap`**
> ```bash
> cd ~/devops/zenpharma/gitops
> git checkout main && git pull origin main
> git tag -a module-3.4-argocd-bootstrap -m "Module 3.4: ArgoCD bootstrapped with gitops repo"
> git push origin module-3.4-argocd-bootstrap
> ```

---

## 3.5 Setup External Secrets (Azure Key Vault)

The final bootstrap step wires up the External Secrets Operator to Azure Key Vault. After this, Kubernetes Secrets will be automatically created from the secrets that Terraform stored in Azure Key Vault (db-credentials and jwt-secret fields).

This is the **key difference** from the AWS version of this course. Instead of AWS Secrets Manager with IRSA, we use **Azure Key Vault** with **Workload Identity**. The concepts are the same, but the implementation details differ significantly.

### The Full Secret Chain

Understanding the end-to-end flow is critical:

```
Terraform (Module 1)                        External Secrets Operator              Pods
┌──────────────────────┐                   ┌──────────────────────────┐          ┌──────────┐
│ azurerm_key_vault_   │                   │ ExternalSecret CRD       │          │ Backend  │
│ secret               │ ── Stores in ──>  │ reads from Key Vault     │ ──────>  │ Service  │
│                      │    Azure Key      │ creates K8s Secret       │  mounts  │ reads    │
│ pharma-dev-kv:       │    Vault          │ in target namespace      │  as env  │ DB_HOST  │
│   pharma-dev-db-     │                   │                          │  vars    │ DB_PASS  │
│     username         │                   │                          │          │ JWT_SEC  │
│   pharma-dev-db-     │                   │                          │          │          │
│     password         │                   │                          │          │          │
│   pharma-dev-db-host │                   │                          │          │          │
│   pharma-dev-jwt-    │                   │                          │          │          │
│     secret           │                   │                          │          │          │
└──────────────────────┘                   └──────────────────────────┘          └──────────┘
```

> **Key Vault vs AWS Secrets Manager — a critical structural difference:**
>
> | Aspect | AWS Secrets Manager | Azure Key Vault |
> |--------|-------------------|-----------------|
> | **Secret structure** | Stores JSON objects (e.g., `{"username": "admin", "password": "abc123", "host": "db.example.com"}` as a single secret) | Stores individual key-value pairs (each field is its own secret) |
> | **How ESO references them** | One `remoteRef.key` + multiple `remoteRef.property` values to extract JSON fields | One `remoteRef.key` per secret — no `property` needed |
> | **Secret naming** | Hierarchical paths: `/pharma/dev/db-credentials` | Flat names with dashes: `pharma-dev-db-username` (Key Vault does not support `/` or `.` in secret names) |
> | **Auth mechanism** | IRSA (IAM Roles for Service Accounts) | Workload Identity (Federated Identity Credentials) |
>
> In the AWS version, we had one secret `/pharma/dev/db-credentials` containing a JSON object with `username`, `password`, and `host` fields. In Azure, each of those is a separate Key Vault secret: `pharma-dev-db-username`, `pharma-dev-db-password`, `pharma-dev-db-host`.

> **Why not just create Kubernetes Secrets directly with Terraform?**
> - **Separation of concerns:** Terraform manages Azure infrastructure. Kubernetes operators manage in-cluster state. Mixing the two creates tight coupling.
> - **Secret rotation:** If a password changes in Azure Key Vault, ESO automatically picks up the new value (every hour by default). With Terraform-created Secrets, you'd need to re-run Terraform and restart pods.
> - **No secrets in state files:** Terraform state files contain the values of everything Terraform manages. If Terraform created K8s Secrets directly, the secret values would be in the state file in plaintext.

### Step 1: Create the Target Namespace (Manual)

The ExternalSecrets will create Kubernetes Secrets in the `dev` namespace. Ensure it exists:

```bash
kubectl create namespace dev --dry-run=client -o yaml | kubectl apply -f -
```

### Step 2: Configure Workload Identity for ESO (Manual)

The External Secrets Operator needs Azure permissions to read secrets from Key Vault. On Azure, this is done via **Workload Identity** — the Azure equivalent of AWS IRSA.

> **Workload Identity vs IRSA — same concept, different implementation:**
>
> Both solve the same problem: giving a Kubernetes pod cloud provider permissions without storing static credentials. Here is how they compare:
>
> | Aspect | AWS IRSA | Azure Workload Identity |
> |--------|---------|------------------------|
> | **Identity type** | IAM Role | Azure Managed Identity |
> | **How the pod gets credentials** | Projected service account token volume (JWT) | Projected service account token volume (JWT) — same mechanism |
> | **Annotation on ServiceAccount** | `eks.amazonaws.com/role-arn=<role-arn>` | `azure.workload.identity/client-id=<client-id>` |
> | **Trust relationship** | IAM role trust policy references the OIDC provider + SA | Federated Identity Credential links OIDC issuer + SA to Managed Identity |
> | **OIDC Issuer** | EKS provides one per cluster | AKS provides one per cluster (enable with `--enable-oidc-issuer`) |
>
> The flow is conceptually identical:
> 1. Kubernetes pod presents its service account token (a JWT)
> 2. Cloud provider validates the JWT against the cluster's OIDC issuer
> 3. Cloud provider exchanges the JWT for short-lived cloud credentials
> 4. Pod uses those credentials to access cloud services (Key Vault / Secrets Manager)

**Step 2a: Create a Kubernetes ServiceAccount with Workload Identity annotation**

```bash
kubectl create serviceaccount external-secrets-wi \
  --namespace external-secrets
```

Now annotate it with the Managed Identity's client ID. First, look up the client ID:

```bash
az identity show \
  --name pharma-dev-eso-identity \
  --resource-group pharma-dev-rg \
  --query clientId -o tsv
```

This returns something like: `a1b2c3d4-e5f6-7890-abcd-ef1234567890`

Now annotate the service account:

```bash
kubectl annotate serviceaccount external-secrets-wi \
  --namespace external-secrets \
  azure.workload.identity/client-id=<ESO_MANAGED_IDENTITY_CLIENT_ID> \
  --overwrite
```

> **What does this annotation do?**
> The `azure.workload.identity/client-id` annotation tells the Azure Workload Identity webhook to inject Azure credentials into any pod that uses this service account. When a pod starts with this SA, the webhook automatically mounts a projected token volume and sets environment variables (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_FEDERATED_TOKEN_FILE`) that Azure SDK libraries use to authenticate.

**Step 2b: Create a Federated Identity Credential**

This is the trust link between the Kubernetes ServiceAccount and the Azure Managed Identity. It tells Azure AD: "when a JWT comes from this specific AKS cluster's OIDC issuer, for this specific service account, treat it as this Managed Identity."

First, get the AKS OIDC issuer URL:

```bash
az aks show \
  --resource-group pharma-dev-rg \
  --name pharma-dev-aks \
  --query oidcIssuerProfile.issuerUrl -o tsv
```

This returns something like: `https://eastus.oic.prod-aks.azure.com/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy/`

Now create the federated credential:

```bash
az identity federated-credential create \
  --name eso-federated-cred \
  --identity-name pharma-dev-eso-identity \
  --resource-group pharma-dev-rg \
  --issuer <AKS_OIDC_ISSUER_URL> \
  --subject system:serviceaccount:external-secrets:external-secrets-wi
```

**What each parameter does:**

- `--name eso-federated-cred` — a friendly name for this federated credential binding.
- `--identity-name pharma-dev-eso-identity` — the Azure Managed Identity that was created by Terraform in Module 1. This identity has a Key Vault access policy granting it `Get` and `List` permissions on secrets.
- `--issuer` — the AKS cluster's OIDC issuer URL. Azure AD uses this to validate the JWT tokens presented by pods.
- `--subject system:serviceaccount:external-secrets:external-secrets-wi` — the exact Kubernetes service account identity. The format is `system:serviceaccount:<namespace>:<sa-name>`. Only pods running as this specific SA can assume the Managed Identity.

> **Note:** If Terraform already created this federated credential in Module 1 (as part of the IAM module), this command may return an error saying it already exists. That is fine — the trust link is already in place.

### Step 3: Create the ClusterSecretStore (Manual)

The ClusterSecretStore tells ESO how to connect to Azure Key Vault:

```bash
kubectl apply -f - <<'EOF'
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: azure-keyvault
spec:
  provider:
    azurekv:
      authType: WorkloadIdentity
      vaultUrl: "https://pharma-dev-kv.vault.azure.net"
      serviceAccountRef:
        name: external-secrets-wi
        namespace: external-secrets
EOF
```

**What this manifest does:**

- **`provider.azurekv`** — tells ESO to use the Azure Key Vault provider (instead of AWS Secrets Manager, GCP Secret Manager, etc.).
- **`authType: WorkloadIdentity`** — tells ESO to authenticate using the Workload Identity mechanism (the annotated ServiceAccount with the federated credential we set up in Step 2).
- **`vaultUrl`** — the URL of the Azure Key Vault instance. This was created by Terraform in Module 1. All Key Vault URLs follow the pattern `https://<vault-name>.vault.azure.net`.
- **`serviceAccountRef`** — points to the ServiceAccount that has the Workload Identity annotation. ESO will use this SA's projected token to authenticate with Azure AD and access Key Vault.

> **ClusterSecretStore vs SecretStore:**
> A `ClusterSecretStore` is cluster-scoped, meaning ExternalSecrets in any namespace can reference it. A regular `SecretStore` would be namespace-scoped. We use `ClusterSecretStore` because we want ExternalSecrets in `dev`, `qa`, and `prod` namespaces to all use the same Key Vault connection.

### Step 4: Create ExternalSecrets (Manual)

Create the ExternalSecret resources that tell ESO which secrets to sync from Azure Key Vault into Kubernetes.

**ExternalSecret: db-credentials**

```bash
kubectl apply -f - <<'EOF'
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: dev
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-keyvault
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: DB_USERNAME
      remoteRef:
        key: pharma-dev-db-username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: pharma-dev-db-password
    - secretKey: SPRING_DATASOURCE_USERNAME
      remoteRef:
        key: pharma-dev-db-username
    - secretKey: SPRING_DATASOURCE_PASSWORD
      remoteRef:
        key: pharma-dev-db-password
    - secretKey: DB_HOST
      remoteRef:
        key: pharma-dev-db-host
EOF
```

**ExternalSecret: jwt-secret**

```bash
kubectl apply -f - <<'EOF'
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: jwt-secret
  namespace: dev
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-keyvault
    kind: ClusterSecretStore
  target:
    name: jwt-secret
    creationPolicy: Owner
  data:
    - secretKey: JWT_SECRET
      remoteRef:
        key: pharma-dev-jwt-secret
EOF
```

> **Notice how the `remoteRef` differs from the AWS version:**
>
> | AWS Secrets Manager | Azure Key Vault |
> |-------------------|-----------------|
> | `remoteRef.key: /pharma/dev/db-credentials` | `remoteRef.key: pharma-dev-db-username` |
> | `remoteRef.property: username` | *(no property needed)* |
>
> In AWS, one secret contained a JSON object with multiple fields, so we used `property` to extract individual fields. In Azure Key Vault, each field is already a separate secret, so `key` alone is sufficient. This is a fundamental structural difference — Key Vault's flat key-value model means each `data` entry maps 1:1 to a Key Vault secret.

> **Why are SPRING_DATASOURCE_USERNAME and DB_USERNAME both mapped from the same source?**
> Different backend services expect different environment variable names. The Java Spring Boot services expect `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`, while the Node.js services expect `DB_USERNAME` and `DB_PASSWORD`. By mapping both from the same Key Vault secret, one Kubernetes Secret serves all services without modification.

> **What does `refreshInterval: 1h` mean?**
> ESO will re-read the value from Azure Key Vault every hour. If someone rotates a database password in Key Vault, the Kubernetes Secret will be updated within an hour. For more frequent updates, you can lower this interval (e.g., `5m`), but each refresh is an Azure API call.

> **What does `creationPolicy: Owner` mean?**
> It means the ExternalSecret "owns" the Kubernetes Secret it creates. If you delete the ExternalSecret, the Kubernetes Secret is also deleted. This prevents orphaned Secrets from lingering in the cluster.

### Step 5: Verify Secrets are Synced

**Check the ClusterSecretStore:**
```bash
kubectl get clustersecretstore
```

**Expected output:**
```
NAME              AGE   STATUS   CAPABILITIES   READY
azure-keyvault    1m    Valid    ReadWrite       True
```

The `STATUS` should be `Valid` and `READY` should be `True`. If `STATUS` shows `InvalidProviderConfig` or `READY` is `False`, the Workload Identity setup from Step 2 is likely incorrect — check the federated credential and SA annotation.

**Check ExternalSecrets:**
```bash
kubectl get externalsecret -n dev
```

**Expected output:**
```
NAME              STORE            REFRESH INTERVAL   STATUS         READY
db-credentials    azure-keyvault   1h                 SecretSynced   True
jwt-secret        azure-keyvault   1h                 SecretSynced   True
```

Both should show `SecretSynced` and `True`.

**Check the Kubernetes Secrets that were created:**
```bash
kubectl get secrets -n dev
```

**Expected output:**
```
NAME              TYPE     DATA   AGE
db-credentials    Opaque   5      1m
jwt-secret        Opaque   1      1m
```

The `db-credentials` Secret has 5 data keys (`DB_USERNAME`, `DB_PASSWORD`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `DB_HOST`) and `jwt-secret` has 1 data key (`JWT_SECRET`).

**If ExternalSecrets show an error**, debug with:
```bash
kubectl describe externalsecret db-credentials -n dev
```

Look at the `Events` section at the bottom for error messages. Common issues:

| Error | Cause | Fix |
|-------|-------|-----|
| `could not get provider client` | Workload Identity not configured correctly | Verify SA annotation, federated credential, and OIDC issuer |
| `secret does not exist` | Key Vault secret name mismatch | Check secret names in Key Vault: `az keyvault secret list --vault-name pharma-dev-kv --query "[].name" -o tsv` |
| `access denied` | Managed Identity lacks Key Vault permissions | Verify Key Vault access policy: `az keyvault show --name pharma-dev-kv --query "properties.accessPolicies"` |

> **Where should these YAML manifests live?** In this module, we applied the ClusterSecretStore and ExternalSecret manifests directly via `kubectl apply`. In a production setup, you'd store them in the gitops repo (under `k8s/external-secrets/`) so ArgoCD manages them. For this course, applying them manually is simpler since they're cluster setup — not application deployments.

### Step 6: The Automated Way — Using the Script

> **Why use a script?** The manual steps above involve creating the namespace, creating and annotating the service account, creating the federated credential, applying the ClusterSecretStore and ExternalSecret manifests, and then polling to confirm secrets synced. The `03_setup_external_secrets.py` script does all of this in one run, plus it polls for sync status automatically (up to 90 seconds) and displays common failure causes if syncing fails.

```bash
cd ~/devops/zenpharma
python3 infra/scripts/03_setup_external_secrets.py
```

The script asks for 4 values:

| Input | Default / How to Find |
|-------|----------------------|
| **Target environment** | Choose `dev` (option 1) |
| **Resource group** | `pharma-dev-rg` |
| **Key Vault name** | `pharma-dev-kv`. Verify: `az keyvault list --resource-group pharma-dev-rg --query "[].name" -o tsv` |
| **ESO Managed Identity name** | Default: `pharma-dev-eso-identity`. Verify: `az identity list --resource-group pharma-dev-rg --query "[?contains(name, 'eso')].name" -o tsv` |

These are the same values you used in the manual steps above — the identity name and resource group are used to look up the client ID and create the federated credential, and the Key Vault name is used in the ClusterSecretStore.

> **No tag needed** — section 3.5 has no code committed to a repo (all kubectl runtime commands).

---

## 3.6 Destroy Infrastructure

Unlike Modules 1 and 2, we now have resources running **inside** the cluster that were created outside of Terraform — Helm charts (NGINX Ingress Controller, ArgoCD, External Secrets Operator), Kubernetes namespaces, and ExternalSecrets. These must be cleaned up **before** running `terraform destroy`, or Terraform will hang waiting for VNet subnets and network interfaces to be released.

### Step 1: Delete ExternalSecrets and ClusterSecretStore

```bash
kubectl delete externalsecret --all -n dev
kubectl delete clustersecretstore azure-keyvault
```

### Step 2: Uninstall Helm Charts

Remove in reverse order of installation:

```bash
helm uninstall external-secrets -n external-secrets
helm uninstall argocd -n argocd
helm uninstall ingress-nginx -n ingress-nginx
```

### Step 3: Delete Namespaces

```bash
kubectl delete namespace argocd external-secrets ingress-nginx dev --ignore-not-found
```

### Step 4: Verify No Azure Load Balancers Remain

The NGINX Ingress Controller creates an Azure Load Balancer via its `Service` of type `LoadBalancer`. When you uninstall the Helm chart, the Service is deleted, and AKS should automatically delete the associated Azure Load Balancer. Wait 2–3 minutes for cleanup to complete:

```bash
az network lb list \
  --resource-group MC_pharma-dev-rg_pharma-dev-aks_eastus \
  --query "[].name" -o tsv
```

> **Why `MC_pharma-dev-rg_pharma-dev-aks_eastus`?** AKS creates a managed resource group (prefixed with `MC_`) that contains the cluster's underlying infrastructure: VM Scale Sets, load balancers, public IPs, disks, etc. This resource group is managed by AKS — you should not create or delete resources in it manually. The load balancer created for the NGINX Ingress Service lives here, not in your `pharma-dev-rg` resource group.

If any non-default load balancers are listed (besides the internal `kubernetes` LB), wait and check again. **Do NOT proceed until external-facing load balancers are gone.**

> **Why?** Azure Load Balancers have associated public IP addresses and network interfaces. If these exist when Terraform deletes the AKS cluster and VNet, the deletion may stall with "resource has dependencies" errors. This is the Azure equivalent of the AWS ALB cleanup issue.

### Step 5: Run Terraform Destroy

**Option A: Azure Pipelines (recommended)**

1. Go to `infra` repo → **Pipelines** → **Terraform Infrastructure**
2. Click **Run pipeline**
3. Set `action` to `destroy`
4. Type `destroy` in the confirmation field
5. Click **Run** → Approve in the `dev` environment gate

**Option B: Local Terraform**

```bash
cd ~/devops/zenpharma/infra/envs/dev
terraform destroy
```

Type `yes` when prompted. This takes 10–15 minutes.

### Step 6: Verify Cleanup

```bash
az aks list --resource-group pharma-dev-rg --query "[].name" -o tsv
az postgres flexible-server list --resource-group pharma-dev-rg --query "[].name" -o tsv
az network vnet list --resource-group pharma-dev-rg --query "[].name" -o tsv
az keyvault list --resource-group pharma-dev-rg --query "[].name" -o tsv
```

All should return empty results.

> **Note about Key Vault soft delete:** By default, Azure Key Vault has soft-delete enabled. Even after `terraform destroy`, the Key Vault enters a "soft-deleted" state for 90 days. If you recreate infrastructure with the same Key Vault name, Terraform will recover the soft-deleted vault. This is usually fine, but if you need a truly clean slate: `az keyvault purge --name pharma-dev-kv`.

> **End of Module 3.** Infrastructure is destroyed. Recreate it before Module 4.

---

## Module 3 Summary

| What We Built | Details |
|--------------|---------|
| **AKS Cluster** | Recreated from Terraform (same as Module 1, now via Azure Pipelines or local apply) |
| **Bootstrap Scripts** | 6 Python scripts added to infra repo for automated cluster setup |
| **NGINX Ingress Controller** | Helm chart in `ingress-nginx` namespace, reverse proxy that routes Ingress traffic via Azure Load Balancer |
| **ArgoCD** | Helm chart in `argocd` namespace, GitOps CD controller with Azure Repos gitops repo registered |
| **External Secrets Operator** | Helm chart in `external-secrets` namespace, syncs Azure Key Vault into K8s Secrets |
| **Workload Identity** | ServiceAccount annotated with Managed Identity client ID, federated credential linking AKS OIDC to Azure AD |
| **ClusterSecretStore** | Connects ESO to Azure Key Vault via Workload Identity authentication |
| **ExternalSecrets** | `db-credentials` (5 keys) and `jwt-secret` (1 key) synced into the `dev` namespace |

### AWS vs Azure Comparison (Module 3)

| Aspect | AWS (Original Course) | Azure (This Course) |
|--------|----------------------|---------------------|
| **Ingress Controller** | AWS Load Balancer Controller (creates ALBs via AWS API) | NGINX Ingress Controller (reverse proxy + Azure LB auto-created) |
| **Ingress Identity** | IRSA role required for ALB Controller | No identity needed — AKS handles LB natively |
| **Secret Store** | AWS Secrets Manager | Azure Key Vault |
| **Secret Structure** | JSON objects (one secret = multiple fields) | Flat key-value pairs (one secret = one field) |
| **Pod Identity** | IRSA (IAM Roles for Service Accounts) | Workload Identity (Federated Identity Credentials) |
| **SA Annotation** | `eks.amazonaws.com/role-arn` | `azure.workload.identity/client-id` |
| **ESO Provider** | `aws` with `SecretsManager` service | `azurekv` with `WorkloadIdentity` authType |

| Tag | Repos |
|-----|-------|
| `module-3.2-bootstrap-scripts` | infra |
| `module-3.4-argocd-bootstrap` | gitops |

> **Next:** [Module 4 — Dockerize & Build CI/CD for Frontend](MODULE-4-DOCKERIZE-AND-BUILD-CICD-FOR-FRONTEND.md)
