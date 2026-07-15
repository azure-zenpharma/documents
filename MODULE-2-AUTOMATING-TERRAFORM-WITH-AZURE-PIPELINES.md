# Module 2 — Automating Terraform with Azure Pipelines

> Automate Terraform plan, apply, and destroy through Azure Pipelines with approval gates, exclusive locks, and branch policies.
> Estimated time: 1.5--2 hours.

---

## 2.1 Introduction to Azure Pipelines

Before we create our Terraform pipeline, let's understand how Azure Pipelines works — and how it compares to GitHub Actions.

### What Are Azure Pipelines?

Azure Pipelines is the CI/CD platform built into Azure DevOps. Instead of maintaining a separate Jenkins server, you define automation as YAML files inside your repository. When something happens in your repo (a push, a PR, a manual trigger), Azure DevOps assigns an agent from a pool, runs your stages and steps, and reports the results — all without any infrastructure to manage.

### Core Concepts

> **Triggers** — Events that start a pipeline: a push to a branch (`trigger`), a pull request (`pr`), or a manual run with parameters. Unlike GitHub Actions, Azure Pipelines separates push and PR triggers into distinct top-level YAML keys.
>
> **Stages** — The highest-level grouping in a pipeline. Each stage can contain one or more jobs. Stages run sequentially by default and can have conditions and dependencies. There is no direct equivalent in GitHub Actions — GitHub Actions uses jobs as its top-level grouping.
>
> **Jobs** — A unit of work that runs on an agent. Each job runs on a fresh agent (virtual machine) from a pool. Jobs within a stage run in parallel by default unless you specify `dependsOn`.
>
> **Steps** — A job contains a sequence of steps. Each step is either a `script` (inline shell command), a `bash` step, or a `task` (a pre-built reusable action, like `TerraformInstaller@1`). Steps within a job run sequentially on the same agent.
>
> **Agents and Pools** — Agents are the machines that execute your pipeline. Microsoft provides hosted agents (Ubuntu, macOS, Windows) via the `ubuntu-latest`, `macos-latest`, and `windows-latest` pool images. You can also register self-hosted agents on your own machines.

### Pipeline YAML Syntax

Every Azure Pipeline YAML file follows this structure:

```yaml
trigger:                             # WHEN to run (on push)
  branches:
    include: [main]

pool:                                # WHERE to run (agent pool)
  vmImage: 'ubuntu-latest'

stages:                              # WHAT to run
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo "Hello World"    # Inline shell command
          - task: UseDotNet@2              # Pre-built task
            inputs:
              version: '8.x'
```

### Understanding Triggers

Azure Pipelines supports several trigger types. Our Terraform pipeline uses three:

**1. `trigger` — Fires when code is pushed to a branch (including merges)**
```yaml
trigger:
  branches:
    include: [main]
  paths:
    include:
      - envs/dev/**
      - modules/**
```
This fires when someone pushes (or completes a PR merge) to `main`, but **only** if the changed files are under `envs/dev/` or `modules/`. Changing the README will not trigger an expensive Terraform run.

> **Why `paths` filtering?** Without it, every push to `main` — even editing a README — would trigger Terraform plan and apply. Path filtering saves pipeline minutes and avoids unnecessary plan/apply cycles. Only changes to Terraform code should trigger the Terraform pipeline.

**2. `pr` — Fires when a pull request targets a branch**
```yaml
pr:
  branches:
    include: [main]
  paths:
    include:
      - envs/dev/**
      - modules/**
```
This fires when a PR targeting `main` is created or updated. We use this to run `terraform plan` so reviewers can see what will change before completing the PR.

> **Key difference from GitHub Actions:** In GitHub Actions, `pull_request` is a sub-key under `on:`. In Azure Pipelines, `pr:` is a separate top-level key with its own syntax.

**3. Manual trigger via `parameters`**

Azure Pipelines does not have a direct `workflow_dispatch` equivalent. Instead, you define `parameters` at the top of the pipeline. When you click "Run pipeline" in the Azure DevOps UI, a form appears with your parameters. The pipeline can then reference `${{ parameters.paramName }}` in conditions and scripts.

```yaml
parameters:
  - name: action
    displayName: 'Terraform Action'
    type: string
    default: 'plan'
    values: [plan, apply, destroy]
```

### Key Differences from GitHub Actions

| Concept | GitHub Actions | Azure Pipelines |
|---------|---------------|-----------------|
| **File location** | `.github/workflows/*.yml` | `azure-pipelines.yml` (root, or custom path) |
| **Top-level grouping** | Jobs | Stages > Jobs |
| **Push trigger** | `on: push:` | `trigger:` |
| **PR trigger** | `on: pull_request:` | `pr:` |
| **Manual trigger** | `workflow_dispatch` with `inputs` | `parameters` (shown on "Run pipeline" form) |
| **Pre-built actions** | `uses: actions/checkout@v5` | `task: Checkout@1` (or implicit checkout) |
| **Secrets** | Repository/Environment Secrets | Variable Groups (with secret toggle) |
| **Environment approval** | Environment protection rules | Environment approvals and checks |
| **Concurrency control** | `concurrency:` groups | Exclusive lock check on environments |
| **Cloud auth** | OIDC or secrets | Service Connections |
| **Artifact passing** | `upload-artifact`/`download-artifact` actions | `PublishPipelineArtifact`/`DownloadPipelineArtifact` tasks |

> **Service Connections** are a concept unique to Azure DevOps. A service connection stores the credentials to connect to an external service (Azure subscription, Docker registry, Kubernetes cluster). You create them once in Project Settings, and pipelines reference them by name. This is more centralized than GitHub's approach of storing individual secret values — the connection itself encapsulates the authentication method (service principal, managed identity, etc.).

> **No tag needed** — this section is conceptual background, no code changes.

---

## 2.2 Create Terraform Azure Pipeline

Let's create the pipeline file. Once we understand what it does, we will add the service connections and variables it needs in the next section.

### Step 1: Create the Pipeline File

Azure Pipelines looks for `azure-pipelines.yml` in the root of the repository by default (though you can configure a custom path when creating the pipeline).

```bash
cd ~/devops/azure-zenpharma/infra
```

### Step 2: Create the Pipeline YAML

Create the file `azure-pipelines.yml` in the repository root:

```bash
code ~/devops/azure-zenpharma/infra/azure-pipelines.yml
```

```yaml
# ─────────────────────────────────────────────────────────────────────────────
# Terraform Infrastructure Pipeline
# ─────────────────────────────────────────────────────────────────────────────
# PR to main        → plan only
# Push/merge to main → plan (auto) → environment approval → apply
# Manual run         → plan, apply, or destroy dev environment
# ─────────────────────────────────────────────────────────────────────────────

trigger:
  branches:
    include: [main]
  paths:
    include:
      - envs/dev/**
      - modules/**

pr:
  branches:
    include: [main]
  paths:
    include:
      - envs/dev/**
      - modules/**

parameters:
  - name: action
    displayName: 'Terraform Action'
    type: string
    default: 'plan'
    values: [plan, apply, destroy]
  - name: confirmDestroy
    displayName: 'Type "destroy" to confirm (required when action=destroy)'
    type: string
    default: ''

variables:
  - group: terraform-vars
  - name: TF_VERSION
    value: '1.11.4'
  - name: WORKING_DIR
    value: 'envs/dev'

pool:
  vmImage: 'ubuntu-latest'

# ── Plan Stage ─────────────────────────────────────────────────────────────
stages:
  - stage: Plan
    displayName: 'Terraform Plan'
    jobs:
      - job: TerraformPlan
        displayName: 'Format, Init, Validate, Plan'
        steps:
          - checkout: self

          - task: TerraformInstaller@1
            displayName: 'Install Terraform $(TF_VERSION)'
            inputs:
              terraformVersion: '$(TF_VERSION)'

          - script: terraform fmt -check -recursive
            displayName: 'Terraform Format Check'
            workingDirectory: '$(WORKING_DIR)'

          - script: |
              terraform init \
                -backend-config="resource_group_name=$(TF_STATE_RG)" \
                -backend-config="storage_account_name=$(TF_STATE_STORAGE)" \
                -backend-config="container_name=$(TF_STATE_CONTAINER)" \
                -backend-config="key=envs/dev/terraform.tfstate"
            displayName: 'Terraform Init'
            workingDirectory: '$(WORKING_DIR)'
            env:
              ARM_CLIENT_ID: $(ARM_CLIENT_ID)
              ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
              ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
              ARM_TENANT_ID: $(ARM_TENANT_ID)

          - script: terraform validate -no-color
            displayName: 'Terraform Validate'
            workingDirectory: '$(WORKING_DIR)'

          - script: |
              terraform plan \
                -var="db_password=$(DEV_DB_PASSWORD)" \
                -var="jwt_secret=$(DEV_JWT_SECRET)" \
                -out=$(Build.ArtifactStagingDirectory)/tfplan \
                -no-color
            displayName: 'Terraform Plan'
            workingDirectory: '$(WORKING_DIR)'
            env:
              ARM_CLIENT_ID: $(ARM_CLIENT_ID)
              ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
              ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
              ARM_TENANT_ID: $(ARM_TENANT_ID)

          - task: PublishPipelineArtifact@1
            displayName: 'Publish Plan Artifact'
            inputs:
              targetPath: '$(Build.ArtifactStagingDirectory)/tfplan'
              artifactName: 'tfplan'
            condition: succeeded()

  # ── Apply Stage ────────────────────────────────────────────────────────────
  - stage: Apply
    displayName: 'Terraform Apply'
    dependsOn: Plan
    condition: |
      and(
        succeeded(),
        or(
          and(
            eq(variables['Build.SourceBranch'], 'refs/heads/main'),
            ne(variables['Build.Reason'], 'PullRequest')
          ),
          and(
            eq(variables['Build.Reason'], 'Manual'),
            eq('${{ parameters.action }}', 'apply')
          )
        )
      )
    jobs:
      - deployment: TerraformApply
        displayName: 'Apply Infrastructure'
        environment: 'dev'
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - task: TerraformInstaller@1
                  displayName: 'Install Terraform $(TF_VERSION)'
                  inputs:
                    terraformVersion: '$(TF_VERSION)'

                - script: |
                    terraform init \
                      -backend-config="resource_group_name=$(TF_STATE_RG)" \
                      -backend-config="storage_account_name=$(TF_STATE_STORAGE)" \
                      -backend-config="container_name=$(TF_STATE_CONTAINER)" \
                      -backend-config="key=envs/dev/terraform.tfstate"
                  displayName: 'Terraform Init'
                  workingDirectory: '$(WORKING_DIR)'
                  env:
                    ARM_CLIENT_ID: $(ARM_CLIENT_ID)
                    ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
                    ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
                    ARM_TENANT_ID: $(ARM_TENANT_ID)

                - task: DownloadPipelineArtifact@2
                  displayName: 'Download Plan Artifact'
                  inputs:
                    artifact: 'tfplan'
                    path: '$(WORKING_DIR)'

                - script: |
                    chmod +x tfplan
                    terraform apply \
                      -auto-approve \
                      -no-color \
                      tfplan
                  displayName: 'Terraform Apply'
                  workingDirectory: '$(WORKING_DIR)'
                  env:
                    ARM_CLIENT_ID: $(ARM_CLIENT_ID)
                    ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
                    ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
                    ARM_TENANT_ID: $(ARM_TENANT_ID)

  # ── Destroy Stage ──────────────────────────────────────────────────────────
  - stage: Destroy
    displayName: 'Terraform Destroy'
    dependsOn: []
    condition: |
      and(
        eq(variables['Build.Reason'], 'Manual'),
        eq('${{ parameters.action }}', 'destroy'),
        eq('${{ parameters.confirmDestroy }}', 'destroy')
      )
    jobs:
      - deployment: TerraformDestroy
        displayName: 'Destroy Infrastructure'
        environment: 'dev'
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - task: TerraformInstaller@1
                  displayName: 'Install Terraform $(TF_VERSION)'
                  inputs:
                    terraformVersion: '$(TF_VERSION)'

                - script: |
                    terraform init \
                      -backend-config="resource_group_name=$(TF_STATE_RG)" \
                      -backend-config="storage_account_name=$(TF_STATE_STORAGE)" \
                      -backend-config="container_name=$(TF_STATE_CONTAINER)" \
                      -backend-config="key=envs/dev/terraform.tfstate"
                  displayName: 'Terraform Init'
                  workingDirectory: '$(WORKING_DIR)'
                  env:
                    ARM_CLIENT_ID: $(ARM_CLIENT_ID)
                    ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
                    ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
                    ARM_TENANT_ID: $(ARM_TENANT_ID)

                - script: |
                    terraform destroy \
                      -var="db_password=$(DEV_DB_PASSWORD)" \
                      -var="jwt_secret=$(DEV_JWT_SECRET)" \
                      -auto-approve \
                      -no-color
                  displayName: 'Terraform Destroy'
                  workingDirectory: '$(WORKING_DIR)'
                  env:
                    ARM_CLIENT_ID: $(ARM_CLIENT_ID)
                    ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
                    ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
                    ARM_TENANT_ID: $(ARM_TENANT_ID)
```

### Step 3: Understanding the Pipeline — Section by Section

Let's walk through every important design decision in this pipeline.

#### Triggers and Path Filtering

```yaml
trigger:
  branches:
    include: [main]
  paths:
    include:
      - envs/dev/**
      - modules/**

pr:
  branches:
    include: [main]
  paths:
    include:
      - envs/dev/**
      - modules/**
```

The pipeline has two trigger blocks. `trigger:` fires on pushes (including PR merges) to `main`. `pr:` fires when a pull request targeting `main` is created or updated. Both use **path filtering**. The pipeline only runs when files under `envs/dev/` or `modules/` change. This means:
- Editing the README or `.gitignore` does **not** trigger the pipeline
- Adding a new module under `modules/` **does** trigger it
- Changing `envs/qa/` does **not** trigger it (we would create a separate pipeline for each environment)

> **Why not a single `'**/*.tf'` filter?** Being explicit about `envs/dev/**` and `modules/**` prevents accidentally triggering dev deployments when working on other environments. Each environment should have its own pipeline (or its own path filter).

> **Why separate `trigger:` and `pr:` blocks?** In Azure Pipelines, push triggers and PR triggers are configured independently — unlike GitHub Actions where both are sub-keys under `on:`. This separation gives you fine-grained control. For example, you could have PR triggers watch additional paths (like `tests/`) that push triggers ignore.

#### Parameters (Manual Trigger)

```yaml
parameters:
  - name: action
    displayName: 'Terraform Action'
    type: string
    default: 'plan'
    values: [plan, apply, destroy]
  - name: confirmDestroy
    displayName: 'Type "destroy" to confirm (required when action=destroy)'
    type: string
    default: ''
```

Parameters serve the same purpose as `workflow_dispatch` inputs in GitHub Actions. When you click **Run pipeline** in the Azure DevOps UI, a form appears with these parameters. The `values` list creates a dropdown for the `action` parameter. The `confirmDestroy` parameter is a free-text field — the user must manually type "destroy" to confirm.

> **Key difference from GitHub Actions:** Parameters in Azure Pipelines are resolved at **compile time** (before the pipeline runs), not at runtime. This means you reference them with the template expression syntax `${{ parameters.action }}` (double curly braces with `$`), not the runtime expression syntax `$(variableName)`. This compile-time resolution is what makes parameters work in stage conditions.

#### Variables and Variable Groups

```yaml
variables:
  - group: terraform-vars
  - name: TF_VERSION
    value: '1.11.4'
  - name: WORKING_DIR
    value: 'envs/dev'
```

The `variables` block combines two sources:

1. **Variable group `terraform-vars`** — A named collection of variables (and secrets) stored in Azure DevOps Library. We will create this in Section 2.3. It contains values like `ARM_CLIENT_ID`, `DEV_DB_PASSWORD`, `TF_STATE_RG`, etc.
2. **Inline variables** — Simple key-value pairs defined directly in the YAML. `TF_VERSION` and `WORKING_DIR` are not sensitive and are convenient to have visible in the pipeline file.

> **Why variable groups instead of inline variables for everything?** Variable groups let you store secrets (masked, encrypted) and share the same set of variables across multiple pipelines. You cannot store secrets as inline YAML variables — they would be visible in the repository.

#### Pool Configuration

```yaml
pool:
  vmImage: 'ubuntu-latest'
```

This tells Azure DevOps to use a Microsoft-hosted Ubuntu agent. The `pool` block is defined at the top level and applies to all stages/jobs unless overridden. This is equivalent to `runs-on: ubuntu-latest` in GitHub Actions, but in Azure Pipelines you can also specify self-hosted pools by name.

#### Plan Stage — Format, Init, Validate, Plan

```yaml
stages:
  - stage: Plan
    displayName: 'Terraform Plan'
    jobs:
      - job: TerraformPlan
        steps:
          - checkout: self
```

The Plan stage runs on every trigger: push to main, PR, and manual run. It has a single job with sequential steps.

`checkout: self` is the Azure Pipelines equivalent of `actions/checkout@v5`. It clones the repository into the agent's working directory. In Azure Pipelines, the checkout step is actually implicit for regular jobs (it happens automatically), but explicit for deployment jobs. We include it explicitly for clarity.

```yaml
          - task: TerraformInstaller@1
            displayName: 'Install Terraform $(TF_VERSION)'
            inputs:
              terraformVersion: '$(TF_VERSION)'
```

`TerraformInstaller@1` is a marketplace task that downloads and installs a specific version of Terraform on the agent. This is the Azure Pipelines equivalent of `hashicorp/setup-terraform@v4` in GitHub Actions.

> **Where do tasks come from?** Azure DevOps has a marketplace of tasks (similar to GitHub Marketplace for actions). Some tasks are built-in, others are installed from the marketplace. `TerraformInstaller@1` comes from the official HashiCorp extension. You may need to install it in your Azure DevOps organization first: go to Organization Settings > Extensions > Browse marketplace > search "Terraform".

```yaml
          - script: |
              terraform init \
                -backend-config="resource_group_name=$(TF_STATE_RG)" \
                -backend-config="storage_account_name=$(TF_STATE_STORAGE)" \
                -backend-config="container_name=$(TF_STATE_CONTAINER)" \
                -backend-config="key=envs/dev/terraform.tfstate"
            displayName: 'Terraform Init'
            workingDirectory: '$(WORKING_DIR)'
            env:
              ARM_CLIENT_ID: $(ARM_CLIENT_ID)
              ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
              ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
              ARM_TENANT_ID: $(ARM_TENANT_ID)
```

Terraform Init configures the Azure Storage backend and downloads providers. Notice two important patterns:

1. **`-backend-config` flags** — We pass backend configuration values from the variable group rather than hardcoding them in `backend.tf`. This makes the same Terraform code work with different storage accounts for different environments.

2. **`env:` block** — The AzureRM Terraform provider authenticates using four environment variables: `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_SUBSCRIPTION_ID`, and `ARM_TENANT_ID`. We map them from the variable group using the `env:` block. The values from the variable group marked as secrets will be masked in the pipeline logs.

> **Why environment variables instead of a Service Connection task?** Azure DevOps Service Connections are designed for Azure CLI tasks (`AzureCLI@2`) and Azure PowerShell tasks. Terraform does not natively understand Service Connections — it uses its own provider authentication. The most straightforward approach is to pass the service principal credentials as environment variables that the AzureRM provider expects. An alternative approach using `AzureCLI@2` to set these variables dynamically is possible but adds complexity.

```yaml
          - script: |
              terraform plan \
                -var="db_password=$(DEV_DB_PASSWORD)" \
                -var="jwt_secret=$(DEV_JWT_SECRET)" \
                -out=$(Build.ArtifactStagingDirectory)/tfplan \
                -no-color
            displayName: 'Terraform Plan'
            workingDirectory: '$(WORKING_DIR)'
```

The plan command saves its output to the artifact staging directory. `$(Build.ArtifactStagingDirectory)` is a predefined Azure Pipelines variable that points to a temporary directory designed for artifacts that will be published.

> **Why `-no-color`?** Terraform uses ANSI color codes by default to highlight additions (green), deletions (red), and changes (yellow). These color codes appear as garbled escape sequences in pipeline logs. `-no-color` produces clean, readable output.

#### Artifact Passing Between Stages

```yaml
          - task: PublishPipelineArtifact@1
            displayName: 'Publish Plan Artifact'
            inputs:
              targetPath: '$(Build.ArtifactStagingDirectory)/tfplan'
              artifactName: 'tfplan'
            condition: succeeded()
```

In the Apply stage:
```yaml
                - task: DownloadPipelineArtifact@2
                  displayName: 'Download Plan Artifact'
                  inputs:
                    artifact: 'tfplan'
                    path: '$(WORKING_DIR)'
```

> **Why upload/download the plan file?** Each stage runs on a separate agent (virtual machine). The Plan stage generates a `tfplan` binary file that captures exactly what changes Terraform will make. The Apply stage needs this file to apply those exact changes — not re-plan and potentially apply different changes. Pipeline artifacts are the mechanism to pass files between stages.
>
> **Why `PublishPipelineArtifact` instead of `PublishBuildArtifacts`?** Azure Pipelines has two artifact systems: the older "Build Artifacts" (`PublishBuildArtifacts@1`) and the newer "Pipeline Artifacts" (`PublishPipelineArtifact@1`). Pipeline Artifacts are faster, support larger files, and are the recommended approach.

#### Apply Stage — Conditions and Deployment Job

```yaml
  - stage: Apply
    displayName: 'Terraform Apply'
    dependsOn: Plan
    condition: |
      and(
        succeeded(),
        or(
          and(
            eq(variables['Build.SourceBranch'], 'refs/heads/main'),
            ne(variables['Build.Reason'], 'PullRequest')
          ),
          and(
            eq(variables['Build.Reason'], 'Manual'),
            eq('${{ parameters.action }}', 'apply')
          )
        )
      )
```

The Apply stage condition has three important properties:

1. **`dependsOn: Plan`** — Only runs after the Plan stage succeeds
2. **`succeeded()`** — Only runs if the Plan stage completed successfully
3. **The `or(...)` condition** — Only runs in two scenarios:
   - A push to `main` that is **not** a PR (i.e., a merge or direct push) — `eq(variables['Build.SourceBranch'], 'refs/heads/main')` AND `ne(variables['Build.Reason'], 'PullRequest')`
   - A manual run with `action: apply` — `eq(variables['Build.Reason'], 'Manual')` AND `eq('${{ parameters.action }}', 'apply')`

This prevents apply from running on pull requests — PRs only get a plan.

> **Azure Pipelines condition syntax vs GitHub Actions `if:`:** Azure Pipelines uses a function-based syntax: `and()`, `or()`, `eq()`, `ne()`. GitHub Actions uses JavaScript-like expressions: `&&`, `||`, `==`, `!=`. The concepts are the same, but the syntax is different. Also note that `${{ parameters.action }}` uses template expression syntax (resolved at compile time), while `variables['Build.Reason']` uses runtime expression syntax (resolved at execution time).

```yaml
    jobs:
      - deployment: TerraformApply
        displayName: 'Apply Infrastructure'
        environment: 'dev'
        strategy:
          runOnce:
            deploy:
              steps:
                ...
```

The Apply stage uses a **deployment job** instead of a regular job. This is a critical difference from the Plan stage:

- **`deployment:` instead of `job:`** — Deployment jobs are a special job type that integrates with Azure DevOps Environments. They support approval gates, deployment history tracking, and exclusive locks.
- **`environment: 'dev'`** — This links the job to the `dev` environment in Azure DevOps. When the pipeline reaches this stage, it pauses and waits for any checks configured on the environment (approvals, exclusive lock) to pass.
- **`strategy: runOnce: deploy:`** — The deployment strategy. `runOnce` is the simplest strategy — it runs the steps once. Other strategies like `rolling` and `canary` are available for more complex scenarios. The `deploy` lifecycle hook is where the actual deployment steps go.

> **Why deployment jobs for Apply and Destroy but not Plan?** The Plan stage runs `terraform plan`, which is a read-only operation — it does not modify infrastructure. There is no need for approval gates or deployment tracking. Apply and Destroy modify real infrastructure, so they benefit from the safety features that deployment jobs provide: approval gates, exclusive locks, and deployment history.

```yaml
                - script: |
                    chmod +x tfplan
                    terraform apply \
                      -auto-approve \
                      -no-color \
                      tfplan
                  displayName: 'Terraform Apply'
                  workingDirectory: '$(WORKING_DIR)'
```

> **Why `-auto-approve`?** Normally `terraform apply` asks "Do you want to perform these actions?" and waits for you to type `yes`. In CI, there is no one to type `yes`. We use `-auto-approve` to skip the prompt. This is safe because:
> 1. We are applying a **saved plan file** (`tfplan`), not re-planning — so the changes are exactly what was reviewed
> 2. A human already approved the PR (code review) and the environment gate (approval in Azure DevOps)
> 3. The plan output was visible in the Plan stage logs for review

> **Why `chmod +x tfplan`?** When pipeline artifacts are downloaded, file permissions may not be preserved. The plan file is a binary that Terraform needs to read. On some systems, the downloaded file may lack execute permissions. `chmod +x` ensures the file is accessible. This is a defensive measure — it may not always be necessary, but it prevents a class of "permission denied" errors.

#### Destroy Stage — Safety Gates

```yaml
  - stage: Destroy
    displayName: 'Terraform Destroy'
    dependsOn: []
    condition: |
      and(
        eq(variables['Build.Reason'], 'Manual'),
        eq('${{ parameters.action }}', 'destroy'),
        eq('${{ parameters.confirmDestroy }}', 'destroy')
      )
```

> **Why `dependsOn: []`?** By default, stages depend on the previous stage. If we did not set `dependsOn: []`, the Destroy stage would depend on Apply, which depends on Plan. The Destroy stage would never run because the Apply stage condition would fail (destroy is not apply), and a failed/skipped dependency blocks downstream stages. By setting `dependsOn: []` (empty array), the Destroy stage has no dependencies — it can run independently.
>
> **Why so many safety gates for destroy?** Destroying infrastructure is irreversible. This stage requires three conditions to align:
> 1. It must be triggered **manually** (`Build.Reason == 'Manual'`) — no automated destroys from pushes or PRs
> 2. The `action` parameter must be set to **`destroy`** — prevents accidental runs with the default `plan` action
> 3. The user must type the word **`destroy`** in the `confirmDestroy` parameter — prevents accidental clicks
> 4. The `environment: 'dev'` on the deployment job adds a fourth gate: a reviewer must approve the run
>
> **Four layers of protection.** An accidental destroy requires someone to: (1) click "Run pipeline" manually, (2) select "destroy" from the action dropdown, (3) type the word "destroy" in the confirmation field, and (4) approve the environment deployment. This level of paranoia is appropriate — a single `terraform destroy` can delete databases, clusters, and all the data in them.

> **Why does Destroy NOT use a saved plan file?** Unlike Apply, the Destroy stage does not depend on the Plan stage (`dependsOn: []`). It runs `terraform destroy` directly, which computes its own destruction plan. This is intentional — you might want to destroy infrastructure even when the Plan stage would fail (e.g., if your Terraform code has errors but you need to tear down what was previously created).

#### Exclusive Lock Instead of Concurrency Groups

In GitHub Actions, we used `concurrency:` groups to prevent parallel Terraform runs:
```yaml
# GitHub Actions approach:
concurrency:
  group: terraform-${{ github.ref }}
  cancel-in-progress: false
```

Azure Pipelines does not have a direct equivalent of concurrency groups. Instead, we use an **Exclusive Lock** check on the environment (configured in Section 2.4). When a deployment job targets an environment with an exclusive lock, Azure DevOps ensures only one deployment to that environment runs at a time. Other runs are queued and wait.

> **Why is this important for Terraform?** Terraform modifies real infrastructure and uses a state file. If two pipeline runs execute `terraform apply` simultaneously, they can corrupt the state file and create orphaned resources. The exclusive lock on the `dev` environment ensures only one Apply or Destroy runs at a time — other runs wait in the queue.

### Step 4: Verify Your File Structure

```bash
ls -la ~/devops/azure-zenpharma/infra/azure-pipelines.yml
```

**Expected output:**
```
-rw-r--r--  1 user  staff  XXXX  date time  azure-pipelines.yml
```

### Step 5: Commit and Push

```bash
cd ~/devops/azure-zenpharma/infra
git add azure-pipelines.yml
git commit -m "ci: add terraform Azure Pipelines pipeline"
git push origin main
```

> **Note:** Pushing this commit will NOT trigger the pipeline — the `paths` filter only watches `envs/dev/**` and `modules/**`, and we only changed the root `azure-pipelines.yml`. Azure DevOps will register the pipeline (it appears in Pipelines once you create it in the UI), but it will not run until a commit modifies actual Terraform code. You can also trigger it manually using the **Run pipeline** button once the pipeline is created.

> **Tag `infra` repo: `module-2.2-terraform-pipeline`**
> ```bash
> cd ~/devops/azure-zenpharma/infra
> git tag -a module-2.2-terraform-pipeline -m "Module 2.2: Terraform Azure Pipelines pipeline"
> git push origin module-2.2-terraform-pipeline
> ```

---

## 2.3 Adding Service Connections and Variables

Now that we have the pipeline YAML, we need to configure the credentials and variables it references. Azure DevOps provides two mechanisms: **Service Connections** (centralized authentication to external services) and **Variable Groups** (collections of variables and secrets shared across pipelines).

### Understanding Secrets vs. Variables

> **Secrets** (variables with the lock icon enabled) are for sensitive values like passwords, client secrets, and access keys. They are encrypted at rest, never shown in pipeline logs (Azure DevOps automatically masks them), and cannot be read back after being set — only overwritten. In pipeline YAML, you must explicitly map secrets to environment variables using the `env:` block for `script` steps; they are not automatically available as environment variables.
>
> **Variables** (without the lock icon) are for non-sensitive configuration like resource group names, storage account names, and subscription IDs. They are stored in plaintext, visible in logs, and can be read back in the Azure DevOps UI.
>
> **Rule of thumb:** If you would be uncomfortable seeing the value in a public build log, mark it as a secret. Otherwise, leave it as a plain variable.

### Step 1: Create Azure DevOps Service Connection

A service connection stores the credentials to authenticate with Azure. Even though our pipeline passes credentials via environment variables (not via the `AzureCLI@2` task), creating a service connection is useful for future pipelines and provides a centralized place to manage the service principal.

1. Go to your Azure DevOps project: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. Click **Project Settings** (gear icon, bottom left)
3. In the left sidebar under **Pipelines**, click **Service connections**
4. Click **New service connection** (or **Create service connection**)
5. Select **Azure Resource Manager**
6. Click **Next**

**Choose authentication method:**

**Option A — Service principal (automatic):**
- Azure DevOps creates a new service principal for you
- Select your Azure subscription from the dropdown
- Service connection name: `azure-pharma-dev`
- Check "Grant access permission to all pipelines"
- Click **Save**

**Option B — Service principal (manual) — use the SP from Module 1.1:**
- Select **Service principal (manual)**
- Subscription Id: Your Azure subscription ID (from `az account show --query id -o tsv`)
- Subscription Name: Your subscription name
- Service Principal Id: The `appId` from `az ad sp create-for-rbac` (Module 1.1)
- Service principal key: The `password` from `az ad sp create-for-rbac`
- Tenant ID: The `tenant` from `az ad sp create-for-rbac`
- Service connection name: `azure-pharma-dev`
- Check "Grant access permission to all pipelines"
- Click **Verify and save**

> **Which option to choose?** If you created a service principal manually in Module 1.1, use Option B to reuse it. Option A is simpler (Azure DevOps creates everything for you), but it creates a separate service principal that you would need to grant Terraform-appropriate permissions to (Contributor on the subscription or relevant resource groups). For this course, either approach works.

### Step 2: Create Variable Group `terraform-vars`

1. Go to your Azure DevOps project: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. In the left sidebar, click **Pipelines** > **Library**
3. Click **+ Variable group**
4. Name: `terraform-vars`

**Add the following variables (click "+ Add" for each):**

**Plain variables (leave the lock icon unlocked):**

| Name | Value | Notes |
|------|-------|-------|
| `TF_STATE_RG` | `zen-pharma-terraform-rg` | Resource group for the state storage account |
| `TF_STATE_STORAGE` | `zenpharmatfstate<unique>` | Storage account name from Module 1.4 (must be globally unique) |
| `TF_STATE_CONTAINER` | `tfstate` | Blob container name for state files |
| `ARM_SUBSCRIPTION_ID` | Your subscription ID | Run: `az account show --query id -o tsv` |

**Secret variables (click the lock icon to mark as secret):**

| Name | Value | Notes |
|------|-------|-------|
| `ARM_CLIENT_ID` | Service principal appId | From `az ad sp create-for-rbac` (Module 1.1) |
| `ARM_CLIENT_SECRET` | Service principal password | From `az ad sp create-for-rbac` (Module 1.1) |
| `ARM_TENANT_ID` | Azure AD tenant ID | From `az ad sp create-for-rbac` or `az account show --query tenantId -o tsv` |
| `DEV_DB_PASSWORD` | A strong password | For the dev PostgreSQL Flexible Server (e.g., `MyDevDb#2025!Secure`) |
| `DEV_JWT_SECRET` | A random string | For JWT signing (e.g., `dev-jwt-secret-zenpharma-2025`) |

> **Important:** Use a strong password for `DEV_DB_PASSWORD` with uppercase, lowercase, numbers, and special characters. Azure Database for PostgreSQL rejects weak passwords. Do NOT use quotes or backslashes in the password — they can cause escaping issues in shell commands.

5. Click **Save** at the top of the page

You should see 9 variables listed: 4 plain variables and 5 secrets (shown with a lock icon).

> **Why `ARM_SUBSCRIPTION_ID` as a plain variable?** The subscription ID is not sensitive — it is visible in the Azure Portal URL and in many Azure CLI outputs. Making it a plain variable keeps it visible in logs for debugging. However, the three credentials (`ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_TENANT_ID`) are sensitive and should be secrets.

### Step 3: Link Variable Group to Pipeline

The pipeline YAML already references the variable group:

```yaml
variables:
  - group: terraform-vars
```

This line tells Azure Pipelines to load all variables from the `terraform-vars` group. However, the first time a pipeline uses a variable group, Azure DevOps may require you to authorize the access:

1. Go to **Pipelines** > **Library**
2. Click on `terraform-vars`
3. Click the **Pipeline permissions** tab (or the lock icon at the top)
4. Click **+** and add your Terraform pipeline
5. Alternatively, on the first pipeline run, Azure DevOps will show an "Authorize resources" button — click it to grant access

> **Why explicit authorization?** Variable groups can contain secrets. Azure DevOps requires you to explicitly grant each pipeline access to a variable group. This prevents a rogue pipeline in another repo from accessing your secrets.

### Step 4: Create the Pipeline in Azure DevOps

Unlike GitHub Actions (which automatically discovers workflow files in `.github/workflows/`), Azure Pipelines requires you to explicitly create a pipeline and point it to the YAML file.

1. Go to **Pipelines** > **Pipelines**
2. Click **New pipeline** (or **Create Pipeline**)
3. Select **Azure Repos Git** as the source
4. Select the `infra` repository
5. Select **Existing Azure Pipelines YAML file**
6. Branch: `main`
7. Path: `/azure-pipelines.yml`
8. Click **Continue**
9. Review the YAML — click **Run** to save and run, or click the dropdown arrow next to Run and select **Save** to save without running

> **The pipeline is now registered.** It will trigger automatically when files matching the path filters change on `main` or in a PR targeting `main`. You can also trigger it manually by clicking **Run pipeline**.

### Step 5: Verify Variable Group Is Linked

There is no way to view secret values after creation — this is by design. To verify the variables work, we will run the pipeline in Section 2.5. For now, double-check:

1. The `terraform-vars` variable group exists with 9 variables
2. The 5 secret variables show a lock icon
3. The pipeline has been authorized to use the variable group

---

## 2.4 Enable Branch Policies and Approval Process

Right now, anyone can push directly to `main`, which triggers an immediate apply. That is dangerous — a typo could destroy infrastructure. We need two safety layers:

1. **Branch policies** — Prevent direct pushes to `main`; require pull requests with passing checks
2. **Environment approval** — Require a human to approve before `terraform apply` runs
3. **Exclusive lock** — Prevent parallel Terraform runs against the same environment

### Step 1: Configure Branch Policies on `main`

1. Go to your Azure DevOps project: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. In the left sidebar, click **Repos** > **Branches**
3. Find the `main` branch in the list
4. Click the three-dot menu (**...**) next to `main`
5. Click **Branch policies**

**Configure the following policies:**

**Require minimum number of reviewers:**
- Toggle **ON**
- Minimum number of reviewers: **0** (for solo work)
- Check "Allow requestors to approve their own changes"

> **Why set required reviewers to 0?** We want learners to experience the PR workflow — create a branch, open a PR, see the plan run, review it, then complete the PR. But since you are working solo, requiring an approval from another person would block you. Setting it to 0 means: a PR is required (no direct pushes to `main`), but you can complete it yourself without waiting for a reviewer.
>
> In a real team, you would set this to 1 or 2 so that a colleague reviews every infrastructure change before it goes to `main`.

**Require linked work items (optional):**
- Toggle **OFF** for this course (toggle ON in production to enforce traceability)

**Build validation (add the Terraform pipeline):**
- Click **+ Add build policy**
- Build pipeline: Select your Terraform pipeline
- Trigger: **Automatic**
- Policy requirement: **Required** (the PR cannot be completed if the build fails)
- Build expiration: **Immediately when `main` is updated** (ensures the plan is re-run if `main` changes while the PR is open)
- Display name: `Terraform Plan`
- Click **Save**

> **Why add build validation?** This ensures `terraform plan` runs automatically on every PR and the result is visible in the PR page. If the plan fails (syntax error, missing variable, provider issue), the PR is blocked from being completed. Unlike GitHub Actions where status checks can be tricky to match by name, Azure DevOps build validation links directly to a pipeline — no name-matching issues.

6. Click **Save changes** at the top

### Step 2: Create Azure DevOps Environment `dev`

Azure DevOps Environments provide deployment gates — most importantly, approval checks and exclusive locks. When a deployment job references an environment, it pauses and waits for all checks to pass before proceeding.

1. Go to **Pipelines** > **Environments**
2. Click **New environment**
3. Name: `dev`
4. Description: `Dev environment for Terraform infrastructure`
5. Resource: **None** (we are not deploying to a specific resource — Terraform manages its own targets)
6. Click **Create**

### Step 3: Add Approval Check to Environment

1. On the `dev` environment page, click **Approvals and checks** (or the three-dot menu > **Approvals and checks**)
2. Click **+ Add check** (or the **+** button)
3. Select **Approvals**
4. Add yourself as an approver (search for your name/email)
5. Under **Advanced**:
   - Timeout: **1440 minutes** (24 hours — how long to wait for approval before the pipeline fails)
   - Allow approvers to approve their own runs: **Check this** (required for solo work)
6. Click **Create**

> **Why an environment with approval?** Our pipeline's Apply and Destroy stages use `environment: 'dev'`. When these stages run, Azure DevOps sees the approval check and pauses the pipeline. A notification is sent to the approvers. Only after an approver clicks "Approve" does the deployment job proceed. This gives you a final checkpoint to review the plan output before applying changes to real infrastructure.

### Step 4: Add Exclusive Lock Check to Environment

1. On the same `dev` environment page, click **Approvals and checks**
2. Click **+ Add check** (or the **+** button)
3. Select **Exclusive Lock**
4. Click **Create**

> **What does the exclusive lock do?** When multiple pipeline runs target the same environment simultaneously, the exclusive lock ensures only one deployment job runs at a time. Other runs are queued and wait for the current deployment to finish. This is critical for Terraform — parallel `terraform apply` commands against the same state file can corrupt state and create orphaned resources.
>
> **How does this compare to GitHub Actions `concurrency:` groups?** In GitHub Actions, you define concurrency groups in the workflow YAML. In Azure Pipelines, the exclusive lock is configured on the environment itself — it is a property of the target, not the pipeline. This means the protection applies to ALL pipelines that deploy to the `dev` environment, not just the Terraform pipeline. This is arguably a more robust approach.

### Step 5: Understand the Full Workflow

Now that branch policies and environment checks are configured, here is the complete flow for making an infrastructure change:

```
1. Create a feature branch
   +-- git checkout -b feat/add-new-module

2. Make changes and push
   +-- git push origin feat/add-new-module

3. Create a Pull Request (PR) against main
   +-- Azure DevOps triggers: pr event
   +-- Pipeline runs: Plan stage executes terraform plan
   +-- PR shows: Build validation - Terraform Plan (passed or failed)

4. Code Review
   +-- Reviewer reads the PR diff (Terraform code changes)
   +-- Reviewer checks the plan output in the pipeline logs
   +-- Reviewer approves the PR (or it auto-approves with 0 required reviewers)

5. Complete (merge) the PR
   +-- Azure DevOps triggers: trigger event (push to main)
   +-- Pipeline runs: Plan stage re-runs -> Apply stage starts
   +-- Apply stage pauses: "Waiting for approval - dev environment"

6. Environment Approval
   +-- Approver sees notification (email or Azure DevOps bell icon)
   +-- Reviews the plan output one final time
   +-- Clicks "Approve"

7. Apply Executes
   +-- terraform apply runs with the saved plan file
   +-- Infrastructure is created/updated in Azure
```

> **Two levels of approval:**
> 1. **PR review** — Reviews the code changes (what Terraform code was added/modified)
> 2. **Environment approval** — Reviews the plan output (what Azure resources will actually be created/changed/destroyed)
>
> This separation is important because the same Terraform code can produce different plans depending on the current state of the infrastructure.

---

## 2.5 Run Terraform Through Azure Pipelines

Now let's test the full workflow by pushing a change through the CI pipeline.

### Step 1: Create a Feature Branch

Since we enabled branch policies, we can no longer push directly to `main`. All changes must go through a pull request.

```bash
cd ~/devops/azure-zenpharma/infra
git checkout -b feat/trigger-ci
```

### Step 2: Make a Small Change

We need to change a file under `envs/dev/` or `modules/` to trigger the pipeline (path filtering). Let's add a comment to the main Terraform configuration:

```bash
code ~/devops/azure-zenpharma/infra/envs/dev/main.tf
```

Add a comment at the top of the file:

```hcl
# ZenPharma Dev Environment — managed via Azure Pipelines CI/CD
locals {
  project = "pharma"
  env     = "dev"
  region  = "eastus"
}
...
```

### Step 3: Commit and Push the Feature Branch

```bash
cd ~/devops/azure-zenpharma/infra
git add envs/dev/main.tf
git commit -m "ci: trigger initial CI pipeline run"
git push origin feat/trigger-ci
```

### Step 4: Create a Pull Request

**Option A — Azure DevOps CLI:**

```bash
az repos pr create \
  --organization https://dev.azure.com/azure-zenpharma \
  --project zenpharma \
  --repository infra \
  --source-branch feat/trigger-ci \
  --target-branch main \
  --title "ci: trigger initial terraform CI pipeline" \
  --description "Trigger the Terraform Azure Pipeline to verify the pipeline works end-to-end."
```

**Option B — Azure DevOps Web UI:**

1. Go to `https://dev.azure.com/azure-zenpharma/zenpharma/_git/infra`
2. You will see a banner: "feat/trigger-ci updated — Create a pull request"
3. Click **Create a pull request**
4. Title: `ci: trigger initial terraform CI pipeline`
5. Description: `Trigger the Terraform Azure Pipeline to verify the pipeline works end-to-end.`
6. Click **Create**

### Step 5: Watch the Plan Run

1. On the PR page, you will see the **Build Validation** section showing the Terraform pipeline running (or queued)
2. Click on the pipeline run link to see the execution
3. Click on the **Plan** stage in the pipeline view
4. Click on the **Format, Init, Validate, Plan** job
5. Expand each step to see the output:
   - **Terraform Format Check** — Verifies code formatting
   - **Terraform Init** — Downloads providers and initializes backend
   - **Terraform Validate** — Checks syntax
   - **Terraform Plan** — Shows what will be created/changed/destroyed

**Expected plan output (summary line):**

```
Plan: XX to add, 0 to change, 0 to destroy.
```

> **Note:** The Apply stage will NOT run at this point — its condition excludes PR triggers. The PR only triggers the Plan stage.

6. Once the plan succeeds, the PR build validation shows a green checkmark

### Step 6: Review and Complete the PR

1. On the PR page, click the **Files** tab to review the code diff
2. Since we set minimum reviewers to 0, you can complete the PR yourself
3. Click **Complete** (top right)
4. In the completion dialog:
   - Merge type: **Merge (no fast forward)** or **Squash commit** (your preference)
   - Check "Delete feat/trigger-ci after merging" (optional cleanup)
5. Click **Complete merge**

### Step 7: Watch Plan and Apply on Main

After completing the PR, the push to `main` triggers the pipeline again:

1. Go to **Pipelines** > **Pipelines** in the left sidebar
2. Click on your Terraform pipeline
3. You should see a new pipeline run triggered by the merge
4. Click on the run to see the stages:
   - **Terraform Plan** — Runs first (should succeed)
   - **Terraform Apply** — Shows a "Review" button, waiting for environment approval

5. The Apply stage shows: **Waiting for review** (with a blue clock icon)

### Step 8: Approve and Apply

1. Click the **Review** button on the Apply stage (or click the notification bell and find the approval request)
2. You will see the approval dialog:
   - Review the pipeline run — you can navigate back to the Plan stage to check the `terraform plan` output
   - Optionally add a comment (e.g., "Plan looks good, applying")
3. Click **Approve**

The Apply stage now runs:
- Downloads the plan file from the Plan stage
- Runs `terraform init`
- Runs `terraform apply -auto-approve tfplan`

**Expected output:**
```
Apply complete! Resources: XX added, 0 changed, 0 destroyed.
```

### Step 9: Verify Infrastructure in Azure Portal

1. Go to the **Azure Portal**: `https://portal.azure.com`
2. Check the following resources exist:

**Resource Group:**
- Search for `pharma-dev-rg` in the portal search bar
- You should see the resource group with all resources inside

**VNet:**
- Navigate to the resource group > look for `pharma-dev-vnet`
- Click on it to see subnets, NSGs, and address space

**AKS (if included in your Terraform):**
- Search for `pharma-dev-aks` in the portal
- You should see the AKS cluster with node pools

**PostgreSQL Flexible Server (if included):**
- Search for `pharma-dev-db` in the portal
- You should see the PostgreSQL Flexible Server instance

**ACR (if included):**
- Search for your container registry name in the portal

**Key Vault (if included):**
- Search for your key vault name in the portal

3. Check the **Terraform state file** in Azure Storage:
   - Navigate to your state storage account (`zenpharmatfstate<unique>`)
   - Click **Containers** > `tfstate`
   - You should see `envs/dev/terraform.tfstate`
   - The file should have been updated recently

> **Congratulations!** You have successfully run Terraform through a CI/CD pipeline. No one needs local Azure credentials to modify infrastructure anymore — all changes go through code review, automated planning, and approval gates.

> **Tag `infra` repo: `module-2.5-infra-via-ci`**
> ```bash
> cd ~/devops/azure-zenpharma/infra
> git tag -a module-2.5-infra-via-ci -m "Module 2.5: Infrastructure deployed via Azure Pipelines"
> git push origin module-2.5-infra-via-ci
> ```

---

## 2.6 Destroy Infrastructure via Azure Pipelines

When you are done working or want to save costs, you can tear down all infrastructure. At this point in the course, only Terraform-managed resources exist (VNet, AKS, PostgreSQL, ACR, IAM, Key Vault) — no Helm charts or ArgoCD apps have been deployed yet, so a simple `terraform destroy` is all that is needed.

> **Note:** In later modules (after Helm charts and ArgoCD are installed), you will need to clean up those resources first before running destroy. That process is covered when we reach those modules.

### Step 1: Navigate to the Pipeline

1. Go to your Azure DevOps project: `https://dev.azure.com/azure-zenpharma/zenpharma`
2. In the left sidebar, click **Pipelines** > **Pipelines**
3. Click on your Terraform pipeline

### Step 2: Trigger the Destroy

1. Click **Run pipeline** (top right)
2. You will see a form with the following fields:
   - **Branch/tag:** `main` (leave as default)
   - **Terraform Action:** Select `destroy` from the dropdown
   - **Type "destroy" to confirm:** Type `destroy` in this field
3. Click **Run**

### Step 3: Observe the Pipeline Stages

After clicking Run, notice what happens:

- The **Plan** stage is **skipped** — when you manually run the pipeline with `action: destroy`, the Plan stage still runs (it has no condition that would skip it), but the Apply stage is skipped because its condition requires `action: apply` or a push to main
- The **Destroy** stage runs — its condition matches: manual trigger + action=destroy + confirmDestroy=destroy
- The **Destroy** stage pauses for environment approval (because of `environment: 'dev'`)

> **Wait — the Plan stage runs on manual destroy triggers too?** Yes, the Plan stage has no condition, so it runs on every pipeline execution. This is fine — it is a read-only operation and its output is useful context for the person reviewing the destroy approval. The Plan stage's artifact will not be used by the Destroy stage (Destroy does not depend on Plan).

### Step 4: Approve the Destroy

The Destroy stage has `environment: 'dev'`, so it pauses for approval just like Apply:

1. Click on the running pipeline
2. The **Terraform Destroy** stage shows: **Waiting for review** (blue clock icon)
3. Click **Review**
4. Review the request — note that this is a destroy operation
5. Optionally add a comment: "Confirmed destroy for cost savings"
6. Click **Approve**

### Step 5: Monitor the Destroy

The Destroy stage runs `terraform destroy -auto-approve`. This will take **10-20 minutes** depending on the resources (AKS clusters and PostgreSQL Flexible Servers are slow to delete).

**Expected output (last line):**
```
Destroy complete! Resources: XX destroyed.
```

### Step 6: Verify Cleanup

After the destroy completes, verify in the Azure Portal and CLI:

```bash
# Check no AKS clusters remain
az aks list --resource-group pharma-dev-rg --query '[].name' -o tsv

# Check no PostgreSQL servers remain
az postgres flexible-server list --resource-group pharma-dev-rg --query '[].name' -o tsv

# Check no VNets remain in the resource group
az network vnet list --resource-group pharma-dev-rg --query '[].name' -o tsv

# Check the resource group is empty (or does not exist)
az group show --name pharma-dev-rg 2>/dev/null && echo "Resource group still exists" || echo "Resource group deleted"
```

All should return empty results or indicate the resources no longer exist.

### Understanding the Destroy Safety Gates

Let's recap all the protections preventing accidental destruction:

| Safety Gate | How It Protects |
|-------------|----------------|
| **Manual trigger only** | Destroy cannot be triggered by a push or PR — only by manually clicking "Run pipeline" |
| **Action selection** | You must explicitly choose "destroy" from the dropdown — "plan" is the default |
| **Confirmation text** | You must type the word "destroy" in a separate field — prevents accidental clicks |
| **Stage condition** | The pipeline checks all three conditions: `Build.Reason == 'Manual'` AND `action == 'destroy'` AND `confirmDestroy == 'destroy'` |
| **Environment approval** | Even after all the above, an approver must click "Approve" |
| **Exclusive lock** | If another deployment is running, the destroy waits — prevents conflicts |

> **Six layers of protection.** An accidental destroy requires someone to: (1) go to the Pipelines page, (2) click Run pipeline, (3) select "destroy" from the dropdown, (4) type the word "destroy" in the confirmation field, (5) click Run, and (6) approve the environment deployment. This level of paranoia is appropriate — a single `terraform destroy` can delete databases, clusters, and all the data in them.

> **End of Module 2.** Infrastructure can now be planned, applied, and destroyed entirely through Azure Pipelines. No team member needs local Azure credentials for day-to-day infrastructure changes — everything goes through code review, automated planning, and approval gates.

---

## Module 2 Summary

| What We Configured | Details |
|-------------------|---------|
| **Service Connection** | `azure-pharma-dev` — Azure Resource Manager connection using Service Principal |
| **Variable Group** | `terraform-vars` — ARM_CLIENT_ID, ARM_CLIENT_SECRET, ARM_TENANT_ID, ARM_SUBSCRIPTION_ID, TF_STATE_RG, TF_STATE_STORAGE, TF_STATE_CONTAINER, DEV_DB_PASSWORD, DEV_JWT_SECRET |
| **Terraform Pipeline** | 3 stages: Plan (on every push/PR), Apply (on merge to main + approval), Destroy (manual + confirmation) |
| **Exclusive Lock** | One Terraform deployment per environment at a time, queued (not cancelled) |
| **Artifact Passing** | Plan file published by Plan stage, downloaded by Apply stage |
| **Branch Policies** | Required PRs (0 approvals — solo-friendly), build validation, no direct pushes to main |
| **Environment Approval** | `dev` environment with required approver before Apply/Destroy (the real safety gate) |

| Tag | Repos |
|-----|-------|
| `module-2.2-terraform-pipeline` | infra |
| `module-2.5-infra-via-ci` | infra |

> **Next:** [Module 3 — Kubernetes Cluster Bootstrap](MODULE-3-KUBERNETES-CLUSTER-BOOTSTRAP.md)
