---
title: "Stage 06 — Deploy: ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "06 - Deploy"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
previous_phase: "[[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]]"
next_phase: "[[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]]"
code_templates:
  - "../02 - Code/code/lab03-cloudformation/vpc-ec2-web-stack.yaml"
  - "../02 - Code/code/lab05-terraform/main.tf"
  - "code/lab10-serverless/lambda_function.py"
  - "code/lab10-serverless/template.yaml"
course_outcomes:
  - CO2
  - CO4
  - CO5
  - CO6
labs_included:
  - "Lab 03: AWS CloudFormation Templates, Stacks & Rollbacks"
  - "Lab 05: Terraform / OpenTofu IaC Deployment & Drift Resolution"
  - "Lab 10: Serverless Microservice (AWS Lambda, API Gateway & CloudWatch)"
tags:
  - devops-cycle/deploy
  - ecs-fargate
  - alb
  - cloudfront-waf
  - api-gateway
  - aws-lambda
  - kubernetes-internals
  - zero-downtime-deploy
status: "completed"
last_updated: 2026-12-01
---

# Stage 06 — Deploy: Compute Orchestration, Request Path, Zero-Downtime Rollouts & IaC State

> [!NOTE] Where We Are in the DevOps Infinity Loop
> In **[[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]]**, our pipeline scanned our code, built a minimal non-root container image, and pushed an immutable SHA-tagged artifact to Amazon ECR using keyless OIDC authentication.
>
> Now in **Stage 06 — Deploy**, that artifact must become live production traffic **without dropping a single active customer request**. You will master:
> 1. **Amazon ECS Fargate Architecture** (Clusters, Capacity Providers, Task Definitions, Task Execution Role vs. Task Role, `awsvpc` ENI wiring, and the **5-Layer Production Deployment Verification** protocol).
> 2. **The Edge-to-Task Request Path** (Route 53 $\to$ CloudFront with OAC $\to$ AWS WAF $\to$ Application Load Balancer vs. API Gateway with Lambda Authorizers $\to$ ECS/Lambda).
> 3. **Zero-Downtime Deployment Strategies & Database Compatibility** (Rolling, Blue/Green ALB Target Swap, Canary weighted routing, and Expand-Backfill-Contract schema rollbacks).
> 4. **Kubernetes Under the Hood (`Rabbit Hole 03`)** (`kube-apiserver` pipeline, `etcd` Raft consensus & quorum math, two-phase `kube-scheduler`, CRI/CNI/CSI, and the Pause container).
> 5. **Infrastructure Deployment & State Locking in Practice** (**Lab 03 CloudFormation** + `ROLLBACK_FAILED` recovery, and **Lab 05 OpenTofu/Terraform** S3/DynamoDB lock mechanics & stuck-lock/drift recovery).
> 6. **Serverless Deployment (`AWS Lambda`, `Firecracker`, `API Gateway v2`) + Progressive AWS SAM Ladder + Lab 10**.

---

## Part 1: Amazon ECS & Fargate Deep Dive

Modern fintech and SaaS engineering teams frequently choose **Amazon ECS with AWS Fargate** over self-managed Kubernetes when they want container orchestration deeply integrated with AWS IAM, VPC security groups, and ALB without paying the operational tax of upgrading EKS control planes, CNI plugins, kubelets, and EC2 node groups.

### 1.1 ECS Core Object Model & Compute Options

```mermaid
flowchart TD
    Cluster["ECS Cluster<br>(Logical boundary + Capacity Providers: FARGATE, FARGATE_SPOT)"] --> Service["ECS Service<br>(Maintains desiredCount, owns Rolling Deploy + ALB registration)"]
    Service -->|"Launches & replaces Tasks using"| TaskDef["Task Definition Revision<br>(Immutable blueprint: family:revision, CPU/RAM, containers, IAM roles)"]
    Service -->|"Registers active Task Private IPs"| TG["ALB Target Group<br>(target_type = ip, port 8000, HTTP /healthz)"]
    Service -->|"Starts Task inside Private Subnets"| Task["Running ECS Task (Fargate MicroVM)<br>1 Private ENI (awsvpc) + Ephemeral 20GB SSD"]
    Task -->|"Pulls image & emits logs"| ExecRole["Task Execution Role<br>(ECS Control Plane Identity)"]
    Task -->|"Application Boto3 API calls"| TaskRole["Task Role<br>(App Container Runtime Identity)"]
```

| Concept | Purpose & Exact Mechanics | Production Pitfall to Avoid |
|---|---|---|
| **ECS Cluster** | Logical grouping of services and tasks. With Fargate, there are no EC2 instances to patch—the cluster simply binds **Capacity Providers** (`FARGATE` and `FARGATE_SPOT`). Enable **Container Insights** at cluster creation for task-level CPU/RAM/network telemetry. | Putting staging and production services in the same cluster violates blast-radius isolation; use separate AWS accounts (or at minimum separate clusters and VPCs). |
| **EC2 Launch Type vs. Fargate Launch Type** | **EC2 Launch Type**: You provision EC2 VMs running the ECS agent; you control kernel flags, GPU instances, local NVMe cache, and save cost at stable high utilization—but you own AMI patching and cluster bin-packing. **Fargate Launch Type**: AWS runs each Task inside a dedicated **Firecracker/Nitro microVM** isolated by hardware virtualization. You pay strictly per vCPU/GB-second allocated to running tasks. | Mixing expectations: Fargate does **not** allow `--privileged`, host path mounts (`/var/run/docker.sock`), or SSH into the underlying host (use **ECS Exec** via SSM instead). |
| **Task Definition** | Immutable versioned JSON blueprint (`api-service:42`). Every update to image tag, env var, secret ARN, or CPU/RAM creates a **new integer revision** (`:43`). Supports **multiple containers per task** (all sharing `localhost` and IPC, similar to a Kubernetes Pod) such as `app` + `xray-daemon` or `fluent-bit`. | Hardcoding secrets in `environment` instead of `secrets` (plaintext visible in AWS Console & `DescribeTaskDefinition`). |
| **Fargate CPU & Memory Pairs** | AWS enforces strict discrete combinations! You cannot pick arbitrary values (e.g., `1 vCPU` + `16 GB` is invalid). Examples: `256` (0.25 vCPU) supports `512`, `1024`, `2048` MB; `512` (0.5 vCPU) supports `1024`–`4096` MB; `1024` (1 vCPU) supports `2048`–`8192` MB; `2048` (2 vCPU) supports `4096`–`16384` MB; `4096` (4 vCPU) supports `8192`–`30720` MB. | CI/Terraform apply fails mid-deploy with `ClientException: Invalid 'cpu' or 'memory' value` if someone bumps memory without bumping CPU into an allowed tier. |
| **Linux `initProcessEnabled`** | Inside `linuxParameters`, setting `"initProcessEnabled": true` injects a lightweight `tini`-style `PID 1` process into the container so zombie children are reaped and `SIGTERM` propagates cleanly. | Without an init process (or `exec` form `CMD`), stopping an ECS task during deploy hangs for the full `stopTimeout` (default `30s`, max `120s`) before sending `SIGKILL` (`137`). |
| **Networking (`awsvpc` Mode)** | Required for Fargate. Every single ECS Task receives its **own dedicated Elastic Network Interface (ENI)** with its own private VPC IP (`10.0.10.42`) and its own attached **Security Group**. Containers in the same task communicate over `127.0.0.1` (localhost). | Exhausting subnet `/26` or `/24` private IPs during autoscaling bursts or `200%` rolling deployments! Always size ECS private subnets `/22` or `/21` if scaling rapidly. |

---

### 1.2 Task Execution Role vs. Task Role (Top Interview Question)

Every serious AWS ECS interview probes whether you confuse these two IAM roles. They represent two completely different callers on the AWS hypervisor/control-plane boundary:

```mermaid
flowchart LR
    subgraph ECS_Agent["ECS Agent / Fargate Infrastructure Bootstrap (Before App Boots)"]
        Agent["Fargate Control Plane Agent"] -->|"Assumes executionRoleArn"| ExecRole["Task Execution Role"]
        ExecRole --> ECR["ecr:GetAuthorizationToken<br>ecr:BatchGetImage (Pull Container)"]
        ExecRole --> Secrets["secretsmanager:GetSecretValue<br>ssm:GetParameters (Inject Env Secrets)"]
        ExecRole --> Logs["logs:CreateLogStream<br>logs:PutLogEvents (Ship stdout/stderr)"]
    end

    subgraph App_Process["Running Application Container (After App Boots)"]
        App["Django / Node.js Process"] -->|"Queries 169.254.170.2 ($AWS_CONTAINER_CREDENTIALS_RELATIVE_URI)"| TaskRole["Task Role"]
        TaskRole --> AppS3["s3:GetObject / s3:PutObject (Tenant Invoices)"]
        TaskRole --> AppSQS["sqs:SendMessage / sqs:ReceiveMessage"]
        TaskRole --> AppKMS["kms:Decrypt / GenerateDataKey"]
    end
```

| Comparison Dimension | **Task Execution Role (`executionRoleArn`)** | **Task Role (`taskRoleArn`)** |
|---|---|---|
| **Who assumes it?** | The **Amazon ECS Container Agent / Fargate Agent** (infrastructure layer). | Your **application code** (Python `boto3`, AWS SDK for JS/Go) running inside the container. |
| **Trusted Principal** | `ecs-tasks.amazonaws.com` | `ecs-tasks.amazonaws.com` |
| **When is it used?** | **At task startup & log streaming**: pulling private ECR images, resolving `secrets` blocks from Secrets Manager/SSM Parameter Store (plus KMS decrypt if secrets use a CMK), and shipping container `stdout`/`stderr` via the `awslogs` driver to CloudWatch Logs. | **At application runtime**: whenever your app reads/writes S3 buckets, publishes to SQS/SNS, invokes KMS, or uses IAM DB authentication. |
| **How are credentials delivered?** | Internal Fargate bootstrap agent credentials. | ECS injects `$AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` into the container environment; the AWS SDK fetches short-lived STS credentials from the link-local endpoint **`http://169.254.170.2$AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`** (never static keys, never EC2 IMDS!). |
| **Security Mistake** | Giving your app permissions (like `s3:DeleteObject` on user buckets) to the Execution Role does nothing for the app *and* breaks least privilege. Conversely, forgetting `secretsmanager:GetSecretValue` or `kms:Decrypt` on the **Execution Role** causes tasks to fail immediately at `PENDING -> STOPPED` with `ResourceInitializationError` before your app even starts! | Leaving `TaskRole` overly permissive (`AmazonS3FullAccess`), so an RCE or SSRF vulnerability inside the Node/Python app compromises every bucket in the account. |

---

### 1.3 Service Autoscaling & Rolling Deployment Mechanics

#### ECS Service Autoscaling
- **Target Tracking Scaling Policy**: Maintains a chosen CloudWatch metric at a target value, e.g., `ECSServiceAverageCPUUtilization = 65%` or `ALBRequestCountPerTarget = 800`. Note that ECS enforces a **scale-in cooldown** (default 300s) longer than **scale-out cooldown** (default 60s) to avoid flapping.
- **SQS Queue Depth Scaling (Backpressure)**: For worker services, scale on `ApproximateNumberOfMessagesVisible / RunningTaskCount` (backlog per task) rather than CPU—because network-bound workers waiting on downstream APIs or DB locks can be pinned at 100% concurrency with only 15% CPU!
- **Predictive / Scheduled Scaling**: Pre-warm `minCapacity` before 09:00 IST market open for financial platforms so Fargate cold-provision latency (~30–60s image pull + ENI attach) doesn't coincide with the traffic spike.

#### Rolling Deployment Parameters & Circuit Breaker
Two percentages inside `deploymentConfiguration` govern how ECS swaps tasks:
- **`minimumHealthyPercent` (e.g., `100%`)**: Lower bound on healthy tasks during deployment. With `desiredCount = 4` and `minimumHealthyPercent = 100%`, ECS **must never drop below 4 healthy old tasks** while starting new ones (zero capacity degradation).
- **`maximumPercent` (e.g., `200%`)**: Upper bound on total running tasks (old + new) allowed simultaneously. With `desiredCount = 4` and `maximumPercent = 200%`, ECS launches all 4 new tasks first (8 total), waits for them to pass health checks, then drains the 4 old tasks. If subnet IPs are tight, `100%` / `150%` rolls 2 tasks at a time.
- **Deployment Circuit Breaker (`enable = true, rollback = true`)**: Tracks failed task launches (`reason != graceful drain`). If new tasks keep crashing on startup (`CrashLoop`), ECS trips the circuit breaker, halts the rollout, marks the deployment `FAILED`, and automatically rolls the service back to the previous stable Task Definition revision instead of retrying forever.

---

### 1.4 The 7-Step Rolling Deployment Sequence & 5-Layer Production Verification

An interview answer like *"My Bitbucket pipeline exits with status 0 after `aws ecs update-service`, so prod is deployed"* is an automatic fail. `aws ecs update-service` is **asynchronous**—it only tells the ECS control plane *"I wish the desired revision were `:43`"*. It returns HTTP 200 immediately *before* a single container pulls `:43`!

#### Exact 7-Step Production Deployment Sequence
1. **New Image Pushed**: CI builds immutable `123456789012.dkr.ecr.ap-south-1.amazonaws.com/arth/api:a1b2c3d` and pushes manifest to ECR.
2. **New Task Definition Registered**: CI (or OpenTofu) registers `arn:aws:ecs:ap-south-1:123456789012:task-definition/arth-api:43` referencing `@sha256:...` or `:a1b2c3d`.
3. **ECS Service Updated**: `aws ecs update-service --cluster arth-prod --service api --task-definition arth-api:43`.
4. **New Tasks Provision & Start**: Fargate allocates ENIs in private subnets (`PROVISIONING`), Task Execution Role pulls image & injects Secrets Manager secrets (`PENDING`), containers start (`RUNNING`).
5. **Dual Health Checks Pass**: Container-level health check (`CMD-SHELL`, optional) passes, **AND** ALB Target Group registers the new task IP and receives `healthyThresholdCount` (e.g., 2–3) consecutive `HTTP 200` responses on `GET /healthz`.
6. **Old Tasks Drain & Stop**: Once replacements hit `HEALTHY` in the Target Group, ECS instructs ALB to deregister old task IPs (`draining` for `deregistration_delay`, e.g., `30s`—ALB finishes in-flight requests, refuses new ones), then sends `SIGTERM`, waits `stopTimeout`, and sends `SIGKILL` (`DEPROVISIONING` $\to$ `STOPPED`).
7. **Deployment Completes (`PRIMARY` Only)**: `ROLLOUT_STATE = COMPLETED` on the `PRIMARY` deployment, zero `ACTIVE` older deployments remain, and running count equals desired count at `:43`.

```mermaid
sequenceDiagram
    autonumber
    actor CI as CI Pipeline / Engineer
    participant ECS as ECS Control Plane
    participant Fargate as New Fargate Task (:43)
    participant ALB as Application Load Balancer
    participant Old as Old Fargate Task (:42)

    CI->>ECS: 1-3. register-task-def (:43) + update-service
    ECS->>Fargate: 4. Attach Private ENI + Pull ECR Image + Inject Secrets
    Fargate-->>ECS: Task Status = RUNNING
    ECS->>ALB: Register New Task IP in Target Group
    ALB->>Fargate: 5. GET /healthz (Wait for 2 consecutive HTTP 200s)
    Fargate-->>ALB: HTTP 200 OK (Target = HEALTHY)
    ALB->>Old: 6. Begin Deregistration Delay (Finish in-flight TCP requests)
    ECS->>Old: Send SIGTERM (wait stopTimeout) -> Stop Old Task
    ECS-->>CI: 7. PRIMARY Deployment RolloutState = COMPLETED
```

#### The 5-Layer Production Verification Protocol (Never Trust Exit Code 0 Alone)
1. **Layer 1 — Control Plane Wait**: Run `aws ecs wait services-stable --cluster arth-prod --services api` (blocks up to ~10 minutes, polling every 15s until **only one** `PRIMARY` deployment exists and `runningCount == desiredCount`).
2. **Layer 2 — Exact Revision & Digest Check**: Confirm running tasks actually use the intended revision (`:43`) and image digest—not rolled back silently by the Circuit Breaker!
   ```bash
   aws ecs describe-services --cluster arth-prod --services api \
     --query "services[0].deployments[*].{Status:status,TaskDef:taskDefinition,Rollout:rolloutState,Running:runningCount,Desired:desiredCount}" \
     --output table
   ```
   Verify `PRIMARY` shows `:43` and `COMPLETED` (if Circuit Breaker tripped, `update-service` exits 0 at trigger, then `:43` shows `FAILED` and `:42` stays `PRIMARY`!).
3. **Layer 3 — ALB Target Group Health**: Verify all active targets in the Target Group match the new task private IPs and report `State: healthy`.
   ```bash
   aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
     --query "TargetHealthDescriptions[*].{IP:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}" \
     --output table
   ```
4. **Layer 4 — Log & Canary Endpoint Assertion**: Tail the new CloudWatch log stream for `:43` startup errors (`Migration check OK`, zero `Traceback`), and hit the live public health endpoint checking the embedded build metadata (`curl -sf https://api.arth.example/healthz | jq -r .git_sha` == `$BITBUCKET_COMMIT`).
5. **Layer 5 — 5–10 Minute Post-Deploy Telemetry Watch**: Watch ALB `HTTPCode_Target_5XX_Count`, `TargetResponseTime` (p95/p99), and ECS `MemoryUtilization` for 10 minutes before closing the change ticket.

---

### 1.5 Progressive Exercise: Production ECS Task Definition JSON Ladder

#### Level 1: Minimal Development Task Definition
Only specifies the bare image, port mapping, and execution role. Dangerous for prod (runs as root, hardcoded env secret, no graceful init, no log stream config).

```json
{
  "family": "arth-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "123456789012.dkr.ecr.ap-south-1.amazonaws.com/arth/api:latest",
      "portMappings": [{ "containerPort": 8000, "protocol": "tcp" }]
    }
  ]
}
```

#### Level 2: Production-Hardened ECS Fargate Task Definition
Adds **immutable SHA tag**, **Task Role vs Execution Role separation**, **Secrets Manager KMS-decrypted injection**, **`initProcessEnabled`** + `stopTimeout`, **non-root user**, **read-only root filesystem** (with `tmpfs`/writable temp mount), **`awslogs` CloudWatch driver**, and a deterministic container health check.

```json
{
  "family": "arth-api-prod",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "runtimePlatform": {
    "cpuArchitecture": "ARM64",
    "operatingSystemFamily": "LINUX"
  },
  "executionRoleArn": "arn:aws:iam::222222222222:role/arth-prod-ecs-exec-role",
  "taskRoleArn": "arn:aws:iam::222222222222:role/arth-prod-api-task-role",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "999999999999.dkr.ecr.ap-south-1.amazonaws.com/arth/api:a1b2c3d4",
      "essential": true,
      "user": "10001:10001",
      "readonlyRootFilesystem": true,
      "linuxParameters": {
        "initProcessEnabled": true,
        "capabilities": { "drop": ["ALL"] }
      },
      "stopTimeout": 30,
      "portMappings": [
        { "name": "http", "containerPort": 8000, "protocol": "tcp" }
      ],
      "environment": [
        { "name": "APP_ENV", "value": "production" },
        { "name": "PORT", "value": "8000" },
        { "name": "LOG_FORMAT", "value": "json" },
        { "name": "GIT_SHA", "value": "a1b2c3d4" }
      ],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:secretsmanager:ap-south-1:222222222222:secret:prod/arth/db-app-AbCdEf:url::"
        },
        {
          "name": "JWT_SIGNING_KEY",
          "valueFrom": "arn:aws:ssm:ap-south-1:222222222222:parameter/prod/arth/jwt_key"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/prod/arth-api",
          "awslogs-region": "ap-south-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "python -c \"import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)\" || exit 1"],
        "interval": 15,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 20
      }
    }
  ]
}
```
> [!TIP] Cost & Performance Win (`ARM64` Graviton)
> Switching `runtimePlatform.cpuArchitecture` to `ARM64` on Fargate reduces compute cost by **~20%** while delivering equal or better Python/Node throughput—as long as your CI uses `docker buildx` (or Graviton runners) to publish `linux/arm64` images!

---

## Part 2: The Edge-to-Task Request Path (Route 53, CloudFront, WAF, ALB & API Gateway)

When an interviewer asks *"Trace an HTTPS API call or frontend page load from the user's browser to your private ECS container or Lambda function"*, draw this complete layered path:

```mermaid
flowchart LR
    User["Client Browser / Mobile App"] -->|"1. DNS Lookup (A/ALIAS)"| R53["Route 53<br>(Edge DNS)"]
    R53 -->|"2. TLS 1.3 + ACM Cert"| CF["Amazon CloudFront<br>(CDN Edge POP)"]
    WAF["AWS WAFv2<br>(Rate Limit, OWASP Top 10,<br>Bot / Geo Rules)"] ---|"Inspects at Edge"| CF
    CF -->|"Origin 1: Static Assets<br>(Signed via OAC)"| S3[("Private S3 Bucket<br>(SPA React/Next Build)")]
    CF -->|"Origin 2: /api/*<br>(Custom Origin Header Verified)"| ALB["Internet-Facing ALB<br>(Public Subnets AZ-a, AZ-b)"]
    ALB -->|"SG Allows Only Port 8000 From ALB SG"| ECS["Private ECS Fargate Tasks<br>(Private Subnets)"]
    CF -->|"Origin 3: Serverless /webhooks/*"| APIGW["API Gateway HTTP API<br>+ Lambda Authorizer"]
    APIGW -->|"Invoke"| Lambda["AWS Lambda Function<br>(VPC Private Subnet)"]
```

### 2.1 Edge Layer: Route 53 $\to$ CloudFront $\to$ Origin Access Control (OAC) $\to$ AWS WAF
- **Route 53 Alias Records**: Unlike `CNAME` records (banned at the zone apex `arth.in` per DNS RFC 1034), Route 53 **`ALIAS` records** resolve zone apex domains directly to CloudFront distributions or ALBs at zero per-query cost.
- **CloudFront + S3 Origin Access Control (OAC)**: Static frontends live in a **100% private S3 bucket** (`Block Public Access = ON`). CloudFront signs requests with SigV4 using **OAC** (`cloudfront.amazonaws.com` service principal scoped to `AWS:SourceArn` of your exact distribution), so nobody can bypass WAF/CloudFront and hit the S3 URL directly.
- **Preventing ALB Origin Bypass**: Notice the attack risk if CloudFront sits in front of an internet-facing ALB: an attacker who learns the ALB DNS name could hit the ALB directly, bypassing AWS WAF on CloudFront! Two layered defenses prevent this:
  1. Restrict the ALB Security Group ingress strictly to the **AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing`** (`pl-...`), rejecting direct Internet packets at the ENI level.
  2. Configure CloudFront to inject a secret custom header (`X-Origin-Verify: <rotated-token>`), and add an ALB Listener Rule at priority 10 that forwards `/api/*` **only if `X-Origin-Verify` matches**, returning `403 Fixed Response` otherwise.
- **AWS WAFv2**: Filters L7 HTTP floods (Rate-Based Rules per IP), SQL injection (`AWSManagedRulesSQLiRuleSet`), XSS, and Known Bad Inputs *at CloudFront Edge locations before packets ever enter your VPC*. Always enable **WAF Logging** to S3/CloudWatch/Kinesis Firehose with sensitive Authorization/Cookie headers **redacted**.

### 2.2 Application Load Balancer (ALB) Deep Mechanics
- **L7 vs L4 (NLB)**:
  - **ALB (Layer 7 HTTP/HTTPS/gRPC)**: Terminates TLS (using **ACM certificates**), parses HTTP headers/paths/cookies, routes `/api/v1/*` to `api-tg` and `/auth/*` to `auth-tg`. Supports sticky sessions (`AWSALB` cookie) and Lambda/ECS/EC2 targets.
  - **NLB (Layer 4 TCP/UDP)**: Ultra-low latency, static Elastic IPs, handles millions of req/sec, preserves client source IP natively without `X-Forwarded-For`, used for PrivateLink endpoint services or non-HTTP protocols.
- **Listeners vs. Target Groups**:
  - **Listener**: Listens on port (`80` $\to$ redirect HTTP 301 to `443`; `443` $\to$ TLS termination with `ELBSecurityPolicy-TLS13-1-2-2021-06`). Evaluates ordered **Listener Rules** (Priority `1..50000`, falling through to the `Default` catch-all rule).
  - **Target Group**: Holds registered endpoints (`target_type = ip` is mandatory for Fargate `awsvpc`). Defines the **Health Check** (`GET /healthz`, interval `15s`, timeout `5s`, healthy `2`, unhealthy `3`, matcher `200`).
- **Internet-Facing ALB vs. Internal ALB**:
  - **Internet-Facing ALB**: Placed in **Public Subnets** (with route to `igw`), receives a public DNS + AWS-managed public IPs, proxies traffic into Private Subnets via Security Group reference (`ECS_SG` allows `8000` from `ALB_SG`).
  - **Internal ALB**: Placed strictly in **Private Subnets** (`scheme = internal`), receives only private RFC1918 IPs, reachable only over VPC/Transit Gateway/VPN/PrivateLink for internal microservice-to-microservice calls or internal admin portals.
- **Connection Draining (`deregistration_delay`)**: Default is `300s` (way too slow for fast CI/CD rollouts!). Setting `deregistration_delay = 30` means when ECS marks an old task for removal, the ALB stops sending *new* requests immediately while keeping existing TCP connections open up to 30 seconds so active financial transactions finish cleanly without HTTP 502.

### 2.3 API Gateway with Lambda Authorizer (And the Multi-Tenant Cache Trap)
API Gateway sits in front of serverless Lambda workloads or private ALB integrations via VPC Link:
- **REST API (`v1`) vs. HTTP API (`v2`)**: HTTP API (`v2`) is up to **70% cheaper** and lower latency, natively supports JWT/OIDC authorizers (Cognito/Auth0), and suffices for most JSON microservices. REST API (`v1`) adds usage plans/API keys, request/response Velocity Template transformation, edge-optimized deployments, and WAF direct attachment (though CloudFront in front of HTTP API also gives WAF).
- **Lambda Authorizer Flow**:
  1. Client calls `GET /v1/ledgers` with `Authorization: Bearer <jwt>`.
  2. API Gateway extracts token and invokes `auth_authorizer_lambda`.
  3. Authorizer validates signature/claims/tenant membership and returns an **IAM Policy (`Allow` or `Deny`)** + `principalId` + `context` dictionary (`{"tenant_id": "t_104", "role": "admin"}`).
  4. API Gateway passes `context` down to the backend microservice inside `event.requestContext.authorizer.lambda`.

> [!CAUTION] Classic Production Security Bug: Lambda Authorizer Policy Caching
> API Gateway caches the returned IAM Policy by default for **300 seconds (TTL)** keyed only on the identity source (usually the `Authorization` header)!
> - **Bug 1**: If your Lambda Authorizer returns `Resource: "arn:aws:execute-api:...:GET/v1/ledgers"` (exact method+path only) instead of a method wildcard `.../GET/*`, caching causes `GET /v1/invoices` with the exact same valid token 5 seconds later to fail with **HTTP 403 User is not authorized**!
> - **Bug 2**: If you set TTL > 0 while revoking a compromised user's permissions in the DB or authenticating on custom headers that share a cache key, revoked tokens keep working until the TTL expires. For instant RBAC revocation or multi-tenant safety, either disable caching (`authorizerResultTtlInSeconds = 0`) for sensitive endpoints or scope the wildcard carefully per token hash.

---

## Part 3: Zero-Downtime Rollout Strategies & Kubernetes Under the Hood

### 3.1 Comparing Deployment Strategies & Fast Rollbacks

```mermaid
flowchart TD
    subgraph Rolling["1. Rolling Update (ECS Default)"]
        R1["Replace batches incrementally<br>(min 100%, max 200%)"]
        R2["Old & New versions live briefly simultaneously"]
    end

    subgraph BlueGreen["2. Blue / Green (AWS CodeDeploy + ALB 2 Target Groups)"]
        BG1["Blue TG (Port 443 Live) vs Green TG (Port 8443 Test Listener)"]
        BG2["Run smoke tests against Green on Test Listener"]
        BG3["Instant ALB Listener shift: Blue 0% / Green 100%"]
        BG4["Keep Blue warm 30 mins -> Instant rollback if alarms fire"]
        BG1 --> BG2 --> BG3 --> BG4
    end

    subgraph Canary["3. Canary / Linear Shifting"]
        C1["Shift 10% Prod traffic to Green"]
        C2["Wait 10m -> Evaluate CloudWatch 5XX & p99 Alarms"]
        C3["Alarms OK -> Shift 100% | Alarm Fires -> Instant 0% Auto-Rollback"]
        C1 --> C2 --> C3
    end
```

| Strategy | Downtime | Rollback Speed | Cost During Deploy | Biggest Gotcha |
|---|---|---|---|---|
| **Rolling** | Zero (with proper health checks & drain) | Medium (`1–3 mins` to spin up previous revision or trip Circuit Breaker) | Up to 2x compute for 1–3 mins | Two code versions run side-by-side $\to$ code & DB schemas MUST be backwards-compatible. |
| **Blue/Green** | Zero | **Instant (`< 5 seconds`)** (flip ALB Listener rule back to warm Blue Target Group) | 2x compute while Blue remains warm | Requires managing two Target Groups (`blue-tg`, `green-tg`), creating Terraform drift risk unless handled via `lifecycle { ignore_changes = [default_action, task_definition] }` when CodeDeploy owns shifts! |
| **Canary (10% $\to$ 100%)** | Zero | **Instant (`< 5 seconds`)** + blasts at most 10% of users | 1.1x to 2x compute | Requires deterministic CloudWatch error/latency alarms wired directly to rollback triggers. |

#### Why Rollbacks Break When Database Migrations Run First (Expand-Backfill-Contract)
Suppose `v43` drops column `legacy_status` and `v43` crashes in prod. You roll back ECS to `v42` in 30 seconds—**and `v42` immediately crashes with `SQL ERROR: column legacy_status does not exist`**!
Never execute breaking DDL (`DROP COLUMN`, `RENAME COLUMN`, `NOT NULL` without default) inside the same deploy as app code:
1. **Release 1 (Expand)**: Add new nullable column `status_v2`, deploy app code writing to *both* `legacy_status` and `status_v2` (reading from `legacy_status`). Safe to roll back!
2. **Backfill**: Background batch script populates `status_v2` for historical rows in small throttled batches (avoiding lock contention).
3. **Release 2 (Switch)**: Deploy app reading from `status_v2` (still dual-writing). Safe to roll back!
4. **Release 3 (Contract)**: Once `v43` proves stable for a full release window, drop `legacy_status` in its own clean PR.

---

### 3.2 Kubernetes Under the Hood: The Life of a Pod (`Rabbit Hole 03`)

Even if a team primarily runs ECS Fargate today, DevOps/SRE interviews routinely test **Kubernetes control-plane internals** to evaluate your distributed systems depth (and you may run EKS/K8s later as clusters scale). Notice how K8s separates every responsibility ECS hides inside AWS's closed control plane.

```mermaid
flowchart TD
    Client["1. kubectl apply -f pod.yaml"] --> APIServer["2. kube-apiserver"]
    
    subgraph ControlPlane["Kubernetes Control Plane Pipeline"]
        Auth["AuthN (x509/OIDC) & AuthZ (RBAC)"]
        Mutate["Mutating Admission Webhooks (Inject Sidecars)"]
        Validate["Object Schema Validation & Validating Webhooks"]
        etcd[("etcd Cluster (Raft Consensus Storage)")]
        
        Auth --> Mutate --> Validate --> etcd
    end

    APIServer --> ControlPlane

    subgraph AsyncControllers["Asynchronous Controllers"]
        Sched["3. kube-scheduler (Filters & Scores Nodes)"]
        Kubelet["4. kubelet (Worker Node Daemon)"]
    end

    etcd -.->|"Watch API Trigger"| Sched
    Sched -->|"Binds NodeName to Pod"| APIServer
    etcd -.->|"Watch API Trigger"| Kubelet

    subgraph WorkerNode["Worker Node Internal Handshakes"]
        CRI["CRI (containerd): Runtime Interface"]
        CNI["CNI (Cilium / Calico): Network Interface"]
        CSI["CSI (EBS / Ceph): Storage Interface"]
        Pause["Pause Container (Holds Network Namespace)"]
        AppCont["User Application Container"]

        Kubelet --> CRI
        CRI --> CNI
        CRI --> CSI
        CRI --> Pause --> AppCont
    end
```

#### Phase 1: `kube-apiserver` Processing Pipeline
`kube-apiserver` is the sole gateway to the cluster—even `kube-scheduler` and `kubelet` never read `etcd` directly; everything speaks HTTP/gRPC to `kube-apiserver`:
1. **Client-Side Validation & Serialization**: `kubectl` validates YAML against its local OpenAPI schema, converts to JSON/Protobuf, and sends `HTTP POST` over mTLS.
2. **Authentication (AuthN)**: Inspects x509 client certs, ServiceAccount tokens, or OIDC JWTs to extract username, UID, and groups.
3. **Authorization (AuthZ)**: Evaluates RBAC (`can alice verb create on resource pods in namespace prod?`).
4. **Mutating Admission Webhooks**: Modify the Pod object in flight (e.g., Istio/Linkerd automatically injecting an Envoy proxy sidecar container!).
5. **Schema Validation & Validating Admission Webhooks**: Policy engines (**OPA Gatekeeper / Kyverno**) reject non-compliant manifests (`privileged: true`, missing resource limits) with HTTP `403`.
6. **Persist to `etcd`**: Writes validated state to `etcd`.

#### Phase 2: `etcd` Internals, MVCC & Raft Quorum Math
`etcd` is a distributed consistent key-value store powered by the **Raft consensus algorithm**:
- **MVCC (Multi-Version Concurrency Control)**: `etcd` never overwrites keys in place; every mutation increments a global 64-bit `Revision`. Objects expose `metadata.resourceVersion`, giving controllers **optimistic concurrency control**—if two controllers modify the same object simultaneously, the second gets HTTP `409 Conflict` and must re-read and reconcile.
- **Why Odd Cluster Sizes (3 or 5) Are Mandatory**:

$$\text{Quorum} = \left\lfloor \frac{N}{2} \right\rfloor + 1$$

| Cluster Size ($N$) | Quorum Needed | Fault Tolerance (Failures Survived) | Engineering Verdict |
|---|---|---|---|
| **1 Node** | 1 | **0 Nodes** | Unacceptable SPOF for production. |
| **3 Nodes** | 2 | **1 Node** | Standard production baseline. |
| **4 Nodes** | 3 | **1 Node** | **Anti-Pattern**: Costs more *and* increases split-brain/partition surface while still surviving only 1 node failure! |
| **5 Nodes** | 3 | **2 Nodes** | High-availability enterprise standard (survives 1 planned maintenance + 1 surprise crash). |

#### Phase 3: `kube-scheduler` Two-Phase Node Selection
```mermaid
flowchart TD
    AllNodes["All Worker Nodes in Cluster (e.g., 50 Nodes)"] --> Filtering["Stage 1: Filtering (Predicates)<br>Hard Constraints: Eliminates Unsuitable Nodes"]
    subgraph Filters["Filtering Checks"]
        F1["NodeResourcesFit (CPU & RAM available)"]
        F2["PodFitsHostPorts (Port conflicts)"]
        F3["NodeSelector / Affinity matching"]
        F4["TaintsAndTolerations (GPU / dedicated nodes)"]
    end
    Filtering --> Filters --> RemainingNodes["Eligible Nodes (e.g., 5 Nodes)"]
    RemainingNodes --> Scoring["Stage 2: Scoring (Priorities)<br>Soft Constraints: Ranks Nodes 0-100"]
    subgraph Scores["Scoring Algorithms"]
        S1["NodeResourcesBalancedAllocation (Even CPU/RAM spread)"]
        S2["ImageLocalityPriority (Image already cached on node?)"]
        S3["InterPodAntiAffinity (Spread pods across AZs)"]
    end
    Scoring --> Scores --> BestNode["Selected Node: node-worker-02 (Binds spec.nodeName)"]
```

#### Phase 4: Kubelet & The Holy Trinity (`CRI`, `CNI`, `CSI`) + The Pause Container
Once `kube-scheduler` binds `spec.nodeName = "node-worker-02"`, that node's `kubelet` wakes up on its watch stream and calls three gRPC plugins over UNIX domain sockets:
1. **CSI (Container Storage Interface — EBS/EFS/Ceph)**: Control plane attaches EBS volume to EC2 node; Kubelet calls `NodeStageVolume` (`mkfs.ext4`) and `NodePublishVolume` (bind mount into `/var/lib/kubelet/pods/<uid>/volumes/`).
2. **CRI (`containerd`) + Pause Container**: Before starting your app container, CRI boots a tiny sleeping **`registry.k8s.io/pause`** container that creates and permanently holds the Pod's **Network, IPC, and UTS namespaces**. Every app container and sidecar joins that Pause container via `setns()`—so if your Python app crashes and restarts, **the Pod keeps its exact IP address and localhost ports without interruption!**
3. **CNI (Container Network Interface — Cilium/Calico)**: Creates the `netns`, builds the `veth` pair connecting pod `eth0` to the host bridge/eBPF datapath, and assigns a Pod IP from node IPAM.
4. **Readiness Probe & EndpointSlice Activation**: `kubelet` polls `GET /healthz`; once HTTP `200`, `kubelet` marks `Ready=True`, the Endpoints Controller adds `10.244.2.45` to the Service `EndpointSlice`, and `kube-proxy` (iptables/IPVS) or Cilium eBPF immediately steers Service traffic into the Pod!

---

## Part 4: Deploying Infrastructure — CloudFormation & OpenTofu Execution Labs

### 4.1 OpenTofu / Terraform Remote State Locking & Disaster Recovery in Production

In **[[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]]**, you designed reusable VPC modules and multi-account `assume_role` blocks. Now during **Stage 06 — Deploy**, you actually execute `tofu apply` against live AWS accounts—where concurrent deploys, interrupted laptops, and manual hotfixes collide.

```mermaid
sequenceDiagram
    autonumber
    actor DevA as CI Runner A (Deploy Staging)
    actor DevB as Engineer B (Local Laptop)
    participant DDB as DynamoDB Lock Table (or S3 use_lockfile)
    participant S3 as S3 State Bucket (.tfstate)
    participant AWS as Target AWS Account

    DevA->>DDB: 1. Conditional PutItem (LockID = prod/vpc.tfstate)
    DDB-->>DevA: Lock Acquired!
    DevA->>S3: 2. Download current terraform.tfstate
    DevB->>DDB: 3. Concurrent Apply -> Attempt PutItem
    DDB-->>DevB: 4. REJECTED: Error Acquiring State Lock (Owner = CI Runner A)
    DevA->>AWS: 5. Mutate infrastructure resources
    DevA->>S3: 6. Upload updated terraform.tfstate (new serial++)
    DevA->>DDB: 7. DeleteItem (Release Lock)
```

> [!WARNING] Modern Lock Change (`use_lockfile = true`) vs DynamoDB
> Both Terraform `>= 1.10` and OpenTofu `>= 1.10` now support native **S3 conditional-write locking (`use_lockfile = true`)**, creating a `.tflock` file in S3 via `If-None-Match: *` and removing the need to provision a separate DynamoDB table—though many existing production setups still rely on DynamoDB `LockID`.

#### Recovery Playbooks for State Incidents
1. **Stuck State Lock (`Error acquiring the state lock`)**:
   - *Cause*: A CI runner crashed or was cancelled (`Ctrl+C`) mid-apply before releasing the lock.
   - *Fix*: **Never force-unlock blindly!** First check CI logs to confirm the locked process is truly dead (if another engineer's apply is actively running and you force-unlock, two processes will corrupt `terraform.tfstate`!). Once verified dead, copy the exact UUID from the error output and run:
     ```bash
     tofu force-unlock <LOCK_UUID>
     ```
2. **Corrupted State File (`state corrupted` / interrupted write)**:
   - *Why S3 Versioning Is Mandatory*: Open your S3 state bucket, locate the object version immediately preceding the corrupted `serial`, download/restore the healthy previous JSON version, and verify with `tofu plan`. (If resources were partially created during the crash, import them cleanly via `import {}` blocks so the next apply reconciles.)
3. **Deleted/Lost State Without Backups (Worst-Case Recovery)**:
   - Without state, `tofu apply` attempts to re-create every resource from scratch and fails with `AlreadyExists`—or worse, creates duplicate NAT Gateways and ALBs! Recovery requires mapping every live AWS ARN back into HCL using declarative **`import {}` blocks** (`tofu plan -generate-config-out=recovered.tf`), verifying `tofu plan` shows `No changes` before touching anything in prod.
4. **Importing Legacy Click-Ops Resources Zero-Downtime**:
   ```hcl
   import {
     to = aws_s3_bucket.audit_logs
     id = "arth-prod-audit-logs"
   }
   ```
   Run `tofu plan` immediately after `import` to verify whether any drift exists (`~` vs `-/+` destroy-recreate) before running `tofu apply`.

---

### 4.2 Lab 03: AWS CloudFormation Templates, Stacks & Automated Rollbacks

**Code Location:** [vpc-ec2-web-stack.yaml](file:///c:/Users/navde/Desktop/ubiquitous-adventure/Cloud%20and%20DevOps/02%20-%20Code/code/lab03-cloudformation/vpc-ec2-web-stack.yaml)  
**Target Environment:** AWS Free Tier / LocalStack  
**Cost:** \$0.00 (remember immediate stack teardown at the end!)

#### Core CloudFormation Operational Mechanics
- **Stack**: Single atomic lifecycle unit (`CREATE`, `UPDATE`, `DELETE`) managing all constituent AWS resources in dependency order.
- **Change Sets**: Preview exact diffs (`Modify` vs. `Replacement: True`) before mutating production stacks—essential before editing RDS subnets or EBS volume properties.
- **Automated Server-Side Rollback**: Unlike OpenTofu/Terraform (which pauses partially applied changes when an API call fails), CloudFormation automatically initiates **`ROLLBACK_IN_PROGRESS`** on creation failure or **`UPDATE_ROLLBACK_IN_PROGRESS`** on update failure, restoring the previous stable state.

```mermaid
stateDiagram-v2
    [*] --> CREATE_IN_PROGRESS
    CREATE_IN_PROGRESS --> CREATE_COMPLETE: All Resources Provisioned
    CREATE_IN_PROGRESS --> ROLLBACK_IN_PROGRESS: Resource Failure Detected
    ROLLBACK_IN_PROGRESS --> ROLLBACK_COMPLETE: All Partial Resources Deleted
    ROLLBACK_IN_PROGRESS --> ROLLBACK_FAILED: Critical Resource Locked or Deleted Outside CFN

    CREATE_COMPLETE --> UPDATE_IN_PROGRESS: Stack Update Triggered
    UPDATE_IN_PROGRESS --> UPDATE_COMPLETE: Changes Applied Cleanly
    UPDATE_IN_PROGRESS --> UPDATE_ROLLBACK_IN_PROGRESS: Update Execution Failure
    UPDATE_ROLLBACK_IN_PROGRESS --> UPDATE_ROLLBACK_COMPLETE: Restored to Previous Stable State
    UPDATE_ROLLBACK_IN_PROGRESS --> UPDATE_ROLLBACK_FAILED: Cannot Revert Changes
```

> [!IMPORTANT] Resolving `UPDATE_ROLLBACK_FAILED` / `ROLLBACK_FAILED`
> If a resource (such as a non-empty S3 bucket or a manually modified Security Group with an attached external ENI) cannot be rolled back, CloudFormation freezes in `UPDATE_ROLLBACK_FAILED`. Fix the underlying lock/dependency (empty bucket or detach ENI), or explicitly pass skipped logical IDs to unblock the stack:
> ```bash
> aws cloudformation continue-update-rollback \
>   --stack-name int378-cfn-webstack \
>   --resources-to-skip WebServerInstance
> ```

#### Step-by-Step Lab 03 Execution

**Step 1: Validate Template Syntax Offline**
```bash
aws cloudformation validate-template \
  --template-body file://"Cloud and DevOps/02 - Code/code/lab03-cloudformation/vpc-ec2-web-stack.yaml"
```

**Step 2: Create the CloudFormation Stack & Watch Events**
```bash
aws cloudformation create-stack \
  --stack-name int378-cfn-webstack \
  --template-body file://"Cloud and DevOps/02 - Code/code/lab03-cloudformation/vpc-ec2-web-stack.yaml" \
  --parameters ParameterKey=InstanceType,ParameterValue=t2.micro

aws cloudformation describe-stack-events \
  --stack-name int378-cfn-webstack \
  --query "StackEvents[*].[LogicalResourceId,ResourceType,ResourceStatus,ResourceStatusReason]" \
  --output table

aws cloudformation wait stack-create-complete --stack-name int378-cfn-webstack
echo "Stack successfully created!"

aws cloudformation describe-stacks \
  --stack-name int378-cfn-webstack \
  --query "Stacks[0].Outputs" --output table
```

**Step 3: Preview a Production Update Using a Change Set**
```bash
aws cloudformation create-change-set \
  --stack-name int378-cfn-webstack \
  --change-set-name AddTagChangeSet \
  --template-body file://"Cloud and DevOps/02 - Code/code/lab03-cloudformation/vpc-ec2-web-stack.yaml" \
  --parameters ParameterKey=InstanceType,ParameterValue=t2.micro

aws cloudformation describe-change-set \
  --stack-name int378-cfn-webstack \
  --change-set-name AddTagChangeSet \
  --query "Changes[*].[ResourceChange.Action,ResourceChange.LogicalResourceId,ResourceChange.Replacement]" \
  --output table
```

**Step 4: Intentionally Trigger & Observe Automated Stack Rollback**
```bash
aws cloudformation update-stack \
  --stack-name int378-cfn-webstack \
  --template-body file://"Cloud and DevOps/02 - Code/code/lab03-cloudformation/vpc-ec2-web-stack.yaml" \
  --parameters ParameterKey=AmiId,ParameterValue=ami-99999999bogusami 2>&1 || true

aws cloudformation describe-stack-events \
  --stack-name int378-cfn-webstack \
  --query "StackEvents[?ResourceStatus=='UPDATE_ROLLBACK_IN_PROGRESS' || ResourceStatus=='UPDATE_ROLLBACK_COMPLETE']" \
  --output table
```

**Step 5: Complete Stack Teardown (Reverse Dependency Order)**
```bash
aws cloudformation delete-stack --stack-name int378-cfn-webstack
aws cloudformation wait stack-delete-complete --stack-name int378-cfn-webstack
echo "Stack and all associated resources completely eliminated."
```

---

### 4.3 Lab 05: OpenTofu / Terraform Execution, State Inspection & Drift Remediation

**Code Location:** [lab05-terraform/](file:///c:/Users/navde/Desktop/ubiquitous-adventure/Cloud%20and%20DevOps/02%20-%20Code/code/lab05-terraform/main.tf) (`main.tf`, `variables.tf`, `outputs.tf`, `terraform.tfvars.example`)

```bash
# 1. Navigate to IaC directory & inspect state workflow
cd "Cloud and DevOps/02 - Code/code/lab05-terraform"
cp terraform.tfvars.example terraform.tfvars   # set unique S3 bucket name!

# 2. Initialize providers & modules
tofu init                                      # (or terraform init)

# 3. Validate syntax & format strictly
tofu fmt -check -recursive
tofu validate

# 4. Generate & inspect execution plan (SAVE THE PLAN FILE IN CI!)
tofu plan -out=tfplan
# Carefully check symbols: + (create), ~ (in-place update), -/+ (DESTROY & RECREATE!)

# 5. Apply strictly the reviewed binary plan
tofu apply tfplan
```

#### Inspecting State, Handling External Console Drift & Teardown
```bash
# Inspect live tracked resources in state
tofu state list
tofu state show aws_s3_bucket.lab_bucket

# Simulate Click-Ops Drift:
# Suppose a teammate manually changes a tag or rule in AWS Console!
# Refresh & detect exact drift without mutating yet:
tofu plan -refresh-only

# Restore infrastructure back to declared HCL source of truth:
tofu apply

# Clean teardown (avoid orphaned Free Tier spend!)
tofu destroy -auto-approve
rm -f tfplan
```

---

## Part 5: Serverless Deployment (`AWS Lambda`, `Firecracker` & `API Gateway v2`)

### 5.1 Firecracker microVM Architecture & Cold Start Anatomy

Unlike traditional virtual machines (30–60s boot via QEMU/KVM) or Docker containers (shared host Linux kernel, weaker multi-tenant boundary), AWS Lambda and AWS Fargate rely on **Firecracker**—an open-source Virtual Machine Monitor written in Rust by AWS:
- **Boot Time**: **$< 5\text{ milliseconds}$**; Memory overhead per microVM: **$< 5\text{ MB}$**; Hardware KVM virtualization isolates each customer function's kernel and memory space completely.
- **Cold Start vs. Warm Start**:

```mermaid
sequenceDiagram
    autonumber
    participant APIGW as API Gateway (HTTP API v2)
    participant Placement as Lambda Worker Manager
    participant Firecracker as Firecracker MicroVM Sandbox
    participant Handler as lambda_handler(event, context)

    Note over APIGW,Handler: SCENARIO A: COLD START (First Request / Scale-Out)
    APIGW->>Placement: 1. Invoke request (GET /items)
    Placement->>Firecracker: 2. Boot microVM + Download Deployment ZIP (~300ms)
    Firecracker->>Firecracker: 3. Initialize Python 3.11 + global imports (~250ms)
    Firecracker->>Handler: 4. Run lambda_handler()
    Handler-->>APIGW: 5. Return HTTP 200 (~600ms total latency)

    Note over APIGW,Handler: SCENARIO B: WARM START (Frozen Sandbox Reused)
    APIGW->>Firecracker: 1. Reuse Warm Sandbox (Global DB pools still alive!)
    Firecracker->>Handler: 2. Run lambda_handler() immediately
    Handler-->>APIGW: 3. Return HTTP 200 (~12ms total latency!)
```

#### Production Lambda Tuning & Cold-Start Optimizations
- **CPU Scales Linearly With Memory**: In AWS Lambda, you cannot pick vCPU directly! `128 MB` gets a fraction of 1 vCPU, **`1,769 MB` equals 1 full vCPU**, and `10,240 MB` gives 6 vCPUs. Often doubling memory from 512 MB to 1024 MB cuts CPU-bound duration in half—resulting in **identical billing cost (`GB-seconds`) with 2x faster user latency!**
- **VPC Cold Start Myth (Fixed via Hyperplane ENIs)**: Historically, placing Lambda inside a VPC took 10–15 seconds per cold start creating per-container ENIs. Since 2019, AWS shares pre-warmed **Hyperplane ENIs** per security-group/subnet hash, reducing VPC attachment overhead to ~0ms after the first deployment. Still **only put Lambda in a VPC if it must talk to private Aurora/Redis/Internal ALB** (otherwise, a Lambda inside a private subnet *without* NAT Gateway or VPC Endpoint loses access to public AWS APIs like Secrets Manager or S3!).
- **Provisioned Concurrency vs. SnapStart**: Keep $N$ Firecracker sandboxes pre-initialized (`Init` phase already executed) when strict p99 SLAs cannot tolerate 500ms+ cold starts.
- **Connection Reuse Outside Handler**: Initialize `boto3.client(...)` or RDS Proxy connection pools **outside** `lambda_handler()` so frozen warm containers reuse TCP/TLS connections across thousands of invocations.

---

### 5.2 Progressive AWS SAM (`template.yaml`) Exercise Ladder

**AWS SAM (Serverless Application Model)** extends CloudFormation (`Transform: AWS::Serverless-2016-10-31`) to expand compact serverless declarations into full API Gateway stages, IAM execution roles, Log Groups, and Lambda permissions.

#### Level 1: Minimal Starter Template (`Lab 10` Baseline)
Read from [template.yaml](file:///c:/Users/navde/Desktop/ubiquitous-adventure/Cloud%20and%20DevOps/06%20-%20Deploy/code/lab10-serverless/template.yaml):
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: 'INT378 Lab 10: Minimal Serverless API'

Globals:
  Function:
    Timeout: 10
    MemorySize: 128
    Runtime: python3.11

Resources:
  ServerlessApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: .
      Handler: lambda_function.lambda_handler
      Events:
        GetItems:
          Type: HttpApi
          Properties: { Path: /items, Method: get }
        PostItems:
          Type: HttpApi
          Properties: { Path: /items, Method: post }
        HealthCheck:
          Type: HttpApi
          Properties: { Path: /health, Method: get }

Outputs:
  ApiUrl:
    Value: !Sub 'https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com'
```
*Why Level 1 falls short in production*: Uses x86 default, infinite CloudWatch log retention (cost + compliance risk), no Canary traffic shifting, no VPC/DLQ/tracing, and unbounded Lambda concurrency (risking DB connection exhaustion during spikes).

#### Level 2: Production-Hardened SAM Template (Canary Alias, X-Ray, CloudWatch Retention & Reserved Concurrency)
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: 'Production Serverless Microservice with Canary Deployment & KMS Logs'

Parameters:
  EnvName:
    Type: String
    AllowedValues: [staging, prod]

Globals:
  Function:
    Runtime: python3.11
    Architectures: [arm64]                  # ~20% cheaper Graviton2 Lambdas
    MemorySize: 512
    Timeout: 10
    Tracing: Active                         # Emits W3C traceparent spans to AWS X-Ray / OTel
    Environment:
      Variables:
        APP_ENV: !Ref EnvName
        POWERTOOLS_SERVICE_NAME: orders-api

Resources:
  FunctionLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub '/aws/lambda/arth-${EnvName}-orders-api'
      RetentionInDays: 30                   # Prevent infinite CloudWatch storage bill

  OrdersDeadLetterQueue:
    Type: AWS::SQS::Queue
    Properties:
      QueueName: !Sub 'arth-${EnvName}-orders-dlq'
      MessageRetentionPeriod: 1209600       # 14 days for forensic replay

  OrdersApiErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub 'arth-${EnvName}-lambda-canary-errors'
      Namespace: AWS/Lambda
      MetricName: Errors
      Dimensions:
        - Name: FunctionName
          Value: !Ref ServerlessApiFunction
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 1
      Threshold: 2
      ComparisonOperator: GreaterThanOrEqualToThreshold

  ServerlessApiFunction:
    Type: AWS::Serverless::Function
    DependsOn: FunctionLogGroup
    Properties:
      FunctionName: !Sub 'arth-${EnvName}-orders-api'
      CodeUri: .
      Handler: lambda_function.lambda_handler
      ReservedConcurrentExecutions: 100   # Protect downstream Aurora pool + cap blast radius
      DeadLetterQueue:
        Type: SQS
        TargetArn: !GetAtt OrdersDeadLetterQueue.Arn
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes       # Shift 10% for 5 mins; rollback automatically if Alarm trips!
        Alarms:
          - !Ref OrdersApiErrorAlarm
      Events:
        GetItems:
          Type: HttpApi
          Properties: { Path: /items, Method: get }
```

---

### 5.3 Lab 10: Complete Serverless Microservice Deployment (`Lambda` + `API Gateway v2` + `CloudWatch`)

**Code Location:** [lambda_function.py](file:///c:/Users/navde/Desktop/ubiquitous-adventure/Cloud%20and%20DevOps/06%20-%20Deploy/code/lab10-serverless/lambda_function.py)  
**Cost:** \$0.00 (1,000,000 free Lambda requests & 5 GB CloudWatch logs/month)

```mermaid
flowchart LR
    Client["Client HTTP Request<br>(curl / Postman)"] -->|"GET /items"| APIGW["Amazon API Gateway (HTTP API v2)"]
    APIGW -->|"Proxy Event Payload"| Lambda["AWS Lambda Execution Engine<br>(Python 3.11 Runtime)"]
    Lambda --> Handler["lambda_handler(event, context)"]
    Handler -->|"Async Telemetry"| CWLogs["CloudWatch Log Streams<br>(/aws/lambda/int378-serverless-api)"]
    Lambda -->|"Metrics"| CWMetrics["CloudWatch Metrics<br>(Duration, Invocations, Errors)"]
    Handler -->|"JSON Response"| APIGW -->|"HTTP 200 OK"| Client
```

#### Step 1: Create Least-Privilege Lambda Execution Role
Create trust policy `lambda-trust.json`:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
Provision role & attach `AWSLambdaBasicExecutionRole` (strictly allows creating CloudWatch Log Groups/Streams & putting log events—no S3/EC2 permissions):
```bash
aws iam create-role \
  --role-name int378-lambda-exec-role \
  --assume-role-policy-document file://lambda-trust.json

aws iam attach-role-policy \
  --role-name int378-lambda-exec-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

ROLE_ARN=$(aws iam get-role --role-name int378-lambda-exec-role --query "Role.Arn" --output text)
sleep 10  # Allow global IAM eventual consistency before CreateFunction
```

#### Step 2: Package & Deploy Python 3.11 Lambda Function
```bash
cd "Cloud and DevOps/06 - Deploy/code/lab10-serverless"
zip function.zip lambda_function.py

aws lambda create-function \
  --function-name int378-serverless-api \
  --runtime python3.11 \
  --role "$ROLE_ARN" \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --timeout 10 \
  --memory-size 128
```
Verify direct invocation before adding API Gateway:
```bash
aws lambda invoke \
  --function-name int378-serverless-api \
  --payload '{"rawPath": "/health", "requestContext": {"http": {"method": "GET"}}}' \
  --cli-binary-format raw-in-base64-out \
  response.json && cat response.json
```

#### Step 3: Wire Amazon API Gateway (HTTP API v2) & Resource-Based Invoke Permission
```bash
LAMBDA_ARN=$(aws lambda get-function --function-name int378-serverless-api --query "Configuration.FunctionArn" --output text)

API_ENDPOINT=$(aws apigatewayv2 create-api \
  --name int378-http-api \
  --protocol-type HTTP \
  --target "$LAMBDA_ARN" \
  --query "ApiEndpoint" --output text)

API_ID=$(aws apigatewayv2 get-apis --query "Items[?Name=='int378-http-api'].ApiId" --output text)
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=$(aws configure get region || echo "ap-south-1")

# CRITICAL: Without this resource-based policy, API Gateway returns 500 Internal Server Error!
aws lambda add-permission \
  --function-name int378-serverless-api \
  --statement-id apigateway-invoke-permission \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$REGION:$ACCOUNT_ID:$API_ID/*/*"
```

#### Step 4: Test Cold vs. Warm Latency & Query Structured CloudWatch Logs
```bash
# Request 1 (Observe Cold Start duration)
curl -s -w "\nTime Total: %{time_total}s | HTTP Code: %{http_code}\n" "$API_ENDPOINT/items"

# Request 2 (Observe Warm Start millisecond latency)
curl -s -w "\nTime Total: %{time_total}s | HTTP Code: %{http_code}\n" "$API_ENDPOINT/items"

# Test POST route
curl -s -X POST "$API_ENDPOINT/items" \
  -H "Content-Type: application/json" \
  -d '{"name": "Kubernetes in Action", "category": "Containers"}'

# Inspect latest CloudWatch Logs stream for REPORT lines (Billed Duration + Init Duration!)
LOG_STREAM=$(aws logs describe-log-streams \
  --log-group-name "/aws/lambda/int378-serverless-api" \
  --order-by LastEventTime --descending --limit 1 \
  --query "logStreams[0].logStreamName" --output text)

aws logs get-log-events \
  --log-group-name "/aws/lambda/int378-serverless-api" \
  --log-stream-name "$LOG_STREAM" \
  --query "events[*].message" --output text
```
*(In the `REPORT RequestId: ... Duration: 14.2 ms Billed Duration: 15 ms Memory Size: 128 MB Max Memory Used: 38 MB Init Duration: 168.4 ms` line, `Init Duration` proves a Cold Start occurred; its absence proves a Warm Start!)*

#### Step 5: Complete Serverless Teardown
```bash
aws apigatewayv2 delete-api --api-id "$API_ID"
aws lambda delete-function --function-name int378-serverless-api
aws iam detach-role-policy --role-name int378-lambda-exec-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name int378-lambda-exec-role
aws logs delete-log-group --log-group-name "/aws/lambda/int378-serverless-api" 2>/dev/null || true
rm -f function.zip response.json lambda-trust.json
```

---

## Part 6: Stage 06 High-Yield Interview & Viva Voce Q&A

1. **Explain the difference between ECS Task Execution Role and ECS Task Role. Which one fails with `ResourceInitializationError`?**
   - *Answer*: The **Task Execution Role** is assumed by the Fargate/ECS control plane agent before the container boots to pull images from ECR, push `awslogs` to CloudWatch, and resolve `secrets` from Secrets Manager/SSM (`kms:Decrypt` included). Missing permissions there trigger `ResourceInitializationError` before your process runs. The **Task Role** is assumed at runtime by your application via `169.254.170.2$AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` to talk to S3, SQS, or DynamoDB.
2. **Walk me through how you verify an ECS Fargate rolling deployment actually reached production rather than just seeing `bitbucket-pipelines` green.**
   - *Answer*: Never rely on `aws ecs update-service` exit code 0 because it is asynchronous. Verify across 5 layers: (1) `aws ecs wait services-stable`; (2) `describe-services` confirming the `PRIMARY` deployment points to the *new* Task Definition revision (`:43`, not rolled back by the Circuit Breaker to `:42`) with `rolloutState == COMPLETED` and `runningCount == desiredCount`; (3) `elbv2 describe-target-health` showing only new task private IPs are `healthy`; (4) CloudWatch logs showing clean startup; (5) querying `/healthz` for the exact `git_sha` while watching ALB 5XX and p99 latency for 10 minutes.
3. **Why does CloudFront + S3 use Origin Access Control (OAC), and how do you stop attackers from hitting the ALB directly and bypassing WAF?**
   - *Answer*: OAC ensures the S3 bucket remains completely private and only accepts SigV4-signed requests from your exact CloudFront distribution ARN. For an ALB behind CloudFront, restrict the ALB Security Group strictly to AWS's managed CloudFront origin-facing prefix list (`com.amazonaws.global.cloudfront.origin-facing`) **and** validate a secret custom `X-Origin-Verify` header injected by CloudFront at ALB Listener priority 10.
4. **In API Gateway with a Lambda Authorizer, why can returning an overly specific IAM ARN combined with policy caching break adjacent endpoints?**
   - *Answer*: API Gateway caches the IAM policy keyed by the `Authorization` token for 300s by default. If the authorizer allows `.../GET/items` instead of a scoped wildcard like `.../GET/*`, the next call `GET /orders` with the same token hits the cached policy for `/items` and fails with an unexpected `403`. Furthermore, non-zero TTL delays RBAC revocation.
5. **What happens during a rolling ECS deployment if `v43` runs a `DROP COLUMN` migration, crashes, and you roll back to `v42`?**
   - *Answer*: Rolling back `v42` succeeds at the container layer, then crashes immediately with SQL errors because `v42` still selects the dropped column. Therefore database schema evolution must follow **Expand $\to$ Backfill $\to$ Switch $\to$ Contract** across separate releases.
6. **In Kubernetes, why are 3 or 5 `etcd` nodes standard, while 4 nodes are an anti-pattern?**
   - *Answer*: Raft quorum is $\lfloor N/2 \rfloor + 1$. Both $N=3$ (quorum 2) and $N=4$ (quorum 3) tolerate **only 1 node failure** ($N - \text{quorum} = 1$). Adding a 4th node adds zero fault tolerance while increasing network partition likelihood and write consensus latency.
7. **What does the Kubernetes Pause container actually do?**
   - *Answer*: Started first by `containerd` via CRI, `registry.k8s.io/pause` creates and permanently holds the Pod's Linux Network, IPC, and UTS namespaces. Application and sidecar containers attach to those namespaces via `setns()`, so if an app crashes and restarts, the Pod retains its IP address and network identity.
8. **If an ECS service shows active targets healthy in ALB Target Group yet users get intermittent 502s during deployments, what two settings do you inspect first?**
   - *Answer*: (1) ALB Target Group `deregistration_delay` vs container `stopTimeout` + `initProcessEnabled`: if ECS kills the container before draining finishes, or if `PID 1` ignores `SIGTERM`, open HTTP keep-alive connections snap with 502. (2) Keep-alive idle timeout mismatch: the app server keep-alive timeout (`uvicorn` / `gunicorn` / Node `keepAliveTimeout`) MUST be strictly *greater than* the ALB's `idle_timeout` (`60s`, so set Node/Gunicorn keep-alive to `65s`–`75s`) so the app never closes an idle pooled socket simultaneously as the ALB dispatches a new request on it!
9. **When does OpenTofu fail with `Error acquiring the state lock`, and why is blindly running `force-unlock` dangerous?**
   - *Answer*: It happens when DynamoDB (or S3 `use_lockfile`) already holds an active lock from another runner—or a crashed previous runner. Blindly unlocking while another apply is still mutating AWS resources causes split concurrent writes to `.tfstate`, resulting in corrupted state and orphaned/duplicate resources. Always verify the lock owner process has terminated first.
10. **Why did increasing an AWS Lambda function's memory from 256 MB to 1024 MB leave our monthly bill unchanged while making the API 3x faster?**
    - *Answer*: AWS Lambda allocates CPU proportionally to configured memory (`1,769 MB = 1 vCPU`). Giving CPU-bound crypto/JSON parsing code 4x memory grants 4x CPU, cutting execution duration by ~75%—keeping total `GB-seconds` billed flat while dramatically improving latency.
