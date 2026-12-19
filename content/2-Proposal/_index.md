---
title: "Proposal"
date: 2026-12-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Serverless Geospatial AI & Automated Wildfire Early Warning Platform on Sentinel-2 Imagery
*An Event-Driven Scale-to-Zero AWS Architecture with ONNX Runtime (U-Net & UPerNet) and Baseline V3*

---

### 1. Executive Summary

Wildfires cause severe ecological, infrastructural, and human losses, yet delineating burned areas from 12-band Sentinel-2 L2A multispectral satellite imagery using traditional spectral indices (such as NBR/NDWI) frequently suffers from high false-positive rates over bare soil, urban surfaces, and water bodies. Conversely, hosting deep learning models on always-on 24/7 GPU instances incurs substantial infrastructure overhead (**~$384 – $440/month**), which is financially inefficient for sporadic satellite revisit cycles (every 5 days).

We deployed a service in `ap-southeast-1` to map **suspected burn scars** in 12-band Sentinel-2 L2A images. The Lambda worker runs Baseline V3, U-Net and UPerNet ResNet50. We exported the two neural networks to ONNX and packaged them with ONNX Runtime in a container image stored in Amazon ECR.

The browser uploads GeoTIFFs directly to S3 using presigned URLs. SQS queues the work, DynamoDB tracks each job and CloudWatch records failures. In `all` mode, the worker uses U-Net’s estimate to trigger an SNS notification at 10 ha or more. CloudFront serves the web interface from S3 through OAC. The notification prioritizes scenes for review. An active fire requires independent confirmation.

* **Live Demo (Amazon CloudFront + Private S3 OAC):** https://de8jw87y3dcyx.cloudfront.net
* **GitHub Source Repository:** https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy

#### Team contributions by work area

| Work area | Trần Quang Toản | Trần Văn Tưởng |
| :--- | :--- | :--- |
| **Image processing and visualization** | Prepared Sentinel-2 scenes, exported U-Net and UPerNet to ONNX and optimized tiling and CPU inference. | Built the map interface for comparing the original image with each model’s mask and reviewing burn area estimates and clusters. |
| **Uploads and results** | Implemented the API that creates jobs, signs S3 upload URLs and returns status and result links by `job_id`. | Connected the browser to the API, displayed upload progress and results, and configured CORS. |
| **AWS deployment** | Packaged the worker with Docker, pushed the image to ECR, configured Lambda and resolved initialization, memory and S3 redirect issues. | Configured IAM, S3, CloudFront OAC, SQS, the dead-letter queue and DynamoDB. Set up CloudWatch monitoring and SNS notifications. |
| **Testing and documentation** | Measured Lambda processing times, traced results by job ID, drew the architecture in draw.io and reviewed the lab commands. | Cross-checked the web interface against the AWS console, captured screenshots, prepared the cost estimate and documented deployment. |

Both members checked the three scenarios in [section 5.6](../5-workshop/5.6-monitoring-testing/). For each image, the team compared the web result with the job status, SNS notification or dead-letter queue record.

Team contacts are `tranquangtoandalat@gmail.com` (Toản) and `23110170@student.hcmute.edu.vn` (Tưởng).

---

### 2. Problem Statement

#### What’s the Problem?
1. **False positives in classical spectral baselines:** Rule-based NBR/NDWI thresholds frequently misclassify urban areas and dry bare soil as burned scars (on the zero-fire `EMSR214_AOI06_04` case study, Baseline V3 falsely flags **309.93 ha**).
2. **Cloud-ification bottlenecks for local Geospatial AI apps:**
   * Traditional Streamlit web apps require a 24/7 stateful WebSocket server, burning cloud credits while idle.
   * 12-band Sentinel-2 L2A GeoTIFF files typically range from **7 MB to 60+ MB**, exceeding **API Gateway's 10 MB payload limit** and **Lambda's 6 MB synchronous payload limit**.
   * `PyTorch` + `rasterio`/GDAL + multi-model weights far exceed standard **Lambda ZIP's 250 MB unzipped limit**.
3. **Lack of fault isolation and automated alerting:** Without asynchronous queuing, poison/corrupted inputs (e.g., 3-band RGB files instead of 12-band Sentinel-2) can stall processing, and rangers lack automated coordinate-linked wildfire alerts.

#### The Solution
We implement an **AWS Serverless Event-Driven Pipeline (`ap-southeast-1`)**:
* **CPU inference.** With identical tiling on EMSR239, each exported ONNX model reproduced its PyTorch mask. We kept FP32 weights, increased the stride from 128 to 240 pixels, batched up to four tiles, enabled `ORT_ENABLE_ALL` and disabled the CPU memory arena. Warm processing on EMSR239 and EMSR214 was about 3.1× and 3.6× faster, respectively.
* **Direct Large-File Ingestion via Regional S3 Presigned PUT:** API Gateway (HTTP API v2) + a lightweight Python 3.12 ZIP Lambda (`wildfire-api-handler`) issues regional SigV4 Presigned URLs (`s3.ap-southeast-1.amazonaws.com`) so browsers stream large `.tif`/`.tiff` files directly to `s3://<data-bucket>/uploads/`.
* **Asynchronous Decoupling & Fault Tolerance (SQS + DLQ):** S3 `ObjectCreated` events on `uploads/` (and sample triggers from the API) enqueue messages into `wildfire-inference-queue` consumed by `wildfire-inference-worker` (`BatchSize=1`, `MaximumConcurrency=2`). Invalid scenes fail 3-layer validation and redrive to `wildfire-inference-dlq` (`maxReceiveCount=2`), firing **CloudWatch Alarms**.
* **False-Positive-Resistant Early Warning:** U-Net burned area serves as the primary trigger for **Amazon SNS** (≥ 10 ha, idempotency-guarded via `alert_sent` and enriched with a Google Maps satellite link), keeping non-fire urban scenes below threshold (`EMSR214`: U-Net `7.34 ha < 10 ha`, UPerNet `0.00 ha` → zero false dispatch).

#### Benefits and Return on Investment (ROI)
* **Cost at the target workload.** AWS Pricing Calculator estimates USD 3.20 per month for 100 scenes. Our comparison assumes about USD 440 per month for an always-on EC2 GPU instance and database. The difference depends on configuration and volume.
* **Automated Lifecycle & Budget Guardrails:** S3 Lifecycle expires raw `uploads/` after **1 day** and derived `results/` after **7 days** (synchronized with **DynamoDB TTL**), ECR Lifecycle retains only the latest **2 images**, CloudWatch Logs retain **14 days**, and **AWS Budgets (`FCAJ-Wildfire-Monthly-5USD`)** guards against unexpected spend.

---

### 3. Solution Architecture

![AWS Serverless Wildfire Architecture](/images/2-Proposal/wildfire_architecture.png)

#### AWS Services Used
* **Amazon CloudFront + Origin Access Control (OAC)** *(Global)*: Serves the static Web SPA (Tabler + Leaflet + Plotly) globally over HTTPS with edge caching while keeping the S3 frontend bucket strictly private (verified `HTTP 403` on direct S3 access).
* **AWS IAM** *(Global)*: Two dedicated least-privilege execution roles (`WildfireApiLambdaRole` and `WildfireWorkerLambdaRole`) with prefix-scoped S3 and namespace-scoped CloudWatch policies; zero hardcoded credentials.
* **Amazon S3 (2 Private Buckets — `ap-southeast-1`):**
  * `frontend-bucket`: Private static SPA assets accessible exclusively by CloudFront OAC.
  * `data-bucket`: Segregated prefixes `samples/`, `uploads/` (1-day lifecycle), and `results/` (PNG overlays & `report.json`, 7-day lifecycle).
* **Amazon API Gateway (HTTP API v2):** Low-cost REST interface with stage throttling (`10 req/s`, Burst `20`) and strict CloudFront-origin CORS.
* **AWS Lambda (`wildfire-api-handler` — Python 3.12 ZIP, 256 MB, 15s):** Serves `/health`, `/samples`, `/upload-url`, `/analyze-sample`, `/jobs`, `/jobs/{job_id}` and signs regional SigV4 S3 Presigned PUT/GET URLs.
* **Amazon SQS (`wildfire-inference-queue` & `wildfire-inference-dlq`):** Asynchronous buffer decoupling ingestion from inference and isolating poison/corrupted files after 2 attempts (`maxReceiveCount=2`).
* **Amazon ECR + AWS Lambda Container (`wildfire-inference-worker` — Python 3.12 AL2023, `x86_64`, 3008 MB, 300s):** Runs PyTorch-free multi-model inference (U-Net ONNX, UPerNet ONNX, Baseline V3) capped via SQS Event Source Mapping `MaximumConcurrency=2`.
* **Amazon DynamoDB (`WildfireJobs` — On-Demand + TTL):** Stores job lifecycle states (`PENDING_UPLOAD` → `QUEUED` → `PROCESSING` → `COMPLETED`/`FAILED`), burned areas, and top 50 burn clusters.
* **Amazon SNS (2 Separate Topics):** `wildfire-alert-topic` delivers bilingual wildfire alert emails (≥ 10 ha) and `wildfire-ops-alarm-topic` routes CloudWatch operational alarms.
* **Amazon CloudWatch:** Centralized logs (14-day retention), 4 Custom Metrics under `WildfirePlatform` (`InferenceLatencyMs`, `BurnedAreaHectares`, `ProcessedJobsCount`, `InvalidImageCount`), and 2 Alarms (`WildfireInferenceDLQNotEmpty`, `WildfireWorkerErrors`).

---

### 4. Technical Implementation & Live Benchmarks

#### Model evaluation on the Wildfires-CEMS test set

Precision, recall, F1 and IoU pool pixels across **99 test scenes**. Mean absolute error in burned area (MAE) uses the **88 scenes with a positive ground-truth area**. This offline evaluation used 256 × 256 windows, a stride of 128 pixels and a threshold of 0.5.

| Method | Parameters | Precision | Recall | F1-Score | IoU | Area MAE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline V3 (NBR + NDWI)** | 0 (Rule-based) | 82.54% | 75.66% | 78.95% | 65.22% | 434.13 ha |
| **UPerNet ResNet50** | 37.31M | **90.49%** | 91.64% | **91.06%** | **83.59%** | **166.49 ha** |
| **U-Net** | 31.04M | 81.16% | **95.25%** | 87.64% | 78.00% | 321.37 ha |

**Why use U-Net for alerts?** UPerNet had the highest pooled pixel F1. Giving each positive scene equal weight, mean IoU was **0.6800** for U-Net and **0.6366** for UPerNet. A paired Wilcoxon signed-rank test on the 88 IoU pairs gave `p = 0.0121`. U-Net also had higher pixel recall. We use U-Net for alerts in `all` mode and retain UPerNet for area comparisons.

[Evaluation results](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_danh_gia_tong_hop/ket_qua_so.txt) · [Per-scene IoU](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_danh_gia_tong_hop/per_image.csv) · [Area data](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_dien_tich/thong_ke_dien_tich.csv)

#### Lambda timings in Singapore (3,008 MB)

The table reports worker processing time. The optimized configuration uses `stride=240` and `batch_size=4`. For EMSR214 the worker took 31.61 seconds and Lambda reported a `Duration` of 32.39 seconds. These measurements cover speed. Accuracy on all 99 scenes has yet to be measured with this configuration.

| Scenario / Satellite Scene | File Size | Before (`stride=128`) | After (`stride=240`) | Speedup | Peak Lambda RAM | Segmentation Output (U-Net / UPerNet) | SNS Alert |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| `EMSR239_AOI01_01` (Cold / Warm — Large Fire) | `7.2 MB` (`656×647`) | `56.1s` / `35.0s` | **`11.9s` / `11.3s`** | **3.11× – 4.70×** | `1,495 MB` / `3,008 MB` | `1,187.90 ha` / `1,148.51 ha` (V3 `1,113.15 ha`) | **Sent (`True`)** |
| `EMSR214_AOI06_04` (Direct S3 PUT — Non-Fire) | `24.08 MiB` (`1184×1137`) | `113.5s` | **`31.6s`** | **3.59×** | `1,627 MB` / `3,008 MB` | `7.34 ha` / `0.00 ha` (V3 false positive `309.93 ha`) | **Suppressed (`False`)** |
| Large Custom Scene (`1527×1127`) | `58.36 MiB` | `138.7s` | **`44.6s`** | **3.11×** | `1,676 MB` / `3,008 MB` | `13,642.37 ha` (`+0.04%` delta vs. `stride=128`) | **Sent (`True`)** |
| **Hoang Lien National Park, Sa Pa (`03/2024`)** *(Real Vietnam scene from AWS Open Data)* | `11.91 MB` (`646×645`) | — | **`~12s`** (`5.7s` local) | — | `~1,500 MB` | `252.60 ha` / `214.96 ha` (V3 `105.30 ha`) | **Sent (`True`)** |
| `invalid_3band_corrupted.tif` (Corrupted 3-band) | `0.21 MB` | — | **`0.20s`** | — | — | Rejected (`ValidationError`), emits `InvalidImageCount` | **DLQ / Alarm** |

---

### 5. Timeline & Milestones

* **Weeks 1 – 7 (AWS Core Foundations & System Design):** Hands-on practice across IAM & Permission Boundaries, VPC, EC2/AMI/SSM, S3, Lightsail, ALB/ASG/RDS, DynamoDB, ElastiCache Redis, CloudFront CDN, Managed Microsoft AD, Service Screener v2, SQS/SNS, CloudWatch, plus scoping the Sentinel-2 wildfire graduation project.
* **Week 8 (Local GeoAI Packaging):** Finalized the Serverless Event-Driven design, exported PyTorch U-Net & UPerNet models to PyTorch-free ONNX Runtime, built `inference_core.py` + API/Worker handlers, and passed `local_smoke_test.py`.
* **Week 9 (Live AWS CloudFront OAC Deployment & Optimization):** Built the Tabler/Leaflet/Plotly GIS Workbench, designed the official AWS4 `draw.io` architecture diagram, deployed the full Serverless + CloudFront OAC stack in `ap-southeast-1`, sped up ONNX CPU inference by `3.1×–3.6×`, passed all 3 E2E scenarios + real Vietnam wildfire validation, and synced GitHub.
* **Weeks 10–12.** Complete the cost estimate, bilingual report, seven workshop sections and three technical articles. Check the Hugo build, public URL and team files `summary.md` and `wildfire-aws-architecture.xml`. Clean up test resources after the demonstration.

---

### 6. Budget Estimation & Cost Optimization

* **Official AWS Pricing Calculator Public Link:** [FCAJ Wildfire Serverless Platform (ap-southeast-1)](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be)
* **Exported PDF Attachment:** [budget_estimation.pdf](/attachments/budget_estimation.pdf)

The Singapore estimate assumes **100 scenes per month**, averaging 15 seconds each on a 3,008 MB Lambda worker. It includes 2,000 API Lambda invocations, 5,000 HTTP API requests and 10 GB of outbound CloudFront traffic. Actual charges depend on usage and account benefits.

| AWS Service | AWS Pricing Calculator Monthly Assumptions | Estimate (USD/month) |
| :--- | :--- | :---: |
| **AWS Lambda (Worker + API)** | Worker: 100 req (3,008 MB, 15s) + API: 2,000 req (256 MB, 150ms) | $0.00 |
| **Amazon ECR** | 1 GB stored image / month (0.57 GiB actual, Lifecycle keeps max 2 images) | $0.10 |
| **Amazon S3 (2 Buckets)** | 1 GB S3 Standard + 500 PUT + 5,000 GET (Lifecycle `uploads/` 1d, `results/` 7d) | $0.03 |
| **Amazon CloudFront (OAC)** | 10 GB data transfer out (Asia Pacific) + 50,000 HTTPS requests | $1.26 |
| **Amazon API Gateway (HTTP API)** | 5,000 requests/month | $0.01 |
| **Amazon DynamoDB (On-Demand)** | 1 GB storage + 1,000 Writes + 5,000 Reads/month + TTL | $0.28 |
| **Amazon SQS (Main + DLQ)** | 0.13 million requests/month (`130,000` incl. long-polling) | $0.05 |
| **Amazon SNS (Email)** | 100 EMAIL/EMAIL-JSON notifications/month | $0.00 |
| **Amazon CloudWatch** | 4 Custom Metrics, 2 Standard Alarms, 0.1 GB Standard Logs (14-day retention) | $1.47 |
| **Monthly total** | 100 scenes | **$3.20** |
| **Annual total** | Same monthly workload | **$38.40** |

#### Cost Optimization Practices Applied
1. **Scale-to-Zero Compute & `stride=240` CPU Tuning:** Eliminated 24/7 GPU/CPU servers and NAT Gateway (~$32/month), while cutting Lambda inference duration by `3.1×–3.6×` directly reduces billed GB-seconds per scene.
2. **Automated Storage Lifecycle:** S3 Lifecycle deletes raw `.tif` uploads after 1 day and output masks after 7 days (aligned with DynamoDB TTL); ECR keeps max 2 images; CloudWatch Logs expire after 14 days.
3. **Spend Guardrails:** Capped SQS Event Source Mapping at `MaximumConcurrency = 2`, enabled HTTP API stage throttling (`10 req/s`), and configured **AWS Budgets (`FCAJ-Wildfire-Monthly-5USD`)** alerting at 80% of $5.

---

### 7. Risk Assessment & Mitigation

| Risk | Impact | Likelihood | Implemented Mitigation |
| :--- | :---: | :---: | :--- |
| **Lambda `OOM` or 10s INIT timeout during multi-model inference** | High | Medium | Tuned `SLIDING_STRIDE=240`, `batch_size=4`, disabled ONNX CPU memory arena (`enable_cpu_mem_arena=False`), lazy-loaded ONNX sessions (Init reduced to `1.8s`; verified peak RAM **`1,495 – 1,676 MB / 3,008 MB`**). |
| **S3 `307 Temporary Redirect` errors on newly created buckets** | Medium | High | Configured boto3 S3 client with `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` and `Config(signature_version="s3v4")` for reliable 24–60 MB Presigned PUT uploads. |
| **Uploads exceeding 10 MB limit or invalid non-12-band files** | High | High | Regional S3 Presigned PUT URLs bypass API Gateway limits; 3-layer validation isolates bad inputs into **SQS DLQ + CloudWatch Alarm**. |
| **Abusive traffic causing unexpected Lambda spend** | Medium | Low | HTTP API throttling (`10 req/s`), SQS `MaximumConcurrency = 2`, and **AWS Budgets ($5/month)**. |
| **Public S3 data exposure or account-level CloudFront limits** | High | Low | `Block all public access = ON` on both buckets, CloudFront OAC (`HTTP 403` direct block), 1-hour S3 Presigned GET URLs, 2 separate least-privilege IAM roles, and reproducible deployment on verified AWS accounts. |

---

### 8. Outcomes

* **Test results.** At the 10 ha threshold, the worker published SNS notifications for EMSR239 and the Hoàng Liên scene. U-Net estimated 7.34 ha on EMSR214, below the threshold, so the worker skipped the notification. An image with missing bands was rejected and could be traced through logs and the DLQ.
* **Educational & Practical Value:** A reusable, bilingual hands-on AWS Workshop demonstrating how to deploy scientific deep learning computer vision models on AWS with near-zero idle cost.
