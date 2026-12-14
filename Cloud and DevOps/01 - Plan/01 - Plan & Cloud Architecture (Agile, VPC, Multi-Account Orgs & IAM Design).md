---
title: "Stage 01 — Plan: Agile Planning, AWS Architecture, VPC, Multi-Account Orgs & IAM Design"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "01 - Plan"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
next_phase: "[[02 - Code (Linux Kernel, Git, Scripting, 12-Factor & IaC Coding)]]"
previous_phase: "[[08 - Monitor (Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps)]]"
course_outcomes:
  - CO1
  - CO2
  - CO3
  - CO5
labs_included:
  - "Lab 01: AWS EC2, VPC, Security Groups & Web Server"
  - "Lab 02: AWS IAM, MFA, Custom Policies & RBAC"
tags:
  - devops-cycle/plan
  - agile-safe-less
  - aws-vpc
  - aws-iam
  - aws-organizations
  - cloud-architecture
status: "completed"
last_updated: 2026-12-01
---

# Stage 01 — Plan: Agile Strategy, Cloud Architecture, VPC & Multi-Account IAM Design

> [!IMPORTANT] Where You Are in the DevOps Cycle: **PLAN**
> Before a single line of application code or Terraform is written, high-performing engineering organizations **plan** on two synchronized tracks:
> 1. **Organizational & Product Planning**: How 50–125+ engineers coordinate across distributed teams without drowning in merge conflicts or unprioritized technical debt (**SAFe, LeSS, WSJF, A/B Strategy**).
> 2. **Cloud & Security Blueprinting**: Designing the target **Multi-Account AWS Landing Zone**, **Software-Defined VPC network boundaries**, **Zero-Trust IAM permission hierarchies**, and **Well-Architected resilience** so that traffic flows securely from day one.
>
> Everything in this handbook is self-contained—from bare-metal hypervisor physics and CIDR binary math up to full hands-on **Lab 01** and **Lab 02** walkthroughs.

---

## Part 1: Agile Product Strategy & Enterprise Scale Planning

### 1.1 Why Single-Team Scrum Breaks at Enterprise Scale

Standard Scrum works brilliantly for one cross-functional squad of 5–9 developers operating out of a single product backlog. When an organization scales to 100 engineers building interdependent systems (e.g., mobile checkout, fraud engines, payment gateways, ledger services), coordination collapses due to the **combinatorial explosion of communication channels**:

$$\text{Communication Channels} = \frac{N(N - 1)}{2}$$

- For $7$ engineers: $\frac{7 \times 6}{2} = \mathbf{21\text{ communication paths}}$.
- For $100$ engineers without formal scaling alignment: $\frac{100 \times 99}{2} = \mathbf{4{,}950\text{ potential communication paths}}$—producing dependency deadlocks, conflicting API schemas, and stalled release trains.

```mermaid
flowchart TD
    subgraph EnterpriseChallenge["Unstructured Scale Gridlock"]
        T1["Mobile UI Team"] <-->|"API Desync"| T2["Gateway Team"]
        T2 <-->|"Blocked Releases"| T3["Payments Engine Team"]
        T3 <-->|"Schema Locks"| T4["Fraud / Risk Team"]
    end
    EnterpriseChallenge -->|"Solved By"| Frameworks["Scaling Frameworks: SAFe (Top-Down) or LeSS (Bottom-Up)<br>+ Two-Pizza Autonomy & Trunk CI/CD"]
```

### 1.2 Scaling Agile Compared: SAFe vs. LeSS

```mermaid
flowchart TD
    subgraph SAFe_Arch["SAFe: Scaled Agile Framework (Top-Down Enterprise Governance)"]
        Portfolio["1. Portfolio Level: Strategic Themes & Epics"]
        Solution["2. Large Solution Level: Solution Train"]
        ART["3. Program Level: Agile Release Train (50–125 People)"]
        TeamLevel["4. Team Level: Scrum / Kanban Squads"]
        Portfolio --> Solution --> ART --> TeamLevel
    end

    subgraph LeSS_Arch["LeSS: Large-Scale Scrum (Bottom-Up Simplicity)"]
        SingleBacklog[("1 Single Product Backlog")]
        SinglePO["1 Product Owner"]
        SP1["Sprint Planning 1 (Shared Alignment)"]
        Teams["Up to 8 Cross-Functional Feature Teams"]
        SingleBacklog --> SinglePO --> SP1 --> Teams
    end
```

#### Deep Dive: Scaled Agile Framework (SAFe)
Designed for large regulated enterprises (banking, fintech, telecoms) needing strict compliance governance across four configurations (*Essential*, *Large Solution*, *Portfolio*, *Full SAFe*):
- **Agile Release Train (ART)**: A long-lived "team of teams" (50–125 people) delivering synchronized value on an **8–12 week cadence**.
- **Program Increment (PI) Planning**: The heartbeat of SAFe—a structured 2-day event uniting every engineer, architect, and stakeholder:
  - *Day 1*: Business vision review, architecture runway alignment, team breakouts estimating capacity/story points, draft plan presentation.
  - *Day 2*: Management alignment, dependency mapping across teams on a shared **Program Board**, risk categorization via **ROAMing** (*Resolved, Owned, Accepted, Mitigated*), and a final **Confidence Vote (Fist of Five)**.
- **WSJF (Weighted Shortest Job First)** — Prioritizing strictly by economics rather than politics:
  $$\text{WSJF} = \frac{\text{Cost of Delay (CoD)}}{\text{Job Duration / Size}}$$
  $$\text{Cost of Delay} = \text{User-Business Value} + \text{Time Criticality} + \text{Risk Reduction / Opportunity Enablement}$$
  *High CoD + small job duration wins priority immediately.*

#### Deep Dive: Large-Scale Scrum (LeSS)
Created by Craig Larman & Bas Vodde on the principle *"More with LeSS"*—remove organizational hierarchy layers instead of adding Release Train Engineers (RTEs) and middle backlogs:
- **One Single Product Backlog** & **One Product Owner** serving up to 8 feature teams.
- **Feature Teams over Component Teams**: Siloed "Frontend Team", "Database Team", and "QA Team" create exponential handoff queues. LeSS mandates end-to-end **Feature Teams** owning customer slices from UI down to database migrations.

| Dimension | SAFe (Scaled Agile Framework) | LeSS (Large-Scale Scrum) |
|---|---|---|
| **Core Philosophy** | Prescriptive, top-down enterprise governance | Minimalist, bottom-up expansion of pure Scrum |
| **Backlog Structure** | Multi-tier (Portfolio, Solution, Program, Team) | One unified Product Backlog |
| **Key Cadence** | 8–12 week Program Increments (PI Planning) | Collective Sprint Planning 1 + Team Sprint Planning 2 |
| **Role Overhead** | Adds RTEs, Solution Architects, Epic Owners | Zero new management layers |

### 1.3 Product Strategy, Distributed Teams & Technical Debt

- **A/B Experimentation**: Split production users into randomized cohorts (**Control A** baseline vs **Variant B** feature/UI change) and promote changes to $100\%$ only when conversion/latency lift proves statistically significant ($p\text{-value} < 0.05$).
- **Martin Fowler's Technical Debt Quadrant** (Coined by Ward Cunningham: extra future rework incurred by shipping quick shortcuts today):
  - *Reckless & Deliberate*: *"We have no time for design or tests—just push it!"* (Fatal).
  - *Prudent & Deliberate*: *"Ship today to hit regulatory deadline, allocate Sprint 2 to refactor cleanly."* (Controlled engineering trade-off).
  - *Prudent & Inadvertent*: *"Now that we built v1, we realize the cleaner domain abstraction."*
  - *Reckless & Inadvertent*: *"What is database indexing or dependency isolation?"*
  - **Execution Rule**: Protect **$15\%–20\%$ of every sprint** explicitly for debt retirement, dependency updates, and observability improvements!

---

## Part 2: Cloud Hardware, Virtualization & AWS Global Architecture

### 2.1 Mental Model: From Physical Datacenters to Cloud Abstractions

Cloud computing is not "someone else's server sitting in a closet"—it is **software-defined infrastructure controlled via distributed APIs**:

```mermaid
flowchart TD
    subgraph Physical["Physical Datacenter Hardware"]
        P_Rack["Blade Server Chassis"]
        P_Switch["100GbE Spine-Leaf Switches & VLANs"]
        P_SAN["Distributed NVMe Storage Arrays"]
        P_FW["Perimeter Hardware Firewalls"]
    end

    subgraph Cloud["AWS Software-Defined Control Plane"]
        S_EC2["Amazon EC2 / ECS Fargate (Compute)"]
        S_VPC["Amazon VPC (Geneve/VXLAN Overlay SDN)"]
        S_EBS["Amazon EBS / S3 (Network Block & Object Storage)"]
        S_SG["Security Groups / NACLs (Nitro Kernel Firewalls)"]
    end

    P_Rack -.->|"Nitro Type 1 Hypervisor"| S_EC2
    P_Switch -.->|"Packet Encapsulation"| S_VPC
    P_SAN -.->|"Storage Network Fabric"| S_EBS
    P_FW -.->|"Stateful conntrack Engine"| S_SG
```

### 2.2 Global Infrastructure & AWS vs. Microsoft Azure

1. **Regions** (e.g., `ap-south-1` Mumbai, `us-east-1` Virginia): Completely isolated geographic zones ensuring regulatory data residency and fault containment ($< 2\text{ ms}$ internal latency).
2. **Availability Zones (AZs)**: At least **3 physically isolated datacenter clusters per Region** ($< 1\text{ ms}$ dark-fiber links), each on distinct floodplains, utility power grids, and cooling plants. Multi-AZ survives a datacenter fire; Multi-Region survives regional disasters.
3. **Edge Locations / PoPs**: Global caching endpoints (CloudFront) terminating user TLS handshakes milliseconds from users before hopping onto dedicated cloud fiber.

| Infrastructure Domain | AWS Service | Azure Equivalent | Deep Architectural Distinction |
|---|---|---|---|
| **Virtual Network** | **VPC** | **VNet** | AWS subnets lock strictly to **1 Availability Zone**; Azure subnets span all AZs in a Region. |
| **Virtual Compute** | **EC2** | **Azure VMs** | AWS **Nitro** hardware hypervisor vs Azure **Hyper-V**. |
| **Serverless Containers** | **ECS Fargate** | **Container Apps** | Managed task orchestration without patching OS worker hosts. |
| **Managed Kubernetes** | **Amazon EKS** | **AKS** | Managed upstream Kubernetes control plane (`etcd` + API server). |
| **Object Storage** | **Amazon S3** | **Blob Storage** | Flat key-value fabric achieving $11\text{ 9s}$ durability ($99.999999999\%$). |
| **Block Storage** | **Amazon EBS** | **Managed Disks** | Network-attached persistent NVMe volumes attached to a single compute instance. |
| **Identity Plane** | **AWS IAM** | **Microsoft Entra ID** | JSON Identity/Resource policies & Org SCPs vs OAuth2/RBAC assignments. |

### 2.3 Hypervisors (Type 1 vs Type 2) & The AWS Nitro Revolution

```mermaid
flowchart TD
    subgraph LegacyXen["Legacy Xen Virtualization (Pre-2017)"]
        Guest1["Customer VM"] --> Xen["Xen Hypervisor"]
        Dom0["Dom0 Management OS (Ate 15-30% host CPU/RAM!)"] --> Xen --> Host1["Bare Metal"]
    end

    subgraph NitroArch["Modern AWS Nitro Hardware Offloading"]
        CustVM["Customer EC2 Instance<br>(Receives 100% of Host CPU & RAM!)"] --> MicroHyp["Thin Nitro Hypervisor"]
        MicroHyp --> BareMetal["Physical Motherboard"]
        MicroHyp -.->|"Offloads I/O via PCIe Bus"| ASIC["Dedicated Nitro ASICs:<br>• Nitro VPC Card (SDN)<br>• Nitro EBS Card (NVMe)<br>• Nitro Security Chip"]
    end
```

- **Type 2 (Hosted)** (VirtualBox): Runs inside a Host OS (high I/O trap latency).
- **Type 1 (Bare-Metal)** (KVM/Nitro/ESXi): Runs directly in hardware CPU virtualization rings (`Intel VT-x`/`AMD-V` Ring -1).
- **Why Nitro Matters**: Traditional Xen wasted $15\% - 30\%$ of host CPU/RAM inside `Dom0` managing virtual networking and storage. AWS moved VPC encapsulation, NVMe EBS encryption, and hardware root-of-trust onto custom **PCIe ASIC silicon cards**, giving customers nearly $100\%$ raw metal performance (`*.metal` instances run raw kernels straight on the motherboard!).

### 2.4 Storage Primitives & Compute Purchasing Models

| Storage Class | Physical Reality | Persistence | Throughput / Use Case |
|---|---|---|---|
| **Amazon EBS (`gp3`)** | Network SAN attached via Nitro VPC/storage fabric | **Survives instance Stop/Start** & snapshots to S3 | $3{,}000$ baseline IOPS (up to $16{,}000$). OS root disks, databases. |
| **Ephemeral Instance Store** | Physical NVMe SSD wired into host PCIe slot | **WIPED PERMANENTLY** on Stop or hardware fault! | Millions of IOPS sub-ms. Scratch caches, Redis buffers. |

**Purchasing Strategy**: **On-Demand** (zero lock-in, $100\%$ cost, spiky workloads) vs **Savings Plans / Reserved** (1–3 yr commitment, up to $72\%$ off for 24/7 baselines) vs **Spot Instances** (spare AWS capacity up to $90\%$ off, **2-minute termination notice**—ideal for CI runners, stateless workers, batch jobs).

### 2.5 Instance Metadata Service (IMDSv1 vs. IMDSv2) & `cloud-init`

Every EC2 host accesses `http://169.254.169.254/latest/meta-data/`—an **RFC 3927 Link-Local non-routable IP** answered locally by the physical Nitro card.
- **IMDSv1 Breach Vector (SSRF)**: Any web vulnerability letting an attacker trick the backend into performing a simple `HTTP GET` against `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role>` dumps temporary IAM keys directly to the attacker!
- **IMDSv2 Defense (Mandatory!)**: Enforces a two-step session handshake:
  ```bash
  # Step 1: Must use HTTP PUT with TTL header to mint session token (blocked by standard SSRF GET!)
  TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
  # Step 2: Include token header in GET queries
  curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
  ```
- **`cloud-init`**: Downloads your EC2 **User Data** shell script from IMDS on **first boot only**, runs it as `root`, and records complete stdout/stderr logs in **`/var/log/cloud-init-output.log`**.

---

## Part 3: Software-Defined VPC Networking Architecture

### 3.1 IPv4/IPv6, RFC 1918, CIDR Math & The 5 Reserved AWS IPs

- **IPv4 ($2^{32} \approx 4.29\text{B}$)** exhausted public addresses, requiring **RFC 1918 Private Blocks** dropped instantly by internet routers:
  - `10.0.0.0/8` ($16{,}777{,}216$ IPs — Enterprise VPC standard)
  - `172.16.0.0/12` ($1{,}048{,}576$ IPs — AWS Default VPC)
  - `192.168.0.0/16` ($65{,}536$ IPs — Home/Small Office)
- **CIDR Calculation**:
  $$\text{Total IPs} = 2^{(32 - \text{Prefix})} \qquad \text{Usable AWS Subnet IPs} = 2^{(32 - \text{Prefix})} - 5$$
  - Standard VPC `/16` = $65{,}536$ IPs; Standard Subnet `/24` = $256$ total $\implies$ **251 usable IPs**; Minimum AWS subnet `/28` = $16$ total $\implies$ **11 usable IPs**.
- **The 5 Reserved AWS IPs** (e.g. inside `10.0.1.0/24`):
  - `10.0.1.0`: Network ID
  - `10.0.1.1`: **VPC Router** (subnet gateway)
  - `10.0.1.2`: **AmazonProvidedDNS / Route 53 Resolver** (always VPC Base + 2!)
  - `10.0.1.3`: Future AWS internal reservation
  - `10.0.1.255`: Broadcast address

### 3.2 How VPCs Isolate Traffic (Geneve Encapsulation) & Public vs. Private Subnets

Inside AWS datacenters, your EC2 packet (`10.0.1.50 -> 10.0.2.80`) is wrapped by the Nitro card in a **Geneve/VXLAN** outer UDP frame tagged with your unique Virtual Network Identifier (**VNI**) and transmitted across the 100GbE spine-leaf underlay. Two accounts using identical `10.0.1.0/24` ranges on the same blade server are mathematically isolated by distinct VNIs!

**What Makes a Subnet "Public" vs. "Private"?**
All subnets start identically. A subnet is **Public** if and only if its attached **Route Table** routes `0.0.0.0/0` $\to$ **Internet Gateway (IGW)** and instances carry Public IPv4s. If `0.0.0.0/0` points to a **NAT Gateway** (or has no default internet route at all), it is **Private / Isolated**.

```mermaid
flowchart TD
    subgraph VPC["Production Multi-AZ 3-Tier VPC (10.0.0.0/16)"]
        IGW["Internet Gateway (Stateless 1:1 NAT)"]

        subgraph AZ1["Availability Zone A"]
            PubA["Public Subnet A (10.0.1.0/24)<br>Route: 0.0.0.0/0 -> IGW"]
            NAT_A["NAT Gateway A (EIP)<br>Stateful Outbound PAT"]
            ALB_A["Internet-Facing ALB Node"]
            AppA["Private App Subnet A (10.0.11.0/24)<br>Route: 0.0.0.0/0 -> NAT A<br>Route: pl-s3 -> Gateway Endpoint"]
            DBA["Isolated DB Subnet A (10.0.21.0/24)<br>Route: 10.0.0.0/16 local ONLY"]
        end

        subgraph AZ2["Availability Zone B"]
            PubB["Public Subnet B (10.0.2.0/24)"]
            NAT_B["NAT Gateway B (EIP)"]
            AppB["Private App Subnet B (10.0.12.0/24)<br>Route: 0.0.0.0/0 -> NAT B"]
            DBB["Isolated DB Subnet B (10.0.22.0/24)"]
        end

        VPCE_GW["VPC Gateway Endpoint (S3 & DynamoDB - FREE!)"]
        VPCE_IF["VPC Interface Endpoints (ECR, Secrets Manager, KMS, SSM - PrivateLink)"]
    end

    Internet["Public Internet"] <--> IGW
    IGW <--> ALB_A
    NAT_A <--> IGW
    ALB_A --> AppA & AppB
    AppA --> NAT_A
    AppB --> NAT_B
    AppA & AppB --> VPCE_GW & VPCE_IF
    AppA & AppB -->|"Port 5432 Only"| DBA & DBB
```

- **Internet Gateway (IGW)**: Horizontally distributed **stateless 1:1 NAT** swapping public/private IPs bidirectionally.
- **NAT Gateway**: **Stateful Port Address Translation (PAT)** sitting inside a *public* subnet. Allows private workloads outbound access (OS patches, external APIs) while blocking all unsolicited inbound connections. **Always deploy 1 NAT GW per AZ** in production to eliminate cross-AZ failure risks and avoid **\$0.02/GB cross-AZ transfer bills**!
- **Longest Prefix Match**: Route tables always select the *most specific CIDR* (`10.0.0.0/16 -> local` always beats `0.0.0.0/0 -> igw`!).
- **VPC Endpoints**:
  - **Gateway Endpoints (100% Free!)**: Strictly for **Amazon S3** and **DynamoDB**. Injects a managed prefix list into Route Tables so private S3 calls bypass NAT Gateways completely (saving \$0.045/GB!).
  - **Interface Endpoints (AWS PrivateLink — Hourly/AZ + data cost)**: Spawns a private-IP ENI inside your subnet for 100+ AWS services (ECR, Secrets Manager, SSM, KMS), permitting completely offline private subnets to boot containers with zero internet access.

### 3.3 Security Groups vs. Network ACLs (NACLs)

| Dimension | Security Group (SG) | Network ACL (NACL) |
|---|---|---|
| **Boundary Level** | **Instance / ENI / Fargate Task Level** | **Subnet Perimeter Level** |
| **State Tracking** | **Stateful (`conntrack`)**: Allowing inbound `443` **automatically** permits outbound reply packets regardless of egress rules. | **Stateless**: Must explicitly permit BOTH inbound port `443` AND outbound ephemeral return ports **`1024–65535`**! |
| **Rule Types** | **Allow only** (implicit Deny) | **Allow AND Explicit Deny** (ideal for blacklisting bad attacker IPs) |
| **Evaluation Order** | All rules evaluated collectively | **Ascending Rule Number** (`100`, `200`, `*`)—first match exits immediately! |
| **SG Referencing** | Can reference another SG ID (`Allow 5432 from sg-app`) | Only accepts raw CIDR blocks |

### 3.4 Multi-VPC Connectivity: Peering Non-Transitive Trap vs. Transit Gateway

```mermaid
flowchart LR
    VPCA["VPC A (10.1.0.0/16)"] <-->|"Peer 1"| VPCB["VPC B (10.2.0.0/16)"] <-->|"Peer 2"| VPCC["VPC C (10.3.0.0/16)"]
    VPCA -.->|"BLOCKED! Non-Transitive"| VPCC
```
- **VPC Peering** is strictly **non-transitive**: packets entering VPC B from VPC A cannot exit over another peering link to VPC C. Connecting $N$ VPCs full-mesh requires $\frac{N(N-1)}{2}$ peerings (10 VPCs = 45 links!).
- **AWS Transit Gateway (TGW)**: Acts as a regional hub-and-spoke Layer 3 router—every VPC + Direct Connect link attaches once, gaining clean transitive routing.

---

## Part 4: Multi-Account AWS Organizations, IAM Zero-Trust & Edge Traps

### 4.1 AuthN vs. AuthZ, IAM Users vs. Roles & Temporary STS Tokens

- **Authentication (AuthN)**: *"Who are you?"* (Password + Hardware MFA, SSH Challenge-Response, OIDC JWT).
- **Authorization (AuthZ)**: *"What API calls can you execute?"* (IAM JSON Policy Engine).
- **Accounting (Audit)**: *"Who ran what API from which IP?"* (AWS CloudTrail).
- **IAM Users (`AKIA...`) vs. IAM Roles (`ASIA...`)**: Static user access keys never expire unless manually rotated—avoid for apps and CI/CD! **IAM Roles** hold zero static credentials; authorized principals assume them via **AWS Security Token Service (`sts:AssumeRole`)**, obtaining temporary credentials (`AccessKeyId`, `SecretAccessKey`, `SessionToken`) expiring in 15 min – 12 hours.
- **Trust Policy vs. Permission Policy**:
  - **Trust Policy (`AssumeRolePolicyDocument`)**: Resource policy attached *to the Role* declaring **WHO** can assume it (EC2, ECS Agent, Cross-account CI role, GitHub/Bitbucket OIDC).
  - **Permission Policy**: Identity policy attached to the Role declaring **WHAT AWS actions** it can execute once assumed.

### 4.2 The Complete 6-Step IAM Policy Evaluation Engine

```mermaid
flowchart TD
    Req["Incoming API Call (Principal, Action, Resource, Context)"] --> D{"1. Explicit DENY in ANY Policy<br>(SCP, Resource, Boundary, Identity)?"}
    D -- YES --> Denied["ACCESS DENIED (Overrides Everything!)"]
    D -- NO --> SCP{"2. Organizations SCP Allows?"}
    SCP -- NO --> Denied
    SCP -- YES --> Res{"3. Resource Policy (S3/KMS)<br>Explicitly Allows?"}
    Res -- "YES (Same Account)" --> Bound
    Res -- "NO / Cross-Account" --> Id{"4. Identity Policy Allows?"}
    Id -- NO --> Denied
    Id -- YES --> Bound{"5. Permissions Boundary Allows?"}
    Bound -- NO --> Denied
    Bound -- YES --> Allow["ACCESS GRANTED"]
```

> [!WARNING] The Same-Account vs. Cross-Account Evaluation Rule
> - **Within the Same AWS Account**: Either an Identity Policy OR a Resource Policy `Allow` is sufficient (provided no `Deny` / Boundary / SCP blocks it).
> - **Cross-Account Resource Access (e.g., S3/KMS)**: BOTH the caller's Identity Policy in Account A **AND** the destination Resource Policy in Account B must explicitly allow it!

### 4.3 Multi-Account Landing Zone (AWS Organizations & SCPs)

```mermaid
flowchart TD
    Mgmt["Management Account (Root Payer)<br>Consolidated Billing + AWS Organizations<br>ZERO App Workloads Run Here!"]
    
    Mgmt --> SecOU["Security OU<br>(SCP: Block disabling CloudTrail/Config)"]
    Mgmt --> SharedOU["Shared Services OU"]
    Mgmt --> WorkOU["Workloads OU"]

    SecOU --> LogAcct["Log Archive Account<br>Immutable S3 Object Lock (WORM)"]
    SecOU --> ToolAcct["Security Tooling Account<br>Delegated Admin: GuardDuty, Hub, Access Analyzer"]

    SharedOU --> SharedAcct["Shared Services Account<br>Central ECR Registry + Transit Gateway"]

    WorkOU --> StageAcct["Staging Account (VPC -> ECS -> Aurora)"]
    WorkOU --> ProdAcct["Production Account (VPC -> ECS -> Aurora)<br>SCP: Lock Regions, Mandate Encryption"]

    SharedAcct -.->|"Cross-Account ECR Pull (aws:PrincipalOrgID)"| StageAcct & ProdAcct
    StageAcct & ProdAcct -.->|"Central Log Shipping"| LogAcct
```

- **Management Account**: Consolidated payer + SCP governance. Never deploy application infrastructure here.
- **Organizational Units (OUs) & Member Accounts**: Hard security & billing blast-radius boundaries. Compromising Staging cannot touch Production databases or Log Archive evidence.
- **Service Control Policies (SCPs)**: Define the **maximum allowable permissions ceiling** for member accounts. **SCPs NEVER grant permissions**—and an SCP `Deny` overrides even `AdministratorAccess` and member account **Root Users**!
- **The SCP Global Service `NotAction` Rule**: Global APIs (`iam:*`, `sts:*`, `cloudfront:*`, `route53:*`, `support:*`) run control planes in `us-east-1`. A regional restriction SCP MUST exempt them using `NotAction`, or IAM breaks across the entire organization:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "RestrictApprovedRegionsOnly",
        "Effect": "Deny",
        "NotAction": ["iam:*", "sts:*", "cloudfront:*", "route53:*", "support:*"],
        "Resource": "*",
        "Condition": {
          "StringNotEquals": {
            "aws:RequestedRegion": ["ap-south-1", "us-east-1"]
          }
        }
      }
    ]
  }
  ```

### 4.4 Enterprise IAM Traps ("Rabbit Hole 05")

1. **The Confused Deputy Problem & `sts:ExternalId`**:
   - If you grant a multi-tenant SaaS monitoring vendor (Account `999999999999`) permission to assume your Role without conditions, an attacker (Alice) can sign up for the SaaS and paste *your* Role ARN into her settings. The SaaS ("confused deputy") assumes your role and dumps your production metrics onto Alice's dashboard!
   - **Fix**: Mandate `"Condition": { "StringEquals": { "sts:ExternalId": "<vendor-secret>" } }` inside the Role's Trust Policy!
2. **S3 Cross-Account Object Ownership (`BucketOwnerEnforced`)**:
   - Historically, external accounts uploading files to your S3 bucket *retained ownership* of those objects—leaving you paying storage bills for files you couldn't read! Enable **`BucketOwnerEnforced`** (disables ACLs completely so the bucket owner owns 100% of objects).

---

## Part 5: Well-Architected Planning Pillars & Enterprise Case Studies

- **The 6 AWS Well-Architected Pillars**:
  1. *Operational Excellence*: IaC everywhere, small reversible changes, game days/runbooks.
  2. *Security*: Least privilege, defense in depth, encryption everywhere, automated scanning.
  3. *Reliability*: Multi-AZ isolation, automatic healing, horizontal scaling, tested PITR restores.
  4. *Performance Efficiency*: Right-sized compute, CDN caching, managed serverless engines.
  5. *Cost Optimization*: FinOps tagging, Savings Plans, Spot instances, zero zombie disks.
  6. *Sustainability*: Maximizing utilization & energy-efficient AWS Graviton ARM chips.
- **Industry Blueprints**:
  - **Netflix (Chaos Engineering)**: Simian Army (*Chaos Monkey* kills EC2 instances daily, *Chaos Gorilla* drops an AZ, *Chaos Kong* fails over an entire Region $< 7\text{ min}$); **Open Connect** edge ISP CDN offloads $95\%+$ video bytes.
  - **Amazon (Cell Architecture & Two-Pizza Teams)**: Bounded-context teams (*"You build it, you run it"*); Cell isolation splits traffic by customer hash so a poison pill only affects $1/N$th of users; DynamoDB scales past **105M req/sec** on Prime Day.
  - **Uber (H3 + Ringpop)**: Hexagonal spatial indexing (**H3**) for equal centroid neighbor math + **Ringpop** SWIM gossip consistent hashing across active-active datacenters.

---

## Part 6: Incremental JSON Exercises & Unabridged Hands-On Labs 01 & 02

### Ladder: Incremental IAM Policy Mastery (JSON)
- **Level 1 (Anti-Pattern Wildcard)**: `"Action": "s3:*", "Resource": "*"` — leaks all buckets and allows `DeleteBucket`!
- **Level 2 (Least Privilege + Bucket Prefix + MFA Condition)**:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ListBuckets",
        "Effect": "Allow",
        "Action": "s3:ListAllMyBuckets",
        "Resource": "*"
      },
      {
        "Sid": "ScopedDevObjectsWithMFA",
        "Effect": "Allow",
        "Action": ["s3:ListBucket", "s3:GetObject", "s3:PutObject"],
        "Resource": ["arn:aws:s3:::int378-dev-storage-*", "arn:aws:s3:::int378-dev-storage-*/*"],
        "Condition": {
          "Bool": { "aws:MultiFactorAuthPresent": "true" }
        }
      }
    ]
  }
  ```
- **Level 3 (Cross-Account Confused-Deputy-Safe Trust Policy + OIDC)**: Combines `sts:AssumeRole` with `"sts:ExternalId"` for third-party integrations, or `"sts:AssumeRoleWithWebIdentity"` with `"aud"` and `"sub"` conditions for Bitbucket/GitHub CI federation.

---

### Lab 01 Full Walkthrough: VPC, Subnets, Security Group, EC2 & Nginx (`$0.00` Free Tier)

> [!CAUTION] Student Cost Guardrails
> Use `t2.micro` (or `t3.micro`), **8 GB `gp3`** root volume, and dynamic Public IPv4 (no Elastic IP allocation!). Always terminate immediately after verifying.

#### Step 1: Create Key Pair & Lock Permissions
```bash
aws ec2 create-key-pair --key-name int378-lab01-key --query "KeyMaterial" --output text > int378-lab01-key.pem
chmod 400 int378-lab01-key.pem
```

#### Step 2: Provision Custom VPC, Internet Gateway, Public Subnet & Route Table
```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --query "Vpc.VpcId" --output text)
aws ec2 create-tags --resources $VPC_ID --tags Key=Name,Value=int378-vpc
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

IGW_ID=$(aws ec2 create-internet-gateway --query "InternetGateway.InternetGatewayId" --output text)
aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

SUBNET_ID=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 --availability-zone us-east-1a --query "Subnet.SubnetId" --output text)
aws ec2 modify-subnet-attribute --subnet-id $SUBNET_ID --map-public-ip-on-launch

RTB_ID=$(aws ec2 create-route-table --vpc-id $VPC_ID --query "RouteTable.RouteTableId" --output text)
aws ec2 create-route --route-table-id $RTB_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --subnet-id $SUBNET_ID --route-table-id $RTB_ID
```

#### Step 3: Stateful Security Group & `userdata.sh` EC2 Bootstrap
```bash
SG_ID=$(aws ec2 create-security-group --group-name int378-web-sg --description "Allow HTTP & SSH" --vpc-id $VPC_ID --query "GroupId" --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0

cat << 'EOF' > userdata.sh
#!/bin/bash
dnf update -y && dnf install -y nginx
systemctl enable --now nginx
cat << 'HTML' > /usr/share/nginx/html/index.html
<!DOCTYPE html><html><body style="font-family:Arial;text-align:center;margin-top:50px;">
<h1>INT378 Cloud Lab 01</h1><p>Provisioned EC2 + VPC + Nginx on $(hostname -f)</p>
</body></html>
HTML
EOF

AMI_ID=$(aws ssm get-parameter --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 --query "Parameter.Value" --output text)
INSTANCE_ID=$(aws ec2 run-instances --image-id $AMI_ID --instance-type t2.micro --key-name int378-lab01-key --security-group-ids $SG_ID --subnet-id $SUBNET_ID --user-data file://userdata.sh --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=int378-web-server}]' --query "Instances[0].InstanceId" --output text)
```

#### Step 4: Verify & Connectivity Troubleshooting Decision Engine
```mermaid
flowchart TD
    Issue{"Connection Failed"} --> Type{"Symptom?"}
    Type -->|"SSH Timeout (Port 22)"| SSH{"Inspect"}
    SSH -->|"Permission denied (publickey)"| K["chmod 400 int378-lab01-key.pem + login as 'ec2-user'"]
    SSH -->|"Connection Timed Out"| R["Verify SG Port 22 Inbound + Route Table 0.0.0.0/0 -> IGW"]
    Type -->|"HTTP Failed (Port 80)"| HTTP{"Inspect"}
    HTTP -->|"Connection Refused"| N["SSH in & inspect /var/log/cloud-init-output.log + sudo ss -tulpn"]
    HTTP -->|"Connection Timed Out"| S["SG missing Port 80 Inbound from 0.0.0.0/0"]
```
```bash
aws ec2 describe-instances --instance-ids $INSTANCE_ID --query "Reservations[0].Instances[0].[State.Name,PublicIpAddress]" --output table
ssh -i int378-lab01-key.pem ec2-user@<PUBLIC_IP> "systemctl status nginx && sudo ss -tulpn | grep :80"
```

#### Step 5: Mandatory Teardown
```bash
aws ec2 terminate-instances --instance-ids $INSTANCE_ID
aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
aws ec2 delete-security-group --group-id $SG_ID
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
aws ec2 delete-subnet --subnet-id $SUBNET_ID
aws ec2 delete-route-table --route-table-id $RTB_ID
aws ec2 delete-vpc --vpc-id $VPC_ID
aws ec2 delete-key-pair --key-name int378-lab01-key && rm -f int378-lab01-key.pem userdata.sh
```

---

### Lab 02 Full Walkthrough: IAM Users, Groups, MFA Guardrails & `sts:AssumeRole`
*(Student Sandbox Note: If AWS Academy locks `iam:CreateUser`, spin up LocalStack locally via `docker run -d --name localstack -p 4566:4566 localstack/localstack` and append `--endpoint-url=http://localhost:4566` to every command below, or test JSON via the AWS IAM Policy Simulator!)*

```bash
# 1. Create Group, User, & Access Keys
aws iam create-group --group-name CloudDevelopersGroup
aws iam create-user --user-name dev-alex
aws iam add-user-to-group --group-name CloudDevelopersGroup --user-name dev-alex
aws iam create-access-key --user-name dev-alex > dev-alex-keys.json

# 2. Enforce MFA Guardrail (mfa-enforcement-policy.json using BoolIfExists: aws:MultiFactorAuthPresent=false)
cat << 'EOF' > mfa-policy.json
{"Version":"2012-10-17","Statement":[{"Sid":"DenyAllWithoutMFA","Effect":"Deny","NotAction":["iam:CreateVirtualMFADevice","iam:EnableMFADevice","iam:GetUser","iam:ListMFADevices"],"Resource":"*","Condition":{"BoolIfExists":{"aws:MultiFactorAuthPresent":"false"}}}]}
EOF

# 3. Create Role & Trust Policy allowing dev-alex to elevate via STS
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
cat << EOF > trust-relationship.json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"AWS":"arn:aws:iam::${ACCOUNT_ID}:user/dev-alex"},"Action":"sts:AssumeRole"}]}
EOF
ROLE_ARN=$(aws iam create-role --role-name S3ElevatedAuditorRole --assume-role-policy-document file://trust-relationship.json --query "Role.Arn" --output text)
aws iam attach-role-policy --role-name S3ElevatedAuditorRole --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# 4. Configure alex-profile, verify least-privilege blocks ec2:DescribeInstances, then AssumeRole!
ALEX_KEY=$(jq -r .AccessKey.AccessKeyId dev-alex-keys.json)
ALEX_SEC=$(jq -r .AccessKey.SecretAccessKey dev-alex-keys.json)
aws configure set aws_access_key_id "$ALEX_KEY" --profile alex-profile
aws configure set aws_secret_access_key "$ALEX_SEC" --profile alex-profile

aws ec2 describe-instances --profile alex-profile # Expected: UnauthorizedOperation!

CREDS=$(aws sts assume-role --role-arn $ROLE_ARN --role-session-name "AlexAuditSession" --profile alex-profile)
export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r .Credentials.AccessKeyId)
export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r .Credentials.SecretAccessKey)
export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r .Credentials.SessionToken)
aws sts get-caller-identity # Verified: assumed-role/S3ElevatedAuditorRole/AlexAuditSession

# 5. Cleanup
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
aws iam detach-role-policy --role-name S3ElevatedAuditorRole --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name S3ElevatedAuditorRole
aws iam remove-user-from-group --group-name CloudDevelopersGroup --user-name dev-alex
aws iam delete-access-key --user-name dev-alex --access-key-id $ALEX_KEY
aws iam delete-user --user-name dev-alex
aws iam delete-group --group-name CloudDevelopersGroup
rm -f dev-alex-keys.json mfa-policy.json trust-relationship.json
```

---

## Part 7: Stage 01 High-Yield Interview & Exam Q&A

1. **Q: Draw/explain a multi-account AWS Organization and trace traffic reaching a private microservice.**
   - *Answer*: Management Account holds only billing & SCPs; Security OU houses Log Archive (S3 Object Lock WORM) & Security Tooling (GuardDuty/Hub); Shared Services OU hosts central ECR & Transit Gateway; Workloads OU isolates Staging and Production accounts. Inside Prod VPC (`10.0.0.0/16`), traffic hits Route 53 $\to$ CloudFront (TLS/OAC) $\to$ AWS WAF $\to$ Internet-facing ALB in Public Subnets $\to$ Private App Subnet ECS Tasks (`10.0.11.0/24`) with SGs allowing only the ALB SG $\to$ Isolated Subnet Aurora (`10.0.21.0/24`, port 5432) or free S3 Gateway Endpoints.
2. **Q: Why did AWS Nitro eliminate the legacy hypervisor tax, and how does IMDSv2 defeat SSRF attacks?**
   - *Answer*: Nitro offloads SDN, NVMe storage, and security root-of-trust onto dedicated PCIe ASIC cards rather than burning 15–30% CPU in Xen `Dom0`. IMDSv2 enforces an HTTP `PUT` handshake to mint a custom header token (`X-aws-ec2-metadata-token`), blocking standard SSRF `GET` exploits from reading `169.254.169.254` credentials.
3. **Q: If an AWS subnet is `10.0.1.0/24`, why do you only get 251 usable IP addresses?**
   - *Answer*: AWS reserves 5 IPs in every subnet: `.0` (network ID), `.1` (VPC router), `.2` (AmazonProvidedDNS), `.3` (future AWS use), and `.255` (broadcast).
4. **Q: Explain why an explicit SCP `Allow *` grants zero permissions to an IAM user, and why regional SCPs need `NotAction`.**
   - *Answer*: SCPs only cap the maximum permission ceiling—every member identity still requires an explicit Identity/Resource `Allow`. Regional SCPs must exempt global control-plane APIs (`iam:*`, `sts:*`, `cloudfront:*`, `route53:*`) via `NotAction` because those global services execute strictly inside `us-east-1`.
5. **Q: Why are Security Groups stateful while NACLs are stateless, and what breaks when hardening a NACL?**
   - *Answer*: SGs track connection state (`conntrack`), automatically letting outbound replies pass for permitted inbound port 443. NACLs track nothing—forgetting an outbound NACL `Allow` rule covering ephemeral ports `1024–65535` drops all HTTP responses back to clients!
6. **Q: Compare SAFe vs. LeSS and WSJF prioritization.**
   - *Answer*: SAFe scales top-down using ARTs (50–125 people), PI Planning, and economic WSJF ($\frac{\text{Cost of Delay}}{\text{Job Size}}$). LeSS strips extra management tiers and runs up to 8 cross-functional Feature Teams off one single Product Backlog and Product Owner.
