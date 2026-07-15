# Module 7 — Dockerize & Deploy Backend Microservices

> Build and deploy all 8 ZenPharma backend microservices to the DEV environment.
> Estimated time: 3–4 hours.

---

## Architecture Overview

```
Azure Repos (8 service repos)
    │
    ▼
Azure Pipelines (per-service CI pipelines)
    │         │
    │         ▼
    │      Docker Build → Trivy Scan → ACR Push
    │                                    │
    │                                    ▼
    │                          pharmadevacr.azurecr.io
    │                          ├── pharma-ui
    │                          ├── auth-service
    │                          ├── drug-catalog-service
    │                          ├── inventory-service
    │                          ├── manufacturing-service
    │                          ├── quality-control-service
    │                          ├── supplier-service
    │                          ├── notification-service
    │                          └── api-gateway
    │
    ▼
GitOps Repo (updated by pipeline)
    │
    ▼
ArgoCD → AKS (dev namespace)
```

| Service | Language | Port | Database Schema |
|---------|----------|------|----------------|
| auth-service | Java (Spring Boot) | 8081 | auth |
| drug-catalog-service | Java (Spring Boot) | 8082 | drug_catalog |
| inventory-service | Java (Spring Boot) | 8083 | inventory |
| manufacturing-service | Java (Spring Boot) | 8084 | manufacturing |
| quality-control-service | Java (Spring Boot) | 8085 | quality_control |
| supplier-service | Node.js (Express) | 8086 | supplier |
| notification-service | Node.js (Express) | 8087 | notification |
| api-gateway | Java (Spring Boot) | 8080 | — (no DB) |

---

## 7.1 Dockerfiles for Java Services

The Java-based services use the same Dockerfile pattern: compile with Maven in a JDK image, then run in a lightweight JRE image.

### Auth Service Dockerfile

```dockerfile
# auth-service/Dockerfile

# Stage 1: Build
FROM maven:3.9-eclipse-temurin-21-alpine AS builder

WORKDIR /app

# Cache dependencies separately from source code
COPY pom.xml .
RUN mvn dependency:go-offline -q

# Compile
COPY src ./src
RUN mvn package -DskipTests -q

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Create non-root user for security
RUN addgroup -S pharma && adduser -S pharma -G pharma

# Copy the built JAR
COPY --from=builder /app/target/*.jar app.jar

# Switch to non-root user
USER pharma

EXPOSE 8081

ENTRYPOINT ["java", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+UseContainerSupport", \
  "-jar", \
  "app.jar"]
```

> **Why multi-stage?** The Maven build image (~400 MB) is only needed during compilation. The final runtime image uses only the JRE (~100 MB), reducing the attack surface and image size. The JAR is the only build artifact carried forward.

> **Why `-XX:MaxRAMPercentage=75.0 -XX:+UseContainerSupport`?** By default, Java reads total system memory (not container limits) for heap sizing. These flags make the JVM respect cgroup memory limits, which is critical in Kubernetes where containers have strict memory limits.

### Apply the Same Pattern to All Java Services

Each of the 4 Java services has the same Dockerfile structure — only the EXPOSE port differs:

| Service | Port |
|---------|------|
| auth-service | 8081 |
| drug-catalog-service | 8082 |
| inventory-service | 8083 |
| manufacturing-service | 8084 |
| quality-control-service | 8085 |
| api-gateway | 8080 |

```bash
for svc in auth-service drug-catalog-service inventory-service manufacturing-service quality-control-service api-gateway; do
  port=$(case "$svc" in
    api-gateway) echo 8080 ;;
    auth-service) echo 8081 ;;
    drug-catalog-service) echo 8082 ;;
    inventory-service) echo 8083 ;;
    manufacturing-service) echo 8084 ;;
    quality-control-service) echo 8085 ;;
  esac)
  
  sed "s/EXPOSE 8081/EXPOSE $port/" auth-service/Dockerfile > "$svc/Dockerfile"
  echo "Created $svc/Dockerfile with port $port"
done
```

---

## 7.2 Dockerfiles for Node.js Services

The Node.js services use a similar two-stage approach: install dependencies in a full Node.js image, copy only production node_modules to a slim runtime image.

### Supplier Service Dockerfile

```dockerfile
# supplier-service/Dockerfile

# Stage 1: Install dependencies
FROM node:22-alpine AS deps

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

# Stage 2: Runtime
FROM node:22-alpine AS runtime

WORKDIR /app

# Create non-root user
RUN addgroup -S pharma && adduser -S pharma -G pharma

# Copy production dependencies from deps stage
COPY --from=deps /app/node_modules ./node_modules

# Copy application source
COPY --chown=pharma:pharma . .

# Remove development files
RUN rm -rf test/ tests/ *.test.js *.spec.js coverage/ .nyc_output/ .git*

USER pharma

EXPOSE 8086

CMD ["node", "src/server.js"]
```

### Notification Service Dockerfile

```dockerfile
# notification-service/Dockerfile

FROM node:22-alpine AS deps

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

FROM node:22-alpine AS runtime

WORKDIR /app

RUN addgroup -S pharma && adduser -S pharma -G pharma

COPY --from=deps /app/node_modules ./node_modules
COPY --chown=pharma:pharma . .

RUN rm -rf test/ tests/ *.test.js *.spec.js coverage/

USER pharma

EXPOSE 8087

CMD ["node", "src/server.js"]
```

---

## 7.3 Reusable Pipeline Templates

Rather than duplicating the Docker build steps across 8 pipeline files, we extract them into **reusable templates** stored in a dedicated `pipeline-templates` repository.

### Repository Structure

```
pipeline-templates/
├── steps/
│   ├── docker-build-push.yml    # Build, scan, push to ACR
│   ├── java-build.yml           # Maven build and test
│   ├── node-build.yml           # npm test and lint
│   └── update-gitops.yml        # Update image tag in gitops repo
└── stages/
    ├── ci-java-service.yml      # Complete Java CI stage set
    └── ci-node-service.yml      # Complete Node.js CI stage set
```

### Template: docker-build-push.yml

```yaml
# pipeline-templates/steps/docker-build-push.yml
parameters:
  - name: serviceName
    type: string
  - name: acrName
    type: string
    default: pharmadevacr
  - name: dockerfilePath
    type: string
    default: Dockerfile
  - name: buildContext
    type: string
    default: .
  - name: acrServiceConnection
    type: string
    default: pharmadevacr-connection

steps:
  - task: Docker@2
    displayName: "Build ${{ parameters.serviceName }} image"
    inputs:
      containerRegistry: "${{ parameters.acrServiceConnection }}"
      repository: "${{ parameters.serviceName }}"
      command: build
      Dockerfile: "${{ parameters.dockerfilePath }}"
      buildContext: "${{ parameters.buildContext }}"
      tags: |
        latest
        $(Build.SourceVersion)

  - script: |
      docker pull ${{ parameters.acrName }}.azurecr.io/${{ parameters.serviceName }}:$(Build.SourceVersion) 2>/dev/null || \
      docker pull ${{ parameters.acrName }}.azurecr.io/${{ parameters.serviceName }}:latest 2>/dev/null || true

      trivy image \
        --exit-code 1 \
        --severity HIGH,CRITICAL \
        --no-progress \
        --format table \
        ${{ parameters.acrName }}.azurecr.io/${{ parameters.serviceName }}:$(Build.SourceVersion) || \
      trivy image \
        --exit-code 1 \
        --severity HIGH,CRITICAL \
        --no-progress \
        --format table \
        ${{ parameters.serviceName }}:$(Build.SourceVersion)
    displayName: "Trivy scan ${{ parameters.serviceName }}"
    continueOnError: true

  - task: Docker@2
    displayName: "Push ${{ parameters.serviceName }} to ACR"
    inputs:
      containerRegistry: "${{ parameters.acrServiceConnection }}"
      repository: "${{ parameters.serviceName }}"
      command: push
      tags: |
        latest
        $(Build.SourceVersion)
```

### Template: java-build.yml

```yaml
# pipeline-templates/steps/java-build.yml
parameters:
  - name: javaVersion
    type: string
    default: "21"
  - name: mavenGoals
    type: string
    default: "verify"
  - name: sonarEnabled
    type: boolean
    default: true

steps:
  - task: JavaToolInstaller@0
    displayName: "Install JDK ${{ parameters.javaVersion }}"
    inputs:
      versionSpec: "${{ parameters.javaVersion }}"
      jdkArchitectureOption: x64
      jdkSourceOption: PreInstalled

  - task: Maven@4
    displayName: "Maven ${{ parameters.mavenGoals }}"
    inputs:
      mavenPomFile: pom.xml
      goals: "${{ parameters.mavenGoals }}"
      publishJUnitResults: true
      testResultsFiles: "**/surefire-reports/TEST-*.xml"
      javaHomeOption: JDKVersion
      jdkVersionOption: "1.${{ parameters.javaVersion }}"
      mavenVersionOption: Default

  - ${{ if eq(parameters.sonarEnabled, true) }}:
    - task: SonarCloudAnalyze@1
      displayName: "Run SonarCloud analysis"

    - task: SonarCloudPublish@1
      displayName: "Publish SonarCloud results"
      inputs:
        pollingTimeoutSec: 300
```

### Template: update-gitops.yml

```yaml
# pipeline-templates/steps/update-gitops.yml
parameters:
  - name: serviceName
    type: string
  - name: environment
    type: string
    default: dev
  - name: gitopsRepoUrl
    type: string
    default: "https://azure-zenpharma@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"
  - name: azureDevOpsPat
    type: string
  - name: imageTag
    type: string
    default: "$(Build.SourceVersion)"

steps:
  - script: |
      set -euo pipefail

      # Install yq if not present
      if ! command -v yq &> /dev/null; then
        wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
        chmod +x /usr/local/bin/yq
      fi

      # Clone the gitops repo
      GIT_URL="https://zen-ci:${{ parameters.azureDevOpsPat }}@dev.azure.com/azure-zenpharma/zenpharma/_git/gitops"
      git clone "$GIT_URL" gitops-update
      cd gitops-update

      # Update the image tag
      VALUES_FILE="envs/${{ parameters.environment }}/values-${{ parameters.serviceName }}.yaml"

      if [ ! -f "$VALUES_FILE" ]; then
        echo "Error: Values file $VALUES_FILE not found!"
        exit 1
      fi

      yq e -i '.image.tag = "${{ parameters.imageTag }}"' "$VALUES_FILE"

      # Commit and push
      git config user.email "azure-pipelines@azure-zenpharma.com"
      git config user.name "Azure Pipelines"
      git add "$VALUES_FILE"
      git commit -m "chore: update ${{ parameters.serviceName }} to ${{ parameters.imageTag }} [skip ci]"
      git push origin main
    displayName: "Update ${{ parameters.serviceName }} image tag in gitops"
```

> **Why `[skip ci]`?** The gitops repo also has a pipeline that triggers on commits. Adding `[skip ci]` prevents an infinite loop where updating the gitops repo triggers another pipeline run.

---

## 7.4 Per-Service CI Pipelines

Each service gets its own Azure Pipeline file. Here we show the pattern for one Java service and one Node.js service — the others follow the same structure.

### Auth Service Pipeline (Java)

```yaml
# auth-service/azure-pipelines.yml
trigger:
  branches:
    include:
      - develop
      - main
  paths:
    include:
      - "src/**"
      - "Dockerfile"
      - "pom.xml"

resources:
  repositories:
    - repository: templates
      type: git
      name: zenpharma/pipeline-templates
      ref: refs/heads/main

variables:
  - group: pharma-dev-secrets
  - name: SERVICE_NAME
    value: auth-service
  - name: ACR_NAME
    value: pharmadevacr
  - name: SONAR_PROJECT_KEY
    value: azure-zenpharma_auth-service

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Validate
    displayName: "Validate"
    jobs:
      - job: Lint
        displayName: "Checkstyle"
        steps:
          - task: Maven@4
            displayName: "Run Checkstyle"
            inputs:
              mavenPomFile: pom.xml
              goals: "checkstyle:check"
              javaHomeOption: JDKVersion
              jdkVersionOption: "1.21"

  - stage: Test
    displayName: "Test"
    dependsOn: Validate
    jobs:
      - job: UnitTests
        displayName: "Unit Tests"
        steps:
          - task: SonarCloudPrepare@1
            displayName: "Prepare SonarCloud"
            inputs:
              SonarCloud: sonarcloud-connection
              organization: azure-zenpharma
              scannerMode: Other
              extraProperties: |
                sonar.projectKey=$(SONAR_PROJECT_KEY)
                sonar.projectName=$(SERVICE_NAME)
                sonar.java.coveragePlugin=jacoco
                sonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml

          - template: steps/java-build.yml@templates
            parameters:
              javaVersion: "21"
              mavenGoals: "verify sonar:sonar"
              sonarEnabled: true

  - stage: Build
    displayName: "Build"
    dependsOn: Test
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - job: DockerBuildPush
        displayName: "Docker Build & Push"
        steps:
          - template: steps/docker-build-push.yml@templates
            parameters:
              serviceName: $(SERVICE_NAME)
              acrName: $(ACR_NAME)

  - stage: DeployDev
    displayName: "Deploy to DEV"
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - deployment: DeployDev
        displayName: "Update GitOps for DEV"
        environment: pharma-dev
        strategy:
          runOnce:
            deploy:
              steps:
                - template: steps/update-gitops.yml@templates
                  parameters:
                    serviceName: $(SERVICE_NAME)
                    environment: dev
                    azureDevOpsPat: $(AZURE_DEVOPS_PAT)
```

### Supplier Service Pipeline (Node.js)

```yaml
# supplier-service/azure-pipelines.yml
trigger:
  branches:
    include:
      - develop
      - main
  paths:
    include:
      - "src/**"
      - "Dockerfile"
      - "package*.json"

resources:
  repositories:
    - repository: templates
      type: git
      name: zenpharma/pipeline-templates
      ref: refs/heads/main

variables:
  - group: pharma-dev-secrets
  - name: SERVICE_NAME
    value: supplier-service
  - name: ACR_NAME
    value: pharmadevacr

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Validate
    displayName: "Validate"
    jobs:
      - job: Lint
        displayName: "ESLint"
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: "22.x"
          - script: |
              npm ci
              npm run lint
            displayName: "Run ESLint"

  - stage: Test
    displayName: "Test"
    dependsOn: Validate
    jobs:
      - job: UnitTests
        displayName: "Jest Tests"
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: "22.x"
          - script: |
              npm ci
              npm test -- --coverage \
                --coverageReporters=lcov \
                --forceExit
            displayName: "Run Jest with coverage"
          - task: PublishTestResults@2
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: "junit.xml"
          - task: PublishCodeCoverageResults@1
            inputs:
              codeCoverageTool: Cobertura
              summaryFileLocation: coverage/cobertura-coverage.xml

  - stage: Build
    displayName: "Build"
    dependsOn: Test
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - job: DockerBuildPush
        displayName: "Docker Build & Push"
        steps:
          - template: steps/docker-build-push.yml@templates
            parameters:
              serviceName: $(SERVICE_NAME)
              acrName: $(ACR_NAME)

  - stage: DeployDev
    displayName: "Deploy to DEV"
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
    jobs:
      - deployment: DeployDev
        displayName: "Update GitOps for DEV"
        environment: pharma-dev
        strategy:
          runOnce:
            deploy:
              steps:
                - template: steps/update-gitops.yml@templates
                  parameters:
                    serviceName: $(SERVICE_NAME)
                    environment: dev
                    azureDevOpsPat: $(AZURE_DEVOPS_PAT)
```

---

## 7.5 Register Pipelines in Azure DevOps

For each of the 8 services, register the pipeline using the Azure DevOps CLI:

```bash
#!/bin/bash
set -euo pipefail

SERVICES=(
  "auth-service"
  "drug-catalog-service"
  "inventory-service"
  "manufacturing-service"
  "quality-control-service"
  "supplier-service"
  "notification-service"
  "api-gateway"
)

for svc in "${SERVICES[@]}"; do
  echo "Creating pipeline for $svc..."
  
  az pipelines create \
    --name "ci-${svc}" \
    --repository "${svc}" \
    --repository-type tfsgit \
    --branch develop \
    --yml-path azure-pipelines.yml \
    --org https://dev.azure.com/azure-zenpharma \
    --project zenpharma \
    --skip-first-run true

  echo "  ✓ Pipeline ci-${svc} created"
done

echo ""
echo "All pipelines created. Link the pharma-dev-secrets variable group to each:"
for svc in "${SERVICES[@]}"; do
  echo "  az pipelines variable-group link --name pharma-dev-secrets --pipeline ci-${svc}"
done
```

---

## 7.6 Helm Values Files for Backend Services

Each service has its own values file in the gitops repo under `envs/dev/`.

### Auth Service Values (Java with DB)

```yaml
# gitops/envs/dev/values-auth-service.yaml
nameOverride: "auth-service"
fullnameOverride: "auth-service"

replicaCount: 1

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

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8081
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 5

livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8081
  initialDelaySeconds: 45
  periodSeconds: 15
  failureThreshold: 3
```

### Drug Catalog Service Values (Java with DB)

```yaml
# gitops/envs/dev/values-drug-catalog-service.yaml
nameOverride: "drug-catalog-service"
fullnameOverride: "drug-catalog-service"

replicaCount: 1

image:
  repository: pharmadevacr.azurecr.io/drug-catalog-service
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 8082
  targetPort: 8082

ingress:
  enabled: true
  ingressClassName: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: "/$2"
    nginx.ingress.kubernetes.io/use-regex: "true"
  rules:
    - http:
        paths:
          - path: /api/drugs(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: drug-catalog-service
                port:
                  number: 8082

serviceAccount:
  create: true
  name: "drug-catalog-sa"

env:
  - name: SERVER_PORT
    value: "8082"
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

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8082
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 5
```

### Supplier Service Values (Node.js with DB)

```yaml
# gitops/envs/dev/values-supplier-service.yaml
nameOverride: "supplier-service"
fullnameOverride: "supplier-service"

replicaCount: 1

image:
  repository: pharmadevacr.azurecr.io/supplier-service
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 8086
  targetPort: 8086

ingress:
  enabled: true
  ingressClassName: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: "/$2"
    nginx.ingress.kubernetes.io/use-regex: "true"
  rules:
    - http:
        paths:
          - path: /api/suppliers(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: supplier-service
                port:
                  number: 8086

serviceAccount:
  create: true
  name: "supplier-service-sa"

env:
  - name: PORT
    value: "8086"
  - name: DB_HOST
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: DB_HOST
  - name: DB_USERNAME
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: DB_USERNAME
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: DB_PASSWORD
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: jwt-secret
        key: JWT_SECRET
  - name: NODE_ENV
    value: "production"

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi

readinessProbe:
  httpGet:
    path: /health
    port: 8086
  initialDelaySeconds: 10
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health
    port: 8086
  initialDelaySeconds: 15
  periodSeconds: 15
```

### API Gateway Values (Java, No DB)

```yaml
# gitops/envs/dev/values-api-gateway.yaml
nameOverride: "api-gateway"
fullnameOverride: "api-gateway"

replicaCount: 1

image:
  repository: pharmadevacr.azurecr.io/api-gateway
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 8080
  targetPort: 8080

ingress:
  enabled: true
  ingressClassName: nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: "/$1"
    nginx.ingress.kubernetes.io/use-regex: "true"
  rules:
    - http:
        paths:
          - path: /api/(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: api-gateway
                port:
                  number: 8080

serviceAccount:
  create: true
  name: "api-gateway-sa"

env:
  - name: SERVER_PORT
    value: "8080"
  - name: JWT_SECRET
    valueFrom:
      secretKeyRef:
        name: jwt-secret
        key: JWT_SECRET
  - name: AUTH_SERVICE_URL
    value: "http://auth-service:8081"
  - name: DRUG_CATALOG_SERVICE_URL
    value: "http://drug-catalog-service:8082"
  - name: INVENTORY_SERVICE_URL
    value: "http://inventory-service:8083"
  - name: MANUFACTURING_SERVICE_URL
    value: "http://manufacturing-service:8084"
  - name: QUALITY_CONTROL_SERVICE_URL
    value: "http://quality-control-service:8085"
  - name: SUPPLIER_SERVICE_URL
    value: "http://supplier-service:8086"
  - name: NOTIFICATION_SERVICE_URL
    value: "http://notification-service:8087"
  - name: SPRING_PROFILES_ACTIVE
    value: "kubernetes"

resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 500m
    memory: 1Gi

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 5
```

### Create Values Files for Remaining Services

Apply the same pattern for the remaining services, adjusting only the service name, port, and URL path:

| Service | Port | Path Prefix | DB Secret |
|---------|------|-------------|-----------|
| inventory-service | 8083 | /api/inventory | Yes |
| manufacturing-service | 8084 | /api/manufacturing | Yes |
| quality-control-service | 8085 | /api/quality | Yes |
| notification-service | 8087 | /api/notifications | Yes (Node.js) |

---

## 7.7 ArgoCD Application Manifests for Backend Services

Create an ArgoCD Application for each backend service pointing to the same Helm chart with a different values file.

### Bulk Application Create Script

```bash
#!/bin/bash
set -euo pipefail

SERVICES=(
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

for svc in "${SERVICES[@]}"; do
  cat > ~/devops/azure-zenpharma/gitops/argocd/apps/dev/${svc}-app.yaml <<EOF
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
        - ../envs/dev/values-${svc}.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF
  echo "Created argocd/apps/dev/${svc}-app.yaml"
done

# Apply all at once
kubectl apply -f ~/devops/azure-zenpharma/gitops/argocd/apps/dev/

echo "All ArgoCD applications applied"
```

---

## 7.8 Trigger All Backend CI Pipelines

```bash
#!/bin/bash
set -euo pipefail

SERVICES=(
  "auth-service"
  "drug-catalog-service"
  "inventory-service"
  "manufacturing-service"
  "quality-control-service"
  "supplier-service"
  "notification-service"
  "api-gateway"
)

for svc in "${SERVICES[@]}"; do
  echo "Triggering pipeline for $svc..."
  az pipelines run \
    --name "ci-${svc}" \
    --branch develop \
    --org https://dev.azure.com/azure-zenpharma \
    --project zenpharma
  echo "  ✓ $svc pipeline triggered"
done
```

> **Note:** All 8 pipelines run in parallel. Azure DevOps uses Microsoft-hosted agents (parallelism depends on your Azure DevOps tier). On the free tier, pipelines queue and run one at a time. Each pipeline takes approximately 5–10 minutes.

---

## 7.9 Verify Full DEV Environment

After all pipelines complete, verify the entire DEV stack.

### Check All Pods

```bash
kubectl get pods -n dev -o wide
```

**Expected output (all 9 services including pharma-ui):**
```
NAME                                          READY   STATUS    RESTARTS   AGE
api-gateway-xxxxxxxxxx-xxxxx                  1/1     Running   0          5m
auth-service-xxxxxxxxxx-xxxxx                 1/1     Running   0          6m
drug-catalog-service-xxxxxxxxxx-xxxxx         1/1     Running   0          7m
inventory-service-xxxxxxxxxx-xxxxx            1/1     Running   0          7m
manufacturing-service-xxxxxxxxxx-xxxxx        1/1     Running   0          6m
notification-service-xxxxxxxxxx-xxxxx         1/1     Running   0          5m
pharma-ui-xxxxxxxxxx-xxxxx                    1/1     Running   0          20m
quality-control-service-xxxxxxxxxx-xxxxx      1/1     Running   0          6m
supplier-service-xxxxxxxxxx-xxxxx             1/1     Running   0          5m
```

All pods must be `1/1 Running`.

### Check All Ingress Rules

```bash
kubectl get ingress -n dev
```

**Expected output:**
```
NAME                      CLASS   HOSTS   ADDRESS         PORTS   AGE
api-gateway               nginx   *       20.50.100.123   80      5m
auth-service              nginx   *       20.50.100.123   80      6m
drug-catalog-service      nginx   *       20.50.100.123   80      7m
inventory-service         nginx   *       20.50.100.123   80      7m
manufacturing-service     nginx   *       20.50.100.123   80      6m
notification-service      nginx   *       20.50.100.123   80      5m
pharma-ui                 nginx   *       20.50.100.123   80      20m
quality-control-service   nginx   *       20.50.100.123   80      6m
supplier-service          nginx   *       20.50.100.123   80      5m
```

All services share the same NGINX LoadBalancer IP, routed by path.

### Test API Endpoints

```bash
EXTERNAL_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

echo "External IP: $EXTERNAL_IP"

# Test auth service
curl -s -o /dev/null -w "%{http_code}" \
  http://$EXTERNAL_IP/api/auth/health
# Expected: 200

# Test drug catalog service
curl -s -o /dev/null -w "%{http_code}" \
  http://$EXTERNAL_IP/api/drugs/health
# Expected: 200

# Test frontend
curl -s -o /dev/null -w "%{http_code}" \
  http://$EXTERNAL_IP
# Expected: 200
```

### Full Login Flow Test

```bash
# 1. Login and capture JWT token
TOKEN=$(curl -s -X POST http://$EXTERNAL_IP/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"changeme"}' \
  | jq -r .token)

echo "Token: ${TOKEN:0:50}..."

# 2. Use token to call a protected endpoint
curl -s http://$EXTERNAL_IP/api/drugs \
  -H "Authorization: Bearer $TOKEN" \
  | jq '.[] | {id, name, category}' | head -20
```

### ArgoCD UI — Verify All Applications

1. Open **https://localhost:8080**
2. All 9 applications should show:
   - **Sync Status:** Synced ✓
   - **Health Status:** Healthy ✓
   - **Last Sync:** < 5 minutes ago

---

## Module 7 Summary

| What We Did | Details |
|------------|---------|
| **Dockerfiles** | Multi-stage Dockerfiles for 6 Java services + 2 Node.js services |
| **Pipeline templates** | Reusable `docker-build-push.yml`, `java-build.yml`, `update-gitops.yml` |
| **Per-service pipelines** | 8 Azure Pipeline YAML files with Lint → Test → Build → Deploy stages |
| **Helm values files** | 8 service-specific values files using ACR image URLs |
| **ArgoCD applications** | 8 ArgoCD Application manifests, automated sync enabled |
| **End-to-end verified** | All 9 services (8 backend + pharma-ui) running in DEV |

| Tag | Repos |
|-----|-------|
| `module-7.1-dockerfiles` | all service repos |
| `module-7.2-pipelines` | all service repos + pipeline-templates |
| `module-7.3-backend-deployed` | gitops |
| `module-7.4-dev-stack-verified` | all repos |

> **Next:** [Module 8 — Environment Promotion](MODULE-8-ENVIRONMENT-PROMOTION.md)
