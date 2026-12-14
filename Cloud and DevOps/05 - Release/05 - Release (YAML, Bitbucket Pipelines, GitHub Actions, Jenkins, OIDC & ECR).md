---
title: "Stage 05 — Release: YAML Mastery, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "05 - Release"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
previous_phase: "[[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]]"
next_phase: "[[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]]"
code_templates:
  - "code/lab06-07-jenkins-devsecops/Jenkinsfile.basic"
  - "code/lab06-07-jenkins-devsecops/Jenkinsfile.devsecops"
  - "code/lab06-07-jenkins-devsecops/docker-compose.jenkins.yml"
course_outcomes:
  - CO2
  - CO5
labs_included:
  - "Lab 06: Automated CI/CD with Jenkins & GitHub Webhooks"
tags:
  - devops-cycle/release
  - yaml-fundamentals
  - bitbucket-pipelines
  - github-actions
  - jenkins
  - oidc-federation
  - amazon-ecr
status: "completed"
last_updated: 2026-12-01
---

# Stage 05 — Release: Pipeline Engines, YAML Mastery, Keyless OIDC & Amazon ECR

> [!IMPORTANT] Where You Are in the DevOps Cycle: **RELEASE**
> Once code builds cleanly (Stage 03) and passes every test and security scanner (Stage 04), the **Release** phase packages the verified artifact, stamps it with an immutable Git commit SHA, authenticates to AWS **without storing static IAM keys** (OIDC), pushes the signed image to **Amazon ECR**, and gates promotion from **Staging $\to$ Production** via automated checks or manual human approval.

---

## Part 1: Release Engineering Foundations & Distributed CI Topology

### 1.1 Continuous Integration vs. Continuous Delivery vs. Continuous Deployment

```mermaid
flowchart LR
    Commit["Developer Push"] --> CI["Continuous Integration (CI)<br>Lint + Unit Tests + SAST + Trivy"]
    CI --> Package["Immutable Release Artifact<br>Push to Shared ECR (:sha-9f8a12b)"]
    Package --> Stage["Auto-Release to Staging"]
    Stage --> Gate{"Production Gate"}
    Gate -->|"Manual Approval Click"| CDel["Continuous Delivery<br>(Regulated Fintech Standard)"]
    Gate -->|"100% Automated Canary"| CDep["Continuous Deployment<br>(Zero Human Intervention)"]
```

- **Continuous Delivery**: Every commit is build-verified, scanned, and staged ready to go live—but final production promotion waits on an explicit manual approval (`trigger: manual` in Bitbucket Pipelines or GitHub Environment Reviewers). Standard for SEBI/SOC 2 regulated environments!
- **Continuous Deployment**: Zero human sign-off; green tests deploy straight to live users automatically.
- **Artifact Immutability Rule**: **Never tag production releases with `:latest`!** Tag every image with the exact short Git SHA (`sha-9f8a12b`) and SemVer (`v2.4.1`). If `latest` is overwritten mid-outage, ECS cannot tell what version failed and rollbacks become guesswork.

### 1.2 Distributed Jenkins Controller-Agent Architecture
Never execute `docker build` or npm installs directly on the **Jenkins Controller (Master)** node:
- The Controller only hosts the Web GUI, Credentials Store, and build queue. Running arbitrary build scripts on it lets malicious PRs read every credential on disk or crash the controller via OOM.
- Delegate execution via SSH/JNLP/Kubernetes API to ephemeral **Worker Agents** (`agent { docker { image 'python:3.11-alpine' } }`).

---

## Part 2: Complete YAML Mastery From First Principles

Most CI headaches come from subtle YAML parsing traps. Master these 5 fundamentals cleanly:

1. **Strict 2-Space Indentation (ZERO Tabs)**: YAML forbids tab characters (`\t`). Indentation determines parent-child nesting.
2. **Scalars vs. Maps (`key: value`) vs. Sequences/Lists (`- item`)**:
   ```yaml
   service_name: auth-api        # String scalar (quotes optional unless special chars!)
   ports: [80, 443]              # Flow-style inline list
   steps:                        # List of Map objects (each '- ' starts a new list element!)
     - name: Run Unit Tests
       script:
         - pytest -v
   ```
3. **Multiline Strings (`|` Literal vs. `>` Folded)**:
   - **`|` (Literal Block)**: Keeps line breaks intact—use for multi-line Bash commands!
   - **`>` (Folded Block)**: Joins lines with spaces into one single command—ideal for wrapping long `aws sts assume-role-with-web-identity ...` flags cleanly!
4. **Anchors (`&`) & Aliases (`*`)** (Eliminate YAML duplication in Bitbucket Pipelines):
   ```yaml
   definitions:
     steps:
       - step: &unit-test
           name: Pytest Suite
           script:
             - pytest
   ```
   Later reference `*unit-test` anywhere in the pipeline!
5. **The "Norway Problem" Coercion Trap**: Unquoted YAML parses `NO`, `no`, `yes`, `on`, `off` as Booleans (`false`/`true`), and `3.10` as float `3.1`! Always wrap versions (`"3.10"`), branch patterns (`"**"`), country codes (`"NO"`), and cron strings (`"0 2 * * *"`) in quotes.

---

## Part 3: Keyless OIDC Federation (Eliminating Static AWS Keys Forever)

Storing long-lived `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` (`AKIA...`) inside CI variables violates security best practices (never auto-rotates, hard to attribute per-job in CloudTrail, high leak risk). **OpenID Connect (OIDC)** issues ephemeral 15–60 minute credentials per CI step:

```mermaid
sequenceDiagram
    autonumber
    actor Runner as CI Step (Bitbucket / GitHub Runner)
    participant OIDC as CI OIDC Authority (JWT Signer)
    participant STS as AWS Security Token Service (STS)
    participant IAM as AWS IAM Role Trust Policy
    participant ECR as Shared Services ECR / Target ECS

    Runner->>OIDC: 1. Request Ephemeral OIDC JWT
    OIDC-->>Runner: 2. Return Signed JWT (aud + sub claims: repo, branch, deploy env)
    Runner->>STS: 3. sts:AssumeRoleWithWebIdentity(RoleArn, JWT)
    STS->>OIDC: 4. Fetch Public JWKS Endpoint & Verify JWT Cryptographic Signature
    STS->>IAM: 5. Validate Trust Policy Condition (Exact org, repo, & branch match?)
    IAM-->>STS: Authorized
    STS-->>Runner: 6. Issue Temporary Keys (ASIA... + SessionToken - 15 min TTL)
    Runner->>ECR: 7. Authenticate Docker & Push Image / Deploy to ECS
```

### Bitbucket vs. GitHub OIDC IAM Setup Comparison

| Setup Step | GitHub Actions OIDC | Bitbucket Pipelines OIDC |
|---|---|---|
| **1. Register IAM Identity Provider** | Provider URL: `https://token.actions.githubusercontent.com`<br>Audience: `sts.amazonaws.com` | Provider URL: `https://api.bitbucket.org/2.0/workspaces/<WORKSPACE>/pipelines-config/identity/oidc`<br>Audience: `ari:cloud:bitbucket::workspace/<WORKSPACE_UUID>` |
| **2. Step Opt-in Syntax** | Job/workflow permissions block:<br>`permissions: { id-token: write, contents: read }` | Step-level boolean:<br>`oidc: true` |
| **3. How CI Exchanges Token** | Official action `aws-actions/configure-aws-credentials@v4` automatically handles it | Built-in env var **`$BITBUCKET_STEP_OIDC_TOKEN`** passed to `aws sts assume-role-with-web-identity` (or `atlassian/aws-ecs-deploy` pipe) |
| **4. Trust Policy Scope (`sub`)** | `"StringLike": { "...:sub": "repo:org/repo:ref:refs/heads/main" }` | `"StringLike": { "...:sub": "{<REPO_UUID>}:production:*" }` |

---

## Part 4: Amazon ECR & Cross-Account Shared Registry Releases

In a Multi-Account AWS Organization, CI builds images **once**, pushes to a central **Shared Services Account ECR**, and both Staging and Production ECS clusters pull cross-account—guaranteeing the exact same tested SHA digest runs everywhere!

1. **Tag Immutability**: Set `image_tag_mutability = "IMMUTABLE"` so compromised jobs cannot silently overwrite `:sha-9f8a12b`.
2. **Cross-Account Organization Pull Policy**: Attach an ECR Repository Policy granting `ecr:GetDownloadUrlForLayer` & `ecr:BatchGetImage` to any account matching `"StringEquals": { "aws:PrincipalOrgID": "o-myorgid123" }`.
3. **ECR Lifecycle Policy (Cost Control)**: Prevent unbounded $\$0.10\text{/GB-mo}$ registry bloat by auto-deleting untagged layers after 7 days and retaining only the latest 25 tagged releases.

---

## Part 5: 3 Incremental CI/CD Pipeline Ladders

### Ladder A: Declarative `Jenkinsfile` (`code/lab06-07-jenkins-devsecops/`)

#### Level 1 — Minimal 3-Stage Pipeline (`Jenkinsfile.basic`)
```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Test')     { steps { sh 'python3 -m pytest || echo "No tests yet"' } }
        stage('Build')    { steps { sh 'docker build -t myapp:${BUILD_NUMBER} .' } }
    }
    post {
        failure { echo "Build failed! Notifying Slack..." }
    }
}
```

#### Level 2 — Isolated Docker Agent + Branch Gates + Workspace Cleanup
Uses `agent { docker { image 'python:3.11-alpine' } }` (zero controller pollution!), `options { timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds() }`, `when { branch 'main' }`, and `post { always { cleanWs() } }`.

#### Level 3 — Complete DevSecOps Pipeline (`code/lab06-07-jenkins-devsecops/Jenkinsfile.devsecops`)
Binds `DB_SECRET = credentials('PROD_DB_TOKEN')` (masked automatically as `****` in logs), enforces **Gitleaks** $\to$ **Semgrep** $\to$ **Docker Build** $\to$ **Trivy `--exit-code 1 --severity CRITICAL`** $\to$ **Secure Container Deploy** $\to$ **Archive JSON Reports**!

---

### Ladder B: GitHub Actions YAML (`.github/workflows/release.yml`)

#### Level 1 (Simple PR Check) $\to$ Level 2 (Matrix + Caches)
```yaml
name: Build & Test Matrix
on:
  pull_request:
    branches: ["main"]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"
      - run: pip install -r requirements.txt && pytest
```

#### Level 3 — Production OIDC Release Workflow (No Secrets Needed!)
```yaml
name: Production Release to ECR & ECS
on:
  push:
    branches: ["main"]

permissions:
  id-token: write # Required for GitHub OIDC JWT minting
  contents: read

jobs:
  build-scan-push:
    runs-on: ubuntu-latest
    outputs:
      image_uri: ${{ steps.meta.outputs.uri }}
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }

      - name: Secret Scan (Gitleaks)
        uses: gitleaks/gitleaks-action@v2
        env: { GITHUB_TOKEN: "${{ secrets.GITHUB_TOKEN }}" }

      - name: Authenticate AWS via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/GitHubActionsSharedECRDeployer
          aws-region: ap-south-1

      - uses: aws-actions/amazon-ecr-login@v2
        id: ecr

      - name: Build & Cache Docker Image
        id: meta
        uses: docker/build-push-action@v5
        with:
          context: .
          load: true
          tags: ${{ steps.ecr.outputs.registry }}/arth-api:sha-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Trivy CRITICAL CVE Gate
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.ecr.outputs.registry }}/arth-api:sha-${{ github.sha }}
          exit-code: "1"
          ignore-unfixed: true
          severity: "CRITICAL"

      - run: |
          docker push ${{ steps.ecr.outputs.registry }}/arth-api:sha-${{ github.sha }}
          echo "uri=${{ steps.ecr.outputs.registry }}/arth-api:sha-${{ github.sha }}" >> $GITHUB_OUTPUT
```

---

### Ladder C: Bitbucket Pipelines YAML (`bitbucket-pipelines.yml`)

> [!IMPORTANT] Mastering Bitbucket-Specific Constructs
> - **`definitions.services.docker`**: Grants a sidecar Docker daemon (`memory: 2048` MB recommended for multi-stage builds).
> - **`parallel:`**: Executes Gitleaks, `pip-audit`/`pnpm audit`, Checkov, and unit tests simultaneously to slash feedback latency.
> - **`deployment: staging` / `production`**: Binds Bitbucket Deployment Environment variables (distinct AWS Role ARNs & ECS cluster names per env) and enforces branch protections.
> - **`trigger: manual`**: Pauses pipeline prior to Production release until an authorized reviewer clicks **Deploy**.
> - **`oidc: true`**: Generates `$BITBUCKET_STEP_OIDC_TOKEN` cleanly per step.

#### Level 1 — Minimal PR Pipeline
```yaml
image: python:3.11-slim
pipelines:
  pull-requests:
    "**":
      - step:
          name: Unit Tests
          script:
            - pip install -r requirements.txt && pytest
```

#### Level 2 — Parallel Scanners + Monorepo Caching + Artifacts
Adds `parallel:`, `caches: [pip, node]`, and `artifacts: [deploy.env]` sharing the immutable SHA tag downstream.

#### Level 3 — Complete Production Multi-Environment `bitbucket-pipelines.yml` (OIDC + ECR + Staging $\to$ Manual Prod Gate + Rollback)
```yaml
image: python:3.11-slim

definitions:
  services:
    docker:
      memory: 2048
  caches:
    pip: ~/.cache/pip
    node: ~/.npm

pipelines:
  pull-requests:
    "**":
      - parallel:
          - step:
              name: Secret Scan (Gitleaks)
              image: zricethezav/gitleaks:latest
              script:
                - gitleaks detect --source="." --verbose --exit-code 1
          - step:
              name: Python SCA (pip-audit)
              caches: [pip]
              script:
                - pip install pip-audit && pip-audit -r requirements.txt --strict
          - step:
              name: TS Monorepo Audit (pnpm)
              image: node:20-alpine
              caches: [node]
              script:
                - corepack enable && pnpm audit --audit-level=high
          - step:
              name: IaC Checkov Scan
              image: bridgecrew/checkov:latest
              script:
                - checkov -d ./infra --framework terraform --check HIGH,CRITICAL --compact

  branches:
    main:
      - step:
          name: Build, Trivy Scan & Push to Shared ECR
          services: [docker]
          caches: [docker]
          oidc: true
          script:
            - export IMAGE_TAG="sha-${BITBUCKET_COMMIT:0:7}"
            - docker build -t $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG .
            - docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --exit-code 1 --severity CRITICAL --ignore-unfixed $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG
            # Exchange Bitbucket OIDC JWT cleanly for AWS STS temporary keys
            - >
              CREDS=$(aws sts assume-role-with-web-identity
              --role-arn $AWS_OIDC_ECR_ROLE_ARN
              --role-session-name bb-${BITBUCKET_BUILD_NUMBER}
              --web-identity-token $BITBUCKET_STEP_OIDC_TOKEN
              --duration-seconds 900)
            - export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r .Credentials.AccessKeyId)
            - export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r .Credentials.SecretAccessKey)
            - export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r .Credentials.SessionToken)
            - aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin $ECR_REGISTRY
            - docker push $ECR_REGISTRY/$IMAGE_NAME:$IMAGE_TAG
            - echo "IMAGE_TAG=$IMAGE_TAG" > deploy.env
          artifacts:
            - deploy.env

      - step:
          name: Auto-Deploy to Staging ECS
          deployment: staging     # Injects Staging AWS Role ARN & ECS Cluster vars
          oidc: true
          script:
            - source deploy.env
            - ./scripts/ecs-deploy-and-verify.sh $ECS_CLUSTER $ECS_SERVICE $IMAGE_TAG

      - step:
          name: Release & Deploy to Production ECS
          deployment: production  # Branch-locked to main; Prod Role ARN
          trigger: manual         # Pauses until human SRE/Lead clicks Approve!
          oidc: true
          script:
            - source deploy.env
            - ./scripts/ecs-deploy-and-verify.sh $ECS_CLUSTER $ECS_SERVICE $IMAGE_TAG
```
*(Fast Documented Rollback in Bitbucket: Click **Re-run** on the last green Production pipeline commit OR trigger a manual custom pipeline `rollback` passing the previous stable `TaskDefinition` revision or `IMAGE_TAG`!)*

---

## Part 6: Unabridged Lab 06 Walkthrough (`code/lab06-07-jenkins-devsecops/`)

### Step 1: Launch Jenkins Controller Locally via Docker (`$0.00`)
```bash
cd "05 - Release/code/lab06-07-jenkins-devsecops"
docker run -d --name int378-jenkins -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts-jdk17
docker exec int378-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Open `http://localhost:8080`, paste the password, click **Install Suggested Plugins**, and create your admin user.

### Step 2: Expose Localhost & Wire GitHub Push Webhook
```bash
npx localtunnel --port 8080   # Output URL: https://<subdomain>.loca.lt
```
1. GitHub Repo $\to$ **Settings $\to$ Webhooks $\to$ Add webhook**:
   - Payload URL: `https://<subdomain>.loca.lt/github-webhook/`
   - Content Type: `application/json`, Trigger: **Just the push event**.
2. Jenkins Dashboard $\to$ **New Item** (`Pipeline`) $\to$ Check **GitHub hook trigger for GITScm polling** $\to$ **Pipeline script from SCM (Git)** pointing to `Jenkinsfile.basic`.

### Step 3: Trigger Automated Build & Cleanup
```bash
echo "<!-- Webhook Test -->" >> index.html && git commit -am "chore: test webhook" && git push origin main
# Verify Build #1 triggers automatically inside 2 seconds!
# Teardown when finished:
docker stop int378-jenkins && docker rm int378-jenkins && docker volume rm jenkins_home
```

---

## Part 7: Stage 05 High-Yield Interview & Exam Q&A

1. **Q: Walk me through how Bitbucket Pipelines authenticates to AWS using OIDC without storing secret keys.**
   - *Answer*: Adding `oidc: true` makes Bitbucket mint a short-lived signed JWT inside `$BITBUCKET_STEP_OIDC_TOKEN` encoding workspace UUID, repo UUID, branch, and deployment environment. The step calls `aws sts assume-role-with-web-identity`; AWS STS validates the JWT signature against Bitbucket's public JWKS URL and verifies the IAM Role Trust Policy's `aud` & `sub` conditions before returning temporary 15-minute `ASIA...` session credentials.
2. **Q: Why should heavy compilation/Docker builds never run directly on the Jenkins Controller node?**
   - *Answer*: Running jobs on the controller lets runaway memory spikes crash the entire Jenkins server and gives job scripts access to `/var/jenkins_home` credentials/SSH keys. Builds must run on isolated, ephemeral Docker or Kubernetes worker agents.
3. **Q: Why is tagging images `:latest` in CI/CD an outage waiting to happen?**
   - *Answer*: `:latest` is mutable. If two merges overlap or an image fails partway through scaling, ECS tasks pull mismatched code versions under the same tag, and rollbacks become non-deterministic. Always use immutable tags (`sha-9f8a12b`) and enable `IMMUTABLE` tag enforcement on ECR.
4. **Q: How do you pass data safely between isolated steps in Bitbucket Pipelines or GitHub Actions?**
   - *Answer*: Because each step runs in a fresh ephemeral container, filesystem changes disappear unless explicitly passed via **`artifacts:`** (Bitbucket) / `actions/upload-artifact` + job `outputs:` (GitHub Actions), or persisted externally in S3/ECR.
5. **Q: Differentiate `|` and `>` in YAML and explain the YAML "Norway Problem".**
   - *Answer*: `|` preserves line breaks literally (best for multiline Bash `script:` blocks), while `>` folds newlines into single spaces (best for wrapping long single CLI commands). The Norway problem occurs when unquoted scalars like `NO`, `yes`, or `off` silently coerce into Booleans `false`/`true`—prevented by explicitly quoting strings.
