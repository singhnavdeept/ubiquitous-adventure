---
title: "Stage 08 — Monitor: Prometheus, Grafana, CloudWatch, SRE Incident Triage & FinOps"
course: "INT378: Advancements in Cloud and DevOps"
devops_cycle_phase: "08 - Monitor"
category: "devops-cycle-handbook"
hub: "[[00 - DevOps Master Hub & Study Itinerary]]"
previous_phase: "[[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]]"
next_phase: "[[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]]"
code_templates:
  - "code/lab08-09-monitoring/docker-compose.yml"
  - "code/lab08-09-monitoring/prometheus.yml"
  - "code/lab08-09-monitoring/alert_rules.yml"
course_outcomes:
  - CO2
  - CO4
  - CO6
labs_included:
  - "Lab 08: Prometheus & Node Exporter Metrics & Alerting"
  - "Lab 09: Grafana Dashboards & Prometheus Data Source"
  - "Lab 11: AWS Cost Explorer, Budgets & FinOps Optimization"
tags:
  - devops-cycle/monitor
  - prometheus
  - grafana
  - cloudwatch
  - sre-oncall
  - incident-triage
  - packet-debugging
  - finops
status: "completed"
last_updated: 2026-12-01
---

# Stage 08 — Monitor: Telemetry Internals, Prometheus/Grafana, CloudWatch, SRE Triage & FinOps

> [!NOTE] Completing the Infinity Loop: Monitor Feeds Next Plan
> In **[[07 - Operate (Aurora PG, Tenant RLS, SQS-Redis, Resiliency, SSM, Security & Compliance)]]**, we secured databases, queues, caching, KMS keys, and regulatory audit trails.
>
> **Stage 08 — Monitor** closes the infinite DevOps loop—where production latency, errors, incident postmortems, and cloud unit costs directly generate the engineering priorities for the next sprint in **[[01 - Plan & Cloud Architecture (Agile, VPC, Multi-Account Orgs & IAM Design)]]**:
> 1. **Telemetry Under the Hood (`Aux 05`)**: Kernel `/proc` agents, the Hypervisor RAM privacy boundary, CloudWatch IAM policies, Gorilla 1.37-byte TSDB compression, Cardinality Explosion disaster, and W3C `traceparent`.
> 2. **Observability Architecture & Structured Logging**: Monitoring vs. Observability, 4 Golden Signals / RED / USE, JSON structured logging, and SRE Math (SLI, SLO, Error Budgets, Multi-Window Multi-Burn-Rate alerts, MTTR).
> 3. **Prometheus, Thanos & Grafana**: Pull vs. Pushgateway, Counter/Gauge/Histogram/Summary, PromQL mastery, Thanos global querying, Alertmanager (`INACTIVE -> PENDING -> FIRING`), and Grafana 4-tier dashboards.
> 4. **AWS CloudWatch Production Ecosystem**: Metric vs. Composite Alarms, JSON Metric Filters, Log Insights SQL, ALB Access Logs, WAF Logs, and VPC Flow Logs.
> 5. **On-Call Engineering, Incident Command, 6 Production Triage Playbooks & Deep Packet Debugging (`Rabbit Hole 01`)**.
> 6. **Cloud FinOps Engineering**: AWS Budgets, Cost Explorer, Cost Anomaly Detection, exact AWS cost drivers (NAT GW, CW Logs, Aurora I/O-Optimized, Fargate Spot), plus **Incremental Config Ladders & Full Labs 08, 09, 11**.

---

## Part 1: Telemetry Under the Hood (`Aux 05`)

Telemetry does not magically materialize in cloud dashboards. Monitoring relies on background OS daemons, virtual filesystem counters, strict IAM policies, and specialized columnar time-series engines.

### 1.1 Kernel `/proc` Agents & The Hypervisor "RAM Mystery"

```mermaid
flowchart LR
    subgraph InsideVM["Inside EC2 / Linux Host"]
        ProcFS["/proc and /sys (Kernel Stats)"] --> Agent["Monitoring Agent Daemon<br>(CloudWatch Agent / Node Exporter)"]
        LogFiles["/var/log/nginx/access.log"] --> Agent
    end
    subgraph CloudBackends["Observability Backends"]
        Agent -->|"HTTPS REST PutMetricData / PutLogEvents (443)"| CW["Amazon CloudWatch API"]
        Agent -->|"HTTP GET /metrics Scrape (9100)"| Prom["Prometheus Server"]
    end
```

When you launch an EC2 instance, AWS gives free hypervisor metrics (CPU Utilization, Network Bytes, Disk Read/Write Ops) with zero software installed—yet **Memory (RAM) Utilization and Disk Space (%) are completely missing!** Why?

```mermaid
flowchart TD
    subgraph HypervisorView["What AWS Hypervisor Sees (Outside VM)"]
        CPU["Physical CPU Cycles Scheduled"]
        Net["Packets Crossing Virtual NIC"]
        EBS["Block I/O Crossing PCIe Bus"]
    end
    subgraph GuestOS["Opaque Inside Guest OS (Hypervisor Privacy Boundary)"]
        RAM["RAM Page Allocation (App Cache vs. Free Memory)"]
        Disk["Mounted Filesystem % Used (/ or /var)"]
        Sock["TCP States & Active Process Table"]
    end
    HypervisorView --> Free["Default CloudWatch Metrics (FREE)"]
    GuestOS --> NeedAgent["Requires In-Guest Agent (CloudWatch Agent / Node Exporter)"]
```

- **Hypervisor Privacy Boundary**: The Nitro hypervisor allocates physical RAM pages to a VM, **but never inspects guest OS page contents** to respect strict tenant isolation. Whether Linux uses 90% of RAM for disposable filesystem page cache or active JVM heap is invisible outside the kernel.
- **The Rule**: To alert on **RAM utilization (`MemAvailable`)** or **root disk exhaustion (`/`)**, you **must** run an in-guest daemon reading `/proc/meminfo`, `/proc/stat`, and `statvfs()`—and mount `/proc` (`-v /proc:/host/proc:ro`) when containerizing Node Exporter!

### 1.2 CloudWatch Agent IAM Policies Compared

| IAM Policy Name | Principal | Permissions & Purpose |
|---|---|---|
| **`CloudWatchAgentServerPolicy`** | **EC2 Instances / ECS Nodes** (via Instance Profile) | Grants `cloudwatch:PutMetricData`, `logs:CreateLogStream`, `logs:PutLogEvents`, `ssm:GetParameter` (pull config from SSM), and `ec2:DescribeTags` (dimension enrichment). **Never attach AdminPolicy to EC2!** |
| **`CloudWatchAgentAdminPolicy`** | **DevOps Engineers / CI** | Writes and updates CloudWatch Agent JSON configurations in SSM Parameter Store. |
| **`CloudWatchReadOnlyAccess`** | **Developers / Junior SREs** | Reads dashboards, metrics, alarms, and logs; blocks deleting log groups or mutating alarms. |
| **`CloudWatchFullAccess`** | **Senior SRE / IaC Role** | Full permission to provision alarms, metric filters, anomaly detectors, and dashboards. |

---

### 1.3 Time-Series Databases (TSDB), Gorilla Compression & Cardinality Explosion

Why can't you insert 500,000 metrics/sec into PostgreSQL? Relational B-Tree indexes fragment under massive sequential append-only writes and range aggregations saturate disk IOPS. TSDBs append sequential compressed blocks per series:

$$\text{Metric Sample} = \underbrace{\text{Metric Name} + \{\text{Label}=\text{Value}, \dots\}}_{\text{Unique Time Series Identity}} + \underbrace{\text{Timestamp (int64)} + \text{Value (float64)}}_{\text{16 Bytes Raw Sample}}$$

- **Gorilla Compression (16 Bytes $\to$ 1.37 Bytes Average)**:
  1. **Delta-of-Delta Timestamp Encoding**: Prometheus stores $\Delta_1 = 15\text{s}$, $\Delta_2 = 15\text{s}$, then $D = \Delta_2 - \Delta_1 = 0$—encoding regular 15-second scrapes using **a single `0` bit**!
  2. **XOR Floating-Point Encoding**: Computes bitwise XOR between consecutive `float64` values and writes only changed bits.

#### The Cardinality Explosion Disaster (What Crashes Prometheus)

$$\text{Active Time Series} = \prod (\text{Unique Values of Each Label})$$

```mermaid
flowchart TD
    subgraph Safe["Safe Low-Cardinality Design"]
        S1["env (3) x method (3) x status (3) = 27 Active Series (~Kilobytes RAM)"]
    end
    subgraph Crash["High-Cardinality Disaster (FATAL)"]
        C1["env (3) x endpoint (10) x user_id (1,000,000) = 30,000,000 Active Series!<br>Prometheus TSDB exhausts RAM -> OOM Kill (Exit 137)!"]
    end
```

> [!CAUTION] Golden Rule of Metric Labels
> **NEVER** place unbounded identifiers (`user_id`, `email`, `request_id`, `ip_address`, `order_uuid`) inside Prometheus metric labels or CloudWatch Dimensions! High-cardinality request correlation belongs strictly in **Structured Logs and Distributed Traces**, never Time-Series Metrics!

### 1.4 Distributed Tracing & The W3C `traceparent` Header

How do API Gateway $\to$ Order Service (Python) $\to$ Ledger Service (Go) correlate spans across network hops? They propagate the standard HTTP header:

```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
              │  └───────────────┬──────────────┘ └───────┬──────┘ └─┬┘
           Version            TraceID                   SpanID     Flags
          (2 hex)            (32 hex)                  (16 hex)   (2 hex)
```

1. **TraceID (128-bit)**: Created once at edge ingress (`API Gateway / ALB / OTel Collector`); stays identical across every microservice hop.
2. **SpanID (64-bit)**: Generated freshly by each service (`Order` records Edge's SpanID as `ParentSpanID`).
3. **OpenTelemetry (OTel)** Collectors ingest traces, metrics, and logs vendor-neutrally via OTLP (`4317/4318`) and export cleanly to **AWS X-Ray**, **Grafana Tempo**, or **Jaeger**.

---

## Part 2: Monitoring vs. Observability, Structured Logging & SRE Math

### 2.1 Monitoring vs. Observability & Choosing the Right Metric Framework

- **Monitoring ("Known Unknowns")**: Watching dashboards and thresholds for predictable failures you already anticipated (*"Page me if CPU > 85% or 5XX > 1%"*).
- **Observability ("Unknown Unknowns")**: Instrumenting rich high-dimensional structured logs, metrics, and distributed traces so during a novel failure (e.g., *"Why are only iOS 18 clients in Mumbai getting 504 timeouts?"*), you can ask **arbitrary new questions** without redeploying code!

| Methodology | Signals Measured | Best Applied To |
|---|---|---|
| **Google 4 Golden Signals** | **Latency** (track unsuccessful latency separately!), **Traffic**, **Errors**, **Saturation** | Public customer-facing APIs & Edge ALBs |
| **RED Method** *(Tom Wilkie)* | **Rate** (req/s), **Errors**, **Duration** (latency distribution) | Microservices & request-driven APIs |
| **USE Method** *(Brendan Gregg)* | **Utilization** (% busy), **Saturation** (queue length), **Errors** | Host hardware (CPU, RAM, Disk IOPS, ENI bandwidth, DB connection pools) |

### 2.2 Structured JSON Logging (Zero-Regex Auditing & PII Safety)

Unstructured plain-text logs (`[INFO] Failed payment for user 44 in 320ms`) force brittle regex scripts. Emit **single-line JSON** to `stdout`/`stderr` so CloudWatch Logs Insights, Loki, or OpenSearch index every field automatically!

```python
import json, logging, time, uuid
from flask import Flask, request, g

app = Flask(__name__)

class JsonFormatter(logging.Formatter):
    def format(self, record):
        payload = {
            "timestamp": self.formatTime(record, "%Y-%m-%dT%H:%M:%SZ"),
            "level": record.levelname,
            "service": "orders-api",
            "message": record.getMessage(),
            "request_id": getattr(g, "request_id", None),
            "trace_id": getattr(g, "trace_id", None),
            "tenant_id": getattr(g, "tenant_id", None),
            "http_method": getattr(g, "method", None),
            "path": getattr(g, "path", None),
            "status_code": getattr(g, "status_code", None),
            "duration_ms": getattr(g, "duration_ms", None),
        }
        # NEVER log: Authorization header, cookies, PAN, Aadhaar, passwords, raw card tokens!
        return json.dumps({k: v for k, v in payload.items() if v is not None})

handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
logger = logging.getLogger("arth")
logger.setLevel(logging.INFO)
logger.addHandler(handler)
```

---

### 2.3 SRE Math: SLI, SLO, Error Budgets & Burn-Rate Alerting

- **SLI (Service Level Indicator)**: Actual measured quantitative ratio:
  $$\text{Availability SLI} = \frac{\text{Valid Non-5XX HTTP Requests}}{\text{Total Valid HTTP Requests}} \times 100\%$$
  $$\text{Latency SLI} = \frac{\text{Requests Completing} < 250\text{ ms}}{\text{Total Valid Requests}} \times 100\%$$
- **SLO (Service Level Objective)**: Internal target threshold over a rolling window (e.g., **$99.9\%$ Availability over 30 days**). Strictly tighter than the external legal **SLA** (which triggers financial refunds).
- **Error Budget ($100\% - \text{SLO}$)**: Maximum allowable unreliability before feature freezes! At $99.9\%$ over 30 days (`43,200` minutes):

| Target SLO ("Nines") | Allowed Downtime / Month (30d) | Allowed Downtime / Year | Engineering & Spend Reality |
|---|---|---|---|
| **99.0% (Two 9s)** | `7.2 hours` | `3.65 days` | Internal staging / dev environments. |
| **99.9% (Three 9s)** | **`43.2 minutes`** | `8.76 hours` | Standard production SaaS / API target. |
| **99.95%** | `21.6 minutes` | `4.38 hours` | Production customer-facing fintech APIs. |
| **99.99% (Four 9s)** | **`4.32 minutes`** | `52.6 minutes` | Requires automated Multi-AZ failover, automated Canary rollbacks, zero manual intervention! |
| **99.999% (Five 9s)** | `26 seconds` | `5.26 minutes` | Multi-region Active-Active; astronomical cost; usually only core payment switches/DNS. |

> [!IMPORTANT] Why Multi-Window, Multi-Burn-Rate Alerting Beats Static Thresholds
> Alerting if `5XX > 0.1%` for 1 minute pages you on transient noise; alerting only after 24 hours means your entire 30-day budget is already gone!
> Google SRE's **Burn Rate** compares current error rate against your SLO error budget ($0.1\%$):
> - **Fast Burn Page (14.4x burn rate)**: Error rate is $14.4 \times 0.1\% = 1.44\%$, consuming **2% of the entire 30-day budget in just 1 hour** (alert fires only if BOTH `1h` window AND `5m` window breach $\to$ instantly clears false recoveries!).
> - **Slow Burn Page (6x burn rate)**: Error rate $0.6\%$ over BOTH `6h` AND `30m` windows consumes **5% of the monthly budget in 6 hours** $\to$ real silent regression needing action.

- **Incident Timeline Metrics**:
  - **MTTD (Mean Time To Detect)**: Failure start $\to$ Alert/Pager fires.
  - **MTTR (Mean Time To Recover/Resolve)**: Alert fires $\to$ Service restored for users.
  - **MTBF (Mean Time Between Failures)**: Average uptime between incidents.

---

## Part 3: Prometheus, Thanos & Grafana Mastery

### 3.1 Prometheus Architecture (`Pull` Model, TSDB Storage & Thanos HA)

1. **Pull Scraping vs. Pushgateway**: Prometheus scrapes HTTP `/metrics` endpoints every `15s` over HTTP—making dead targets trivially detectable via `up == 0`! Only short-lived cron/batch jobs that die before a scrape interval push to a **Pushgateway** (never push persistent microservices through Pushgateway—stale metrics stay frozen forever if the batch crashes!).
2. **TSDB Internals**: Incoming samples hit memory **Head Block** + disk **Write-Ahead Log (WAL)** (survives crashes), compacting every **2 hours** into immutable disk blocks (default retention `15d`).

```mermaid
flowchart LR
    subgraph ZoneA["Region / AZ Cluster A"]
        PromA["Prometheus Pod<br>(Local 15d TSDB)"] --> SidecarA["Thanos Sidecar"]
    end
    subgraph ZoneB["Region / AZ Cluster B"]
        PromB["Prometheus Pod<br>(Local 15d TSDB)"] --> SidecarB["Thanos Sidecar"]
    end
    SidecarA -->|"Upload 2h Immutable Blocks"| S3[("S3 Long-Term Store<br>(Years of Historical Metrics)")]
    SidecarB -->|"Upload 2h Immutable Blocks"| S3
    S3 --> StoreGW["Thanos Store Gateway<br>(Queries S3 Blocks)"]
    Querier["Thanos Querier<br>(Global PromQL + Deduplication)"] --> SidecarA
    Querier --> SidecarB
    Querier --> StoreGW
    Grafana["Grafana Dashboard"] -->|"Single PromQL Query"| Querier
```

Why **Thanos**? A single Prometheus instance stores limited local disk and has a 15-day horizon. Thanos adds:
- **Sidecar**: Exposes Prometheus via StoreAPI + ships 2-hour blocks to S3.
- **Store Gateway**: Serves multi-year historical blocks straight from S3.
- **Querier**: Provides one unified global PromQL endpoint across clusters while **deduplicating HA Prometheus pairs**.

### 3.2 Prometheus Metric Types & Essential PromQL Queries

| Metric Type | Behavior | Example Metric | PromQL Query Pattern |
|---|---|---|---|
| **Counter** | Monotonically increases (only resets to `0` on process restart). | `http_requests_total` | `sum by (status) (rate(http_requests_total[5m]))` |
| **Gauge** | Arbitrary number moving up or down at any instant. | `node_memory_MemAvailable_bytes`, `up` | `100 - ((node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100)` |
| **Histogram** | Buckets observations (`_bucket`, `_sum`, `_count`). **Server-side aggregatable across pods!** | `http_request_duration_seconds_bucket` | **`histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))`** |
| **Summary** | Computes quantiles client-side (`0.95`). Cannot mathematically average quantiles across multiple containers! | `rpc_duration_seconds` | Only valid per-single-instance (`quantile="0.99"`). Prefer Histograms! |

> [!TIP] `rate()` vs. `irate()`
> - **`rate(metric[5m])`**: Per-second average over the full 5-minute range (handles counter resets cleanly). **Always use `rate()` for Alerting Rules and Dashboards!**
> - **`irate(metric[1m])`**: Instantaneous rate using only the **last two data points** inside the range—shows sharp sub-minute spikes for debugging, too noisy for paging alerts.

#### Alertmanager Lifecycle (`INACTIVE` $\to$ `PENDING` $\to$ `FIRING`)

```mermaid
stateDiagram-v2
    [*] --> INACTIVE
    INACTIVE --> PENDING: Expression true (e.g. CPU > 80%), waiting for `for: 5m` duration
    PENDING --> INACTIVE: Condition dips below threshold before 5m finishes (flap absorbed!)
    PENDING --> FIRING: Condition stayed true continuously >= `for: 5m` -> Dispatches Alertmanager!
    FIRING --> INACTIVE: Condition resolves (`Resolved` notification emitted)
```

### 3.3 Grafana Multi-Datasource Correlation & 4-Tier Hierarchy

Grafana overlays Prometheus (Metrics), Loki/CloudWatch (Logs), and Tempo/X-Ray (Traces) on one shared time axis (`Shift+Drag` zoom synchronizes all panels!). Structure dashboards systematically:
1. **Tier 1 — Executive / Overview**: Golden Signals (Availability SLO, Burn Rate, Revenue/Checkout rate).
2. **Tier 2 — Service Dashboards**: RED panels + Pod/Task restarts + DB Latency split.
3. **Tier 3 — Infrastructure Dashboards**: USE panels (Node Exporter **Dashboard ID `1860`**, Aurora CPU/Connections/BufferCache).
4. **Tier 4 — Ad-Hoc Explorer**: Deep dive Log Insights / Trace waterfall correlation during active incidents.

---

## Part 4: AWS CloudWatch Production Ecosystem

### 4.1 CloudWatch Alarms vs. Composite Alarms & JSON Metric Filters

- **Standard Metric Alarm**: Evaluates a single metric/Math expression (`m1 / m2`). Two critical traps:
  - **`TreatMissingData`**: For sparse metrics (like `Lambda Errors` or `SQS DLQ`), missing datapoints are NOT `0`—default `missing` marks alarms `INSUFFICIENT_DATA` cleanly or `notBreaching` (`0`). Conversely, for a **heartbeat/uptime** check, set `treat_missing_data = "breaching"` so dead exporters actually page!
  - **`DatapointsToAlarm` (M out of N)**: Set `evaluation_periods = 3`, `datapoints_to_alarm = 2` (pages if 2 of last 3 minutes fail) to filter 1-minute transient blips without slowing detection.
- **Composite Alarms**: Combine multiple alarms with boolean logic (`ALARM(HighLatency) AND ALARM(High5XX)`)—reducing alert storms to **one single correlated page**.

#### Terraform / OpenTofu Example: JSON Metric Filter + Alarm for Structured Logs
CloudWatch counts occurrences matching JSON filters (`{ $.level = "ERROR" && $.status >= 500 }`) in real time without running Prometheus!

```hcl
resource "aws_cloudwatch_log_group" "api_logs" {
  name              = "/ecs/prod/arth-api"
  retention_in_days = 30
  kms_key_id        = aws_kms_key.logs.arn
}

resource "aws_cloudwatch_log_metric_filter" "api_5xx_errors" {
  name           = "ProdApi5xxErrorCount"
  log_group_name = aws_cloudwatch_log_group.api_logs.name
  pattern        = "{ $.level = \"ERROR\" && $.status_code >= 500 }"

  metric_transformation {
    name          = "Api5xxCount"
    namespace     = "Arth/API"
    value         = "1"
    default_value = "0"
  }
}

resource "aws_cloudwatch_metric_alarm" "api_5xx_page" {
  alarm_name          = "prod-api-5xx-spike"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 3
  datapoints_to_alarm = 2
  metric_name         = "Api5xxCount"
  namespace           = "Arth/API"
  period              = 60
  statistic           = "Sum"
  threshold           = 10
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.oncall_pager.arn]
}
```

### 4.2 High-Signal AWS Logs & CloudWatch Logs Insights

| Log Source | Stored In | Forensic Questions Answered |
|---|---|---|
| **ALB Access Logs** | S3 (5m batches) | Did the timeout happen inside ALB (`request_processing_time`), TCP handshake (`target_processing_time = -1`!), or slow backend (`target_processing_time = 29.8s`)? Did ALB emit 502 or the target container (`elb_status_code` vs `target_status_code`)? |
| **AWS WAF Logs** | S3 / CW Logs | Why was IP `203.0.113.9` blocked (`terminatingRuleId`), which rule matched, and are real users hitting false-positive SQLi blocks? *(Redact `Authorization`/`Cookie` headers!)* |
| **VPC Flow Logs** | CW Logs / S3 | Accepted vs. Rejected traffic at the ENI layer—critical for diagnosing **Security Group / NACL silent drops** (`REJECT`), NAT Gateway spikes, or crypto-miner outbound C2 exfiltration! |
| **CloudTrail** | S3 (WORM) | Who modified a Security Group rule, deleted a KMS grant, or forced an ECS service update at 03:12 AM? |

**CloudWatch Logs Insights Query (Slowest Endpoints Breakdown)**:
```sql
fields @timestamp, method, path, status_code, duration_ms, request_id
| filter status_code >= 500 or duration_ms > 1000
| stats count() as hits, avg(duration_ms) as avg_ms, pct(duration_ms, 95) as p95_ms by path, status_code
| sort hits desc
| limit 20
```

---

## Part 5: On-Call Alert Design, Incident Command, Runbooks, 6 Triage Playbooks & Packet Debugging

### 5.1 Symptom-Based Alerting & Severity SLAs

Page on **User Symptoms** (High 5XX rate, Checkout latency SLO burn, Dead SQS workers, Aurora disk $< 10\%$ free), **NOT** transient Causes (temporary 80% CPU while serving fast 20ms responses—route non-urgent warnings to `#infra-warnings` Slack ticket queue!).

| Severity | Meaning & Customer Impact | Initial Ack SLA | Escalation & Artifacts Required |
|---|---|---|---|
| **SEV-1 (P1)** | Full prod outage, active financial corruption, or security breach. | **$\le 5\text{ mins}$ (Phone Page)** | Dedicated War Room; 15-min stakeholder status updates; mandatory Blameless Postmortem within 48h. |
| **SEV-2 (P2)** | Major feature degraded or failover running on reduced redundancy. | **$\le 15\text{ mins}$ (Page)** | Slack incident channel + Jira tracker; Postmortem required. |
| **SEV-3 (P3)** | Minor non-critical job delay or single staging failure. | Next business hour | Slack ticket / Backlog triage. |
| **SEV-4 (P4)** | Informational threshold (cert expiring in 25d, 70% disk warning). | Weekly review | Automated ticket / Runbook cleanup. |

### 5.2 ICS Incident Command & Copy-Ready Templates

During SEV-1 outages, **never let 6 engineers randomly restart containers without coordination**. Assign three clear roles:
1. **Incident Commander (IC)**: Owns overall strategy, assigns debugging tracks, declares severity—**never touches the terminal directly** so they maintain tunnel-vision immunity.
2. **Operations / Tech Lead**: Runs diagnostics, applies mitigations, executes rollbacks.
3. **Communications Lead**: Updates internal Slack/Execs and external Statuspage every 15–30 minutes and logs timeline events.

#### Production Runbook Template (`docs/runbooks/ALB_5XX_Spike.md`)
```markdown
# Runbook: Prod API 5XX Spike (Alarm: prod-api-5xx-spike)
- **Severity**: SEV-1 if 5XX > 2% for 5m | **Owner**: Platform SRE
- **Probable Causes**: Recent ECS deploy regression, Aurora lock exhaustion, OOM Task restarts.
- **Immediate Triage (First 3 Minutes)**:
  1. Check last deployment timestamp: `aws ecs describe-services --cluster prod --services api`
  2. Check ALB Target Health & UnHealthyHostCount.
  3. Run Logs Insights query on `/ecs/prod/arth-api` filtering `level = "ERROR"`.
- **Fast Mitigation (Recover Users Before Deep RCA)**:
  - If regression correlates within 30 mins of deploy -> Roll back ECS Service immediately:
    `aws ecs update-service --cluster prod --service api --task-definition arth-api:<PREV_REV> --force-new-deployment`
- **Escalation**: If DB lock/disk saturation, page DBA/On-Call Secondary.
```

#### Blameless Postmortem & 5-Whys Template
Assume every engineer showed up trying to do good work; **fix broken guardrails, not people!**
- **Incident Summary & Impact**: Start/End UTC, Duration, % users failed, SLO budget consumed.
- **Exact Timeline (UTC)**: Detection $\to$ Ack $\to$ Mitigation $\to$ Full Recovery.
- **Root Cause (5 Whys)**: *(Example: Why 502s? $\to$ Migrations dropped column $\to$ Why? No backward-compat check $\to$ Why didn't CI catch it? Migration linter didn't flag `DROP COLUMN` $\to$ Fix: Enforce Expand-Contract linter in CI!)*
- **Action Items**: Strictly assigned Owner + Ticket ID + Due Date (prevent repeat class of failure).

---

### 5.3 The 6 Must-Know AWS Production Failure Triage Playbooks

Memorize the exact diagnostic signals and fixes for every single one of these scenarios:

| Failure Scenario | Exact Diagnostic Commands / Metrics to Check | Common Root Causes & Exact Remediation |
|---|---|---|
| **1. ECS Task Repeatedly Restarting (`PENDING -> STOPPED`)** | `aws ecs describe-tasks --cluster prod --tasks <ARN> --query "tasks[0].{StoppedReason:stoppedReason,Containers:containers[*].{Name:name,Exit:exitCode,Reason:reason}}"` + CloudWatch Log stream. | **Exit Code `137`**: `SIGKILL` from **OOM Killer** (`MemoryUtilization` hit 100%) OR slow graceful shutdown exceeding `stopTimeout` without `initProcessEnabled`. **Exit Code `1`**: Env var missing / Python import crash. **`ResourceInitializationError`**: Task Execution Role lacks `ecr:BatchGetImage`, `secretsmanager:GetSecretValue`, or `kms:Decrypt`, OR private subnet has no NAT/VPC endpoint! **ALB Health Check Fail**: Wrong container port or `/healthz` redirects 301 HTTP $\to$ HTTPS instead of returning `200`. |
| **2. ALB Returning `502 Bad Gateway` vs. `504 Gateway Timeout`** | Query ALB Access Logs (`elb_status_code`, `target_status_code`, `target_processing_time`) + Target Health. | **ALB `502` (`target_status_code = -` or app crash)**: Container crashed mid-request (`OOM`), malformed HTTP response headers, **OR Keep-Alive race condition** (`app keepAliveTimeout < ALB 60s idle_timeout`—always set Gunicorn/Uvicorn/Node keep-alive to `65s–75s`!). **ALB `504`**: Either (a) Target Security Group blocked ALB $\to$ Task port (`target_processing_time = -1`, TCP SYN dropped!) OR (b) Slow DB query held response past ALB idle timeout (`60s`). |
| **3. High CPU or Memory Utilization Spike** | Prometheus `container_memory_working_set_bytes` / `node_cpu_seconds_total` + Python/Node profiler / `/metrics`. | Check whether traffic surged (`RequestCount` rose linearly $\to$ scale ECS desired count/CPU) vs. non-linear runaway (infinite retry loop, regex DoS, unclosed DB cursors/ORM query accumulation). Watch **Disk/Memory OOM** separately (`Exit 137`). |
| **4. Increased API p95/p99 Latency (No 5XX Yet)** | X-Ray / OTel Trace Waterfall + RDS Performance Insights (`DBLoad`). | Trace splits into App CPU vs. Downstream wait: look for **N+1 SQL queries**, missing DB B-Tree indexes (`Seq Scan`), **DB lock contention**, cache stampede (Redis miss storm), or upstream synchronous API slowdowns triggering thread exhaustion. |
| **5. Failed Database Connections (`Connection refused` / `too many clients`)** | Check Aurora `DatabaseConnections`, `CPUUtilization`, RDS Proxy `ClientConnections` + App logs. | **Timeout connecting**: SG rule missing (`ECS_SG` not whitelisted on `DB_SG:5432`) or wrong subnet route. **`FATAL: sorry, too many clients already`**: ECS autoscaled past `max_connections` without RDS Proxy/PgBouncer! **`password authentication failed`**: Secrets Manager rotated secret and app cached stale password in memory without refresh-on-auth-error retry. |
| **6. Unusual Outbound Network Traffic Surge (Security / FinOps Alert)** | Query **VPC Flow Logs** (`action = ACCEPT` sorted by `bytes` + `dstaddr`) + **GuardDuty** + NAT GW `BytesOutToDestination`. | Check whether legitimate S3/ECR traffic exited through **NAT Gateway** instead of free S3 **Gateway VPC Endpoint** (`BytesOut` + massive NAT data processing bill!), OR compromised container running C2 beacon / crypto-miner / data exfiltration (`GuardDuty CryptoCurrency` finding $\to$ immediately isolate task SG to `Deny All`, snapshot logs, revoke IAM role!). |

---

### 5.4 Deep Packet Debugging: Life of a Packet (`Rabbit Hole 01`)

When network packets vanish silently inside containers, VPCs, or ALBs, use the kernel packet path (`veth` $\to$ Bridge $\to$ `iptables MASQUERADE` $\to$ ENI):

```mermaid
flowchart LR
    App["Container App (eth0: 172.17.0.2)<br>Container netns"] -->|"veth pair"| Br["Host Linux Bridge (docker0)<br>Host netns"]
    Br -->|"iptables POSTROUTING MASQUERADE<br>(Rewrites Src IP -> Host ENI IP)"| ENI["Host eth0 (10.0.10.42)<br>-> VPC SG / NACL -> NAT/IGW"]
```

Four Low-Level Kernel Network Traps SREs Diagnose in Seconds:
1. **`nf_conntrack` Table Full (Silent Dropped Packets)**: Stateful NAT (`MASQUERADE`) and Security Groups track connections in `nf_conntrack`. Under DDoS or tight microservice chatter, if `/proc/sys/net/netfilter/nf_conntrack_count` reaches `nf_conntrack_max`, the kernel silently drops incoming/outgoing SYN packets with **zero CPU spike**! Diagnose via `dmesg | grep nf_conntrack: table full` and inspect `conntrack -S`.
2. **PMTUD ICMP Black Hole (Small pings pass, large TLS/JSON payloads hang!)**: Standard Ethernet MTU is `1500` bytes; VPN/VXLAN overlays reduce tunnel MTU (e.g. `1420` or `9001` jumbo frames vs internet `1500`). If intermediate firewalls drop `ICMP Type 3 Code 4 (Fragmentation Needed)` packets when the `DF` (Don't Fragment) bit is set, TCP handshakes succeed (`60B` SYN) while actual TLS certificates or big JSON payloads stall silently! Fix with `tcpdump` inspecting DF+ICMP or MSS clamping (`1360`–`1400`).
3. **DNS `ndots:5` Latency Amplification**: On Alpine/musl (`resolv.conf` `options ndots:5`), querying an FQDN with fewer than 5 dots (`api.github.com` has 2 dots) triggers **up to 4–8 useless DNS lookups across local search domains** (`api.github.com.svc.cluster.local`, `.cluster.local`, etc.) before appending a trailing root dot—multiplying CoreDNS/Route 53 load 5x unless you keep `ndots:2` or trailing dots cleanly!
4. **Live Packet Capture Commands**:
   ```bash
   ss -tulnpa                      # Check listening sockets, PIDs, and Recv-Q / Send-Q backlogs
   curl -v --trace-time https://api.arth.example/healthz  # Split DNS vs TCP vs TLS vs TTFB timings
   sudo tcpdump -nn -i any host 10.0.10.42 and port 5432  # Watch real SYN / SYN-ACK / RST packets
   ```

---

## Part 6: Cloud FinOps Engineering & Exact Cost Drivers

Cloud cost is a core operational reliability metric: runaway CloudWatch ingestion or unoptimized NAT transfer silently burns startup runway. FinOps operates as an ongoing loop: **Inform** (Tagging + Visibility) $\to$ **Optimize** (Right-sizing + Architecture) $\to$ **Operate** (Budgets + Anomaly Guardrails).

### 6.1 The Big AWS Cost Drivers & Exact Numbers to Know

| Cost Driver | Exact Mechanism & Pricing Baseline | High-Impact Architectural Fix (Saves 40%–95%) |
|---|---|---|
| **NAT Gateway** | **\$0.045/hour** (~\$32.40/mo per AZ **even at 0 traffic!**) + **\$0.045 per GB** processed. Multi-AZ = \$97/mo idle! | Deploy **Free S3 & DynamoDB Gateway VPC Endpoints** immediately! Pulling gigabytes of Docker layers or ML datasets from S3/ECR through NAT Gateway incurs massive data-processing fees; **Gateway Endpoints cost \$0.00**. In Dev/Staging, use 1 shared NAT GW (or `fck-nat` EC2 instance). |
| **CloudWatch Logs Ingestion** | **\$0.50 per GB ingested** + \$0.03/GB/mo archived forever by default! Verbose `DEBUG` JSON logging or VPC Flow Logs into CW Logs easily costs more than compute. | Set **Retention (`14–30 days`)** via OpenTofu (never infinite!), turn off `DEBUG` logs in prod, sample noisy 200 OK ALB health checks, and ship bulky audit/Flow Logs **directly to S3** instead of CloudWatch Logs! |
| **ECS & Fargate Compute** | Pay per allocated vCPU-hour + GB-hour regardless of CPU actually used (~$0.04048$/vCPU-hr + $0.004445$/GB-hr `us-east-1`). | Use **ARM64 Graviton** (~20% cheaper), tune task sizes accurately (don't run idle `4 vCPU` dev tasks), run **`FARGATE_SPOT`** (up to **70% off**) for stateless SQS workers & staging, and buy **Compute Savings Plans** for predictable prod baseline. |
| **Aurora PostgreSQL Storage & I/O** | **Aurora Standard**: Lower storage (`$0.10/GB`) + compute, **PLUS \$0.20 per million I/O requests** (can dwarf compute cost under heavy polling!). **Aurora I/O-Optimized**: +30% higher compute/storage rate, **\$0.00 I/O request fees**. | Rule of Thumb: **If your monthly I/O charges exceed 25% of total Aurora spend, switch cluster billing to Aurora I/O-Optimized instantly** (instant 30–50% bill drop!). Stop staging Aurora instances overnight/weekends or run Serverless v2 (scales down to 0.5 ACU). |
| **Cross-AZ Data Transfer** | **\$0.01/GB out + \$0.01/GB in = \$0.02/GB** every time an ECS Task in `az-a` queries a Redis node or RDS Reader in `az-b`! | Enable **AZ-local routing** (`Topology Aware Routing`) or read-local replicas when transferring gigabytes of cache/DB rows internally. |
| **Zombie Resources** | Unattached `gp3`/`gp2` EBS volumes left behind after pod/EC2 termination, orphaned Elastic IPs (**\$0.005/hr = \$3.60/mo every hour unattached**), un-expired ECR old images, forgotten Load Balancers (`$16–$22/mo` each). | Enforce **ECR Lifecycle Policies** (keep last 10–20 images only), nightly teardown automation for staging/sandbox (`cloud-sweep.sh`), and automated **AWS Budgets + Cost Anomaly Detection**. |

### 6.2 FinOps Math: S3 Glacier 95% Cost Savings Calculation
Storing 100 TB of compliance logs in `S3 Standard` vs. automated Lifecycle Tiering:
- `100 TB` in `S3 Standard` (`$0.023 / GB`) $\approx$ **\$2,300 / month**.
- Transitioning logs cleanly to `Glacier Deep Archive` (`$0.00099 / GB`) drops the bill to **\$99 / month**—a **95.7% cost reduction** with zero manual intervention!

### 6.3 Cost Explorer, AWS Budgets & Cost Anomaly Detection (HCL)

- **Cost Explorer**: Groups historical & 12-month forecasted spend by **Service**, **Linked Account**, **Usage Type** (spot `NatGateway-Bytes` vs `BoxUsage`), and **Cost Allocation Tags** (`env=prod`, `team=core`, `service=api`).
- **AWS Budgets**: Proactive alerts hitting **50%, 80%, 100% Actual AND Forecasted** spend (triggers SNS/Slack/automated Lambda quarantine).
- **Cost Anomaly Detection (ML)**: Catches sudden spend velocity *before* the end of the month—e.g., an infinite recursive Lambda loop burning \$400 in 4 hours won't wait until an absolute monthly threshold breaks:

```hcl
resource "aws_ce_anomaly_monitor" "service_monitor" {
  name              = "arth-aws-service-anomaly-monitor"
  monitor_type      = "DIMENSIONAL"
  monitor_dimension = "SERVICE"
}

resource "aws_ce_anomaly_subscription" "slack_email_alert" {
  name      = "arth-daily-anomaly-alerts"
  frequency = "DAILY"

  monitor_arn_list = [aws_ce_anomaly_monitor.service_monitor.arn]

  subscriber {
    type    = "EMAIL"
    address = "finops-alerts@arth.example"
  }

  threshold_expression {
    dimension {
      key           = "ANOMALY_TOTAL_IMPACT_ABSOLUTE"
      values        = ["25.0"] # Alert immediately if unexpected delta > $25
      match_options = ["GREATER_THAN_OR_EQUAL"]
    }
  }
}
```

---

## Part 7: Incremental Monitoring Config Ladder + Labs 08, 09 & 11

### 7.1 Incremental Prometheus & Alertmanager Config Exercise

#### Level 1: Basic `prometheus.yml` Scraping Self & Node Exporter
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

#### Level 2: Production `alert_rules.yml` With `for:` Flap Suppression & Runbook Annotations
Matches [alert_rules.yml](file:///c:/Users/navde/Desktop/ubiquitous-adventure/Cloud%20and%20DevOps/08%20-%20Monitor/code/lab08-09-monitoring/alert_rules.yml):
```yaml
groups:
  - name: InfrastructureAlerts
    rules:
      - alert: HostHighCpuLoad
        expr: (100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)) > 80
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Host high CPU load detected on {{ $labels.instance }}"
          description: "CPU load has remained above 80% for more than 1 minute."

      - alert: HostLowMemory
        expr: ((node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100) < 15
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Host running out of physical memory on {{ $labels.instance }}"
          description: "Available physical memory is below 15%."

      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Target service down: {{ $labels.instance }}"
          description: "Prometheus failed to scrape endpoint {{ $labels.instance }} for > 1 minute."
```

#### Level 3: Production `prometheus.yml` With AWS EC2 Service Discovery (`ec2_sd_configs`), Relabeling & Alertmanager
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: "arth-prod-ap-south-1"

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: "ecs_or_ec2_dynamic_targets"
    ec2_sd_configs:
      - region: ap-south-1
        port: 9100
        filters:
          - name: "tag:Environment"
            values: ["production"]
    relabel_configs:
      - source_labels: [__meta_ec2_tag_Name]
        target_label: instance_name
      - source_labels: [__meta_ec2_availability_zone]
        target_label: az
```

---

### 7.2 Lab 08 & Lab 09: Prometheus, Node Exporter, Alerting & Grafana Dashboards

**Code Location:** [docker-compose.yml](file:///c:/Users/navde/Desktop/ubiquitous-adventure/Cloud%20and%20DevOps/08%20-%20Monitor/code/lab08-09-monitoring/docker-compose.yml)  
**Cost:** \$0.00 (100% Local Docker Stack)

```mermaid
sequenceDiagram
    autonumber
    participant User as Engineer Browser
    participant Grafana as Grafana (:3000)
    participant Prom as Prometheus (:9090)
    participant NE as Node Exporter (:9100)

    Prom->>NE: 1. HTTP GET /metrics every 15s
    NE-->>Prom: 2. Linux /proc CPU, RAM, Disk, Network counters
    User->>Grafana: 3. Open Dashboard (Auto-Refresh 5s)
    Grafana->>Prom: 4. Execute PromQL Query (rate / MemAvailable)
    Prom-->>Grafana: 5. JSON Time-Series Vectors
    Grafana-->>User: 6. Render Gauges & Graphs
```

#### Step 1: Launch Monitoring Stack (`Prometheus` + `Node Exporter` + `Grafana`)
```bash
cd "Cloud and DevOps/08 - Monitor/code/lab08-09-monitoring"
docker compose up -d
docker compose ps
```
Verify raw Node Exporter exposition format:
```bash
curl -s http://localhost:9100/metrics | grep -E "node_cpu_seconds_total|node_memory_MemAvailable" | head -n 10
```

#### Step 2: Inspect Targets & Execute 4 Essential PromQL Queries
1. Open `http://localhost:9090` $\to$ **Status $\to$ Targets**: verify both `prometheus` and `node_exporter` show **`UP`**.
2. Execute in **Graph** tab:
   - **Memory Used (%)**: `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100`
   - **CPU Utilization (%)**: `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)`
   - **Root Filesystem Free (%)**: `(node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100`
   - **Network Receive Throughput (Bytes/sec)**: `rate(node_network_receive_bytes_total{device!~"lo|veth.*"}[1m])`

#### Step 3: Trigger & Verify Real `ServiceDown` Alert Transition
1. Open `http://localhost:9090/alerts`—confirm `ServiceDown`, `HostHighCpuLoad`, and `HostLowMemory` are Green (`INACTIVE`).
2. Simulate target failure:
   ```bash
   docker compose stop node-exporter
   ```
3. Watch `ServiceDown` (`expr: up == 0`, `for: 1m`):
   - **0–15s**: Turns **Yellow (`PENDING`)** (`up == 0` detected, waiting for 1-minute flap timer).
   - **After 60s**: Turns **Red (`FIRING`)**!
4. Recover:
   ```bash
   docker compose start node-exporter
   ```
   Wait 15–30s $\to$ `ServiceDown` clears cleanly to **Green (`INACTIVE`)**.

#### Step 4: Configure Grafana (`Lab 09`) & Import Dashboard `1860`
1. Open `http://localhost:3000` (login: `admin` / `admin`).
2. **Connections $\to$ Data sources $\to$ Add data source $\to$ Prometheus**:
   - **URL**: `http://prometheus:9090` *(Docker Compose internal DNS name—NOT `localhost`!)*
   - Click **Save & test** (`Data source is working`).
3. **Build 4 Custom Panels**:
   - *Panel 1 (Gauge — Memory %)*: `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100` (Thresholds: Green `0`, Yellow `70`, Red `85`).
   - *Panel 2 (Stat — Uptime Status)*: `up{job="node_exporter"}` (Value mappings: `1` = `ONLINE`, `0` = `OFFLINE`).
   - *Panel 3 (Time Series — CPU %)*: `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)`.
   - *Panel 4 (Bar Gauge — Disk Free %)*: `(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"}) * 100`.
4. **Enterprise Shortcut (Import Dashboard ID `1860`)**:
   - **Dashboards $\to$ New $\to$ Import** $\to$ enter **`1860`** (*Node Exporter Full*) $\to$ **Load** $\to$ pick Prometheus data source $\to$ **Import**.
5. **Teardown**: `docker compose down -v` when finished.

---

### 7.3 Lab 11: AWS Cost Explorer, Zero-Spend Budgets & FinOps Audit Automation

#### Step 1: Cost Explorer Spend Forensics (AWS Console)
Open **AWS Billing and Cost Management $\to$ Cost Explorer**:
1. Set Date Range: `Last 3 Months`, Granularity: `Monthly` / `Daily`.
2. **Group by $\to$ `Service`**, then switch **Group by $\to$ `Usage Type`** to isolate hidden culprits like `DataTransfer-Out-Bytes` vs `NatGateway-Bytes` vs `CW:PutLogEvents`.
3. Inspect **Free Tier Usage** dashboard verifying zero services sit above 85%.

#### Step 2: Provision Automated \$5.00 Budget via AWS CLI (`budget.json` & `notifications.json`)
Create `budget.json`:
```json
{
  "BudgetName": "INT378-Student-ZeroCost-Guardrail",
  "BudgetLimit": { "Amount": "5.0", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST",
  "CostTypes": { "IncludeTax": true, "IncludeSubscription": true, "UseBlended": false }
}
```
Create `notifications.json` (alerts at **50% Actual** and **80% Forecasted** spend):
```json
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 50,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "YOUR_EMAIL@example.com" }]
  },
  {
    "Notification": {
      "NotificationType": "FORECASTED",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 80,
      "ThresholdType": "PERCENTAGE"
    },
    "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "YOUR_EMAIL@example.com" }]
  }
]
```
Deploy via CLI:
```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws budgets create-budget \
  --account-id "$ACCOUNT_ID" \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json

aws budgets describe-budgets --account-id "$ACCOUNT_ID" --output table
```

#### Step 3: Run `finops-audit.sh` to Hunt Zombie Resources
```bash
#!/bin/bash
echo "=== 1. Running EC2 Instances ==="
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,Tags[?Key=='Name'].Value|[0]]" --output table

echo "=== 2. Unattached Zombie EBS Volumes (Costing Monthly Fee!) ==="
aws ec2 describe-volumes --filters "Name=status,Values=available" \
  --query "Volumes[*].[VolumeId,Size,VolumeType]" --output table

echo "=== 3. Unattached Zombie Elastic IPs (\$0.005/hr Charge!) ==="
aws ec2 describe-addresses --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table

echo "=== 4. NAT Gateways (Active \$0.045/hr Drain!) ==="
aws ec2 describe-nat-gateways --filter "Name=state,Values=available" \
  --query "NatGateways[*].[NatGatewayId,SubnetId]" --output table
```

#### Step 4: Clean Up Lab 11 Budget Artifacts
```bash
aws budgets delete-budget --account-id "$ACCOUNT_ID" --budget-name "INT378-Student-ZeroCost-Guardrail"
rm -f budget.json notifications.json
```

---

## Part 8: Stage 08 High-Yield Interview & Viva Voce Q&A

1. **Why can't AWS CloudWatch show EC2 Memory (RAM) utilization or Disk Free (%) without installing an agent?**
   - *Answer*: The cloud hypervisor sits outside the VM and never inspects guest virtual memory pages due to tenant privacy isolation—it only observes physical CPU cycles, PCIe disk IOPS, and network packet bytes. Reading `MemAvailable` or `df` percentages requires an in-guest daemon reading `/proc/meminfo` (`CloudWatchAgentServerPolicy` or Node Exporter).
2. **What causes a "Cardinality Explosion" in Prometheus, and how do you fix it cleanly?**
   - *Answer*: Placing unbounded high-cardinality data (`user_id`, `email`, `request_id`, `ip`) inside metric labels creates millions of distinct time-series tracked in RAM (`product of all label cardinalities`), causing Prometheus OOM kills (`Exit 137`). Keep metrics strictly bounded (`env`, `method`, `status_code`, `path_template`) and push per-user IDs into Structured Logs or OpenTelemetry Traces!
3. **Why must Grafana inside `docker-compose.yml` point to `http://prometheus:9090` instead of `http://localhost:9090`?**
   - *Answer*: Inside Grafana's isolated network namespace, `localhost` resolves to the Grafana container itself, causing `connection refused`. Docker Compose's embedded DNS resolves service name `prometheus` to the Prometheus container's bridge IP.
4. **How do you build monitoring that pages engineers for real production failures without alert fatigue?**
   - *Answer*: (1) **Alert on user symptoms, not transient causes** (SLO error/latency impact rather than isolated CPU blips); (2) Use **Multi-Window Burn-Rate alerts** (`14.4x` 1h + 5m, `6x` 6h + 30m) or `M-of-N` evaluation (`2 of 3 periods`) + Prometheus `for:` timers to suppress 30-second blips; (3) Correlate infrastructure anomalies via **Composite Alarms**; (4) Attach every paging alert directly to a tested **Runbook**.
5. **Walk me through debugging an ECS service where the ALB suddenly returns `502 Bad Gateway` vs. `504 Gateway Timeout`.**
   - *Answer*: First check **ALB Access Logs**: in `502`, inspect `target_status_code` (`-` means TCP reset mid-flight: container OOM-killed `Exit 137` OR **keep-alive timeout mismatch** where Python/Node closed an idle connection before ALB's 60s timeout). In `504`, `target_processing_time = -1` indicates a **Security Group/NACL blocked ALB $\to$ Task TCP SYN**, whereas `target_processing_time = 60.0s` indicates downstream DB lock/slow query starvation.
6. **You open the AWS bill and see NAT Gateway charges jumped by \$800 this month. What caused it and how do you eliminate it permanently in 5 minutes?**
   - *Answer*: Private ECS tasks pulling Docker layers from ECR/S3 or downloading/uploading bulk files to S3 traversed the NAT Gateway (`\$0.045/GB`), because ECR/S3 endpoints sit outside the VPC by default. Create a **Free S3 Gateway VPC Endpoint** attached to the private route tables (re-routes all S3 + ECR layer downloads off the NAT Gateway at \$0.00 data processing!).
7. **When should you switch an Aurora PostgreSQL cluster from Aurora Standard to Aurora I/O-Optimized?**
   - *Answer*: When monthly I/O request charges (`\$0.20/million IOs`) exceed **~25% of total Aurora database spend**—typical for high-throughput OLTP ledgers, heavy queueing tables, or analytical polling—since I/O-Optimized eliminates I/O fees completely for a flat ~30% compute/storage trade-off.
8. **Explain `rate()` vs. `irate()` and why histograms beat summaries in microservice clusters.**
   - *Answer*: `rate([5m])` computes smooth per-second averages across the entire 5m window (safe for alerting/dashboards), while `irate([1m])` uses only the last two samples (extremely spiky). **Histograms** count requests in cumulative `_bucket` counters that aggregate accurately across 20 pods via `histogram_quantile(0.95, sum by (le) (rate(...)))`; **Summaries** compute quantiles locally on one instance and cannot mathematically be averaged across containers.
9. **What is the role of Thanos in multi-cluster Prometheus deployments?**
   - *Answer*: Prometheus alone stores short local retention (15d) on one node. **Thanos Sidecar** uploads 2-hour TSDB blocks to S3 for multi-year retention, **Store Gateway** serves those historical S3 blocks, and **Thanos Querier** provides a unified global PromQL query endpoint that automatically deduplicates HA Prometheus pairs.
10. **What do `nf_conntrack` exhaustion and PMTUD ICMP Black Holes look like in real production outages?**
    - *Answer*: When `nf_conntrack` hits max on a NAT/worker node, new packets drop silently with zero CPU load (`dmesg | grep table full`). In a PMTUD black hole (firewall blocks `ICMP Type 3 Code 4` when `DF` bit is set), small TCP SYN/ping checks succeed while larger TLS certificates or HTTP payloads hang indefinitely!
