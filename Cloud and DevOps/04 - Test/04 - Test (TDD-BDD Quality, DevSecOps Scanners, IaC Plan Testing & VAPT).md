---
title: "Stage 04 — Test: TDD/BDD Quality, Shift-Left DevSecOps, IaC Plan Testing & VAPT"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "04 - Test"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
previous_phase: "[[03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts)]]"
next_phase: "[[05 - Release (YAML, Bitbucket Pipelines, GitHub Actions, Jenkins, OIDC & ECR)]]"
course_outcomes:
  - CO2
  - CO5
labs_included:
  - "Lab 07: DevSecOps Pipeline (SAST, Trivy & Secret Management)"
tags:
  - devops-cycle/test
  - tdd-bdd
  - devsecops
  - gitleaks-semgrep-trivy-checkov
  - typescript-monorepo-scan
  - tofu-plan-review
  - vapt
status: "completed"
last_updated: 2026-12-01
---

# Stage 04 — Test: Automated Quality, Shift-Left DevSecOps, IaC Verification & VAPT

> [!IMPORTANT] Where You Are in the DevOps Cycle: **TEST**
> Before any artifact earns the right to be released (Stage 05) or deployed to users (Stage 06), the **Test** gate answers four uncompromising questions automatically:
> 1. *Does the business logic work reliably?* (**TDD, BDD, Integration Test Pyramid**)
> 2. *Did we leak keys, introduce SQLi/XSS, or bundle vulnerable dependencies/containers?* (**Gitleaks, `pip-audit`, `pnpm audit`, Semgrep SAST, Trivy**)
> 3. *Is our OpenTofu/CloudFormation plan free of misconfigurations or unintended production deletions (`-/+`)?* (**Checkov, `tofu plan`, Change Sets**)
> 4. *Can real ethical hackers chain vulnerabilities together across our staging app?* (**DAST & VAPT**)

---

## Part 1: Software Engineering Quality — TDD, BDD & The Test Pyramid

### 1.1 The Practical Test Pyramid (70 / 20 / 10 Rule)
Fast CI feedback requires keeping the pyramid properly proportioned:
- **70% Unit Tests (`pytest`, `jest`, `vitest`)**: Isolated, sub-millisecond tests mocking external DBs/APIs; run on every local save & PR commit.
- **20% Integration Tests**: Real PostgreSQL/Redis Docker containers (`Testcontainers`) verifying ORM queries, RLS policies, and API schema contracts.
- **10% End-to-End (E2E) Tests (`Playwright`, `Cypress`)**: Full browser flows against Staging; slow and brittle—keep lean!

### 1.2 Test-Driven Development (TDD) vs. Behavior-Driven Development (BDD)

```mermaid
flowchart LR
    subgraph TDD["TDD: Developer Code Correctness"]
        R["1. RED: Write failing unit test"] --> G["2. GREEN: Write minimal passing code"] --> F["3. REFACTOR: Clean design keeping tests green"] --> R
    end

    subgraph BDD["BDD: Business Alignment (Gherkin)"]
        B1["Feature + Scenario Outline"] --> B2["Given (Precondition)<br>When (Action)<br>Then (Observable Result)"]
    end
```

- **TDD**: Focuses on boundary conditions, edge cases, and decoupled clean modular interfaces.
- **BDD**: Eliminates ambiguity between Product Owners, Developers, and QA by expressing acceptance criteria in plain English **Gherkin (`Given-When-Then`)** bound to **Cucumber / Behave** step definitions:
  ```gherkin
  Feature: Zero-Downtime Payment Authorization
    Scenario Outline: User authorizes card checkout
      Given a verified cart totaling <amount>
      And a valid card ending in "<last4>"
      When the user submits "Authorize Payment"
      Then the payment gateway returns "<status>"
      Examples:
        | amount | last4 | status   |
        | $45.00 | 4242  | APPROVED |
        | $99.99 | 0002  | DECLINED |
  ```

---

## Part 2: Shift-Left DevSecOps Philosophy & Security Scanning Taxonomy

### 2.1 Why "Shift-Left" Saves Millions
Historically, security waited until manual penetration tests days before launch—creating adversarial blockers and emergency delays. According to IBM Systems Sciences studies, fixing a flaw scales exponentially in cost across the lifecycle:

$$\text{Design Phase (\$80)} \longrightarrow \text{Coding Phase (\$240)} \longrightarrow \text{CI Test Phase (\$960)} \longrightarrow \text{Post-Release Breach (\$7,200+)}$$

**DevSecOps** treats **Security as Code**, embedding automated blocking gates on every developer PR inside CI:

```mermaid
flowchart LR
    G1["1. Secret Scan<br><b>Gitleaks / TruffleHog</b><br>Stops leaked keys pre-commit & in CI"] --> G2["2. SAST (White-Box)<br><b>Semgrep / CodeQL / Sonar</b><br>AST taint analysis (SQLi/XSS)"]
    G2 --> G3["3. SCA (Lockfiles)<br><b>pip-audit / pnpm audit / Trivy fs</b><br>Open-source library CVEs"]
    G3 --> G4["4. IaC Audit<br><b>Checkov / tfsec</b><br>Open 0.0.0.0/0 SGs, unencrypted S3"]
    G4 --> G5["5. Container & Supply Chain<br><b>Aqua Trivy + Cosign + SBOM</b><br>Base OS CVEs & image signing"]
    G5 --> G6["6. DAST (Black-Box)<br><b>OWASP ZAP (Staging)</b><br>Live HTTP fuzzing"]
```

### 2.2 Complete Security Tooling Comparison Matrix

| Category | Phase | What It Inspects | Leading Tools | Key Strength & Blind Spot |
|---|---|---|---|---|
| **Secret Scanning** | Pre-commit Git hook & PR CI | Regex patterns + Shannon high-entropy strings across Git diffs/history | **Gitleaks**, TruffleHog | Stops `AKIA...` keys, JWTs, RSA private keys immediately. Does not check logic bugs. |
| **SAST** | PR / Compile | Uncompiled AST source code paths (White-Box) | **Semgrep**, CodeQL, SonarQube | Pinpoints exact file/line of SQLi, SSRF, insecure deserialization. Can yield false positives without rule tuning. |
| **SCA** | PR / Build | Third-party dependency lockfiles (`requirements.txt`, `pnpm-lock.yaml`) | **`pip-audit`**, **`pnpm audit`**, Snyk, Trivy | Catches vulnerable packages ($80\%+$ of modern codebases). Doesn't inspect your custom app code. |
| **IaC Scanning** | PR (`infra/`) | OpenTofu HCL, CloudFormation YAML, Dockerfiles | **Checkov**, `tfsec`, `trivy config` | Blocks open `0.0.0.0/0` DB ports, missing KMS encryption, wildcard IAM before `apply`. |
| **Container Scan** | Post-Build | Base OS packages (Alpine `apk`, Debian `dpkg`) + bundled language packages | **Aqua Trivy**, Grype | Stops unpatched CRITICAL OS CVEs (`libssl`, `curl`, `glibc`) before ECR push. |
| **DAST** | Staging Deploy | Live running HTTP endpoints & auth cookies (Black-Box) | OWASP ZAP, Burp Suite | Catches runtime CORS/header/auth misconfigurations missed by static scans. Too slow for every commit. |
| **Runtime eBPF** | Production | Live Linux kernel syscalls | **Falco**, Sysdig | Detects reverse shells or reads of `/etc/shadow` inside running containers. |

### 2.3 Software Supply Chain Security (SBOM & Sigstore Cosign)
To defend against poisoning attacks (Log4Shell, SolarWinds):
- **SBOM (Software Bill of Materials)**: Machine-readable inventory (`CycloneDX`, `SPDX`) emitted by `trivy image --format cyclonedx app:sha` cataloging every compiled library inside the image.
- **Sigstore Cosign**: Cryptographically signs built container digests (`cosign sign <ECR_URI>@sha256:...`) and logs transparency proofs cleanly.

---

## Part 3: Multi-Language Execution Guide (Python/Django + TypeScript Monorepos)

### 3.1 Exact CI Commands Across Tech Stacks

| Tool | Python / Django Backend | Node.js / TypeScript Monorepo | Notes & Failure Thresholds |
|---|---|---|---|
| **Gitleaks** | `gitleaks detect --source="." --verbose --exit-code 1` | Identical (`gitleaks` is language-agnostic) | Use `.gitleaksignore` strictly for vetted test dummy strings. |
| **SCA Audit** | `pip install pip-audit && pip-audit -r requirements.txt --strict` | `pnpm audit --audit-level=high` (or `npm audit --omit=dev`) | Fails build if any direct/transitive dependency has known High/Critical CVEs. |
| **Trivy Unified FS** | `trivy fs --scanners vuln --exit-code 1 --severity HIGH,CRITICAL .` | Scans **every workspace** (`apps/*`, `packages/*`) reading `pnpm-lock.yaml` / `yarn.lock` offline! | Much more reliable in CI than `npm audit` hitting flaky external npm APIs. |
| **Semgrep SAST** | `semgrep --config p/python --config p/django --config p/owasp-top-ten --error` | `semgrep --config p/typescript --config p/nodejs --config p/react --error` | `--error` forces non-zero exit code when blocking findings trigger. |
| **Checkov IaC** | `checkov -d ./infra --framework terraform --check HIGH,CRITICAL --compact` | Scans Terraform/OpenTofu, CloudFormation, K8s manifests, Dockerfiles | Skip intentional non-prod exemptions with `#checkov:skip=CKV_AWS_...:<reason>`. |
| **Trivy Image** | `trivy image --exit-code 1 --severity CRITICAL --ignore-unfixed <IMAGE>` | Same command for Node/Next.js container images | `--ignore-unfixed` avoids deadlocking CI on CVEs where the OS vendor has no patch yet! |

### 3.2 Managing False Positives Safely (`.trivyignore`)
Never blindly disable scanners with `|| true`! Require peer-reviewed exception files with expiry dates:
```text
# .trivyignore
# CVE-2024-XXXX: OpenSSL edge bug only affects DTLS servers; API strictly runs TLS 1.3 via ALB. Expires: 2027-01-15
CVE-2024-XXXX exp:2027-01-15
```

---

## Part 4: Testing Infrastructure Before Apply (`tofu plan` & CloudFormation Change Sets)

### 4.1 Automated IaC Static & Drift Checks
```bash
# 1. Formatting & Syntax Verification (Runs offline in seconds)
tofu fmt -check -recursive
tofu validate

# 2. Drift Detection (Ideal for nightly scheduled CI verification)
tofu plan -detailed-exitcode -no-color
# Exit Code 0 = Clean match (no drift)
# Exit Code 1 = Error in syntax or IAM permissions
# Exit Code 2 = DRIFT DETECTED! (Someone modified AWS Console manually!)
```

### 4.2 Reading Plan Symbols & Auditing Forced Replacements (`-/+`)

| Symbol | Meaning | Impact on Running Production Systems |
|---|---|---|
| `+` | **Create** | Safe addition |
| `~` | **Update in-place** | Low risk (tags, descriptions, scaling counts) |
| `-` | **Destroy** | Destructive removal |
| `-/+` | **Destroy FIRST $\to$ Create SECOND** | **CRITICAL ALERT**: Wipes databases, breaks DNS, causes outage! |
| `+/-` | **Create FIRST $\to$ Destroy SECOND** | Safe (`lifecycle { create_before_destroy = true }`) |

#### The 4-Step Plan Review Protocol When `-/+` Appears on Production
1. **Verify Guardrail**: Ensure stateful databases/KMS keys carry `lifecycle { prevent_destroy = true }` so `tofu apply` aborts rather than wiping production data.
2. **Trace `# forces replacement`**: Identify which immutable property triggered replacement (`cidr_block`, `kms_key_id`, `subnet_group_name`, `availability_zone`, or HCL resource rename).
3. **If Renamed/Refactored**: Add a declarative `moved { from = ...; to = ... }` block so diff drops cleanly to `0 to destroy`!
4. **If Genuine Hardware Change Needed**: For RDS/Aurora, **never let IaC delete-recreate in place**. Restore a parallel cluster via snapshot/PITR, cut over the DNS/app endpoint, verify health, and retire the old cluster cleanly.

- **AWS CloudFormation Change Sets**: Run `aws cloudformation create-change-set` + `describe-change-set` to inspect whether `ResourceChange.Replacement` says `False` (*No/Some Interruption*) or **`True`** (*Destructive Recreation!*) before executing!

---

## Part 5: VAPT (Vulnerability Assessment vs. Penetration Testing)

Regulated fintechs (SEBI CSCRF, SOC 2, ISO 27001) mandate periodic third-party **VAPT**:
- **Vulnerability Assessment (VA)**: Automated scanning (Inspector, Trivy, Nessus, Qualys) producing breadth-first CVE checklists across IPs, OS packages, and APIs.
- **Penetration Testing (PT)**: Manual, adversarial ethical hacking over 1–3 weeks attempting to **chain low-severity flaws into business breaches** (e.g., chaining an IDOR + SSRF $\to$ IMDSv1 theft $\to$ database exfiltration, or testing Row-Level Security tenant isolation bypasses!).
- **Engineering Workflow**: Scoped Staging/Prod authorization $\to$ VAPT Report ranked by **CVSS v3.1 Severity** $\to$ Fixed Remediation SLAs (**Critical $< 7$ days**, **High $< 30$ days**) $\to$ **Confirmatory Re-Test Certificate** archived cleanly for external compliance auditors!

---

## Part 6: Incremental Security Gate Exercises & Unabridged Lab 07 Walkthrough

### Ladder: Adding Security Pre-Commit & CI Gates Incrementally
1. **Level 1 (Developer Laptop Pre-Commit Hook — `.pre-commit-config.yaml`)**: Stops leaked AWS keys *before `git commit` ever leaves your laptop*:
   ```yaml
   repos:
     - repo: https://github.com/gitleaks/gitleaks
       rev: v8.18.4
       hooks:
         - id: gitleaks
   ```
2. **Level 2 (CI Pull Request Blocking Parallel Gates)**: Run Gitleaks, `pip-audit`/`pnpm audit`, Semgrep SAST, and Checkov concurrently inside PR pipelines so flawed code cannot merge to `main`.
3. **Level 3 (Post-Build Artifact Scan + Archived Reports — Lab 07 `Jenkinsfile.devsecops`)**: Runs Trivy `--exit-code 1 --severity CRITICAL` on the built Docker image and archives JSON security reports for audit evidence.

### Lab 07 Full Walkthrough: DevSecOps Pipeline & Negative Gate Validation (`$0.00`)

#### Step 1: Install Scanners & Configure Masked Credentials
```bash
# Install Trivy locally (Linux/macOS; Windows: winget install AquaSecurity.Trivy)
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin
trivy --version
```
In Jenkins UI: *Manage Jenkins $\to$ Credentials $\to$ System $\to$ Global* $\to$ Add Secret Text (`ID: PROD_DB_TOKEN`, `Secret: super-secret-db-token-2026`). Jenkins AES-128 encrypts it and auto-masks all occurrences in logs (`****`).

#### Step 2: Execute Standalone Scans (Repo + Vulnerable vs. Hardened Image)
```bash
# 1. Secret detection scan across repository history
docker run --rm -v $(pwd):/path zricethezav/gitleaks:latest detect --source="/path" -v

# 2. Scan an old bloated base image to watch Trivy flag dozens of HIGH/CRITICAL CVEs
trivy image --severity HIGH,CRITICAL python:3.9-slim

# 3. Scan your Stage 03 multi-stage Alpine image & emit audit JSON
trivy image --exit-code 1 --severity CRITICAL --format json -o trivy-report.json int378-webapp:1.0
```

#### Step 3: Run Full DevSecOps Jenkins Pipeline & Negative Verification Tests
Configure Jenkins Pipeline pointing to `05 - Release/code/lab06-07-jenkins-devsecops/Jenkinsfile.devsecops` and verify every negative test fails cleanly:
- [ ] **Negative Test 1 (Secret Leak)**: Add dummy key `AKIAIOSFODNN7EXAMPLE` to code $\implies$ Stage 1 **Gitleaks fails build (Exit 1)**.
- [ ] **Negative Test 2 (SAST SQLi)**: Introduce `"SELECT * FROM users WHERE id = " + user_id` $\implies$ **Semgrep flags SQL injection** (`semgrep-report.json` archived).
- [ ] **Negative Test 3 (Vulnerable Base Image)**: Swap Dockerfile `FROM node:10` $\implies$ **Trivy `--exit-code 1` fails build on CRITICAL CVEs**.
- [ ] **Positive Verification**: Passing build binds `PROD_DB_TOKEN`, prints masked `****` in console logs, deploys cleanly, and archives scan artifacts.

#### Step 4: Cleanup
```bash
rm -f trivy-report.json semgrep-report.json
docker rmi -f python:3.9-slim
```

---

## Part 7: Stage 04 High-Yield Interview & Exam Q&A

1. **Q: Differentiate SAST, SCA, DAST, and Container Scanning—why do you need all four?**
   - *Answer*: **SAST** (Semgrep) inspects custom application source code statically for flaws like SQLi/XSS; **SCA** (`pip-audit`/`pnpm audit`) inspects third-party dependency lockfiles ($80\%+$ of codebases); **Container Scanning** (Trivy) checks OS/glibc libraries inside image layers; **DAST** (OWASP ZAP) dynamically attacks running staging HTTP endpoints for runtime auth/header bugs. None of them replaces the others!
2. **Q: How do you scan a TypeScript/Node.js monorepo in CI alongside Python/Django services?**
   - *Answer*: Run `gitleaks` globally for secrets, `semgrep --config p/typescript --config p/nodejs --error` for TS AST taint analysis, `pnpm audit --audit-level=high` plus offline **`trivy fs --scanners vuln .`** (scans every monorepo `pnpm-lock.yaml`, `package-lock.json`, and `requirements.txt` against one CVE database), `checkov` for OpenTofu HCL, and `trivy image` post-build.
3. **Q: What is `--ignore-unfixed` in Trivy, and when would you enable it in CI?**
   - *Answer*: `--ignore-unfixed` skips CVEs where the upstream Linux distro (Alpine/Debian) has not yet published a patched package version. Without it, a single unpatched zero-day in an OS utility freezes 100% of company releases indefinitely; instead, track unfixed CVEs via risk exceptions/Security Hub while blocking all *fixable* CRITICAL CVEs!
4. **Q: How does Jenkins Credentials binding prevent secrets leaking inside pipeline logs?**
   - *Answer*: It intercepts the build console stdout/stderr stream and dynamically masks matching credential substrings using asterisks (`****`).
5. **Q: Explain the difference between Vulnerability Assessment (VA) and Penetration Testing (PT).**
   - *Answer*: VA relies on automated scanners (Inspector/Trivy) to produce broad CVE lists without verifying exploitability. PT engages human ethical hackers to actively chain weaknesses (IDOR $\to$ SSRF $\to$ IAM escalation) to demonstrate real-world business impact.
6. **Q: Why does a Jenkins/CI runner require `fetch-depth: 0` when running Gitleaks?**
   - *Answer*: Shallow clones (`fetch-depth: 1`) download only the latest commit. If a developer accidentally committed an AWS secret in commit A and "deleted" it in commit B before opening a PR, Gitleaks needs full commit history (`fetch-depth: 0`) to catch the leaked secret still living inside Git `.git/objects/`!
