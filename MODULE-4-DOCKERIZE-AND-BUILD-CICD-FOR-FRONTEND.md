# Module 4 -- Dockerize & Build CI/CD for Frontend

**Estimated Time:** 2-3 hours

**Prerequisites:**
- Azure DevOps organization `azure-zenpharma` with project `zenpharma` created
- Azure Container Registry (ACR) provisioned (e.g., `pharmadevacr`)
- Frontend application (Pharma-UI) source code in Azure Repos
- SonarCloud account with organization created
- AKS cluster provisioned (from Module 3)

**Learning Objectives:**
- Containerize a React/frontend application using multi-stage Docker builds
- Configure Azure Repos branch policies for protected branches
- Set up Azure Pipelines variable groups and service connections
- Build a complete CI/CD pipeline with lint, test, scan, build, and deploy stages
- Implement GitOps-based deployment updates
- Create promotion pipelines for QA and Production environments

---

## 4.1 Create Dockerfile for Pharma-UI

The Pharma-UI application is a single-page application (SPA) built with React. We will containerize it using a multi-stage Docker build that separates the build environment from the production runtime. This approach produces a minimal, secure container image.

### Why Multi-Stage Builds?

Multi-stage Docker builds provide several important benefits:

1. **Smaller image size:** The final image contains only the compiled static assets and NGINX, not the entire Node.js runtime, node_modules, or build toolchain.
2. **Better security:** Fewer packages in the final image means a smaller attack surface. Build-time dependencies (compilers, dev packages) are excluded.
3. **Reproducible builds:** The build happens inside a container with a pinned Node.js version, ensuring consistency across developer machines and CI.
4. **Clear separation of concerns:** Stage 1 handles building; Stage 2 handles serving.

### The Dockerfile

Create `Dockerfile` in the root of the `pharma-ui` repository:

```dockerfile
# ============================================================
# Stage 1: Build the React application
# ============================================================
FROM node:22-alpine AS build

# Set working directory
WORKDIR /app

# Copy dependency files first for better Docker layer caching
# This means if only source code changes (not dependencies),
# Docker will reuse the cached node_modules layer
COPY package.json package-lock.json ./

# Install dependencies using clean install (ci) for reproducibility
# npm ci is preferred over npm install in CI/CD because:
#   - It requires package-lock.json to exist
#   - It removes existing node_modules before installing
#   - It never writes to package.json or package-lock.json
#   - It fails if dependencies don't match the lock file
RUN npm ci

# Copy the rest of the application source code
COPY . .

# Build the production bundle
# This creates optimized, minified static files in /app/build
RUN npm run build

# ============================================================
# Stage 2: Serve with NGINX
# ============================================================
FROM nginx:1.25-alpine

# Remove default NGINX configuration
RUN rm /etc/nginx/conf.d/default.conf

# Copy our custom NGINX configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy built assets from the build stage
# Only the /app/build directory is needed -- everything else
# from the build stage (node_modules, source code, etc.) is discarded
COPY --from=build /app/build /usr/share/nginx/html

# Expose port 80 (NGINX default HTTP port)
EXPOSE 80

# Start NGINX in foreground mode
# The "daemon off" directive keeps the process in the foreground,
# which is required for Docker containers (PID 1 must stay running)
CMD ["nginx", "-g", "daemon off;"]
```

### Layer Caching Strategy

The order of `COPY` instructions is deliberate:

```
COPY package.json package-lock.json ./   <-- Changes infrequently
RUN npm ci                                <-- Cached if package files unchanged
COPY . .                                  <-- Changes frequently (source code)
RUN npm run build                         <-- Re-runs when source changes
```

When you modify a source file but not `package.json`, Docker reuses the cached `npm ci` layer, saving 30-60 seconds on each build. This optimization is especially valuable in CI/CD pipelines where builds run frequently.

### The NGINX Configuration

Create `nginx.conf` in the repository root:

```nginx
server {
    listen 80;
    server_name _;

    # Root directory for static files
    root /usr/share/nginx/html;
    index index.html;

    # ──────────────────────────────────────────────
    # Gzip Compression
    # ──────────────────────────────────────────────
    # Enable gzip to reduce transfer sizes by 60-80%
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_min_length 256;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/json
        application/xml
        application/xml+rss
        image/svg+xml
        font/woff2;

    # ──────────────────────────────────────────────
    # Security Headers
    # ──────────────────────────────────────────────
    # Prevent MIME type sniffing
    add_header X-Content-Type-Options "nosniff" always;

    # Prevent clickjacking by disallowing iframe embedding
    add_header X-Frame-Options "SAMEORIGIN" always;

    # Enable XSS protection in older browsers
    add_header X-XSS-Protection "1; mode=block" always;

    # Control referrer information sent with requests
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # ──────────────────────────────────────────────
    # SPA Routing (Client-Side Routing Support)
    # ──────────────────────────────────────────────
    # React Router (or any SPA framework) handles routing client-side.
    # When a user navigates to /patients/123 and refreshes, NGINX
    # must serve index.html (not look for a file at /patients/123).
    # The try_files directive does exactly this:
    #   1. Try to serve the exact file ($uri)
    #   2. Try to serve a directory ($uri/)
    #   3. Fall back to index.html for all unmatched routes
    location / {
        try_files $uri $uri/ /index.html;
    }

    # ──────────────────────────────────────────────
    # API Proxy (Backend Communication)
    # ──────────────────────────────────────────────
    # In Kubernetes, the api-gateway service handles backend routing.
    # Requests to /api/* are forwarded to the api-gateway service.
    # This avoids CORS issues since the browser talks to the same origin.
    location /api/ {
        proxy_pass http://api-gateway:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts for long-running API calls
        proxy_connect_timeout 30s;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }

    # ──────────────────────────────────────────────
    # Static Asset Caching
    # ──────────────────────────────────────────────
    # React's build system adds content hashes to filenames
    # (e.g., main.a1b2c3d4.js). These can be cached aggressively
    # because the filename changes when content changes.
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Health check endpoint for Kubernetes probes
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

### Key NGINX Configuration Decisions

| Feature | Why It Matters |
|---------|---------------|
| `try_files $uri $uri/ /index.html` | Enables client-side routing. Without this, refreshing on `/patients/123` returns 404. |
| `proxy_pass http://api-gateway:8080/` | Routes API calls to the backend gateway service within the Kubernetes cluster. The service name `api-gateway` resolves via Kubernetes DNS. |
| `gzip on` | Reduces transfer size of text-based assets by 60-80%, improving load times. |
| Security headers | Prevents common web vulnerabilities (clickjacking, MIME sniffing, XSS). |
| Static asset caching (`expires 1y`) | React's content-hashed filenames allow aggressive caching. |
| `/health` endpoint | Kubernetes liveness/readiness probes need a lightweight health check. |

### Build and Test Locally

Before pushing to Azure Repos, verify the Docker build works on your local machine:

```bash
# Build the Docker image
docker build -t pharma-ui:local .

# Run the container
docker run -d -p 3000:80 --name pharma-ui-test pharma-ui:local

# Verify it serves the application
curl -s http://localhost:3000 | head -20

# Verify SPA routing works (should return index.html, not 404)
curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/patients/123
# Expected output: 200

# Verify health endpoint
curl http://localhost:3000/health
# Expected output: healthy

# Check image size (should be ~25-40 MB)
docker images pharma-ui:local

# Clean up
docker stop pharma-ui-test && docker rm pharma-ui-test
```

### Troubleshooting Local Build

| Issue | Cause | Fix |
|-------|-------|-----|
| `npm ci` fails with "package-lock.json not found" | Missing lock file | Run `npm install` locally first to generate it |
| Build fails with memory error | Node.js out of memory during build | Add `ENV NODE_OPTIONS=--max-old-space-size=4096` before `RUN npm run build` |
| NGINX returns 502 Bad Gateway on `/api/` | No backend running locally | Expected when running standalone; backend proxy only works in Kubernetes |
| Large image size (>100MB) | Build artifacts leaking to final stage | Verify `COPY --from=build` copies only `/app/build` |

---

## 4.2 Protect Main Branch and Create Develop Branch

Branch protection ensures that code reaching the `main` branch has been reviewed and validated. In Azure DevOps, this is configured through Branch Policies in Azure Repos.

### Why Branch Protection Matters

Without branch protection, anyone with push access can directly commit to `main`, potentially introducing bugs, breaking builds, or deploying untested code to production. Branch policies enforce gates:

- Code must be reviewed before merging
- CI pipeline must pass
- Work items must be linked (optional)
- Comments must be resolved

### Configure Branch Policies for Main

**Step 1: Navigate to Branch Policies**

1. Go to Azure DevOps: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. Navigate to **Repos** > **Branches**
3. Find the `main` branch
4. Click the three-dot menu (ellipsis) next to `main`
5. Select **Branch policies**

**Step 2: Configure Minimum Reviewers**

- Toggle **Require a minimum number of reviewers** to ON
- Set **Minimum number of reviewers** to `0` (for solo development)
  - In a real team environment, set this to 1 or 2
- Check **Allow requestors to approve their own changes** (for solo development)
- Check **When new changes are pushed: Reset all approval votes**

> **Note for solo developers:** Setting minimum reviewers to 0 allows you to practice the PR workflow without blocking yourself. In production, always require at least one reviewer.

**Step 3: Configure Build Validation (Optional)**

Once you have the CI pipeline created (Section 4.4), come back and add build validation:

1. Under **Build validation**, click **Add build policy**
2. Select the CI pipeline (e.g., `pharma-ui-ci`)
3. Set **Trigger** to "Automatic"
4. Set **Policy requirement** to "Required"
5. Set **Build expiration** to "Immediately when main is updated"

This ensures every PR targeting `main` must pass the CI pipeline before it can be merged.

**Step 4: Optional Additional Policies**

- **Require linked work items:** Enforces traceability between code changes and Azure Boards items
- **Require comment resolution:** All code review comments must be marked as resolved
- **Limit merge types:** Restrict to "Squash merge" for a clean commit history

### Create the Develop Branch

The `develop` branch serves as the integration branch where feature work is merged before being promoted to `main` for releases.

**Option A: Azure DevOps UI**

1. Navigate to **Repos** > **Branches**
2. Click **New branch**
3. Name: `develop`
4. Based on: `main`
5. Click **Create**

**Option B: Git CLI**

```bash
# Ensure you are on main and up to date
git checkout main
git pull origin main

# Create and push the develop branch
git checkout -b develop
git push -u origin develop
```

### Branching Strategy

The recommended branching strategy for this project:

```
main (production-ready code)
  |
  +-- develop (integration branch)
       |
       +-- feature/add-patient-search
       +-- feature/update-dashboard
       +-- bugfix/fix-login-redirect
       |
  +-- release/1.0.0 (release candidate)
  +-- release/1.1.0
  |
  +-- hotfix/critical-security-patch
```

| Branch Type | Naming Convention | Created From | Merges To | Purpose |
|-------------|-------------------|--------------|-----------|---------|
| `main` | `main` | -- | -- | Production-ready code. Always deployable. |
| `develop` | `develop` | `main` | `main` | Integration branch. All features merge here first. |
| `feature/*` | `feature/short-description` | `develop` | `develop` | New features and enhancements. |
| `release/*` | `release/x.y.z` | `develop` | `main` + `develop` | Release candidates. Bug fixes only, no new features. |
| `hotfix/*` | `hotfix/short-description` | `main` | `main` + `develop` | Critical production fixes. |
| `bugfix/*` | `bugfix/short-description` | `develop` | `develop` | Non-critical bug fixes. |

### Pipeline Trigger Strategy

Different branches trigger different pipeline behaviors:

| Branch | Pipeline Action |
|--------|----------------|
| `develop` | Full CI/CD: lint, test, scan, build, Docker push, deploy to DEV |
| `release/*` | Full CI/CD: same as develop, deploys to DEV for final validation |
| `feature/*` | CI only: lint, test, scan (no Docker build, no deploy) |
| PR to `main` | CI only: lint, test, scan (validation only) |
| PR to `develop` | CI only: lint, test, scan (validation only) |

---

## 4.3 Add Secrets to Azure Pipelines

Azure Pipelines provides two mechanisms for managing configuration and secrets: **Variable Groups** and **Service Connections**. We will use both.

### Create Variable Group: `frontend-vars`

Variable Groups allow you to define a set of variables that can be shared across multiple pipelines. Secret variables are encrypted at rest and masked in logs.

**Step 1: Navigate to Variable Groups**

1. Go to **Pipelines** > **Library**
2. Click **+ Variable group**
3. Name: `frontend-vars`
4. Description: "Variables for Pharma-UI frontend CI/CD pipeline"

**Step 2: Add Non-Secret Variables**

Click **+ Add** for each variable:

| Variable Name | Value | Secret? | Description |
|---------------|-------|---------|-------------|
| `ACR_NAME` | `pharmadevacr` | No | Azure Container Registry name (without `.azurecr.io`) |
| `GITOPS_REPO` | `azure-zenpharma/zenpharma/_git/gitops` | No | Path to the gitops repository in Azure DevOps |
| `SONAR_ORG` | `azure-zenpharma` | No | SonarCloud organization key |
| `SONAR_PROJECT_KEY_FRONTEND` | `azure-zenpharma_pharma-ui` | No | SonarCloud project key for frontend |

**Step 3: Add Secret Variables**

For each secret, click **+ Add**, enter the value, then click the **lock icon** to mark it as secret:

| Variable Name | Value | Secret? | How to Obtain |
|---------------|-------|---------|---------------|
| `GITOPS_PAT` | `<your-pat>` | YES | Azure DevOps PAT with Code Read+Write scope on gitops repo |
| `SONAR_TOKEN` | `<your-token>` | YES | Generated in SonarCloud > My Account > Security |

**Step 4: Save the Variable Group**

Click **Save** at the top of the page.

### Create Azure DevOps Personal Access Token (PAT) for GitOps

The `GITOPS_PAT` is used by the CI pipeline to clone and push changes to the gitops repository. Create it with minimal permissions:

1. Click your profile icon (top right) > **Personal access tokens**
2. Click **+ New Token**
3. Name: `gitops-pipeline-pat`
4. Organization: `azure-zenpharma`
5. Expiration: Choose an appropriate duration (90 days, 180 days, or custom)
6. Scopes: Select **Custom defined**, then:
   - **Code** > **Read & Write** (required to clone and push to gitops repo)
7. Click **Create**
8. **Copy the token immediately** -- it will not be shown again

> **Security best practice:** Create a service account (not your personal account) for CI/CD PATs. This avoids token invalidation when team members leave. In production, consider using Azure DevOps managed service identities or a secrets vault integration.

### Create Service Connection for ACR

A service connection allows Azure Pipelines to authenticate with Azure Container Registry without embedding credentials in the pipeline.

**Step 1: Create the Service Connection**

1. Go to **Project Settings** (gear icon, bottom left)
2. Under **Pipelines**, click **Service connections**
3. Click **New service connection**
4. Select **Docker Registry**
5. Choose **Azure Container Registry**
6. Authentication type: **Service Principal** (recommended) or **Managed Identity**
7. Select your Azure subscription
8. Select your ACR: `pharmadevacr`
9. Service connection name: `acr-connection`
10. Check **Grant access permission to all pipelines** (or manage individually)
11. Click **Save**

**Alternative: Using Azure Resource Manager Service Connection**

If you prefer, you can create an Azure Resource Manager service connection and use the `AzureCLI@2` task to log in to ACR:

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: 'azure-subscription-connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az acr login --name $(ACR_NAME)
```

However, the Docker Registry service connection (`acr-connection`) is simpler and works directly with the `Docker@2` task.

### SonarCloud Setup

SonarCloud provides static code analysis to catch bugs, code smells, and security vulnerabilities before they reach production.

**Step 1: Create SonarCloud Organization**

1. Go to [SonarCloud](https://sonarcloud.io)
2. Log in with your Azure DevOps account
3. Create organization: `azure-zenpharma`
4. Create project: `azure-zenpharma_pharma-ui`
5. Set up analysis method: **With Azure DevOps Pipelines**

**Step 2: Generate SonarCloud Token**

1. In SonarCloud, go to **My Account** > **Security**
2. Generate token with name: `azure-pipelines`
3. Copy the token and add it to the `frontend-vars` variable group as `SONAR_TOKEN`

**Step 3: Create SonarCloud Service Connection in Azure DevOps**

1. Go to **Project Settings** > **Service connections**
2. Click **New service connection**
3. Select **SonarCloud**
4. Enter your SonarCloud token
5. Service connection name: `sonarcloud-connection`
6. Click **Verify and save**

### Variable Group Security

Azure Pipelines variable groups have important security characteristics:

| Feature | Behavior |
|---------|----------|
| Secret variables | Encrypted at rest, masked in logs (`***`), cannot be viewed in UI after saving |
| Pipeline access | By default, any pipeline can use the group. Lock it down via **Pipeline permissions** |
| Variable group approvals | You can require approval before a pipeline uses the variable group |
| Audit trail | All changes to variable groups are logged in the Azure DevOps audit log |

> **Important:** Even though secrets are masked in logs, a malicious pipeline step could exfiltrate them (e.g., `echo $SECRET | base64`). Always review pipeline changes carefully and restrict who can edit pipeline definitions.

---

## 4.4 Create CI/CD Pipeline for Pharma-UI

This is the core of the module: a complete CI/CD pipeline that takes the frontend from source code to a running deployment in the DEV environment.

### Pipeline Architecture

The pipeline has six stages that execute in sequence (with some parallelism where possible):

```
Lint  -->  Test  -->  CodeQuality  -->  Build  -->  DockerBuildPush  -->  DeployDev
                                                    (skip on PRs)        (skip on PRs)
```

Each stage acts as a quality gate. If any stage fails, subsequent stages do not execute.

### Create the Pipeline File

Create `azure-pipelines-ci.yml` in the root of the `pharma-ui` repository:

```yaml
# ============================================================
# Pharma-UI CI/CD Pipeline
# ============================================================
# This pipeline runs on every push to develop and release/*
# branches, and on every PR targeting main or develop.
#
# Stages:
#   1. Lint       - ESLint static analysis
#   2. Test       - Unit tests with coverage
#   3. CodeQuality - SonarCloud analysis
#   4. Build      - Production build
#   5. DockerBuildPush - Build and push to ACR (skip on PRs)
#   6. DeployDev  - Update gitops repo for ArgoCD (skip on PRs)
# ============================================================

trigger:
  branches:
    include:
      - develop
      - 'release/*'

pr:
  branches:
    include:
      - main
      - develop

variables:
  - group: frontend-vars
  - name: imageName
    value: pharma-ui

# ──────────────────────────────────────────────
# Stage 1: Lint
# ──────────────────────────────────────────────
# Run ESLint to catch code quality issues early.
# This is the fastest check, so it runs first.
# If linting fails, there's no point running tests.
stages:
  - stage: Lint
    displayName: 'Stage 1: Lint'
    jobs:
      - job: Lint
        displayName: 'ESLint Analysis'
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: NodeTool@0
            displayName: 'Install Node.js 22.x'
            inputs:
              versionSpec: '22.x'

          - script: npm ci
            displayName: 'Install dependencies'

          - script: ./node_modules/.bin/eslint src/ --ext .js,.jsx
            displayName: 'Run ESLint'

  # ──────────────────────────────────────────────
  # Stage 2: Test
  # ──────────────────────────────────────────────
  # Run unit tests with coverage collection.
  # Depends on Lint to avoid wasting compute on
  # code that doesn't meet style standards.
  - stage: Test
    displayName: 'Stage 2: Unit Tests'
    dependsOn: Lint
    jobs:
      - job: UnitTests
        displayName: 'Run Unit Tests'
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: NodeTool@0
            displayName: 'Install Node.js 22.x'
            inputs:
              versionSpec: '22.x'

          - script: npm ci
            displayName: 'Install dependencies'

          - script: npm test -- --ci --coverage
            displayName: 'Run tests with coverage'
            env:
              CI: 'true'

          - task: PublishTestResults@2
            displayName: 'Publish test results'
            condition: succeededOrFailed()
            inputs:
              testResultsFormat: 'JUnit'
              testResultsFiles: '**/junit.xml'
              mergeTestResults: true

          - publish: $(System.DefaultWorkingDirectory)/coverage
            displayName: 'Publish coverage artifact'
            artifact: coverage-report

  # ──────────────────────────────────────────────
  # Stage 3: Code Quality (SonarCloud)
  # ──────────────────────────────────────────────
  # Runs SonarCloud analysis using the coverage
  # report from Stage 2. This stage checks for:
  # - Bugs and potential bugs
  # - Code smells (maintainability issues)
  # - Security vulnerabilities
  # - Code duplication
  # - Test coverage thresholds
  - stage: CodeQuality
    displayName: 'Stage 3: Code Quality'
    dependsOn: Test
    jobs:
      - job: SonarCloud
        displayName: 'SonarCloud Analysis'
        pool:
          vmImage: ubuntu-latest
        steps:
          - checkout: self
            fetchDepth: 0  # Full clone needed for blame/history analysis

          - download: current
            artifact: coverage-report
            displayName: 'Download coverage report'

          - task: SonarCloudPrepare@3
            displayName: 'Prepare SonarCloud analysis'
            inputs:
              SonarCloud: 'sonarcloud-connection'
              organization: $(SONAR_ORG)
              scannerMode: CLI
              configMode: manual
              cliProjectKey: $(SONAR_PROJECT_KEY_FRONTEND)
              cliSources: src
              extraProperties: |
                sonar.javascript.lcov.reportPaths=$(Pipeline.Workspace)/coverage-report/lcov.info

          - task: SonarCloudAnalyze@3
            displayName: 'Run SonarCloud analysis'

          - task: SonarCloudPublish@3
            displayName: 'Publish SonarCloud results'
            inputs:
              pollingTimeoutSec: '300'

  # ──────────────────────────────────────────────
  # Stage 4: Build
  # ──────────────────────────────────────────────
  # Create the production build artifact.
  # This stage validates that the application
  # compiles successfully with production settings.
  - stage: Build
    displayName: 'Stage 4: Build'
    dependsOn:
      - Test
      - CodeQuality
    jobs:
      - job: BuildApp
        displayName: 'Build Production Bundle'
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: NodeTool@0
            displayName: 'Install Node.js 22.x'
            inputs:
              versionSpec: '22.x'

          - script: npm ci
            displayName: 'Install dependencies'

          - script: npm run build
            displayName: 'Build production bundle'

          - publish: $(System.DefaultWorkingDirectory)/build
            displayName: 'Publish build artifact'
            artifact: build-artifact

  # ──────────────────────────────────────────────
  # Stage 5: Docker Build & Push to ACR
  # ──────────────────────────────────────────────
  # Build the Docker image and push it to Azure
  # Container Registry. This stage ONLY runs on
  # branch pushes (not PRs) because:
  # - PRs should validate code, not produce artifacts
  # - Each PR build would create an unused image
  # - ACR storage costs money
  - stage: DockerBuildPush
    displayName: 'Stage 5: Docker Build & Push'
    dependsOn: Build
    condition: and(succeeded(), ne(variables['Build.Reason'], 'PullRequest'))
    jobs:
      - job: DockerBuildPush
        displayName: 'Build and Push Docker Image'
        pool:
          vmImage: ubuntu-latest
        steps:
          - script: |
              SHORT_SHA=$(echo $(Build.SourceVersion) | cut -c1-7)
              echo "##vso[task.setvariable variable=IMAGE_TAG]sha-${SHORT_SHA}"
              echo "Image tag: sha-${SHORT_SHA}"
            displayName: 'Set image tag from commit SHA'

          - task: Docker@2
            displayName: 'Build and push to ACR'
            inputs:
              containerRegistry: acr-connection
              repository: $(imageName)
              command: buildAndPush
              Dockerfile: Dockerfile
              tags: |
                $(IMAGE_TAG)
                latest

          - script: |
              docker run --rm \
                -v /var/run/docker.sock:/var/run/docker.sock \
                aquasec/trivy image \
                --severity HIGH,CRITICAL \
                --exit-code 0 \
                --format table \
                $(ACR_NAME).azurecr.io/$(imageName):$(IMAGE_TAG)
            displayName: 'Trivy vulnerability scan'

  # ──────────────────────────────────────────────
  # Stage 6: Deploy to DEV via GitOps
  # ──────────────────────────────────────────────
  # Update the gitops repository with the new image
  # tag. ArgoCD watches this repo and automatically
  # deploys the new version to the DEV cluster.
  - stage: DeployDev
    displayName: 'Stage 6: Deploy to DEV'
    dependsOn: DockerBuildPush
    condition: and(succeeded(), ne(variables['Build.Reason'], 'PullRequest'))
    jobs:
      - deployment: DeployDev
        displayName: 'Update GitOps for DEV'
        environment: dev
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - script: |
                    # ── Set image tag ───────────────────────────
                    SHORT_SHA=$(echo $(Build.SourceVersion) | cut -c1-7)
                    IMAGE_TAG="sha-${SHORT_SHA}"
                    echo "Deploying image tag: ${IMAGE_TAG}"

                    # ── Clone gitops repository ────────────────
                    # Using PAT for authentication with Azure Repos
                    git clone https://$(GITOPS_PAT)@dev.azure.com/$(GITOPS_REPO) _gitops
                    cd _gitops

                    # ── Install yq for YAML manipulation ───────
                    # yq is used instead of sed to safely modify
                    # YAML files without breaking structure
                    wget -qO /usr/local/bin/yq \
                      https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
                    chmod +x /usr/local/bin/yq

                    # ── Update image tag in values file ────────
                    yq e ".image.tag = \"${IMAGE_TAG}\"" -i envs/dev/values-pharma-ui.yaml

                    # ── Show the change ────────────────────────
                    echo "Updated values file:"
                    cat envs/dev/values-pharma-ui.yaml

                    # ── Commit and push ────────────────────────
                    git config user.name "Azure Pipelines"
                    git config user.email "azuredevops@azure-zenpharma.com"
                    git add .
                    git diff --staged --quiet && echo "Already up to date" && exit 0
                    git commit -m "ci(dev): update pharma-ui -> ${IMAGE_TAG}"
                    git push
                  displayName: 'Update gitops repo'
```

### Stage-by-Stage Explanation

#### Why Lint First, Test Second, SonarCloud Third?

The stages are ordered by **speed** and **cost**, from fastest/cheapest to slowest/most expensive:

| Stage | Typical Duration | Why This Order |
|-------|-----------------|----------------|
| **Lint** (Stage 1) | 15-30 seconds | Fastest check. Catches style violations and obvious errors instantly. No point running tests if the code does not even pass linting. |
| **Test** (Stage 2) | 30-90 seconds | Runs unit tests and generates coverage. If tests fail, there is no reason to run the expensive SonarCloud analysis. |
| **CodeQuality** (Stage 3) | 1-3 minutes | SonarCloud analysis requires downloading the scanner, sending code to the cloud, and waiting for results. It depends on the coverage report from Stage 2. |
| **Build** (Stage 4) | 30-60 seconds | Production build. Depends on Test and CodeQuality both passing. |
| **DockerBuildPush** (Stage 5) | 2-5 minutes | Builds Docker image, pushes to ACR, runs Trivy scan. Most expensive stage. |
| **DeployDev** (Stage 6) | 30-60 seconds | Updates gitops repo. Only meaningful after a successful Docker push. |

This "fail fast" approach saves compute time and money. If lint fails, you get feedback in under 30 seconds instead of waiting 5-10 minutes for the full pipeline.

#### Why Skip Docker Build on Pull Requests?

The condition `ne(variables['Build.Reason'], 'PullRequest')` prevents Docker builds on PRs for several reasons:

1. **PR images are throwaway:** A PR may be updated many times before merging, creating numerous images that are never deployed.
2. **Cost savings:** Each Docker build consumes compute time and ACR storage.
3. **Security:** PR builds from forks could potentially push malicious images if Docker push were allowed.
4. **PR purpose is validation:** The PR pipeline validates code quality (lint, test, scan), not produce deployable artifacts.

Once the PR is merged to `develop`, the merge commit triggers the full pipeline including Docker build and deployment.

#### Image Tag Strategy: `sha-<7-char>`

```
sha-a1b2c3d
```

The image tag consists of the prefix `sha-` followed by the first 7 characters of the Git commit SHA. This strategy provides:

- **Traceability:** Every image can be traced back to the exact commit that produced it.
- **Immutability:** Each commit produces a unique tag, preventing overwriting.
- **Debugging:** If a deployment is broken, you can immediately identify which commit introduced the issue.
- **Rollback:** Rolling back is as simple as changing the tag to a previous commit SHA.

The `latest` tag is also applied as a convenience, but **never rely on `latest` for deployments**. It is mutable and provides no traceability.

#### ACR Authentication via Service Connection

The `Docker@2` task uses the `acr-connection` service connection to authenticate with ACR. Under the hood:

1. Azure Pipelines retrieves the service principal credentials from the service connection.
2. The task runs `docker login` using the service principal.
3. The task builds the image and pushes it to `pharmadevacr.azurecr.io/pharma-ui:<tag>`.
4. No credentials appear in the pipeline YAML or logs.

This is more secure than storing ACR credentials in environment variables because:
- Credentials are managed by Azure DevOps, not by developers
- Rotation is handled through the service connection
- Access is audited

#### Trivy Vulnerability Scanning

[Trivy](https://github.com/aquasecurity/trivy) scans the Docker image for known vulnerabilities in OS packages and application dependencies:

```yaml
- script: |
    docker run --rm \
      -v /var/run/docker.sock:/var/run/docker.sock \
      aquasec/trivy image \
      --severity HIGH,CRITICAL \
      --exit-code 0 \
      --format table \
      $(ACR_NAME).azurecr.io/$(imageName):$(IMAGE_TAG)
  displayName: 'Trivy vulnerability scan'
```

| Flag | Purpose |
|------|---------|
| `--severity HIGH,CRITICAL` | Only report HIGH and CRITICAL vulnerabilities (ignore LOW, MEDIUM) |
| `--exit-code 0` | Do not fail the build on findings (informational). Change to `1` to enforce zero-vulnerability policy |
| `--format table` | Human-readable output in the pipeline logs |

> **Production recommendation:** Change `--exit-code 0` to `--exit-code 1` once you have resolved existing vulnerabilities. This enforces a security gate: no image with HIGH/CRITICAL vulnerabilities can be deployed.

#### GitOps Update Pattern

The DeployDev stage implements the GitOps pattern:

1. **Clone** the gitops repository using a PAT for authentication
2. **Update** the image tag in `envs/dev/values-pharma-ui.yaml` using `yq`
3. **Commit and push** the change

ArgoCD watches the gitops repository and detects the change. It then applies the updated Helm values to the Kubernetes cluster, which triggers a rolling update of the pharma-ui deployment.

This pattern is powerful because:
- **Declarative:** The desired state is always in Git
- **Auditable:** Every deployment is a Git commit with author, timestamp, and diff
- **Rollback-friendly:** `git revert` undoes a deployment
- **Separation of concerns:** The CI pipeline produces artifacts; the CD system (ArgoCD) manages deployments

### Create the Pipeline in Azure DevOps

**Step 1: Create the Pipeline**

1. Go to **Pipelines** > **Pipelines**
2. Click **New pipeline**
3. Select **Azure Repos Git**
4. Select the `pharma-ui` repository
5. Select **Existing Azure Pipelines YAML file**
6. Branch: `develop`
7. Path: `azure-pipelines-ci.yml`
8. Click **Continue**
9. Review the pipeline, then click **Run**

**Step 2: Rename the Pipeline**

1. After creation, click the three-dot menu on the pipeline
2. Select **Rename/move**
3. Name: `pharma-ui-ci`

### Verify the Pipeline

After the first run:

1. Check that all stages show green checkmarks
2. Review the Lint stage output for ESLint results
3. Review the Test stage for test counts and coverage percentages
4. Check SonarCloud dashboard for the analysis results
5. Verify the Docker image appears in your ACR:

```bash
az acr repository list --name pharmadevacr --output table
az acr repository show-tags --name pharmadevacr --repository pharma-ui --output table
```

6. Verify the gitops repo was updated:

```bash
cd gitops
git log --oneline -5
# Should show: ci(dev): update pharma-ui -> sha-<commit>
```

---

## 4.5 Create QA Promotion Pipeline

The QA promotion pipeline is a **manually triggered** pipeline that promotes a tested image from DEV to QA. It reads the current DEV image tag and creates a pull request to update the QA values file.

### Why a Separate Promotion Pipeline?

In the CI/CD pipeline (Section 4.4), deployment to DEV is automatic -- every merge to `develop` triggers a deployment. QA and Production deployments, however, require deliberate human decision-making:

- **QA:** Someone decides the DEV build is stable enough for formal testing
- **Production:** The QA-verified build must pass a change review process

A separate, manually triggered pipeline provides this control point.

### Create the QA Promotion Pipeline

Create `promote-qa-pharma-ui.yml` in the `pharma-ui` repository:

```yaml
# ============================================================
# QA Promotion Pipeline for Pharma-UI
# ============================================================
# Manually triggered. Reads the current DEV image tag and
# creates a PR to update the QA values file in the gitops repo.
# ============================================================

trigger: none  # Manual trigger only -- never runs automatically

variables:
  - group: frontend-vars
  - name: serviceName
    value: pharma-ui

pool:
  vmImage: ubuntu-latest

steps:
  # ── Step 1: Read current DEV image tag ──────────
  - script: |
      # Clone the gitops repository
      git clone https://$(GITOPS_PAT)@dev.azure.com/$(GITOPS_REPO) _gitops
      cd _gitops

      # Install yq
      wget -qO /usr/local/bin/yq \
        https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
      chmod +x /usr/local/bin/yq

      # Read the current DEV image tag
      DEV_TAG=$(yq e '.image.tag' envs/dev/values-$(serviceName).yaml)
      echo "Current DEV tag: ${DEV_TAG}"

      # Read the current QA image tag (for comparison)
      QA_TAG=$(yq e '.image.tag' envs/qa/values-$(serviceName).yaml)
      echo "Current QA tag: ${QA_TAG}"

      # Abort if tags are already the same
      if [ "${DEV_TAG}" = "${QA_TAG}" ]; then
        echo "##[warning]DEV and QA already have the same tag: ${DEV_TAG}"
        echo "##[warning]No promotion needed."
        echo "##vso[task.setvariable variable=SKIP_PROMOTION]true"
        exit 0
      fi

      # Export for subsequent steps
      echo "##vso[task.setvariable variable=DEV_TAG]${DEV_TAG}"
      echo "##vso[task.setvariable variable=QA_TAG]${QA_TAG}"
    displayName: 'Read DEV image tag from gitops'

  # ── Step 2: Create branch and PR ────────────────
  - script: |
      # Skip if no promotion needed
      if [ "$(SKIP_PROMOTION)" = "true" ]; then
        echo "Skipping promotion -- tags already match."
        exit 0
      fi

      cd _gitops

      # Create promotion branch
      BRANCH_NAME="promote/qa-$(serviceName)-$(DEV_TAG)"
      git checkout -b "${BRANCH_NAME}"

      # Update QA values file
      yq e ".image.tag = \"$(DEV_TAG)\"" -i envs/qa/values-$(serviceName).yaml

      # Show the diff
      echo "Changes:"
      git diff

      # Commit
      git config user.name "Azure Pipelines"
      git config user.email "azuredevops@azure-zenpharma.com"
      git add .
      git commit -m "promote(qa): $(serviceName) $(QA_TAG) -> $(DEV_TAG)"

      # Push the branch
      git push origin "${BRANCH_NAME}"

      echo "##vso[task.setvariable variable=BRANCH_NAME]${BRANCH_NAME}"
    displayName: 'Create promotion branch'

  # ── Step 3: Create Pull Request ─────────────────
  - script: |
      if [ "$(SKIP_PROMOTION)" = "true" ]; then
        echo "Skipping PR creation."
        exit 0
      fi

      # Install Azure DevOps CLI extension
      az extension add --name azure-devops --yes 2>/dev/null || true

      # Configure defaults
      export AZURE_DEVOPS_EXT_PAT=$(GITOPS_PAT)

      # Create PR using Azure CLI
      az repos pr create \
        --organization "https://dev.azure.com/azure-zenpharma" \
        --project "zenpharma" \
        --repository "gitops" \
        --source-branch "$(BRANCH_NAME)" \
        --target-branch "main" \
        --title "Promote $(serviceName) to QA: $(DEV_TAG)" \
        --description "## QA Promotion

      **Service:** $(serviceName)
      **Previous QA tag:** $(QA_TAG)
      **New tag (from DEV):** $(DEV_TAG)

      ### Checklist
      - [ ] DEV deployment verified and stable
      - [ ] No critical bugs in DEV
      - [ ] Smoke tests passed in DEV

      ---
      *Automated by Azure Pipelines*" \
        --auto-complete false
    displayName: 'Create QA promotion PR'
    env:
      GITOPS_PAT: $(GITOPS_PAT)
```

### Register the Pipeline

1. Go to **Pipelines** > **New pipeline**
2. Select the `pharma-ui` repo
3. Select **Existing Azure Pipelines YAML file**
4. Path: `promote-qa-pharma-ui.yml`
5. Rename to `promote-qa-pharma-ui`

### Using the QA Promotion Pipeline

1. Navigate to **Pipelines** > `promote-qa-pharma-ui`
2. Click **Run pipeline**
3. Optionally select the branch (usually `develop`)
4. Click **Run**
5. The pipeline reads the DEV tag and creates a PR in the gitops repo
6. A team member reviews and completes the PR
7. ArgoCD detects the change and deploys to QA

---

## 4.6 Create Production Promotion Pipeline

The production promotion pipeline follows the same pattern as QA but with additional safeguards: a more detailed checklist, an environment approval gate, and a requirement for the QA image to be verified.

### Create the Production Promotion Pipeline

Create `promote-prod-pharma-ui.yml` in the `pharma-ui` repository:

```yaml
# ============================================================
# Production Promotion Pipeline for Pharma-UI
# ============================================================
# Manually triggered. Reads the current QA image tag and
# creates a PR to update the PROD values file.
# Uses 'prod' environment which requires manual approval.
# ============================================================

trigger: none  # Manual trigger only

variables:
  - group: frontend-vars
  - name: serviceName
    value: pharma-ui

stages:
  - stage: ReadQATag
    displayName: 'Read QA Image Tag'
    jobs:
      - job: ReadTag
        pool:
          vmImage: ubuntu-latest
        steps:
          - script: |
              git clone https://$(GITOPS_PAT)@dev.azure.com/$(GITOPS_REPO) _gitops
              cd _gitops

              wget -qO /usr/local/bin/yq \
                https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
              chmod +x /usr/local/bin/yq

              QA_TAG=$(yq e '.image.tag' envs/qa/values-$(serviceName).yaml)
              PROD_TAG=$(yq e '.image.tag' envs/prod/values-$(serviceName).yaml)

              echo "Current QA tag: ${QA_TAG}"
              echo "Current PROD tag: ${PROD_TAG}"

              if [ "${QA_TAG}" = "${PROD_TAG}" ]; then
                echo "##[warning]QA and PROD already have the same tag."
                echo "##vso[task.setvariable variable=SKIP_PROMOTION;isOutput=true]true"
              else
                echo "##vso[task.setvariable variable=SKIP_PROMOTION;isOutput=true]false"
              fi

              echo "##vso[task.setvariable variable=QA_TAG;isOutput=true]${QA_TAG}"
              echo "##vso[task.setvariable variable=PROD_TAG;isOutput=true]${PROD_TAG}"
            displayName: 'Read tags from gitops'
            name: tags

  - stage: PromoteProd
    displayName: 'Promote to Production'
    dependsOn: ReadQATag
    condition: and(succeeded(), ne(dependencies.ReadQATag.outputs['ReadTag.tags.SKIP_PROMOTION'], 'true'))
    variables:
      QA_TAG: $[ dependencies.ReadQATag.outputs['ReadTag.tags.QA_TAG'] ]
      PROD_TAG: $[ dependencies.ReadQATag.outputs['ReadTag.tags.PROD_TAG'] ]
    jobs:
      - deployment: PromoteProd
        displayName: 'Create Production PR'
        environment: prod  # Requires manual approval
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - script: |
                    git clone https://$(GITOPS_PAT)@dev.azure.com/$(GITOPS_REPO) _gitops
                    cd _gitops

                    wget -qO /usr/local/bin/yq \
                      https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
                    chmod +x /usr/local/bin/yq

                    BRANCH_NAME="promote/prod-$(serviceName)-$(QA_TAG)"
                    git checkout -b "${BRANCH_NAME}"

                    yq e ".image.tag = \"$(QA_TAG)\"" -i envs/prod/values-$(serviceName).yaml

                    git config user.name "Azure Pipelines"
                    git config user.email "azuredevops@azure-zenpharma.com"
                    git add .
                    git commit -m "promote(prod): $(serviceName) $(PROD_TAG) -> $(QA_TAG)"
                    git push origin "${BRANCH_NAME}"

                    # Create PR with production checklist
                    az extension add --name azure-devops --yes 2>/dev/null || true
                    export AZURE_DEVOPS_EXT_PAT=$(GITOPS_PAT)

                    az repos pr create \
                      --organization "https://dev.azure.com/azure-zenpharma" \
                      --project "zenpharma" \
                      --repository "gitops" \
                      --source-branch "${BRANCH_NAME}" \
                      --target-branch "main" \
                      --title "PROD: Promote $(serviceName) $(QA_TAG)" \
                      --description "## Production Deployment Request

                    **Service:** $(serviceName)
                    **Current PROD tag:** $(PROD_TAG)
                    **New tag (from QA):** $(QA_TAG)

                    ### Pre-Deployment Checklist
                    - [ ] QA testing completed and signed off
                    - [ ] No P1/P2 bugs open for this service
                    - [ ] Performance testing completed (if applicable)
                    - [ ] Security scan clean (no HIGH/CRITICAL findings)
                    - [ ] Rollback plan documented
                    - [ ] Stakeholders notified of upcoming deployment
                    - [ ] Database migration reviewed (if applicable)
                    - [ ] Monitoring dashboards ready

                    ### Rollback Procedure
                    If issues are detected after deployment:
                    1. Revert this PR in the gitops repo
                    2. ArgoCD will auto-sync to the previous version
                    3. Or: manually sync ArgoCD to the previous commit

                    ---
                    *Automated by Azure Pipelines*" \
                      --auto-complete false
                  displayName: 'Create production promotion PR'
                  env:
                    GITOPS_PAT: $(GITOPS_PAT)
```

### Configure the `prod` Environment with Approvals

The `prod` environment requires manual approval before the pipeline can proceed. This is Azure DevOps' built-in mechanism for deployment gates.

**Step 1: Create the Environment**

1. Go to **Pipelines** > **Environments**
2. Click **New environment**
3. Name: `prod`
4. Description: "Production environment - requires approval"
5. Resource: **None** (we use GitOps, not direct deployment)
6. Click **Create**

**Step 2: Add Approval Check**

1. Click on the `prod` environment
2. Click the three-dot menu > **Approvals and checks**
3. Click **+ Add check** > **Approvals**
4. Add approvers (e.g., your own account for solo, or team leads)
5. Set instructions: "Review the production promotion PR and verify QA sign-off before approving."
6. Click **Create**

Now, when the production promotion pipeline runs, it will pause at the `PromoteProd` stage and wait for the configured approver(s) to approve before proceeding.

### Register the Pipeline

1. Go to **Pipelines** > **New pipeline**
2. Select the `pharma-ui` repo
3. Path: `promote-prod-pharma-ui.yml`
4. Rename to `promote-prod-pharma-ui`

---

## Module 4 Summary

In this module, you accomplished the following:

| Section | What You Built | Key Concepts |
|---------|---------------|--------------|
| **4.1** | Multi-stage Dockerfile + nginx.conf | Layer caching, SPA routing, API proxy, security headers |
| **4.2** | Branch policies + develop branch | Branch protection, branching strategy, merge policies |
| **4.3** | Variable group + service connections | Secret management, ACR authentication, SonarCloud setup |
| **4.4** | Full CI/CD pipeline (6 stages) | Lint, test, code quality, build, Docker push, GitOps deploy |
| **4.5** | QA promotion pipeline | Manual trigger, PR-based promotion, Azure CLI for PR creation |
| **4.6** | Production promotion pipeline | Environment approvals, deployment checklists, rollback procedures |

### Key Takeaways

1. **Fail fast:** Order pipeline stages from fastest to slowest. Catch lint errors in 15 seconds, not after a 5-minute Docker build.
2. **PR validation vs. deployment:** PRs run lint/test/scan but skip Docker build and deployment. Only merged code produces artifacts.
3. **GitOps pattern:** The pipeline never deploys directly to Kubernetes. It updates a Git repository, and ArgoCD handles the deployment.
4. **Progressive delivery:** DEV is automatic, QA is manual with PR review, Production requires approval and a checklist.
5. **Traceability:** Every deployed image is tagged with its Git commit SHA, creating an unbroken chain from code to deployment.

### What is Next

In Module 5, you will create the GitOps repository with the Helm charts and environment-specific values files that the pipelines update. This is the "other half" of the CI/CD story -- the declarative infrastructure that ArgoCD uses to manage Kubernetes deployments.
