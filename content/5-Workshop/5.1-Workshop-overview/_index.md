---
title: "Architecture Overview"
date: 2026-12-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Design constraints

- **Input size.** Some sample GeoTIFFs exceed 20 MB. Sending the bytes to S3 directly keeps large payloads out of the HTTP API and Lambda request path.
- **Runtime size.** The two ONNX models alone occupy about 261 MiB. A Lambda container image also accommodates GDAL, Rasterio and ONNX Runtime.
- **Intermittent demand.** A queue separates upload speed from inference speed. Compute runs on demand, while storage and monitoring can still incur charges between jobs.
- **False positives.** The non-fire scene `EMSR214` produced 309.93 ha with V3 and 7.34 ha with U-Net. This example illustrates why the lab compares models and tests both sides of its notification threshold.

### 2. AWS Solution Architecture Diagram

![AWS Serverless Wildfire Architecture](/images/5-Workshop/5.1-Workshop-overview/wildfire_architecture.png)

#### Core AWS Services & Responsibilities

| AWS Service | Resource / Key Configuration | Architectural Role |
| :--- | :--- | :--- |
| **Amazon CloudFront + OAC** | HTTPS | Serves the site and signs origin requests. Anonymous reads of the S3 frontend should return HTTP 403. |
| **Amazon S3 (2 Private Buckets)** | `frontend-bucket` & `data-bucket` (`ap-southeast-1`) | Hosts static SPA files; stores sample scenes (`samples/`), temporary uploads (`uploads/`, 1-day expiration), and derived PNGs/`report.json` (`results/`, 7-day expiration). |
| **Amazon API Gateway** | `wildfire-http-api` (10 requests/s, burst 20) | Routes HTTP requests to Lambda. Browser CORS allows the CloudFront origin. |
| **AWS Lambda (API Layer)** | `wildfire-api-handler` (Python 3.12 ZIP, 256 MB, 15s) | Serves `/health`, `/samples`, `/upload-url`, `/analyze-sample`, `/jobs`, `/jobs/{job_id}`; generates regional SigV4 **S3 Presigned PUT/GET URLs**. |
| **Amazon SQS + DLQ** | `wildfire-inference-queue` and `wildfire-inference-dlq` | Buffers jobs and isolates messages that fail on both delivery attempts. |
| **Amazon ECR + Lambda Container** | `wildfire-inference-worker` (Python 3.12 AL2023, 3008 MB, 300s) | Packages `onnxruntime` + `rasterio` + both ONNX models (~583 MiB compressed), PyTorch-free, capped at `MaximumConcurrency=2`. |
| **Amazon DynamoDB** | `WildfireJobs` table (On-Demand + TTL) | Persists job lifecycle state, per-model burned hectares, Google Maps coordinates, and top 50 burn clusters. |
| **Amazon SNS** | `wildfire-alert-topic` and `wildfire-ops-alarm-topic` | Separates area alerts from CloudWatch alarms. |
| **Amazon CloudWatch + AWS Budgets** | 4 Custom Metrics (`WildfirePlatform`), 2 Alarms, `$5` Budget | Tracks AI latency, burned area, validation errors, enforces 14-day log retention, and alerts at 80% ($4) of monthly budget. |
| **AWS IAM** | `WildfireApiLambdaRole` & `WildfireWorkerLambdaRole` | Enforces strict **Least Privilege** with prefix-scoped S3 and namespace-scoped CloudWatch policies; zero hardcoded keys. |

---

### 3. Follow a job through the system

1. **Sample.** The browser checks `GET /jobs` for a completed result. On a cache miss or a manual rerun, `POST /analyze-sample` creates a `QUEUED` item in DynamoDB and sends a message to SQS referencing `samples/<filename>`.
2. **Upload.** `POST /upload-url` accepts `filename` and `model_mode`. The API creates a `PENDING_UPLOAD` item and signs a PUT for `uploads/<job_id>/<filename>`, valid for 300 seconds. Use `Content-Type: image/tiff`. The S3 object-created event sends the job to SQS.
3. **Processing and recovery.** The worker sets `PROCESSING` and validates the extension, 12 bands, dimensions (up to 2,000 px per side) and reflectance. On success it writes PNG files and `report.json` under `results/<job_id>/`, publishes to SNS when the primary estimate reaches 10 ha, and records `COMPLETED`. U-Net is primary in `all` mode. A single-model job uses the chosen model. The UI polls `GET /jobs/{job_id}` for status and signed result links.

A three-band file produces `FAILED` and `ValidationError`. The worker emits `InvalidImageCount` on the first failed delivery and raises the exception so SQS can retry. The DynamoDB failure can appear well before the message reaches the DLQ.

### 4. AWS Well-Architected Framework Alignment

| Pillar | Architecture Design Choice |
| :--- | :--- |
| **Operational Excellence** | Keep logs for 14 days, track four custom metrics and route two alarms to the operations topic. |
| **Security** | Block public S3 access, scope the frontend policy to the distribution ARN and separate the two Lambda roles. Signed result links expire after one hour. |
| **Reliability** | Limit the SQS trigger to two concurrent workers. Retry failed jobs and inspect the DLQ. The `alert_sent` flag reduces duplicate alerts on retries but does not guarantee exactly-once delivery. |
| **Performance Efficiency** | Use ONNX Runtime with `INFERENCE_STRIDE=240` and batches of four patches. Compare processing time and memory with the measurements in section 5.6. |
| **Cost Optimization** | Use on-demand compute, expire uploads and results, limit ECR history and monitor the monthly budget. |

**Scope of the demo.** The HTTP API is public. CORS controls which browser origins can read responses. Use public sample data and a test inbox. Before handling private imagery, add user authentication and restrict each user's access to their own jobs.
