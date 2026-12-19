---
title: "Blog 3 - Serverless Cost & Lessons"
date: 2026-12-09
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Why do CloudWatch and CloudFront account for 85% of a Lambda AI application’s estimated cost?

> **Trần Văn Tưởng** · [Original AWS Study Group post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375318319899793/)
>
> **Public Estimate:** [AWS Pricing Calculator ($3.20/month)](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) · **Source Code:** [toane54111/Wirefire_Detect](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

![Serverless Scale-to-Zero Cost Guardrails and FinOps Architecture on AWS](/images/3-BlogsPosted/blog3_cost_optimization_architecture.png)

---

### 1. Workload and cost assumptions

We estimated 100 Sentinel-2 scenes per month in Singapore, averaging 15 seconds per scene on a 3,008 MB Lambda worker, with 10 GB outbound through CloudFront. The GPU comparison assumes a server running continuously for the whole month. The two scenarios have different utilization and billing models.

| Deployment Model (`ap-southeast-1`) | Compute & Network Footprint | Estimated Monthly Cost | Production Reality |
| :--- | :--- | :--- | :--- |
| **Always-on EC2 GPU** | `g4dn.xlarge` + NAT Gateway + RDS | About USD 440–485 | Illustrative monthly cost for the assumed configuration |
| **Serverless Scale-to-Zero (List Price)** | [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) (100 scenes/mo + 1 GB headroom on S3/ECR/DDB) | **$3.20 / month** (`$38.40 / year`) | Zero EC2, zero NAT Gateway (`$0`), zero idle RDS |

At 100 scenes per month, CloudWatch (USD 1.47) and CloudFront (USD 1.26) account for **USD 2.73 of USD 3.20, or 85.3%**. The remaining services total USD 0.47. The [December 1 estimate](/attachments/budget_estimation.pdf) assumes 10 GB of outbound traffic and 50,000 HTTPS requests for the frontend. Since images go directly to S3, actual frontend traffic is worth checking against that assumption.

At the time of the AWS Budgets screenshot, the account showed USD 0.00 incurred and a USD 0.15 forecast for the month. The forecast reflected account usage during that period. The USD 3.20 estimate used the workload we entered in AWS Pricing Calculator.

---

### 2. Three Cost & Operations Guardrail Pillars (Steps 1 → 6)

#### Pillar 1 — Compute & Traffic Guardrails (Zero Idle Cost)
* **Step (1) — Ingress Rate Limiting:** **HTTP API Gateway** enforces Stage Throttling (`10 req/s`, `burst=20`) to block abusive traffic before heavy workloads reach the queue.
* **Step 2.** Set `MaximumConcurrency=2` on the SQS event source mapping to limit concurrent worker invocations. Adjusting the stride and ONNX Runtime settings shortened processing. We use configured memory and `Billed Duration` to estimate Lambda costs. The separate SQS setting `maxReceiveCount` controls how many times a message can be received before moving to the DLQ.

#### Pillar 2 — Automated Storage Lifecycle & Retention (Zero Storage Bloat)
Synchronized cleanup policies across all 4 storage layers prevent silent bill creep:
* **Amazon S3 Lifecycle (`iam/s3-lifecycle-uploads.json`):** Automatically expires raw `uploads/` after **1 day** and processed `results/` after **7 days**.
* **Amazon DynamoDB (On-Demand):** Enables **7-day TTL** for zero-cost background expiration of old job records.
* **Amazon ECR Lifecycle:** Retains at most the **2 newest container images** (`583 MiB` each), pruning stale pushes automatically.
* **Amazon CloudWatch Logs:** Caps log retention at **14 days** instead of default `Never Expire`.

```json
{
  "Rules": [
    {
      "ID": "ExpireRawUploadsAfter1Day",
      "Status": "Enabled",
      "Filter": { "Prefix": "uploads/" },
      "Expiration": { "Days": 1 }
    },
    {
      "ID": "ExpireProcessedResultsAfter7Days",
      "Status": "Enabled",
      "Filter": { "Prefix": "results/" },
      "Expiration": { "Days": 7 }
    }
  ]
}
```

#### Pillar 3 — Fault Isolation (DLQ) & Real-Time Ops / Budget Monitoring
* **Step (3) — Poison-Pill Isolation:** Corrupted or 3-band inputs fail validation in `0.20s`, emit `InvalidImageCount` (guarded by `receive_count == 1` against retry double-counting), and isolate into **Amazon SQS DLQ** (`wildfire-inference-dlq`) instead of burning Lambda retries forever.
* **Steps (4) & (5) — Automated Ops Alerts:** **CloudWatch Alarms** (`WildfireInferenceDLQNotEmpty`, `WildfireWorkerErrors`) publish immediate alerts via **Amazon SNS** (`wildfire-ops-alarm-topic`) to the operations email inbox.
* **Step 6.** AWS Budgets emails the team when actual spending exceeds 80% of the USD 5 monthly budget, a threshold of USD 4. Billing data can lag and resources continue to run after the alert.

---

### 3. Five Field Troubleshooting Lessons From `ap-southeast-1`

1. **`python:3.11` (AL2) Triggering NumPy 2.x Source Builds:** Legacy AL2 (`glibc 2.26`) lacks matching prebuilt wheels, failing with missing `cc`. **Fix:** Upgrade to `public.ecr.aws/lambda/python:3.12` (AL2023) with `--only-binary=:all:`.
2. **Missing `libexpat.so.1` for `rasterio`/GDAL:** Minimal AL2023 omits `expat` and `libgomp`. **Fix:** Run `dnf install -y libgomp expat` and add a build-time smoke check `RUN python3 -c "import rasterio, onnxruntime, worker_handler"` inside `Dockerfile`.
3. **10s Lambda INIT Timeout & `3,008 MB` OOM:** Eagerly loading two ONNX models at module import with default CPU arenas exceeded `3,008 MB`. **Fix:** Lazy-load sessions inside `handler()`, set `enable_cpu_mem_arena = False`, and batch 4 patches → INIT dropped to **`1.77s`** and peak RAM stabilized at **`1,495–1,676 MB`**.
4. **S3 `HTTP 307 Temporary Redirect` on Newly Created Buckets:** Default `boto3.client("s3")` generates global hostnames during the first 24 hours, breaking 24–60 MB browser/TLS `PUT` uploads. **Fix:** Explicitly bind `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` and `Config(signature_version="s3v4")`.
5. **CloudFront account verification.** We encountered an account verification request while creating a distribution. We used Amplify to test the frontend in the meantime and later deployed CloudFront with OAC on a verified account.
