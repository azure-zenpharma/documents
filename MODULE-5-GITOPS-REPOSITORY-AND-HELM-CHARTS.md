# Module 5 -- GitOps Repository & Helm Charts

**Estimated Time:** 2-3 hours

**Prerequisites:**
- Azure DevOps organization `azure-zenpharma` with project `zenpharma` created
- Frontend CI/CD pipeline working (Module 4)
- Azure Container Registry (ACR) provisioned
- Basic understanding of Kubernetes resources (Deployments, Services, Ingress)
- Helm CLI installed locally (`helm version` should return v3.x)

**Learning Objectives:**
- Design and implement a GitOps repository structure for multi-environment deployments
- Write Kubernetes namespace definitions for environment isolation
- Configure ArgoCD project and application manifests for Azure Repos
- Create database initialization scripts for Azure PostgreSQL
- Understand the transition from raw Kubernetes manifests to Helm charts
- Build a shared, reusable Helm chart with parameterized templates
- Create environment-specific values files for the Pharma-UI frontend
- Deploy ArgoCD Application manifests that point to Azure Repos

---

## 5.1 Create GitOps Repository Structure

The GitOps repository is the single source of truth for all Kubernetes deployments across all environments. ArgoCD watches this repository and ensures the cluster state matches what is defined here.

### Create the Repository

1. Go to Azure DevOps: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. Navigate to **Repos** > **Repos** (or **Files**)
3. At the top dropdown (which shows the current repo), click the dropdown
4. Click **+ New repository**
5. Repository name: `gitops`
6. Add a README: Yes
7. Click **Create**

### Clone the Repository

```bash
# Clone using HTTPS (Azure DevOps format)
git clone https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops
cd gitops
```

> **Note:** Azure DevOps repo URLs follow the format:
> `https://<org>@dev.azure.com/<org>/<project>/_git/<repo>`
> This is different from GitHub URLs.

### Directory Structure

Create the following directory structure:

```bash
mkdir -p argocd/{projects,applications/{dev,qa,prod}}
mkdir -p db-init
mkdir -p envs/{dev,qa,prod}
mkdir -p helm-charts/pharma-app/templates
mkdir -p k8s
```

The complete structure should look like:

```
gitops/
|-- README.md
|-- argocd/
|   |-- projects/
|   |   +-- pharma-project.yaml       # ArgoCD project definition
|   +-- applications/
|       |-- dev/
|       |   +-- pharma-ui.yaml        # ArgoCD app for DEV pharma-ui
|       |-- qa/
|       |   +-- pharma-ui.yaml        # ArgoCD app for QA pharma-ui
|       +-- prod/
|           +-- pharma-ui.yaml        # ArgoCD app for PROD pharma-ui
|-- db-init/
|   +-- 01-schemas.sql                # Database initialization SQL
|-- envs/
|   |-- dev/
|   |   +-- values-pharma-ui.yaml     # DEV Helm values for pharma-ui
|   |-- qa/
|   |   +-- values-pharma-ui.yaml     # QA Helm values for pharma-ui
|   +-- prod/
|       +-- values-pharma-ui.yaml     # PROD Helm values for pharma-ui
|-- helm-charts/
|   +-- pharma-app/
|       |-- Chart.yaml                # Helm chart metadata
|       |-- values.yaml               # Default values
|       +-- templates/
|           |-- _helpers.tpl          # Template helper functions
|           |-- deployment.yaml       # Deployment template
|           |-- service.yaml          # Service template
|           |-- ingress.yaml          # Ingress template (NGINX)
|           |-- configmap.yaml        # ConfigMap template
|           |-- hpa.yaml             # HorizontalPodAutoscaler template
|           +-- serviceaccount.yaml   # ServiceAccount template
+-- k8s/
    +-- namespaces.yaml               # Namespace definitions
```

### Why This Structure?

| Directory | Purpose | Who Modifies It |
|-----------|---------|-----------------|
| `argocd/` | ArgoCD configuration (projects, applications) | Platform/DevOps engineers |
| `db-init/` | Database schema initialization scripts | Database administrators, developers |
| `envs/` | Environment-specific Helm values | CI/CD pipelines (DEV), PRs (QA, PROD) |
| `helm-charts/` | Shared Helm chart templates | Developers (when adding new features requiring K8s changes) |
| `k8s/` | Raw Kubernetes manifests (namespaces, CRDs, etc.) | Platform/DevOps engineers |

The key design principle: **Helm templates are shared; values files are per-environment.** This means:
- One Deployment template serves DEV, QA, and PROD
- Environment differences (replica count, resource limits, image tags) are captured in values files
- Changes to the Deployment template affect all environments consistently

---

## 5.2 Add Kubernetes Namespace Definitions

Namespaces provide logical isolation between environments within the same Kubernetes cluster. Each environment (dev, qa, prod) gets its own namespace.

### Create Namespace Definitions

Create `k8s/namespaces.yaml`:

```yaml
# ============================================================
# Kubernetes Namespace Definitions
# ============================================================
# These namespaces isolate environments within the AKS cluster.
# Each namespace provides:
#   - Resource isolation (pods, services, configmaps)
#   - RBAC scoping (role bindings per namespace)
#   - Resource quotas (optional, per namespace)
#   - Network policy scoping (optional)
# ============================================================

---
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    environment: dev
    managed-by: argocd
    part-of: zenpharma

---
apiVersion: v1
kind: Namespace
metadata:
  name: qa
  labels:
    environment: qa
    managed-by: argocd
    part-of: zenpharma

---
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    environment: prod
    managed-by: argocd
    part-of: zenpharma
```

### Apply Namespaces

```bash
# Apply the namespace definitions to the AKS cluster
kubectl apply -f k8s/namespaces.yaml

# Verify
kubectl get namespaces
# Expected output should include: dev, qa, prod
```

### Optional: Resource Quotas

For production clusters, you may want to add resource quotas to prevent one environment from consuming all cluster resources:

```yaml
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "50"

---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: prod-quota
  namespace: prod
spec:
  hard:
    requests.cpu: "16"
    requests.memory: 32Gi
    limits.cpu: "32"
    limits.memory: 64Gi
    pods: "200"
```

---

## 5.3 Add ArgoCD Configuration

ArgoCD uses two key concepts:
- **Projects:** Define which repositories, clusters, and namespaces an application can use (security boundary)
- **Applications:** Define what to deploy, where to deploy it, and how to deploy it

### Create ArgoCD Project

The ArgoCD Project defines the security boundary for the ZenPharma applications. It specifies:
- Which Git repositories are allowed as sources
- Which Kubernetes clusters and namespaces are allowed as destinations
- Which Kubernetes resource types are allowed

Create `argocd/projects/pharma-project.yaml`:

```yaml
# ============================================================
# ArgoCD Project: ZenPharma
# ============================================================
# This project defines the security boundary for all
# ZenPharma applications. It restricts:
#   - Source repositories (only our gitops repo)
#   - Destination clusters and namespaces
#   - Allowed resource types
# ============================================================
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: zenpharma
  namespace: argocd
  # Finalizer ensures the project is not deleted while apps exist
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  description: "ZenPharma Application Project"

  # ── Source Repositories ──────────────────────────
  # Only allow deployments from our gitops repo in Azure Repos.
  # This prevents someone from creating an ArgoCD app that
  # deploys from an unauthorized repository.
  sourceRepos:
    - 'https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops'

  # ── Destinations ─────────────────────────────────
  # Allow deployments only to specific namespaces on the
  # in-cluster (local AKS) Kubernetes API server.
  destinations:
    - server: https://kubernetes.default.svc
      namespace: dev
    - server: https://kubernetes.default.svc
      namespace: qa
    - server: https://kubernetes.default.svc
      namespace: prod
    - server: https://kubernetes.default.svc
      namespace: argocd

  # ── Cluster Resource Whitelist ───────────────────
  # Allow the project to create cluster-scoped resources
  # (Namespaces are cluster-scoped, not namespace-scoped)
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace

  # ── Namespace Resource Whitelist ─────────────────
  # Allow all namespace-scoped resources.
  # In production, you might restrict this to specific kinds.
  namespaceResourceWhitelist:
    - group: ''
      kind: '*'
    - group: 'apps'
      kind: '*'
    - group: 'networking.k8s.io'
      kind: '*'
    - group: 'autoscaling'
      kind: '*'
    - group: 'batch'
      kind: '*'

  # ── Orphaned Resources ──────────────────────────
  # Warn about resources in managed namespaces that
  # are not tracked by any ArgoCD application
  orphanedResources:
    warn: true
```

### Key Differences from AWS Setup

| Aspect | AWS (CodeCommit/GitHub) | Azure (Azure Repos) |
|--------|------------------------|---------------------|
| Source repo URL | `https://github.com/org/repo` or CodeCommit URL | `https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops` |
| Authentication | SSH key or GitHub App | Azure DevOps PAT or SSH key |
| URL format | Standard Git URL | Azure DevOps-specific URL with organization prefix |

### Register Azure Repos with ArgoCD

ArgoCD needs credentials to access private Azure Repos repositories. You have two options:

**Option A: Using Azure DevOps PAT (Simpler)**

```bash
# Add the gitops repo to ArgoCD using a PAT
argocd repo add \
  https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops \
  --username azure-zenpharma \
  --password <YOUR_PAT> \
  --name gitops
```

**Option B: Using Kubernetes Secret (Declarative)**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: gitops-repo-creds
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
type: Opaque
stringData:
  type: git
  url: https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops
  username: azure-zenpharma
  password: <YOUR_PAT>
```

```bash
kubectl apply -f argocd-repo-secret.yaml
```

> **Security note:** In production, use Azure Key Vault with External Secrets Operator to manage the PAT, rather than hardcoding it in a Kubernetes Secret.

---

## 5.4 Add Database Initialization Script

The database initialization script creates the schema and tables needed by the backend microservices. This runs once during initial setup.

### Create Database Schema

Create `db-init/01-schemas.sql`:

```sql
-- ============================================================
-- ZenPharma Database Initialization Script
-- ============================================================
-- This script creates the database schemas and tables
-- required by the backend microservices.
--
-- Microservice-to-schema mapping:
--   auth-service       -> auth_schema
--   patient-service    -> patient_schema
--   medication-service -> medication_schema
--   inventory-service  -> inventory_schema
--   order-service      -> order_schema
--   billing-service    -> billing_schema
--   audit-service      -> audit_schema
--
-- Note: notification-service uses its own config, not this DB.
-- ============================================================

-- ──────────────────────────────────────────────
-- Schema: auth_schema
-- Used by: auth-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS auth_schema;

CREATE TABLE IF NOT EXISTS auth_schema.users (
    id              SERIAL PRIMARY KEY,
    username        VARCHAR(100) NOT NULL UNIQUE,
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'USER',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login      TIMESTAMP,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS auth_schema.roles (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(50) NOT NULL UNIQUE,
    description     VARCHAR(255),
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS auth_schema.user_roles (
    user_id         INTEGER REFERENCES auth_schema.users(id),
    role_id         INTEGER REFERENCES auth_schema.roles(id),
    PRIMARY KEY (user_id, role_id)
);

-- Insert default roles
INSERT INTO auth_schema.roles (name, description) VALUES
    ('ADMIN', 'System administrator with full access'),
    ('PHARMACIST', 'Licensed pharmacist'),
    ('TECHNICIAN', 'Pharmacy technician'),
    ('USER', 'Standard user with read access')
ON CONFLICT (name) DO NOTHING;

-- Insert default admin user (password: changeme - BCrypt hash)
INSERT INTO auth_schema.users (username, email, password_hash, role) VALUES
    ('admin', 'admin@zenpharma.com',
     '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy',
     'ADMIN')
ON CONFLICT (username) DO NOTHING;

-- ──────────────────────────────────────────────
-- Schema: patient_schema
-- Used by: patient-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS patient_schema;

CREATE TABLE IF NOT EXISTS patient_schema.patients (
    id              SERIAL PRIMARY KEY,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    date_of_birth   DATE NOT NULL,
    gender          VARCHAR(20),
    phone           VARCHAR(20),
    email           VARCHAR(255),
    address         TEXT,
    insurance_id    VARCHAR(100),
    allergies       TEXT[],
    medical_notes   TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_patients_name
    ON patient_schema.patients(last_name, first_name);
CREATE INDEX IF NOT EXISTS idx_patients_insurance
    ON patient_schema.patients(insurance_id);

-- ──────────────────────────────────────────────
-- Schema: medication_schema
-- Used by: medication-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS medication_schema;

CREATE TABLE IF NOT EXISTS medication_schema.medications (
    id              SERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    generic_name    VARCHAR(255),
    ndc_code        VARCHAR(20) UNIQUE,
    dosage_form     VARCHAR(100),
    strength        VARCHAR(100),
    manufacturer    VARCHAR(255),
    description     TEXT,
    requires_rx     BOOLEAN NOT NULL DEFAULT true,
    schedule        VARCHAR(10),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS medication_schema.drug_interactions (
    id              SERIAL PRIMARY KEY,
    drug_a_id       INTEGER REFERENCES medication_schema.medications(id),
    drug_b_id       INTEGER REFERENCES medication_schema.medications(id),
    severity        VARCHAR(20) NOT NULL,
    description     TEXT NOT NULL,
    UNIQUE(drug_a_id, drug_b_id)
);

CREATE INDEX IF NOT EXISTS idx_medications_name
    ON medication_schema.medications(name);
CREATE INDEX IF NOT EXISTS idx_medications_ndc
    ON medication_schema.medications(ndc_code);

-- ──────────────────────────────────────────────
-- Schema: inventory_schema
-- Used by: inventory-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS inventory_schema;

CREATE TABLE IF NOT EXISTS inventory_schema.inventory (
    id              SERIAL PRIMARY KEY,
    medication_id   INTEGER NOT NULL,
    batch_number    VARCHAR(100) NOT NULL,
    quantity        INTEGER NOT NULL DEFAULT 0,
    unit_cost       DECIMAL(10,2) NOT NULL,
    expiry_date     DATE NOT NULL,
    location        VARCHAR(100),
    reorder_level   INTEGER NOT NULL DEFAULT 10,
    reorder_qty     INTEGER NOT NULL DEFAULT 100,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS inventory_schema.inventory_transactions (
    id              SERIAL PRIMARY KEY,
    inventory_id    INTEGER REFERENCES inventory_schema.inventory(id),
    transaction_type VARCHAR(20) NOT NULL,
    quantity        INTEGER NOT NULL,
    reference_id    VARCHAR(100),
    notes           TEXT,
    created_by      VARCHAR(100),
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_inventory_medication
    ON inventory_schema.inventory(medication_id);
CREATE INDEX IF NOT EXISTS idx_inventory_expiry
    ON inventory_schema.inventory(expiry_date);
CREATE INDEX IF NOT EXISTS idx_inventory_transactions_inventory
    ON inventory_schema.inventory_transactions(inventory_id);

-- ──────────────────────────────────────────────
-- Schema: order_schema
-- Used by: order-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS order_schema;

CREATE TABLE IF NOT EXISTS order_schema.orders (
    id              SERIAL PRIMARY KEY,
    patient_id      INTEGER NOT NULL,
    prescriber_name VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    priority        VARCHAR(20) NOT NULL DEFAULT 'NORMAL',
    notes           TEXT,
    created_by      VARCHAR(100),
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS order_schema.order_items (
    id              SERIAL PRIMARY KEY,
    order_id        INTEGER REFERENCES order_schema.orders(id),
    medication_id   INTEGER NOT NULL,
    quantity        INTEGER NOT NULL,
    dosage          VARCHAR(100),
    frequency       VARCHAR(100),
    duration_days   INTEGER,
    status          VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    dispensed_at    TIMESTAMP,
    dispensed_by    VARCHAR(100)
);

CREATE INDEX IF NOT EXISTS idx_orders_patient
    ON order_schema.orders(patient_id);
CREATE INDEX IF NOT EXISTS idx_orders_status
    ON order_schema.orders(status);
CREATE INDEX IF NOT EXISTS idx_order_items_order
    ON order_schema.order_items(order_id);

-- ──────────────────────────────────────────────
-- Schema: billing_schema
-- Used by: billing-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS billing_schema;

CREATE TABLE IF NOT EXISTS billing_schema.invoices (
    id              SERIAL PRIMARY KEY,
    order_id        INTEGER NOT NULL,
    patient_id      INTEGER NOT NULL,
    subtotal        DECIMAL(10,2) NOT NULL,
    tax             DECIMAL(10,2) NOT NULL DEFAULT 0,
    discount        DECIMAL(10,2) NOT NULL DEFAULT 0,
    total           DECIMAL(10,2) NOT NULL,
    insurance_claim DECIMAL(10,2) DEFAULT 0,
    patient_due     DECIMAL(10,2) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    due_date        DATE,
    paid_at         TIMESTAMP,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS billing_schema.payments (
    id              SERIAL PRIMARY KEY,
    invoice_id      INTEGER REFERENCES billing_schema.invoices(id),
    amount          DECIMAL(10,2) NOT NULL,
    payment_method  VARCHAR(50) NOT NULL,
    reference_number VARCHAR(100),
    status          VARCHAR(50) NOT NULL DEFAULT 'COMPLETED',
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_invoices_order
    ON billing_schema.invoices(order_id);
CREATE INDEX IF NOT EXISTS idx_invoices_patient
    ON billing_schema.invoices(patient_id);
CREATE INDEX IF NOT EXISTS idx_invoices_status
    ON billing_schema.invoices(status);

-- ──────────────────────────────────────────────
-- Schema: audit_schema
-- Used by: audit-service
-- ──────────────────────────────────────────────
CREATE SCHEMA IF NOT EXISTS audit_schema;

CREATE TABLE IF NOT EXISTS audit_schema.audit_logs (
    id              SERIAL PRIMARY KEY,
    event_type      VARCHAR(100) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       VARCHAR(100),
    actor           VARCHAR(100) NOT NULL,
    action          VARCHAR(50) NOT NULL,
    details         JSONB,
    ip_address      VARCHAR(45),
    user_agent      TEXT,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_audit_event_type
    ON audit_schema.audit_logs(event_type);
CREATE INDEX IF NOT EXISTS idx_audit_entity
    ON audit_schema.audit_logs(entity_type, entity_id);
CREATE INDEX IF NOT EXISTS idx_audit_actor
    ON audit_schema.audit_logs(actor);
CREATE INDEX IF NOT EXISTS idx_audit_created
    ON audit_schema.audit_logs(created_at);

-- ──────────────────────────────────────────────
-- Verify setup
-- ──────────────────────────────────────────────
DO $$
BEGIN
    RAISE NOTICE 'Database initialization complete.';
    RAISE NOTICE 'Schemas created: auth_schema, patient_schema, medication_schema, inventory_schema, order_schema, billing_schema, audit_schema';
END $$;
```

### Running the Database Initialization

The SQL script is designed to be idempotent (`IF NOT EXISTS`, `ON CONFLICT DO NOTHING`), so it can safely be run multiple times.

```bash
# Connect to Azure PostgreSQL via kubectl port-forward
# (assuming postgres is running as a pod or via Azure Database for PostgreSQL)

# Option A: Azure Database for PostgreSQL
psql "host=zenpharma-dev.postgres.database.azure.com \
      port=5432 \
      dbname=zenpharma \
      user=zenpharmaadmin@zenpharma-dev \
      sslmode=require" \
  -f db-init/01-schemas.sql

# Option B: PostgreSQL running in-cluster
kubectl port-forward svc/postgres 5432:5432 -n dev &
psql -h localhost -p 5432 -U zenpharmaadmin -d zenpharma -f db-init/01-schemas.sql
```

---

## 5.5 Write Raw Kubernetes Manifests (Conceptual)

Before jumping into Helm, it is valuable to understand what raw Kubernetes manifests look like. This helps you appreciate what Helm abstracts away.

### A Raw Deployment (Without Helm)

Here is what a Deployment for pharma-ui would look like as a raw manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pharma-ui
  namespace: dev
  labels:
    app: pharma-ui
    environment: dev
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pharma-ui
  template:
    metadata:
      labels:
        app: pharma-ui
        environment: dev
    spec:
      containers:
        - name: pharma-ui
          image: pharmadevacr.azurecr.io/pharma-ui:sha-a1b2c3d
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 250m
              memory: 256Mi
          livenessProbe:
            httpGet:
              path: /health
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
```

### The Problem with Raw Manifests

To deploy pharma-ui to three environments, you would need three nearly identical copies of this file, differing only in:

| Field | DEV | QA | PROD |
|-------|-----|-----|------|
| `namespace` | `dev` | `qa` | `prod` |
| `replicas` | 1 | 2 | 3 |
| `image.tag` | `sha-abc1234` | `sha-def5678` | `sha-ghi9012` |
| `resources.requests.cpu` | `100m` | `200m` | `500m` |
| `resources.limits.memory` | `256Mi` | `512Mi` | `1Gi` |

This creates a maintenance nightmare:
- **Duplication:** The same structural YAML is copied three times
- **Drift risk:** A fix applied to DEV might be forgotten in QA or PROD
- **Error-prone:** Manual editing of YAML values is fragile
- **Scaling problem:** With 9 microservices x 3 environments = 27 sets of manifests

Helm solves this by using **templates** (the structure) and **values files** (the differences).

---

## 5.6 Convert to a Shared Helm Chart

A Helm chart packages Kubernetes manifests as templates with configurable values. One chart can serve all microservices across all environments.

### Chart.yaml

Create `helm-charts/pharma-app/Chart.yaml`:

```yaml
# ============================================================
# Helm Chart: pharma-app
# ============================================================
# A shared, reusable Helm chart for all ZenPharma microservices.
# Each service provides its own values file to customize:
#   - Image repository and tag
#   - Resource requests and limits
#   - Replica count
#   - Ingress configuration
#   - Environment variables
# ============================================================
apiVersion: v2
name: pharma-app
description: A shared Helm chart for ZenPharma microservices
type: application
version: 1.0.0
appVersion: "1.0.0"
maintainers:
  - name: ZenPharma DevOps
    email: devops@zenpharma.com
```

### Default values.yaml

Create `helm-charts/pharma-app/values.yaml`:

```yaml
# ============================================================
# Default Values for pharma-app Helm Chart
# ============================================================
# These are sensible defaults. Each service and environment
# overrides these via their own values file
# (e.g., envs/dev/values-pharma-ui.yaml).
# ============================================================

# -- Number of pod replicas
replicaCount: 1

# -- Override the full name of the release
fullnameOverride: ""

# -- Container image configuration
image:
  repository: pharmadevacr.azurecr.io/app
  tag: latest
  pullPolicy: IfNotPresent

# -- Image pull secrets (for private registries)
imagePullSecrets: []

# -- Service account configuration
serviceAccount:
  create: true
  annotations: {}
  name: ""

# -- Service configuration
service:
  type: ClusterIP
  port: 80
  targetPort: 80

# -- Ingress configuration (NGINX Ingress Controller)
ingress:
  enabled: false
  className: nginx
  annotations: {}
  paths:
    - path: /
      pathType: Prefix
  tls: []

# -- Resource requests and limits
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi

# -- Liveness probe configuration
livenessProbe:
  enabled: true
  path: /health
  port: http
  initialDelaySeconds: 15
  periodSeconds: 30
  timeoutSeconds: 5
  failureThreshold: 3

# -- Readiness probe configuration
readinessProbe:
  enabled: true
  path: /health
  port: http
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3

# -- Horizontal Pod Autoscaler
autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

# -- ConfigMap data (environment variables)
configMap:
  enabled: false
  data: {}

# -- Additional environment variables
env: []

# -- Node selector
nodeSelector: {}

# -- Tolerations
tolerations: []

# -- Affinity rules
affinity: {}
```

### Template: _helpers.tpl

Create `helm-charts/pharma-app/templates/_helpers.tpl`:

```yaml
{{/*
============================================================
Template Helper Functions for pharma-app
============================================================
These functions generate consistent names, labels, and
selectors across all templates in the chart.
*/}}

{{/*
Expand the name of the chart.
*/}}
{{- define "app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a fully qualified app name.
We truncate at 63 chars because some Kubernetes name fields are limited.
If fullnameOverride is provided, use that.
*/}}
{{- define "app.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Create chart name and version as used by the chart label.
*/}}
{{- define "app.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Common labels applied to all resources.
These labels enable:
  - Filtering resources: kubectl get all -l app.kubernetes.io/name=pharma-ui
  - Helm management: helm list, helm status
  - Monitoring: Prometheus service discovery
*/}}
{{- define "app.labels" -}}
helm.sh/chart: {{ include "app.chart" . }}
{{ include "app.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels used in Deployment.spec.selector and Service.spec.selector.
These MUST NOT change after initial deployment, as Kubernetes uses them
to match Pods to Deployments and Services.
*/}}
{{- define "app.selectorLabels" -}}
app.kubernetes.io/name: {{ include "app.fullname" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/*
Create the name of the service account to use.
*/}}
{{- define "app.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{- default (include "app.fullname" .) .Values.serviceAccount.name }}
{{- else }}
{{- default "default" .Values.serviceAccount.name }}
{{- end }}
{{- end }}
```

### Template: deployment.yaml

Create `helm-charts/pharma-app/templates/deployment.yaml`:

```yaml
# ============================================================
# Deployment Template
# ============================================================
# Creates a Kubernetes Deployment that manages the lifecycle
# of pods for the application. Supports:
#   - Configurable replicas
#   - Image pull from ACR
#   - Resource limits
#   - Health probes
#   - ConfigMap-based environment variables
#   - Additional environment variables
# ============================================================
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "app.fullname" . }}
  labels:
    {{- include "app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "app.selectorLabels" . | nindent 8 }}
      {{- if .Values.configMap.enabled }}
      annotations:
        # Force pod restart when ConfigMap changes
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
      {{- end }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "app.serviceAccountName" . }}
      containers:
        - name: {{ include "app.fullname" . }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
              protocol: TCP
          {{- if .Values.livenessProbe.enabled }}
          livenessProbe:
            httpGet:
              path: {{ .Values.livenessProbe.path }}
              port: {{ .Values.livenessProbe.port }}
            initialDelaySeconds: {{ .Values.livenessProbe.initialDelaySeconds }}
            periodSeconds: {{ .Values.livenessProbe.periodSeconds }}
            timeoutSeconds: {{ .Values.livenessProbe.timeoutSeconds }}
            failureThreshold: {{ .Values.livenessProbe.failureThreshold }}
          {{- end }}
          {{- if .Values.readinessProbe.enabled }}
          readinessProbe:
            httpGet:
              path: {{ .Values.readinessProbe.path }}
              port: {{ .Values.readinessProbe.port }}
            initialDelaySeconds: {{ .Values.readinessProbe.initialDelaySeconds }}
            periodSeconds: {{ .Values.readinessProbe.periodSeconds }}
            timeoutSeconds: {{ .Values.readinessProbe.timeoutSeconds }}
            failureThreshold: {{ .Values.readinessProbe.failureThreshold }}
          {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          {{- if or .Values.configMap.enabled .Values.env }}
          env:
            {{- if .Values.configMap.enabled }}
            {{- range $key, $value := .Values.configMap.data }}
            - name: {{ $key }}
              valueFrom:
                configMapKeyRef:
                  name: {{ include "app.fullname" $ }}-config
                  key: {{ $key }}
            {{- end }}
            {{- end }}
            {{- with .Values.env }}
            {{- toYaml . | nindent 12 }}
            {{- end }}
          {{- end }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

### Template: service.yaml

Create `helm-charts/pharma-app/templates/service.yaml`:

```yaml
# ============================================================
# Service Template
# ============================================================
# Creates a Kubernetes Service that provides stable networking
# for the pods managed by the Deployment.
#
# The Service acts as an internal load balancer:
#   - Provides a stable DNS name (e.g., pharma-ui.dev.svc.cluster.local)
#   - Distributes traffic across pod replicas
#   - Survives pod restarts (pods get new IPs; service IP stays the same)
# ============================================================
apiVersion: v1
kind: Service
metadata:
  name: {{ include "app.fullname" . }}
  labels:
    {{- include "app.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
      protocol: TCP
      name: http
  selector:
    {{- include "app.selectorLabels" . | nindent 4 }}
```

### Template: ingress.yaml

Create `helm-charts/pharma-app/templates/ingress.yaml`:

```yaml
# ============================================================
# Ingress Template (NGINX Ingress Controller)
# ============================================================
# Creates a Kubernetes Ingress resource that configures external
# access to the service through the NGINX Ingress Controller.
#
# KEY DIFFERENCE FROM AWS:
#   AWS uses ALB Ingress Controller with annotations like:
#     alb.ingress.kubernetes.io/scheme: internet-facing
#     alb.ingress.kubernetes.io/target-type: ip
#
#   Azure uses NGINX Ingress Controller with annotations like:
#     nginx.ingress.kubernetes.io/rewrite-target: /
#     nginx.ingress.kubernetes.io/ssl-redirect: "true"
#
# The NGINX Ingress Controller is deployed as a pod in the
# cluster and gets an Azure Load Balancer public IP automatically.
# ============================================================
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "app.fullname" . }}
  labels:
    {{- include "app.labels" . | nindent 4 }}
  {{- with .Values.ingress.annotations }}
  annotations:
    {{- range $key, $value := . }}
    {{ $key }}: {{ $value | quote }}
    {{- end }}
  {{- end }}
spec:
  ingressClassName: {{ .Values.ingress.className | default "nginx" }}
  {{- if .Values.ingress.tls }}
  tls:
    {{- range .Values.ingress.tls }}
    - hosts:
        {{- range .hosts }}
        - {{ . | quote }}
        {{- end }}
      secretName: {{ .secretName }}
    {{- end }}
  {{- end }}
  rules:
    - http:
        paths:
          {{- range .Values.ingress.paths }}
          - path: {{ .path }}
            pathType: {{ .pathType | default "Prefix" }}
            backend:
              service:
                name: {{ include "app.fullname" $ }}
                port:
                  number: {{ $.Values.service.port }}
          {{- end }}
{{- end }}
```

### Template: configmap.yaml

Create `helm-charts/pharma-app/templates/configmap.yaml`:

```yaml
# ============================================================
# ConfigMap Template
# ============================================================
# Creates a Kubernetes ConfigMap for non-sensitive configuration.
# Environment variables defined here are injected into pods.
#
# Use ConfigMap for:     Use Secrets for:
#   API URLs               Database passwords
#   Feature flags          API keys
#   Log levels             Tokens
#   Service names          Certificates
# ============================================================
{{- if .Values.configMap.enabled }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "app.fullname" . }}-config
  labels:
    {{- include "app.labels" . | nindent 4 }}
data:
  {{- range $key, $value := .Values.configMap.data }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
{{- end }}
```

### Template: hpa.yaml

Create `helm-charts/pharma-app/templates/hpa.yaml`:

```yaml
# ============================================================
# HorizontalPodAutoscaler Template
# ============================================================
# Automatically scales the number of pod replicas based on
# CPU and/or memory utilization.
#
# Scaling behavior:
#   - Scale UP when average CPU > targetCPUUtilizationPercentage
#   - Scale DOWN when average CPU < targetCPUUtilizationPercentage
#   - Respects minReplicas and maxReplicas bounds
#   - Has a cooldown period to prevent flapping
#
# Prerequisites:
#   - Metrics Server must be installed in the cluster
#   - Pods must have resource requests defined
# ============================================================
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "app.fullname" . }}
  labels:
    {{- include "app.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "app.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    {{- if .Values.autoscaling.targetCPUUtilizationPercentage }}
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
    {{- end }}
    {{- if .Values.autoscaling.targetMemoryUtilizationPercentage }}
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetMemoryUtilizationPercentage }}
    {{- end }}
{{- end }}
```

### Template: serviceaccount.yaml

Create `helm-charts/pharma-app/templates/serviceaccount.yaml`:

```yaml
# ============================================================
# ServiceAccount Template
# ============================================================
# Creates a Kubernetes ServiceAccount for the application.
#
# In Azure/AKS, ServiceAccounts can be linked to Azure
# Managed Identities via Workload Identity, enabling pods
# to access Azure resources (Key Vault, Storage, etc.)
# without storing credentials.
#
# Annotations for Azure Workload Identity:
#   azure.workload.identity/client-id: <managed-identity-client-id>
# ============================================================
{{- if .Values.serviceAccount.create }}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "app.serviceAccountName" . }}
  labels:
    {{- include "app.labels" . | nindent 4 }}
  {{- with .Values.serviceAccount.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
{{- end }}
```

### Validate the Chart

```bash
# Lint the chart for syntax errors
helm lint helm-charts/pharma-app/

# Render templates with default values (dry run)
helm template test-release helm-charts/pharma-app/ \
  --set fullnameOverride=pharma-ui \
  --set image.repository=pharmadevacr.azurecr.io/pharma-ui \
  --set image.tag=sha-abc1234 \
  --set ingress.enabled=true

# Render with a specific values file
helm template test-release helm-charts/pharma-app/ \
  -f envs/dev/values-pharma-ui.yaml
```

---

## 5.7 Add Pharma-UI Values File for Dev

The values file for DEV overrides the chart defaults with environment-specific settings. This is what the CI/CD pipeline updates when deploying a new version.

### Create DEV Values File

Create `envs/dev/values-pharma-ui.yaml`:

```yaml
# ============================================================
# DEV Environment Values: Pharma-UI
# ============================================================
# This file is automatically updated by the CI/CD pipeline
# when a new image is built and pushed to ACR.
#
# The pipeline updates ONLY the image.tag field.
# All other values are managed by the DevOps team.
# ============================================================

# -- Replica count (1 for DEV to save resources)
replicaCount: 1

# -- Override the full name (ensures consistent naming)
fullnameOverride: pharma-ui

# -- Container image
image:
  repository: pharmadevacr.azurecr.io/pharma-ui
  tag: v1.0.0  # Updated by CI pipeline (e.g., sha-a1b2c3d)
  pullPolicy: Always  # Always pull in DEV to ensure latest

# -- Service configuration
service:
  type: ClusterIP
  port: 80
  targetPort: 80

# -- Ingress (NGINX Ingress Controller)
ingress:
  enabled: true
  className: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
  paths:
    - path: /
      pathType: Prefix

# -- Resource requests and limits (conservative for DEV)
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi

# -- Health probes
livenessProbe:
  enabled: true
  path: /health
  port: http
  initialDelaySeconds: 10
  periodSeconds: 30
  timeoutSeconds: 5
  failureThreshold: 3

readinessProbe:
  enabled: true
  path: /health
  port: http
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3

# -- Autoscaling (disabled in DEV)
autoscaling:
  enabled: false

# -- ConfigMap (optional environment variables for the frontend)
configMap:
  enabled: true
  data:
    REACT_APP_ENV: "dev"
    REACT_APP_API_URL: "/api"

# -- Service Account
serviceAccount:
  create: true
  annotations: {}
```

### Key Differences Between Environments

This table shows how values differ across DEV, QA, and PROD:

| Setting | DEV | QA | PROD |
|---------|-----|-----|------|
| `replicaCount` | 1 | 2 | 3 |
| `image.pullPolicy` | Always | Always | IfNotPresent |
| `resources.requests.cpu` | 100m | 200m | 500m |
| `resources.requests.memory` | 128Mi | 256Mi | 512Mi |
| `resources.limits.cpu` | 250m | 500m | 1000m |
| `resources.limits.memory` | 256Mi | 512Mi | 1Gi |
| `autoscaling.enabled` | false | false | true |
| `autoscaling.minReplicas` | -- | -- | 3 |
| `autoscaling.maxReplicas` | -- | -- | 10 |

---

## 5.8 Add ArgoCD Application Manifest

The ArgoCD Application manifest tells ArgoCD what to deploy, where to find the source, and where to deploy it.

### Create DEV Application Manifest

Create `argocd/applications/dev/pharma-ui.yaml`:

```yaml
# ============================================================
# ArgoCD Application: Pharma-UI (DEV)
# ============================================================
# This manifest tells ArgoCD to:
#   1. Watch the gitops repo in Azure Repos
#   2. Use the pharma-app Helm chart
#   3. Apply DEV-specific values
#   4. Deploy to the 'dev' namespace
#   5. Auto-sync when changes are detected
# ============================================================
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: pharma-ui-dev
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: zenpharma
    environment: dev
  # Finalizer ensures ArgoCD cleans up resources when the app is deleted
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  # ── Project ──────────────────────────────────
  # Must match an existing ArgoCD Project
  project: zenpharma

  # ── Source ───────────────────────────────────
  # Where to find the Helm chart and values
  source:
    repoURL: https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops
    targetRevision: HEAD  # Always use the latest commit on main
    path: helm-charts/pharma-app  # Path to the Helm chart

    # Helm-specific configuration
    helm:
      # Use the DEV values file for this environment
      valueFiles:
        - ../../envs/dev/values-pharma-ui.yaml

  # ── Destination ──────────────────────────────
  # Where to deploy the application
  destination:
    server: https://kubernetes.default.svc  # In-cluster deployment
    namespace: dev

  # ── Sync Policy ─────────────────────────────
  # Auto-sync: ArgoCD automatically applies changes
  # when it detects a diff between Git and the cluster.
  syncPolicy:
    automated:
      prune: true      # Delete resources that are no longer in Git
      selfHeal: true   # Revert manual changes made directly to the cluster
    syncOptions:
      - CreateNamespace=true  # Create the namespace if it doesn't exist
      - ApplyOutOfSyncOnly=true  # Only apply resources that have changed

    # Retry policy for failed syncs
    retry:
      limit: 3
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

### Understanding the ArgoCD Application Fields

| Field | Value | Purpose |
|-------|-------|---------|
| `project` | `zenpharma` | Security boundary (defined in Section 5.3). Controls which repos and namespaces are allowed. |
| `source.repoURL` | Azure Repos URL | Where ArgoCD pulls the Helm chart and values from. Must be registered with ArgoCD. |
| `source.targetRevision` | `HEAD` | Which Git branch/tag/commit to use. `HEAD` means the latest commit on the default branch. |
| `source.path` | `helm-charts/pharma-app` | Path within the repo to the Helm chart directory. |
| `source.helm.valueFiles` | `../../envs/dev/values-pharma-ui.yaml` | Path to the values file, relative to the chart path. |
| `destination.server` | `https://kubernetes.default.svc` | Deploy to the same cluster where ArgoCD runs. |
| `destination.namespace` | `dev` | Target Kubernetes namespace. |
| `syncPolicy.automated.prune` | `true` | If a resource is removed from Git, ArgoCD deletes it from the cluster. |
| `syncPolicy.automated.selfHeal` | `true` | If someone manually changes a resource in the cluster, ArgoCD reverts it to match Git. |

### Apply the ArgoCD Configuration

```bash
# Apply the ArgoCD project
kubectl apply -f argocd/projects/pharma-project.yaml

# Apply the DEV application
kubectl apply -f argocd/applications/dev/pharma-ui.yaml

# Verify in ArgoCD CLI
argocd app list
argocd app get pharma-ui-dev
```

---

## Module 5 Summary

In this module, you built the complete GitOps repository that serves as the deployment backbone for the ZenPharma platform.

| Section | What You Built | Key Files |
|---------|---------------|-----------|
| **5.1** | Repository structure | Directory layout for argocd/, db-init/, envs/, helm-charts/, k8s/ |
| **5.2** | Namespace definitions | `k8s/namespaces.yaml` (dev, qa, prod) |
| **5.3** | ArgoCD project | `argocd/projects/pharma-project.yaml` with Azure Repos source |
| **5.4** | Database schemas | `db-init/01-schemas.sql` (7 schemas, all tables, indexes) |
| **5.5** | Raw manifests (conceptual) | Understanding of what Helm abstracts |
| **5.6** | Shared Helm chart | 7 templates: deployment, service, ingress, configmap, hpa, serviceaccount, _helpers |
| **5.7** | DEV values file | `envs/dev/values-pharma-ui.yaml` with ACR image URLs |
| **5.8** | ArgoCD application | `argocd/applications/dev/pharma-ui.yaml` with auto-sync |

### Key Takeaways

1. **Single chart, multiple values:** One Helm chart serves all microservices and all environments. Differences are captured in values files, not duplicated templates.
2. **NGINX Ingress vs. ALB:** Azure/AKS uses NGINX Ingress Controller instead of AWS ALB Ingress Controller. The Ingress resource structure is the same (Kubernetes standard), but annotations differ.
3. **Azure Repos URL format:** ArgoCD source URLs must use the full Azure DevOps URL format: `https://<org>@dev.azure.com/<org>/<project>/_git/<repo>`.
4. **GitOps is the deployment mechanism:** The CI pipeline pushes to this repository; ArgoCD pulls from it. The cluster state always matches what is in Git.
5. **Declarative everything:** Namespaces, projects, applications, and deployments are all defined as YAML in Git. Nothing is configured manually in the cluster.

### What is Next

In Module 6, you will bring everything together: bootstrap ArgoCD, initialize the database, run the CI pipeline, and see the Pharma-UI deployed and running in the DEV environment.
