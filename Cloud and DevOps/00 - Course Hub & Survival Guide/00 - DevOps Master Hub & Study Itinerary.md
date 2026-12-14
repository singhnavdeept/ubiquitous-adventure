---
title: "00: DevOps Master Hub & Study Itinerary"
course_code: "INT378"
course_title: "Advancements in Cloud and DevOps"
category: "master-hub"
devops_cycle_stages:
  - "[[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]]"
  - "[[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]]"
  - "[[03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts)]]"
  - "[[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]]"
  - "[[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]]"
  - "[[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]]"
  - "[[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]]"
  - "[[08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps)]]"
quick_references:
  - "[[AWS Student Survival & Zero-Cost Playbook]]"
  - "[[Components of AWS]]"
  - "[[INT378 Comprehensive Exam & Viva Voce Guide]]"
tags:
  - master-hub
  - devops-infinity-loop
  - int378
  - interview-sprint
status: "completed"
last_updated: 2026-12-01
---

# 00: DevOps Master Hub & Study Itinerary

> [!IMPORTANT] Architecture: Organized Strictly Along the 8-Stage DevOps Infinity Cycle
> Rather than jumping back and forth across isolated theory chapters, standalone labs, prerequisites, and interview sheets, **every folder matches an exact stage of the DevOps Lifecycle** (`01 - Plan` $\to$ `02 - Code` $\to$ `03 - Build` $\to$ `04 - Test` $\to$ `05 - Release` $\to$ `06 - Deploy` $\to$ `07 - Operate` $\to$ `08 - Monitor`). Each handbook is **unabridged, self-contained, deeply theoretical**, and contains **incremental progressive configuration exercises**, complete CLI/Docker labs, architectural Mermaid diagrams, and interview Q&A.

---

## 1. The Continuous 8-Stage DevOps Infinity Loop

```mermaid
flowchart TD
    S0["<b>Stage 00: Cost Guardrails & Local Setup</b><br>AWS Budgets $0.50/$2.00 + Docker/CLI"] --> S1

    subgraph LeftLoop["Plan -> Code -> Build -> Test (Left Half: Engineering & Quality)"]
        S1["<b>01 - Plan & Architecture</b><br>SAFe/LeSS, WSJF, Tech Debt, AWS Nitro/IMDSv2,<br>CIDR Math, 3-Tier VPC, Orgs/SCPs, IAM & Labs 01-02"]
        S2["<b>02 - Code</b><br>Linux Kernel (/proc, PID 1, Signals, systemd), Git DAG,<br>12-Factor, Bash/Boto3, OpenTofu Modules & CFN YAML"]
        S3["<b>03 - Build</b><br>Namespaces, cgroups, OverlayFS, runc Escapes,<br>Nginx Proxy, Incremental Dockerfile Ladder & Lab 04"]
        S4["<b>04 - Test</b><br>TDD/BDD, Shift-Left Math, Gitleaks, pip-audit/pnpm,<br>Checkov, Trivy, SBOM/Cosign, Tofu Plan Triage & Lab 07"]
        S1 --> S2 --> S3 --> S4
    end

    S4 --> S5

    subgraph RightLoop["Release -> Deploy -> Operate -> Monitor (Right Half: Prod Delivery & Feedback)"]
        S5["<b>05 - Release</b><br>YAML Mastery, Incremental Jenkins/GHA/Bitbucket,<br>Keyless OIDC STS, Shared Amazon ECR & Lab 06"]
        S6["<b>06 - Deploy</b><br>ECS Fargate, Task Exec vs Task Role, 5-Layer Verify,<br>CloudFront OAC/WAF/ALB, API GW, K8s Pod & Labs 03, 05, 10"]
        S7["<b>07 - Operate</b><br>Aurora PG & PITR Drills, db_migrator vs app Role & RLS,<br>SQS DLQ, Redis, Circuit Breakers, SSM, KMS, SEBI/DPDP/SOC2"]
        S8["<b>08 - Monitor</b><br>/proc Agents, Gorilla TSDB, Cardinality, PromQL/Thanos,<br>CloudWatch, 6 Triage Playbooks, FinOps & Labs 08, 09, 11"]
        S5 --> S6 --> S7 --> S8
    end

    S8 -.->|"Telemetry, Postmortems & FinOps Insights Feed Next Backlog"| S1
```

---

## 2. Stage-by-Stage Curriculum & Progressive Exercise Map

| DevOps Stage | Handbook File | Course Outcomes & Labs | Progressive Exercises & Deep Dives Included |
|---|---|---|---|
| **01 - Plan** | [[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]] | CO1, CO2, CO3, CO5 + **Labs 01 & 02** | SAFe vs. LeSS, WSJF, CIDR subnetting, SGs vs. NACLs, VPC Endpoints, Organizations/SCPs, Incremental IAM JSON $\to$ Confused-Deputy `sts:ExternalId` $\to$ OIDC Trust Policy |
| **02 - Code** | [[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]] | CO1, CO2, CO4 | Kernel `fork`/`exec`/OOM `137`/`systemd`/`ss`, 12-Factor, OpenTofu vs. Terraform (BSL), `for_each`, Multi-Account `assume_role`, **5 Code Ladders** (Bash, Python Boto3, `systemd`, CFN YAML, OpenTofu `modules/vpc`) |
| **03 - Build** | [[03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts)]] | CO1, CO2 + **Lab 04** | Namespaces, `cgroups`, OverlayFS whiteouts, `runc` escapes, Progressive Nginx Proxy Ladder, **4-Level Incremental `Dockerfile` Ladder** (root $\to$ multi-stage distroless/non-root) |
| **04 - Test** | [[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]] | CO2, CO5 + **Lab 07** | TDD/BDD, Gitleaks, `pip-audit` + TypeScript `pnpm audit`/`trivy fs`, Semgrep, Checkov, Trivy image, `.trivyignore`, `tofu plan -/+` Replacement Triage, VAPT, Security Gate CI Ladder |
| **05 - Release** | [[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]] | CO2, CO5 + **Lab 06** | Complete YAML deep dive (Norway problem, `\|` vs `>`, anchors), Keyless OIDC STS, Shared ECR, **3 Incremental Engine Ladders** (`Jenkinsfile`, GitHub Actions, `bitbucket-pipelines.yml` w/ manual Prod gate) |
| **06 - Deploy** | [[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]] | CO2, CO4, CO5, CO6 + **Labs 03, 05 & 10** | Task Execution vs. Task Role, **5-Layer ECS Verification**, CloudFront OAC/WAF/ALB, API GW Lambda Auth caching trap, Rolling/Blue-Green/Canary + Expand-Contract, K8s Pod (`etcd` Raft), ECS JSON + AWS SAM `template.yaml` Ladders |
| **07 - Operate** | [[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]] | CO3, CO4, CO5, CO6 | Aurora PITR Drills, **`db_migrator` vs `app_runtime_role` + Multi-Tenant RLS SQL**, RDS Proxy/`SET LOCAL`, SQS DLQ, Redis, XFetch & Circuit Breakers, SSM Tunneling, KMS Envelope + Rotation, GuardDuty/Config/Hub, SEBI CSCRF/DPDP/SOC2/ISO27001, **S3 TLS & Lifecycle Ladders** |
| **08 - Monitor** | [[08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps)]] | CO2, CO4, CO6 + **Labs 08, 09 & 11** | `/proc` Hypervisor Privacy, Gorilla 1.37B, Cardinality Math, W3C Tracing, SLO Burn Rates, PromQL/Thanos, CW Metric Filters, Runbooks & Postmortems, **6 Production Triage Playbooks**, Packet Debugging (`conntrack`/PMTUD), FinOps Cost Drivers, **`prometheus.yml`/`alert_rules.yml` Ladders** |

---

## 3. Vault Directory Map

```text
Cloud and DevOps/
├── 00 - Course Hub & Survival Guide/
│   ├── 00 - DevOps Master Hub & Study Itinerary.md      <- You are here!
│   ├── AWS Student Survival & Zero-Cost Playbook.md     <- Free-tier guardrails & sweeper script
│   ├── Components of AWS.md                             <- Quick architecture solver matrix
│   └── INT378 Comprehensive Exam & Viva Voce Guide.md   <- 5 Comparison Matrices + Top 30 Q&A
│
├── 01 - Plan/
│   └── 01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design).md
│
├── 02 - Code/
│   ├── 02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding).md
│   └── code/ (lab03-cloudformation/, lab05-terraform/)
│
├── 03 - Build/
│   ├── 03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts).md
│   └── code/ (lab04-docker/)
│
├── 04 - Test/
│   └── 04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT).md
│
├── 05 - Release/
│   ├── 05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR).md
│   └── code/ (lab06-07-jenkins-devsecops/)
│
├── 06 - Deploy/
│   ├── 06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts).md
│   └── code/ (lab10-serverless/)
│
├── 07 - Operate/
│   └── 07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance).md
│
└── 08 - Monitor/
    ├── 08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps).md
    └── code/ (lab08-09-monitoring/)
```

---

## 4. Dual Study Itineraries (Pick Your Tempo)

### Track A: 22-Day Intensive Job Interview Sprint (By Interview Weight, Not File Order!)

> [!TIP] Why Track A Orders Topics Differently From the Infinity Loop
> The vault stores knowledge cleanly by **DevOps Stage (`01` $\to$ `08`)** for holistic reference, whereas interviews test **high-impact AWS Infrastructure, OpenTofu, and ECS Fargate FIRST**. Follow Track A below when preparing for job interviews:

| Study Days | Priority Phase & Vault Target Sections | Non-Negotiable Mastery Outcome |
|---|---|---|
| **Days 1–4** | **Phase 1: AWS Infra & Networking** $\to$ [[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]] *(Parts 3–6, Labs 01–02)* + [[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]] *(Part 2 Request Path)* + [[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]] *(Part 1 Linux/DNS/TLS)* | Whiteboard a multi-account AWS Organization (`OUs` + `SCPs`), trace URL $\to$ DNS $\to$ TLS $\to$ CloudFront/WAF $\to$ ALB $\to$ private VPC task, and nail IAM evaluation order + OIDC STS. |
| **Days 5–7** | **Phase 2: OpenTofu & IaC** $\to$ [[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]] *(Parts 4–5)* + [[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]] *(Part 4 Replacement Triage)* + [[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]] *(Part 4 State Lock Recovery & Lab 05)* | Build reusable `modules/vpc` (`for_each`) deployed across separate staging & prod accounts via `assume_role` aliases; triage `-/+` prod DB replacement safely. |
| **Days 8–11** | **Phase 3: Runtime Platform — ECS Fargate** *(Critical Focus)* $\to$ [[03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts)]] *(Full Dockerfile Ladder + Lab 04)* + [[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]] *(Parts 1 & 3)* | Separate **Task Execution Role vs. Task Role** (`169.254.170.2`), configure `awsvpc` health checks, and narrate all **7 rolling steps + 5-layer prod verification**. |
| **Days 12–14** | **Phase 4: CI/CD & DevSecOps** $\to$ [[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]] *(Full Bitbucket YAML Ladder + OIDC + ECR)* + [[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]] *(Gitleaks, `pip-audit`, TypeScript monorepo scanning, Checkov, Trivy + Lab 07)* | Author a complete `bitbucket-pipelines.yml` (`oidc: true`, parallel scanners, manual prod gate) and tune TypeScript + Python security scanners without alert fatigue. |
| **Days 15–17** | **Phase 5: Observability & On-Call Triage** $\to$ [[08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps)]] *(Parts 1–5 + Labs 08–09)* | Master structured JSON logging, CloudWatch Metric Filters, SLI/SLO burn rates (`14.4x`), and drill all **6 Failure Triage Playbooks** (ECS restarts, ALB 502/504, DB errors, outbound traffic spikes). |
| **Days 18–19** | **Phase 6: Security & Compliance** $\to$ [[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]] *(Parts 4–5)* | Distinguish Config vs. GuardDuty vs. Security Hub vs. Access Analyzer vs. Macie; map KMS/WORM audit trails to **SEBI CSCRF, DPDP Act, ISO 27001, SOC 2 & VAPT**. |
| **Days 20–21** | **Phase 7: Aurora PostgreSQL & Stateful Ops** $\to$ [[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]] *(Parts 1–3)* | Explain `db_migrator` vs `app_runtime_role`, `ALTER DEFAULT PRIVILEGES`, RLS `SET LOCAL` pooling traps, Aurora PITR restore drills, SQS DLQ & SSM port-forwarding. |
| **Day 22** | **Phase 8: FinOps & Final Drill** $\to$ [[08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps)]] *(Part 6 + Lab 11)* + [[INT378 Comprehensive Exam & Viva Voce Guide]] + [[Components of AWS]] | Lock in exact cost numbers (NAT GW \$0.045/hr, CW Logs \$0.50/GB, Aurora I/O-Optimized 25% rule, S3 95% lifecycle math) and rehearse runbook/rollback flows. |

---

### Track B: 8-Week Sequential DevOps Lifecycle Mastery (8–10 Hours / Week)

Read straight down the DevOps Infinity Loop (`01` $\to$ `08`) as course weeks progress:

- **Week 0**: [[AWS Student Survival & Zero-Cost Playbook]] — Configure \$0.50/\$2.00 budgets, MFA, and local Docker/CLI tooling.
- **Week 1**: [[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]] — Agile/SAFe + VPC/IAM Architecture + Labs 01 & 02.
- **Week 2**: [[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]] — Kernel internals, Bash/Boto3, 12-Factor, OpenTofu & CloudFormation coding ladders.
- **Week 3**: [[03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts)]] — Namespaces/cgroups/OverlayFS + Nginx + Progressive Multi-Stage Dockerfiles + Lab 04.
- **Week 4**: [[04 - Test (TDD-BDD Quality, DevSecOps Scanners, IaC Plan Testing & VAPT)]] — Shift-Left quality, Gitleaks/Semgrep/Checkov/Trivy, IaC plan triage + Lab 07.
- **Week 5**: [[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]] — YAML fundamentals, Bitbucket/GHA/Jenkins, OIDC STS, ECR + Lab 06.
- **Week 6**: [[06 - Deploy (ECS Fargate, ALB, CloudFront-WAF, Lambda & Zero-Downtime Rollouts)]] — ECS Fargate, Request Path, Zero-Downtime Rollouts, K8s Pod + Labs 03, 05, 10.
- **Week 7**: [[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]] — Aurora PG/RLS, SQS/Redis/Resiliency, SSM, KMS, Security Posture & Compliance.
- **Week 8**: [[08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps)]] + [[INT378 Comprehensive Exam & Viva Voce Guide]] + [[Components of AWS]] — Prometheus/Grafana/CW, Triage Playbooks, FinOps Labs 08, 09, 11 & full Viva drill.
