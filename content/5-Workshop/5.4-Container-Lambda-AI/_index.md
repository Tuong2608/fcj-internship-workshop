---
title: "ONNX Lambda Container & ECR"
date: 2026-12-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

This module builds the AI compute engine: packaging **U-Net ONNX**, **UPerNet ResNet50 ONNX**, **Baseline V3 (OpenCV)**, and **`rasterio`/GDAL** into a **PyTorch-free** `Python 3.12 AL2023` AWS Lambda Container Image, tuned for both memory safety and CPU speed.

---

### 1. Dockerfile Design & ONNX Runtime CPU Optimization

`backend/worker/Dockerfile` starts from `public.ecr.aws/lambda/python:3.12` (Amazon Linux 2023), installs `libgomp` (OpenMP for `onnxruntime`) and `expat` (`libexpat.so.1` for GDAL/`rasterio`), and runs a build-time import smoke check:

```dockerfile
FROM public.ecr.aws/lambda/python:3.12

RUN dnf install -y libgomp expat && dnf clean all

COPY requirements.txt ${LAMBDA_TASK_ROOT}/
RUN pip install --no-cache-dir --only-binary=:all: -r ${LAMBDA_TASK_ROOT}/requirements.txt

COPY inference_core.py worker_handler.py ${LAMBDA_TASK_ROOT}/
COPY models/unet_sentinel2.onnx models/upernet_sentinel2.onnx ${LAMBDA_TASK_ROOT}/models/

RUN python3 -c "import rasterio, cv2, onnxruntime, PIL, worker_handler; print('CONTAINER IMPORTS OK')"

CMD ["worker_handler.handler"]
```

#### Tuning the worker

The Dockerfile above is an excerpt. Build from the version in the repository. With `INFERENCE_STRIDE=240`, the worker aligns the last patch with each image edge and processes four patches per batch. It loads the ONNX sessions on demand. In the lab, the warm EMSR239 run went from 35.0 to 11.3 seconds and EMSR214 from 113.5 to 31.6 seconds. Peak memory across the measured runs was 1,495–1,676 MB. Actual latency varies with the scene and runtime environment.

---

### Step 1: Create Amazon ECR Repository & Keep-2 Lifecycle Policy

```powershell
aws ecr create-repository --profile $AWS_PROFILE --region $AWS_REGION --repository-name wildfire-inference-worker
$ECR_URI = "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/wildfire-inference-worker"

$ecrLifecycle = '{"rules":[{"rulePriority":1,"description":"Keep latest 2 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":2},"action":{"type":"expire"}}]}'
[System.IO.File]::WriteAllText("$LabDir\ecr_lc.json", $ecrLifecycle, (New-Object System.Text.UTF8Encoding $false))
aws ecr put-lifecycle-policy --profile $AWS_PROFILE --region $AWS_REGION --repository-name wildfire-inference-worker --lifecycle-policy-text "file://$LabDir\ecr_lc.json"
```

*Select a screenshot to enlarge it.*

<div class="workshop-shots">

![ECR lifecycle policy retains the two latest images](/images/5-Workshop/5.4-Container-Lambda-AI/01_ecr_lifecycle.png)
The **Expire** rule covers all tags and retains the two newest images in the repository.

</div>

---

### Step 2: Build Docker Image (`linux/amd64`, `--provenance=false`) & Push to ECR

> **Critical Flag:** Always pass `--provenance=false` on `docker build`; AWS Lambda rejects OCI provenance attestations in container image manifests.

```powershell
docker build --platform linux/amd64 --provenance=false -t wildfire-inference-worker:latest backend/worker

aws ecr get-login-password --profile $AWS_PROFILE --region $AWS_REGION |
  docker login --username AWS --password-stdin "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

docker tag wildfire-inference-worker:latest "${ECR_URI}:latest"
docker push "${ECR_URI}:latest"
```

<div class="workshop-shots">

![Worker repository showing the latest image tag](/images/5-Workshop/5.4-Container-Lambda-AI/02_ecr_image.png)
Under **Images**, verify the `latest` tag and creation time. ECR reports 611.73 MB for this build.

</div>

---

### Step 3: Deploy Lambda Worker (`3,008 MB`, `300s`) & Attach SQS Trigger

The worker reads `SNS_ALERT_TOPIC_ARN` to publish area alerts. Use the alert topic here and reserve `$SNS_OPS_ARN` for CloudWatch in section 5.6. The metric namespace must match the worker IAM policy.

```powershell
$WORKER_ROLE_ARN = "arn:aws:iam::${AWS_ACCOUNT_ID}:role/WildfireWorkerLambdaRole"

# Create Log Group with 14-day retention
aws logs create-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-inference-worker"
aws logs put-retention-policy --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-inference-worker" --retention-in-days 14

# Create Lambda Container Function
$envVars = @{
  Variables = @{
    DATA_BUCKET             = $DATA_BUCKET
    JOBS_TABLE              = "WildfireJobs"
    SNS_ALERT_TOPIC_ARN     = $SNS_ALERT_ARN
    ALERT_THRESHOLD_HA      = "10"
    METRICS_NAMESPACE       = "WildfirePlatform"
    ORT_INTRA_THREADS       = "2"
    INFERENCE_BATCH_SIZE    = "4"
    INFERENCE_STRIDE        = "240"
  }
} | ConvertTo-Json -Depth 4
[System.IO.File]::WriteAllText("$LabDir\worker_env.json", $envVars, (New-Object System.Text.UTF8Encoding $false))

aws lambda create-function --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-inference-worker `
  --package-type Image `
  --code "ImageUri=${ECR_URI}:latest" `
  --role $WORKER_ROLE_ARN `
  --timeout 300 --memory-size 3008 `
  --environment "file://$LabDir\worker_env.json"

aws lambda wait function-active-v2 --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-inference-worker

# Attach SQS Event Source Mapping capped at MaximumConcurrency=2
aws lambda create-event-source-mapping --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-inference-worker `
  --event-source-arn $SQS_ARN `
  --batch-size 1 `
  --scaling-config "MaximumConcurrency=2"
```

<div class="workshop-shots">

![Worker Lambda with 3,008 MB of memory and a five-minute timeout](/images/5-Workshop/5.4-Container-Lambda-AI/03_lambda_worker.png)
Under **General configuration**, verify 3,008 MB of memory and a five-minute timeout.

![Alert threshold and inference settings for the worker](/images/5-Workshop/5.4-Container-Lambda-AI/04_lambda_worker_env.png)
Under **Environment variables**, check the 10 ha threshold, batch size of 4, stride of 240 and `WildfirePlatform` namespace.

</div>

Before running an image, verify that the mapping reaches `Enabled` and the maximum concurrency is 2. If Lambda cannot yet assume the new role, verify the trust policy, wait for IAM propagation and retry the failed create command only.

```powershell
aws lambda list-event-source-mappings --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-inference-worker --event-source-arn $SQS_ARN `
  --query "EventSourceMappings[].{State:State,Max:ScalingConfig.MaximumConcurrency}"
```

<div class="workshop-shots">

![Enabled SQS trigger on the worker Lambda](/images/5-Workshop/5.4-Container-Lambda-AI/05_lambda_sqs_trigger.png)
Open **Triggers → SQS → Details**. The mapping is **Enabled**, with a batch size of 1 and **Maximum concurrency** of 2.

</div>

{{% notice warning %}}
**Field Troubleshooting Notes:**
<br>1. Using `python:3.11` (AL2, `glibc 2.26`) forces source builds of NumPy 2.x and fails without `cc`. Upgrading to **`python:3.12` (AL2023, `glibc 2.34`)** with `--only-binary=:all:` resolves wheel installation cleanly.
<br>2. Minimal AL2023 omits `libexpat.so.1` needed by GDAL/`rasterio`, causing `Runtime.ImportModuleError` at runtime unless `dnf install -y expat` and a build-time `python3 -c "import rasterio, worker_handler"` check are included in `Dockerfile`.
{{% /notice %}}
