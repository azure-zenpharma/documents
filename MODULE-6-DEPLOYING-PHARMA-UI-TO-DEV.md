# Module 6 — Deploying Pharma-UI to Dev

> Bring everything together: run the CI pipeline, deploy pharma-ui to the DEV environment via ArgoCD, and verify it end-to-end in a browser.
> Estimated time: 1–2 hours.

---

## 6.1 Pre-Deployment Checklist

In Modules 1–5, you built every piece of the pipeline independently: infrastructure, CI pipelines, Helm charts, ArgoCD configuration, and External Secrets. Before deploying for the first time, verify that **all** pieces are in place and healthy.

Work through each check below. If any check fails, go back to the relevant module and fix it before proceeding.

### Check 1: AKS Cluster Is Running

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                                STATUS   ROLES    AGE   VERSION
aks-default-12345678-vmss000000     Ready    agent    1h    v1.29.x
aks-default-12345678-vmss000001     Ready    agent    1h    v1.29.x
```

You should see 2–3 nodes in `Ready` status. If not:

```bash
az aks get-credentials \
  --resource-group pharma-dev-rg \
  --name pharma-dev-aks \
  --overwrite-existing
```

### Check 2: Cluster Prerequisites

```bash
# NGINX Ingress Controller
kubectl get pods -n ingress-nginx

# ArgoCD
kubectl get pods -n argocd

# External Secrets Operator
kubectl get pods -n external-secrets
```

**Expected output (NGINX Ingress):**
```
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-nginx-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          1h
```

**Expected output (ArgoCD):**
```
NAME                                               READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                    1/1     Running   0          1h
argocd-repo-server-xxxxxxxxxx-xxxxx               1/1     Running   0          1h
argocd-server-xxxxxxxxxx-xxxxx                    1/1     Running   0          1h
```

**Expected output (External Secrets Operator):**
```
NAME                                                READY   STATUS    RESTARTS   AGE
external-secrets-xxxxxxxxxx-xxxxx                   1/1     Running   0          1h
external-secrets-cert-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          1h
external-secrets-webhook-xxxxxxxxxx-xxxxx           1/1     Running   0          1h
```

All pods must be `Running` with `1/1` ready. If any are in `CrashLoopBackOff` or `Pending`, revisit Module 3.

### Check 3: External Secrets Are Synced

```bash
kubectl get externalsecret -n dev
```

**Expected output:**
```
NAME             STORE            REFRESH INTERVAL   STATUS         READY
db-credentials   azure-keyvault   1h                 SecretSynced   True
jwt-secret       azure-keyvault   1h                 SecretSynced   True
```

Both must show `SecretSynced` and `True`. If not, check the ClusterSecretStore and Workload Identity configuration (Module 3.5).

### Check 4: Key Vault Secrets Exist

```bash
az keyvault secret list \
  --vault-name pharma-dev-kv \
  --query "[].name" \
  --output tsv
```

**Expected output:**
```
pharma-dev-db-host
pharma-dev-db-password
pharma-dev-db-username
pharma-dev-jwt-secret
```

### Check 5: ACR Is Accessible and AKS Is Integrated

```bash
# List ACR
az acr list \
  --query "[].{name:name,loginServer:loginServer}" \
  --output table

# Verify AKS can pull from ACR
az aks check-acr \
  --name pharma-dev-aks \
  --resource-group pharma-dev-rg \
  --acr pharmadevacr.azurecr.io
```

**Expected output:**
```
[2024-01-15 10:00:00] Your cluster can pull images from pharmadevacr.azurecr.io!
```

### Check 6: GitOps Repo Has All Required Files

The CI pipeline and ArgoCD both read from the **remote** gitops repo in Azure Repos — not your local copy. Run this to verify all required files are present:

```bash
cd ~/devops/azure-zenpharma/gitops

echo "=== Helm Chart ==="
for f in helm-charts/Chart.yaml \
         helm-charts/values.yaml \
         helm-charts/templates/_helpers.tpl \
         helm-charts/templates/deployment.yaml \
         helm-charts/templates/service.yaml \
         helm-charts/templates/ingress.yaml \
         helm-charts/templates/configmap.yaml \
         helm-charts/templates/serviceaccount.yaml \
         helm-charts/templates/hpa.yaml; do
  [ -f "$f" ] && echo "  ✓ $f" || echo "  ✗ MISSING: $f"
done

echo ""
echo "=== Dev Environment ==="
for f in envs/dev/values-pharma-ui.yaml \
         argocd/apps/dev/pharma-ui-app.yaml \
         argocd/projects/pharma-project.yaml \
         k8s/namespaces.yaml; do
  [ -f "$f" ] && echo "  ✓ $f" || echo "  ✗ MISSING: $f"
done

echo ""
echo "=== Git Status ==="
git status --short
git log --oneline -3
```

Make sure all files are committed and pushed to Azure Repos (not just saved locally).

### Check 7: ArgoCD Has the GitOps Repo Registered

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
sleep 2

# Get admin password
ARGOCD_PASS=$(kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d)

# Login
argocd login localhost:8080 \
  --username admin \
  --password "$ARGOCD_PASS" \
  --insecure

# Check repos
argocd repo list
```

**Expected output:**
```
TYPE  NAME  REPO                                                                              INSECURE  OCI    LFS    CREDS  STATUS      MESSAGE
git         https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops     false     false  false  true   Successful
```

If the repo is missing or shows an error, proceed to section 6.2.

---

## 6.2 Bootstrap ArgoCD

ArgoCD is installed and running (Module 3.3), but it may not yet have the gitops repo registered or the pharma AppProject configured. This section ensures both are in place.

### Step 1: Create Azure DevOps PAT for ArgoCD

ArgoCD needs read-only access to the private `gitops` repository in Azure Repos.

1. Open **Azure DevOps** at `https://dev.azure.com/azure-zenpharma`
2. Click your **profile picture** (top right) → **Personal access tokens**
3. Click **+ New Token**
4. Configure:
   - **Name:** `argocd-gitops-read`
   - **Organization:** `azure-zenpharma`
   - **Expiration:** 90 days
   - **Scopes:** Custom defined
     - **Code:** Read ✓
5. Click **Create** and copy the token immediately

> **Why read-only?** ArgoCD only needs to clone the repo to read manifests. Write access would be a security risk — ArgoCD should not be able to modify the gitops repo.

### Step 2: Register the GitOps Repository in ArgoCD

```bash
# Create the Kubernetes secret with repo credentials
kubectl create secret generic zen-gitops-repo \
  --namespace argocd \
  --from-literal=type=git \
  --from-literal=url="https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops" \
  --from-literal=username="azure-zenpharma" \
  --from-literal=password="<your-pat-token>" \
  --dry-run=client -o yaml | kubectl apply -f -

# Label it so ArgoCD recognizes it as a repository credential
kubectl label secret zen-gitops-repo \
  argocd.argoproj.io/secret-type=repository \
  --namespace argocd \
  --overwrite
```

> **Why a Kubernetes Secret?** ArgoCD reads repository credentials from labeled Secrets in its namespace — this is ArgoCD's native credential management mechanism. The `--dry-run=client -o yaml | kubectl apply -f -` pattern is idempotent: it works whether the Secret already exists or not.

### Step 3: Create the pharma AppProject

The AppProject defines what ArgoCD is allowed to do — which repos it can pull from and which namespaces it can deploy to.

```bash
kubectl apply -f ~/devops/azure-zenpharma/gitops/argocd/projects/pharma-project.yaml
```

The manifest should look like this (from Module 5):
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

### Step 4: Access the ArgoCD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Then open **https://localhost:8080** in your browser.

> **Certificate warning:** ArgoCD uses a self-signed TLS certificate. Click "Advanced" → "Proceed to localhost" to bypass the browser warning.

**Login credentials:**
- Username: `admin`
- Password:
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret \
    -o jsonpath="{.data.password}" | base64 -d
  ```

Once logged in, verify:
- **Settings → Repositories**: Your gitops repo listed with a green ✓ connection status
- **Settings → Projects**: The `pharma` project visible

---

## 6.3 Setup External Secrets

> **If you already ran `03_setup_external_secrets.py` in Module 3**, skip to verification at the end of this section.

### Step 1: Create the dev Namespace

```bash
kubectl create namespace dev --dry-run=client -o yaml | kubectl apply -f -
```

### Step 2: Verify Workload Identity for ESO

Check that the ESO ServiceAccount has the Workload Identity annotation:

```bash
kubectl get serviceaccount external-secrets-wi \
  -n external-secrets \
  -o jsonpath='{.metadata.annotations}'
```

**Expected output:**
```json
{"azure.workload.identity/client-id":"<ESO_MANAGED_IDENTITY_CLIENT_ID>"}
```

If missing, apply the annotation:
```bash
ESO_CLIENT_ID=$(az identity show \
  --name pharma-dev-eso-identity \
  --resource-group pharma-dev-rg \
  --query clientId -o tsv)

kubectl annotate serviceaccount external-secrets-wi \
  --namespace external-secrets \
  azure.workload.identity/client-id="$ESO_CLIENT_ID" \
  --overwrite
```

### Step 3: Verify ClusterSecretStore

```bash
kubectl get clustersecretstore azure-keyvault
```

**Expected output:**
```
NAME              AGE   STATUS   CAPABILITIES   READY
azure-keyvault    1h    Valid    ReadWrite      True
```

If missing, apply it:
```bash
kubectl apply -f - <<EOF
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

### Step 4: Verify ExternalSecrets

```bash
kubectl get externalsecret -n dev
```

**Expected output:**
```
NAME             STORE            REFRESH INTERVAL   STATUS         READY
db-credentials   azure-keyvault   1h                 SecretSynced   True
jwt-secret       azure-keyvault   1h                 SecretSynced   True
```

If missing, apply them:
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
---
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

---

## 6.4 Initialize Database Schemas

The Azure Database for PostgreSQL Flexible Server was created by Terraform (Module 1.8), but the application schemas need to be created manually. This is a one-time setup step.

### Option 1: Direct Connection (if firewall allows)

```bash
# Get the PostgreSQL server hostname
PG_HOST=$(az postgres flexible-server list \
  --resource-group pharma-dev-rg \
  --query "[0].fullyQualifiedDomainName" -o tsv)

echo "PostgreSQL host: $PG_HOST"

# Connect and run schemas
psql "host=$PG_HOST port=5432 dbname=pharmadb user=pharmaadmin password=<your-password> sslmode=require" \
  -f ~/devops/azure-zenpharma/gitops/db-init/01-schemas.sql
```

### Option 2: Via a Temporary Pod

```bash
# Run a temporary PostgreSQL client pod
kubectl run psql-client \
  --rm -it \
  --image=postgres:15 \
  --namespace=dev \
  --env="PGPASSWORD=<your-password>" \
  -- psql "host=pharma-dev-postgres.postgres.database.azure.com \
           port=5432 \
           dbname=pharmadb \
           user=pharmaadmin \
           sslmode=require"
```

Once connected, run:
```sql
-- Paste the contents of db-init/01-schemas.sql
CREATE SCHEMA IF NOT EXISTS auth;
CREATE SCHEMA IF NOT EXISTS drug_catalog;
CREATE SCHEMA IF NOT EXISTS inventory;
CREATE SCHEMA IF NOT EXISTS manufacturing;
CREATE SCHEMA IF NOT EXISTS quality_control;
CREATE SCHEMA IF NOT EXISTS supplier;
CREATE SCHEMA IF NOT EXISTS notification;

-- Verify schemas
\dn
```

**Expected output:**
```
     List of schemas
      Name       |  Owner
-----------------+----------
 auth            | pharmaadmin
 drug_catalog    | pharmaadmin
 inventory       | pharmaadmin
 manufacturing   | pharmaadmin
 notification    | pharmaadmin
 public          | pg_database_owner
 quality_control | pharmaadmin
 supplier        | pharmaadmin
```

---

## 6.5 Run Pharma-UI CI Pipeline

### Step 1: Trigger the Pipeline

The CI pipeline runs automatically when you push to the `develop` branch. Trigger it now:

```bash
cd ~/devops/azure-zenpharma/frontend
git checkout develop

# Make a small change to trigger the pipeline
echo "# Azure deployment trigger $(date)" >> .azure-deploy-trigger
git add .azure-deploy-trigger
git commit -m "ci: trigger initial Azure pipeline run"
git push origin develop
```

### Step 2: Watch the Pipeline Run

1. Go to your Azure DevOps project: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. Click **Pipelines** in the left sidebar
3. Click on **ci-pharma-ui** (or the frontend CI pipeline)
4. You should see a new run triggered by your push
5. Click on the run to see the stages executing in sequence:
   - **Lint** — ESLint
   - **Test** — Jest with coverage
   - **CodeQuality** — SonarCloud
   - **Build** — React production bundle
   - **DockerBuildPush** — Docker build + Trivy scan + ACR push
   - **DeployDev** — Update gitops repo

**Expected pipeline duration:** 5–10 minutes

### Step 3: Verify Image in ACR

```bash
az acr repository show-tags \
  --name pharmadevacr \
  --repository pharma-ui \
  --output table
```

**Expected output:**
```
Result
-----------
latest
sha-a1b2c3d
```

### Step 4: Verify GitOps Repo Updated

```bash
cd ~/devops/azure-zenpharma/gitops
git pull origin main
cat envs/dev/values-pharma-ui.yaml | grep "tag:"
```

**Expected output:**
```
  tag: sha-a1b2c3d
```

The CI pipeline committed the new image tag directly to the gitops repo. ArgoCD will detect this change and sync automatically.

---

## 6.6 Deploy Pharma-UI via ArgoCD

### Option A: Apply the ArgoCD Application Manifest

```bash
kubectl apply -f ~/devops/azure-zenpharma/gitops/argocd/apps/dev/pharma-ui-app.yaml
```

The manifest (from Module 5.8):
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: pharma-ui
  namespace: argocd
spec:
  project: pharma
  source:
    repoURL: "https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"
    targetRevision: main
    path: helm-charts
    helm:
      valueFiles:
        - ../envs/dev/values-pharma-ui.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Option B: Use ArgoCD CLI

```bash
argocd app create pharma-ui \
  --project pharma \
  --repo "https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops" \
  --path helm-charts \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace dev \
  --helm-values ../envs/dev/values-pharma-ui.yaml \
  --sync-policy automated
```

### Watch the Sync

```bash
argocd app get pharma-ui --watch
```

**Expected output (after sync):**
```
Name:               argocd/pharma-ui
Project:            pharma
Server:             https://kubernetes.default.svc
Namespace:          dev
Health Status:      Healthy
Sync Status:        Synced to main (a1b2c3d)
```

---

## 6.7 Verify Deployment

### Step 1: Check ArgoCD UI

1. Open **https://localhost:8080** (with port-forward running)
2. The `pharma-ui` application should show:
   - **Status:** Synced ✓
   - **Health:** Healthy ✓
3. Click on the application to see the resource tree:
   - Deployment → ReplicaSet → Pod (Running)
   - Service
   - Ingress
   - ConfigMap

### Step 2: Verify Kubernetes Resources

```bash
# Check all resources in dev namespace
kubectl get all -n dev

# Expected output:
# NAME                             READY   STATUS    RESTARTS   AGE
# pod/pharma-ui-xxxxxxxxx-xxxxx    1/1     Running   0          2m

# NAME               TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
# service/pharma-ui  ClusterIP   10.0.100.123   <none>        80/TCP    2m

# NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
# deployment.apps/pharma-ui   1/1     1            1           2m
```

### Step 3: Get the External IP

The NGINX Ingress Controller exposes the application via an Azure Load Balancer:

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

**Expected output:**
```
20.50.100.123
```

> **Note:** It may take 2–3 minutes for Azure to provision the Load Balancer and assign a public IP after installing NGINX Ingress. If the output is empty, wait and retry.

Also check the Ingress resource:
```bash
kubectl get ingress -n dev
```

**Expected output:**
```
NAME        CLASS   HOSTS   ADDRESS         PORTS   AGE
pharma-ui   nginx   *       20.50.100.123   80      2m
```

### Step 4: Open in Browser

Navigate to `http://20.50.100.123` in your browser.

You should see the **ZenPharma login page**:
- Username: `admin`
- Password: `changeme`

> **Note:** API calls will fail if the backend microservices are not yet deployed (Module 7). The frontend will load and render, but all data requests will return errors — this is expected at this stage.

### Step 5: Check Pod Logs

```bash
kubectl logs -n dev deployment/pharma-ui
```

**Expected output (last few lines):**
```
/docker-entrypoint.sh: Configuration complete; ready for start up
2024/01/15 10:00:00 [notice] 1#1: start worker processes
```

No errors should appear in the Nginx logs.

---

## Troubleshooting

### Image Pull Error (ErrImagePull / ImagePullBackOff)

```bash
kubectl describe pod -n dev -l app.kubernetes.io/name=pharma-ui
```

Check the Events section. If you see `unauthorized: authentication required`:

```bash
# Verify ACR integration with AKS
az aks check-acr \
  --name pharma-dev-aks \
  --resource-group pharma-dev-rg \
  --acr pharmadevacr.azurecr.io

# Re-attach ACR if needed
az aks update \
  --name pharma-dev-aks \
  --resource-group pharma-dev-rg \
  --attach-acr pharmadevacr
```

### 503 Service Unavailable

The Ingress exists but the backend returns 503:
```bash
# Check if the Service exists
kubectl get svc -n dev pharma-ui

# Check if the pod is running
kubectl get pods -n dev -l app.kubernetes.io/name=pharma-ui

# Check readiness probe
kubectl describe pod -n dev -l app.kubernetes.io/name=pharma-ui | grep -A 10 "Readiness"
```

### ExternalSecret Not Syncing

```bash
kubectl describe externalsecret db-credentials -n dev
```

Look at the Events section. Common causes:
- **`SecretSyncedError: could not get secret`** — Key Vault secret name mismatch. Verify with `az keyvault secret list --vault-name pharma-dev-kv`
- **`Failed to get credentials`** — Workload Identity not configured. Check the ESO ServiceAccount annotation

### ArgoCD Sync Failing

```bash
argocd app get pharma-ui
```

Common causes:
- **`ComparisonError: failed to load target state`** — Gitops repo not accessible. Check repo credentials in ArgoCD Settings
- **`Namespace dev not found`** — Apply `k8s/namespaces.yaml` first
- **`Helm values file not found`** — Verify `envs/dev/values-pharma-ui.yaml` is pushed to Azure Repos

---

## Module 6 Summary

| What We Did | Details |
|------------|---------|
| **Pre-deployment verification** | Verified AKS, prerequisites, External Secrets, ACR, gitops repo |
| **ArgoCD bootstrapped** | Registered Azure Repos gitops repo, created pharma AppProject |
| **External Secrets** | Verified ClusterSecretStore + ExternalSecrets syncing from Key Vault |
| **Database schemas** | Initialized per-service schemas in PostgreSQL Flexible Server |
| **CI pipeline run** | Azure Pipelines built Docker image, pushed to ACR, updated gitops |
| **ArgoCD deployment** | Applied Application manifest, ArgoCD synced deployment to AKS |
| **Verified end-to-end** | Pharma-UI accessible via NGINX Ingress external IP in browser |

| Tag | Repos |
|-----|-------|
| `module-6.1-argocd-bootstrap` | infra |
| `module-6.2-external-secrets` | infra |
| `module-6.5-pharma-ui-deployed` | gitops |
| `module-6.6-first-deployment-verified` | all repos |

> **Next:** [Module 7 — Dockerize & Deploy Backend Microservices](MODULE-7-DOCKERIZE-AND-DEPLOY-BACKEND-MICROSERVICES.md)
