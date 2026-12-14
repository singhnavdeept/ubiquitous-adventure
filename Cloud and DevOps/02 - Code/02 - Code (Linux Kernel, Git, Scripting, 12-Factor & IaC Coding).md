---
title: "Stage 02 — Code: Linux Kernel, Git, Scripting, 12-Factor Apps & IaC Coding"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "02 - Code"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
previous_phase: "[[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]]"
next_phase: "[[03 - Build (Container Runtimes, OverlayFS, Multi-Stage Dockerfiles & Artifacts)]]"
code_templates:
  - "code/lab03-cloudformation/vpc-ec2-web-stack.yaml"
  - "code/lab05-terraform/main.tf"
  - "code/lab05-terraform/variables.tf"
  - "code/lab05-terraform/outputs.tf"
course_outcomes:
  - CO1
  - CO2
  - CO4
tags:
  - devops-cycle/code
  - linux-kernel
  - bash-python
  - git-internals
  - 12-factor-app
  - opentofu-hcl
  - cloudformation-yaml
status: "completed"
last_updated: 2026-12-01
---

# Stage 02 — Code: Linux Kernel, Git, Scripting, 12-Factor Apps & IaC Coding

> [!IMPORTANT] Where You Are in the DevOps Cycle: **CODE**
> In modern DevOps, **"Code"** spans three worlds:
> 1. **The OS & Execution Substrate**: Understanding the **Linux kernel**, memory paging, signals, `systemd`, `/proc` telemetry, and **Bash / Python Boto3** automation scripts.
> 2. **Application Code Architecture & SCM**: Writing **12-Factor stateless services** tracked inside **Git's immutable DAG** and triggered cleanly via cryptographic webhooks.
> 3. **Infrastructure as Code (IaC)**: Codifying entire multi-account AWS topologies declaratively using **OpenTofu HCL** and **AWS CloudFormation YAML** without copy-pasting code across Staging and Production.

---

## Part 1: Linux Kernel & Systems Engineering Primitives

### 1.1 User Space (Ring 3) vs. Kernel Space (Ring 0) & Syscalls

Linux separates CPU privileges into two strictly enforced hardware rings:
- **Kernel Space (Ring 0)**: Privileged mode where the Linux kernel directly manipulates RAM page tables, NVMe controllers, and Nitro NIC drivers.
- **User Space (Ring 3)**: Unprivileged sandbox where Python, Node.js, Bash, Nginx, and containers execute. User programs cannot touch disks or network wires directly; every I/O action executes a **System Call (`syscall`)** (`open()`, `read()`, `socket()`, `fork()`, `clone()`), trapping briefly into Kernel Space.

```mermaid
flowchart TB
    subgraph User["User Space (Ring 3)"]
        App["App / Script / Daemon"] --> LibC["glibc Wrappers (open, socket, fork)"]
    end
    LibC -->|"Hardware Trap / syscall"| Kernel
    subgraph Kernel["Kernel Space (Ring 0)"]
        VFS["Virtual File System (VFS)"] & Sched["CFS CPU Scheduler"] & Net["TCP/IP & Netfilter"]
    end
```

### 1.2 Memory Architecture: VSZ vs. RSS, Page Cache & `MemAvailable`

Never panic when `top` or `free` shows little "free" memory on a Linux server:
- **VSZ (Virtual Set Size)**: Total virtual memory address range mapped by the process. Calling `malloc(2 GB)` inflates VSZ immediately while using **zero physical RAM** until pages are actually written (lazy demand paging).
- **RSS (Resident Set Size)**: Physical RAM frames actually occupied by that process right now.
- **Page Cache**: Linux intelligently repurposes *idle* RAM as a disk read/write buffer (`buffers/cache`). Whenever an application needs memory, the kernel instantly evicts clean Page Cache pages in microseconds.
- **`MemFree` vs. `MemAvailable` (`/proc/meminfo`)**: `MemFree` ignores reclaimable cache and sits near 0% on busy servers. **`MemAvailable`** estimates true free headroom before hitting swap or OOM—always monitor and alert on **`MemAvailable`**, never `MemFree`!

### 1.3 Process Lifecycle: `fork()`, `execve()`, `PID 1`, Zombies & Orphans

Every Linux process descends in a strict tree rooted at **`PID 1`** (`systemd` on VMs; your entrypoint inside a container):

```mermaid
stateDiagram-v2
    [*] --> Forked: Parent calls fork() (Copy-on-Write page tables)
    Forked --> Running: Child calls execve() (Loads target binary)
    Running --> WaitingIO: Blocked on disk/network (State D: Uninterruptible Sleep)
    WaitingIO --> Running: Hardware IRQ completes
    Running --> Terminated: Calls exit(code)
    Terminated --> Zombie: State Z (<defunct>): Exit status held until parent calls waitpid()
    Zombie --> [*]: Reaped by parent
    Running --> Orphan: Parent exits first
    Orphan --> Adopted: Adopted by PID 1 (systemd), which reaps cleanly
```

- **Zombie Process (`<defunct>` / `State Z`)**: A dead child process whose exit status hasn't been collected by its parent via `waitpid()`. Zombies use **0 RAM and 0 CPU**, *but* occupy precious PID table entries (`/proc/sys/kernel/pid_max`). You **cannot kill a zombie with `kill -9`** because it is already dead—you must fix or restart its parent!
- **The Container `PID 1` Signal Trap**: In standard Linux, processes lacking custom `SIGTERM` handlers die automatically by kernel default. **However, for `PID 1`, the kernel strips all default signal handlers!** If your script runs directly as `PID 1` in Docker without explicitly handling `SIGTERM`, `docker stop` hangs silently for 10–30s before sending brutal `SIGKILL`. *(Solution: enable `initProcessEnabled: true` in ECS or wrap commands with `tini` / `dumb-init`!).*

### 1.4 POSIX Signals & Exit Code Arithmetic

$$\text{Shell Exit Code} = 128 + \text{Signal Number}$$

| Signal | Num | Catchable? | Operational Behavior & DevOps Meaning |
|---|---|---|---|
| **`SIGHUP`** | 1 | Yes | Hangup. Nginx & Prometheus catch it to **reload configs gracefully with zero dropped sockets**. |
| **`SIGINT`** | 2 | Yes | Keyboard interrupt (`Ctrl + C`). Produces Exit Code **`130`** ($128+2$). |
| **`SIGKILL`** | 9 | **NO** | Unblockable kernel termination (`kill -9` or **Linux OOM Killer**). Zero cleanup time; produces **Exit Code `137`** ($128+9$). |
| **`SIGTERM`** | 15 | Yes | Graceful shutdown sent by Docker/ECS/Kubernetes/`systemd`. Drain DB pools & close listeners; produces **Exit Code `143`** ($128+15$). |

### 1.5 Permissions, Special Mode Bits & File Descriptors (`fd`)

```text
- r w x   r - x   r - -     1  appuser  appgroup  4096  script.sh
  \___/   \___/   \___/
  User(7) Group(5) Other(4)   [r=4, w=2, x=1]
```
- **Special 4th Octal Bits**:
  - **SetUID (`4000`, `rws`)**: Process inherits the *owner's* UID during execution (e.g., `/usr/bin/passwd`). Extreme privilege-escalation risk if misapplied!
  - **SetGID (`2000`, `rws` on group)**: New files created inside this directory inherit the directory's group ownership automatically.
  - **Sticky Bit (`1000`, `rwxrwxrwt`)**: Applied to `/tmp`—anyone can write files, but **only the file owner or root can delete/rename them**.
- **File Descriptors**: `0` = `stdin`, `1` = `stdout`, `2` = `stderr` under `/proc/<PID>/fd/`.
  - Default `ulimit -n` (`1024`) causes `"Too many open files"` crashes on busy proxies/DBs; raise `LimitNOFILE=65536` in `systemd`.
  - **Deleted Open File Ghost Bug**: If `df -h` says 100% disk full while `du -sh` says 20%, a running daemon still holds an open FD to a deleted log file (`sudo lsof +L1` reveals it instantly!).

### 1.6 Pseudo-Filesystems (`/proc`, `/sys`) & High-Precision Diagnostics
- `/proc/meminfo`, `/proc/stat`, `/proc/net/dev`, `/proc/diskstats` consume **0 disk bytes** and expose live kernel memory structs. Monitoring agents compute CPU% between two ticks: $\text{CPU \%} = 100 \times \left(1 - \frac{\Delta \text{idle}}{\Delta \text{total}}\right)$.
- **`top` Load Average (`4.50, 2.10, 1.05` — 1m, 5m, 15m)**: Counts **CPU-runnable threads PLUS threads stuck in Uninterruptible Disk/NFS Sleep (`State D`)**! On a 4-core VM, Load = `12.0` with **high `%wa` (iowait)** indicates storage/EBS IOPS saturation, NOT a CPU code bug!
- **`ss -tulpn` vs `netstat`**: `netstat` locks and parses `/proc/net/*` text files slowly; `ss` reads kernel sockets directly via binary **Netlink** sockets (`-t` TCP, `-u` UDP, `-l` listening, `-p` PID, `-n` numeric).
- **`journalctl` & `strace`**: `journalctl -u core-api --since "30m ago" -p err` queries binary systemd logs; `strace -p <PID>` prints real-time syscalls made by a hanging process.

---

## Part 2: Git Internals, Branching Models & Cryptographic Webhooks

### 2.1 Git as an Immutable Content-Addressable DAG
Inside `.git/objects/`, Git stores a **Directed Acyclic Graph (DAG)** of immutable objects addressed by SHA hashes—not diffs:
1. **Blob**: Raw compressed file bytes (zero filename/timestamp metadata—identical files store once!).
2. **Tree**: Directory snapshot mapping filenames + modes (`100644`) to Blob/sub-Tree SHAs.
3. **Commit**: Points to one root Tree SHA, parent Commit SHA(s), author, timestamp, and message.
4. **Branch (`refs/heads/main`)**: Literally a **41-byte file** containing the 40-char Commit SHA! Branching is $O(1)$ instant.

- **Trunk-Based Development vs. GitFlow**: GitFlow uses long-lived `develop` / `release/*` branches causing painful merge conflicts ("merge hell"). Modern DevOps enforces **Trunk-Based Development**: short-lived branches ($< 24\text{h}$) merged daily into `main`, hiding incomplete features behind **Feature Flags**.
- **Webhooks & HMAC SHA-256**: Instead of SCM polling loops every 60s, Git hosts push an instant JSON `POST` signed with `Signature = HMAC_SHA256(WebhookSecret, RawBody)` in `X-Hub-Signature-256`. CI verifies using constant-time comparison (`hmac.compare_digest()`) to block spoofed builds and timing attacks.

---

## Part 3: Cloud-Native Code Architecture — The Twelve-Factor App

Every microservice written in Stage 02 must obey the **12-Factor App Methodology** so it scales horizontally and restarts painlessly in Stage 06 (`ECS Fargate` / `Lambda`):

| Factor | Name | Core Engineering Rule | Production Cloud Realization | Anti-Pattern to Avoid |
|---|---|---|---|---|
| **I** | **Codebase** | One tracked Git repo per deployable service | Multiple deploys (staging/prod) from one codebase | Coupling multiple independent apps into messy cross-branch codebases |
| **II** | **Dependencies** | Explicitly declare & isolate dependencies | Deterministic lockfiles (`requirements.txt`, `pnpm-lock.yaml`) in Docker images | Assuming OS-global packages exist on host |
| **III** | **Config** | Store config strictly in the environment | Inject endpoints/secrets via env vars / Secrets Manager / SSM | Hardcoding credentials or committing `.env` to Git |
| **IV** | **Backing Services** | Treat DBs, caches, queues as attached URLs | Swap local Postgres/Redis for Aurora/ElastiCache purely via `DATABASE_URL` | Hardcoding `localhost` or embedding SQLite in container |
| **V** | **Build, Release, Run** | Strictly separate build, release, and run | Immutable Docker image (`Build`) + Config (`Release`) + Task (`Run`) | SSH-ing into prod servers to hot-patch live `.py` files |
| **VI** | **Processes** | Execute strictly as **stateless, share-nothing** processes | Store sessions in Redis/DynamoDB, uploads in S3—zero local disk assumptions | Storing user auth sessions in local Python/Node RAM |
| **VII** | **Port Binding** | Export services cleanly via bound port | App embeds its own HTTP server (Gunicorn/uvicorn on `PORT=8000`) | Deploying `.war` files inside heavy external Tomcat containers |
| **VIII** | **Concurrency** | Scale out via horizontal process replication | Scale ECS Task replicas behind ALB rather than huge vertical threads | Relying solely on giant multi-threaded monolithic JVMs |
| **IX** | **Disposability** | Fast boot ($< 2\text{s}$) & graceful `SIGTERM` drain | Trap `SIGTERM`, stop accepting connections, finish active DB writes | 4-minute boot scripts or abrupt mid-transaction crashes |
| **X** | **Dev/Prod Parity** | Keep dev, staging & prod backing tools aligned | Run containerized Postgres locally instead of SQLite when prod uses Aurora | SQLite locally $\to$ PostgreSQL dialect crashes in prod |
| **XI** | **Logs** | Treat logs as continuous event streams | Emit structured JSON unbuffered to `stdout`/`stderr` for `awslogs`/FluentBit | App-managed log rotation files filling container rootfs |
| **XII** | **Admin Processes** | Run migrations/admin tasks as isolated one-off jobs | Execute `alembic upgrade head` / Django `migrate` as ephemeral CI/ECS Task | SSH-ing to run manual production `ALTER TABLE` SQL |

---

## Part 4: Declarative Infrastructure as Code Coding (OpenTofu & CloudFormation)

### 4.1 Why Declarative IaC Beats Imperative Scripts & Why OpenTofu Exists

```mermaid
flowchart LR
    Aug23["Aug 2023: HashiCorp shifts Terraform<br>MPL 2.0 -> BSL 1.1 Non-Compete"] --> Sep23["Sept 2023: Linux Foundation<br>forks OpenTofu (Pure MPL 2.0)"]
    Sep23 --> Features["OpenTofu Exclusive Capabilities:<br>• Client-Side AES-GCM + KMS State Encryption<br>• Early variable eval in backend blocks<br>• Drop-in CLI parity (tofu init/plan/apply)"]
```

- **Declarative ("WHAT") vs. Imperative ("HOW")**: Bash scripts fail halfway through and create duplicate subnets on re-runs. Declarative engines (**OpenTofu**, **CloudFormation**) build an internal **Directed Acyclic Graph (DAG)** across decoupled gRPC provider binaries (`terraform-provider-aws`), query live cloud state, and apply only the idempotent delta ($\Delta$).
- **Client-Side State Encryption (OpenTofu Exclusive)**: Traditional Terraform saves secrets/passwords inside `terraform.tfstate` in plaintext JSON (protected only at rest on S3). OpenTofu natively encrypts state payloads with AES-GCM + AWS KMS *before* uploading bytes to S3!
- **Emerging Frameworks**: **AWS CDK** (TypeScript/Python synthesizing CloudFormation via `cdk synth`), **Pulumi** (TypeScript/Python direct to multi-cloud APIs), and **Crossplane** (Kubernetes CRDs managing AWS resources).

### 4.2 OpenTofu HCL Language Mastery (`for_each` vs `count`, Aliases, `moved {}`, Multi-Env)

#### 1. Why `count` Destroys Live Subnets & `for_each` Saves You
- Using `count = length(var.subnets)` keys resources by numerical index (`aws_subnet.pub[0]`, `[1]`, `[2]`). Removing the first item (`ap-south-1a`) shifts `[1]` into `[0]` and `[2]` into `[1]`—forcing OpenTofu to **destroy and rebuild unaffected production subnets in the wrong AZs!**
- **`for_each` over a Map/Set** keys resources stably by string (`aws_subnet.pub["az1"]`). Removing `"az1"` touches *only* `"az1"`! *(Reserve `count` strictly for binary toggles like `count = var.create_nat ? 1 : 0`).*

#### 2. Multi-Account Provider Aliases (`assume_role`) & Explicit Dependencies
```hcl
# Explicit provider configuration targeting Production AWS Account 333333333333
provider "aws" {
  region = "ap-south-1"
  assume_role {
    role_arn     = "arn:aws:iam::333333333333:role/OpenTofuProdDeployer"
    session_name = "tofu-prod"
  }
}

# Alias targeting us-east-1 (mandatory for CloudFront ACM certificates!)
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::333333333333:role/OpenTofuProdDeployer"
  }
}
```
- **Implicit vs. Explicit Dependencies**: Referencing `vpc_id = aws_vpc.this.id` creates automatic DAG ordering. Use `depends_on = [aws_iam_role_policy_attachment.exec]` *only* when hidden side-effects aren't expressed in attribute references.
- **Declarative Refactoring (`moved {}`)**: Renaming a resource or moving it inside a module normally destroys and recreates it! Declare `moved { from = aws_vpc.main; to = module.vpc.aws_vpc.this }` so OpenTofu rewrites state keys cleanly with **`0 to destroy`** (superseding manual `tofu state mv`).
- **Environment Separation Without Copy-Paste**:
  - Avoid **Workspaces** for Staging vs Prod (shares state bucket & credentials, high risk of cross-env mistakes).
  - Use **Directory-Based Root Environments (`environments/staging/` & `environments/prod/`)** invoking shared `modules/` (each directory owns isolated S3 backends, `.tfvars`, and account `assume_role` blocks), or **Terragrunt** wrappers when managing 20+ accounts.

### 4.3 AWS CloudFormation YAML Anatomy & Intrinsic Functions

CloudFormation templates contain 8 sections (`AWSTemplateFormatVersion`, `Description`, `Metadata`, `Parameters`, `Mappings`, `Conditions`, `Transform`, `Resources` [Mandatory], `Outputs`) and runtime **Intrinsic Functions**:
- `!Ref LogicalId`: Returns resource ID or parameter value.
- `!GetAtt [LogicalId, Attribute]`: Extracts nested attributes (`!GetAtt WebInstance.PublicIp`).
- `!Sub "${AWS::StackName}-vpc-${AWS::Region}"`: Interpolates variables + Pseudo-Parameters cleanly.
- `!FindInMap [RegionMap, !Ref "AWS::Region", AMI]`: Static map lookup (Region $\to$ AMI).
- `!Select [0, !GetAZs ""]` & `!Join [".", ["api", "arth", "in"]]`.

| Feature | OpenTofu / Terraform | AWS CloudFormation |
|---|---|---|
| **Language** | Concise HCL (comments, `for_each`, `dynamic`, type validation) | YAML / JSON |
| **Cloud Scope** | Multi-cloud + SaaS (AWS, GitHub, PostgreSQL, Datadog) | Strictly AWS |
| **State Storage** | Explicit `terraform.tfstate` (S3 + DynamoDB lock / OpenTofu KMS encrypted) | Implicit server-side inside AWS |
| **Modularity** | Client-side reusable `modules/` | S3-hosted Nested Stacks / StackSets |

---

## Part 5: 5 Progressive Hands-On Coding Ladders

### Ladder A: Bash Scripting (`Level 1` $\to$ `Level 3`)
- **Level 1 (Broken/Dangerous)**: `cd $BACKUP_DIR; rm -rf *` — if `$BACKUP_DIR` is undefined, wipes `/`!
- **Level 2 (Strict Mode)**: Always open scripts with `#!/usr/bin/env bash` and **`set -euo pipefail`** (`-e` fail fast, `-u` error on unset vars, `-o pipefail` catch errors upstream of `|`) + defaults `${1:-staging}`.
- **Level 3 (Production AWS EBS/EIP Sweeper with `getopts`, `mktemp` & `trap`)**:
```bash
#!/usr/bin/env bash
set -euo pipefail
TMP_FILE=$(mktemp)
trap 'rm -f "$TMP_FILE"' EXIT
trap 'echo "[ERROR] Line $LINENO failed (Exit $?)" >&2' ERR

REGION="ap-south-1"; DRY_RUN=true
while getopts "r:xh" opt; do
  case "$opt" in
    r) REGION="$OPTARG" ;;
    x) DRY_RUN=false ;;
    *) echo "Usage: $0 [-r region] [-x execute]" >&2; exit 1 ;;
  esac
done

aws ec2 describe-volumes --region "$REGION" --filters "Name=status,Values=available" \
  --query "Volumes[*].[VolumeId,Size]" --output text > "$TMP_FILE"
while read -r vid sz; do
  [[ -z "$vid" ]] && continue
  echo "Orphan Volume: $vid (${sz} GiB)"
  [[ "$DRY_RUN" == "false" ]] && aws ec2 delete-volume --region "$REGION" --volume-id "$vid"
done < "$TMP_FILE"
```

### Ladder B: Production Python Boto3 Automation (`zombie_sweeper.py`)
```python
#!/usr/bin/env python3
"""Paginated cross-region AWS FinOps sweeper for unattached EBS & Elastic IPs."""
import argparse, logging, boto3
from botocore.exceptions import ClientError

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger("finops-sweeper")

def sweep_region(region: str, execute: bool) -> None:
    ec2 = boto3.client("ec2", region_name=region)
    try:
        for page in ec2.get_paginator("describe_volumes").paginate(Filters=[{"Name": "status", "Values": ["available"]}]):
            for vol in page.get("Volumes", []):
                logger.warning("[%s] Zombie EBS: %s (%d GiB)", region, vol["VolumeId"], vol["Size"])
                if execute:
                    ec2.delete_volume(VolumeId=vol["VolumeId"])
        for eip in ec2.describe_addresses().get("Addresses", []):
            if "AssociationId" not in eip:
                logger.warning("[%s] Unused EIP: %s (%s)", region, eip["PublicIp"], eip["AllocationId"])
                if execute:
                    ec2.release_address(AllocationId=eip["AllocationId"])
    except ClientError as exc:
        logger.error("[%s] AWS API error: %s", region, exc)

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("--execute", action="store_true")
    args = p.parse_args()
    for r in [x["RegionName"] for x in boto3.client("ec2", region_name="us-east-1").describe_regions()["Regions"]]:
        sweep_region(r, args.execute)
```

### Ladder C: Hardened `systemd` Service Unit (`/etc/systemd/system/core-api.service`)
```ini
[Unit]
Description=Production Python API Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appgroup
WorkingDirectory=/opt/core-api
EnvironmentFile=/etc/core-api/prod.env
ExecStart=/opt/core-api/venv/bin/gunicorn -w 4 -b 127.0.0.1:8000 app:app
ExecReload=/bin/kill -s HUP $MAINPID
Restart=always
RestartSec=5s
TimeoutStopSec=30s
LimitNOFILE=65536
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/log/core-api

[Install]
WantedBy=multi-user.target
```

### Ladder D: Progressive CloudFormation YAML (`code/lab03-cloudformation/vpc-ec2-web-stack.yaml`)
- **Level 1**: Minimal single `AWS::S3::Bucket`.
- **Level 2**: Add `Parameters` (`InstanceType` constrained to `t2.micro`/`t3.micro`) + `AWS::SSM::Parameter::Value` auto-resolving Amazon Linux 2023 AMI + `!Ref` + `!Sub`.
- **Level 3 (Runnable Lab 03 Stack in `code/lab03-cloudformation/vpc-ec2-web-stack.yaml`)**: Declares `LabVPC` $\to$ `LabInternetGateway` + `LabVPCGatewayAttachment` $\to$ `LabSubnet` (`!Select [0, !GetAZs '']`) $\to$ `LabRouteTable` + `LabDefaultRoute` (`DependsOn: LabVPCGatewayAttachment`) $\to$ `LabSecurityGroup` $\to$ `WebServerInstance` (`Fn::Base64: !Sub` Apache httpd UserData) $\to$ Cross-stack `Outputs`.

### Ladder E: Progressive OpenTofu HCL + Multi-Account Reusable VPC Exercise (`code/lab05-terraform/`)
- **Level 1**: Static single-resource `aws_instance` with hardcoded AMI and VPC.
- **Level 2 (Runnable Lab 05 Stack in `code/lab05-terraform/`)**: Combines `random_string` globally unique S3 bucket naming, `aws_s3_bucket_versioning`, `aws_s3_bucket_server_side_encryption_configuration`, `aws_s3_bucket_public_access_block`, `data "aws_ami"` dynamic AMI query, `variables.tf` typed variables, and `outputs.tf`!
- **Level 3 (Practical Exercise — Multi-Account Reusable `modules/vpc` Deployed to Separate Staging & Prod Accounts)**:
```hcl
# modules/vpc/variables.tf
variable "environment" {
  type = string
  validation {
    condition     = contains(["staging", "prod"], var.environment)
    error_message = "Must be staging or prod."
  }
}
variable "vpc_cidr" { type = string }
variable "public_subnets" { type = map(object({ cidr = string, az = string })) }
variable "ingress_ports" {
  type    = list(number)
  default = [80, 443]
}

# modules/vpc/main.tf
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  tags                 = { Name = "${var.environment}-vpc" }
}
resource "aws_subnet" "public" {
  for_each                = var.public_subnets # Stable keys survive middle deletions!
  vpc_id                  = aws_vpc.this.id
  cidr_block              = each.value.cidr
  availability_zone       = each.value.az
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.environment}-pub-${each.key}" }
}
resource "aws_security_group" "web" {
  vpc_id = aws_vpc.this.id
  dynamic "ingress" {
    for_each = toset(var.ingress_ports)
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}

# environments/prod/main.tf (Staging uses Account 222222222222 + separate S3 backend!)
provider "aws" {
  region = "ap-south-1"
  assume_role { role_arn = "arn:aws:iam::333333333333:role/OpenTofuProdRole" }
}
module "prod_vpc" {
  source      = "../../modules/vpc"
  environment = "prod"
  vpc_cidr    = "10.20.0.0/16"
  public_subnets = {
    "az1" = { cidr = "10.20.1.0/24", az = "ap-south-1a" }
    "az2" = { cidr = "10.20.2.0/24", az = "ap-south-1b" }
  }
}
```

---

## Part 6: Stage 02 High-Yield Interview & Exam Q&A

1. **Q: Why does `df -h` report 100% disk full even when `du -sh /*` shows plenty of free space?**
   - *Answer*: A running process holds an open file descriptor (`/proc/<PID>/fd/`) to an unlinked/deleted file. Kernel storage blocks remain locked until the process closes that FD (`sudo lsof +L1` identifies the culprit PID).
2. **Q: Why did OpenTofu fork from Terraform, and what unique features does OpenTofu add?**
   - *Answer*: Forked under the Linux Foundation (MPL 2.0) after HashiCorp's August 2023 switch to BSL 1.1 restricted commercial platform providers. OpenTofu adds native **client-side state encryption** (AES-GCM + KMS) and early variable evaluation while maintaining drop-in HCL/CLI compatibility.
3. **Q: Explain why `for_each` is mandatory over `count` for VPC subnets or security group rules.**
   - *Answer*: `count` creates index-addressed resources (`[0]`, `[1]`). Removing index `[0]` shifts `[1]` $\to$ `[0]`, forcing OpenTofu to destroy/recreate healthy live subnets! `for_each` indexes stably by map keys (`["az1"]`), isolating mutations strictly to the removed key.
4. **Q: How do `moved {}` blocks avoid outages during HCL module refactoring?**
   - *Answer*: Moving a resource into a module changes its state path (`aws_vpc.main` $\to$ `module.vpc.aws_vpc.this`), which would otherwise delete live production infrastructure. A declarative `moved {}` block remaps the state pointer cleanly in PR review with `0 to destroy`.
5. **Q: How do you deploy identical OpenTofu infrastructure to separate Staging and Production AWS accounts cleanly?**
   - *Answer*: Build reusable parameterized `modules/`, call them from separate `environments/staging/` and `environments/prod/` root directories with distinct S3 backends, and configure `provider "aws" { assume_role { role_arn = ... } }` (plus aliases for cross-region/Shared Services).
6. **Q: What are the three most critical 12-Factor rules for containers on ECS Fargate?**
   - *Answer*: **Factor III (Config)**—inject secrets/URLs via runtime environment/Secrets Manager, never Git; **Factor VI (Processes)**—zero local session or file state; **Factor IX (Disposability)**—handle `SIGTERM` cleanly within ECS drain timeout so deploys cause zero 502 errors.
