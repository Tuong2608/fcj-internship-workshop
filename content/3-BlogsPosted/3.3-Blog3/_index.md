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

![Sentinel-2 processing, dead-letter queue alerts and monthly AWS cost estimate](/images/3-BlogsPosted/blog3_cost_optimization_architecture.png)

*Figure 1. Of the estimated USD 3.20 per month, CloudWatch accounts for USD 1.47 (pink) and CloudFront for USD 1.26 (purple).*

---

### 1. Workload and cost assumptions

We estimated 100 Sentinel-2 scenes per month in Singapore, averaging 15 seconds per scene on a 3,008 MB Lambda worker, with 10 GB outbound through CloudFront. The GPU comparison assumes a server running continuously for the whole month. The two scenarios have different utilization and billing models.

| Deployment Model (`ap-southeast-1`) | Compute & Network Footprint | Estimated Monthly Cost | Production Reality |
| :--- | :--- | :--- | :--- |
| **Always-on EC2 GPU** | `g4dn.xlarge` + NAT Gateway + RDS | About USD 440–485 | Illustrative monthly cost for the assumed configuration |
| **Serverless Scale-to-Zero (List Price)** | [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) (100 scenes/mo + 1 GB headroom on S3/ECR/DDB) | **$3.20 / month** (`$38.40 / year`) | Zero EC2, zero NAT Gateway (`$0`), zero idle RDS |

At 100 scenes per month, CloudWatch (USD 1.47) and CloudFront (USD 1.26) account for **USD 2.73 of USD 3.20, or 85.3%**. The remaining services total USD 0.47. The [December 1 estimate](/attachments/budget_estimation.pdf) assumes 10 GB of outbound traffic and 50,000 HTTPS requests for the frontend. Since images go directly to S3, actual frontend traffic is worth checking against that assumption.

At the time of the AWS Budgets screenshot, the account showed USD 0.00 incurred and a USD 0.15 forecast for the month. The forecast reflected account usage during that period. The USD 3.20 estimate used the workload we entered in AWS Pricing Calculator.

![AWS Budgets showing actual spending, the December forecast and the email alert threshold](/images/5-Workshop/5.6-Monitoring-Testing/02_budget_monthly.png)

*Figure 2. The team set a monthly budget of USD 5 and an email alert for actual spending above USD 4 (80%).*

Billing data can lag. Resources continue to run after AWS Budgets sends the alert.

---

### 2. Managing costs and monitoring failures

#### Request rate and worker concurrency
* **Ingress Rate Limiting:** **HTTP API Gateway** enforces Stage Throttling (`10 req/s`, `burst=20`) to block abusive traffic before heavy workloads reach the queue.
* Set `MaximumConcurrency=2` on the SQS event source mapping to limit concurrent worker invocations. Adjusting the stride and ONNX Runtime settings shortened processing. We use configured memory and `Billed Duration` to estimate Lambda costs. The separate SQS setting `maxReceiveCount` controls how many times a message can be received before moving to the DLQ.

#### Alerts for messages in the dead-letter queue

In a test with a 3-band image instead of the required 12 bands, the worker detected the error in about 0.2 seconds. We recorded `InvalidImageCount` only on the first delivery (`receive_count == 1`). Once the receive count exceeds `maxReceiveCount`, SQS moves the message to `wildfire-inference-dlq`.

The bottom row of Figure 1 shows CloudWatch monitoring messages waiting in the DLQ. Both `WildfireInferenceDLQNotEmpty` and `WildfireWorkerErrors` send email alerts through the SNS topic `wildfire-ops-alarm-topic`.

![CloudWatch history for WildfireInferenceDLQNotEmpty](/images/5-Workshop/5.6-Monitoring-Testing/14_dlq_alarm_history.png)

*Figure 3. At 07:51:18 UTC on December 14, 2026, the DLQ alarm changed from **OK** to **In alarm** and CloudWatch successfully notified SNS.*

#### Data retention
We set a retention policy for each service.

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

![Two enabled S3 Lifecycle rules on the data bucket](/images/5-Workshop/5.3-Storage-Queue-Database/03_s3_lifecycle.png)

*Figure 4. The expiration periods are 1 day for `uploads/` and 7 days for `results/`. The original image may have expired by the time the team checks the DLQ.*

---

### 3. Five Field Troubleshooting Lessons From `ap-southeast-1`

1. **`python:3.11` (AL2) Triggering NumPy 2.x Source Builds:** Legacy AL2 (`glibc 2.26`) lacks matching prebuilt wheels, failing with missing `cc`. **Fix:** Upgrade to `public.ecr.aws/lambda/python:3.12` (AL2023) with `--only-binary=:all:`.
2. **Missing `libexpat.so.1` for `rasterio`/GDAL:** Minimal AL2023 omits `expat` and `libgomp`. **Fix:** Run `dnf install -y libgomp expat` and add a build-time smoke check `RUN python3 -c "import rasterio, onnxruntime, worker_handler"` inside `Dockerfile`.
3. **10s Lambda INIT Timeout & `3,008 MB` OOM:** Eagerly loading two ONNX models at module import with default CPU arenas exceeded `3,008 MB`. **Fix:** Lazy-load sessions inside `handler()`, set `enable_cpu_mem_arena = False`, and batch 4 patches → INIT dropped to **`1.77s`** and peak RAM stabilized at **`1,495–1,676 MB`**.
4. **S3 `HTTP 307 Temporary Redirect` on Newly Created Buckets:** Default `boto3.client("s3")` generates global hostnames during the first 24 hours, breaking 24–60 MB browser/TLS `PUT` uploads. **Fix:** Explicitly bind `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` and `Config(signature_version="s3v4")`.
5. **CloudFront account verification.** We encountered an account verification request while creating a distribution. We used Amplify to test the frontend in the meantime and later deployed CloudFront with OAC on a verified account.
