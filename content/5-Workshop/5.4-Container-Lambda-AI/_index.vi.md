---
title: "Lambda Container ONNX & ECR"
date: 2026-12-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Đây là tầng lõi AI của hệ thống: đóng gói cả **U-Net ONNX**, **UPerNet ResNet50 ONNX**, **Baseline V3 (OpenCV)** và **`rasterio`/GDAL** vào một AWS Lambda Container Image (`Python 3.12 AL2023`) hoàn toàn **không có PyTorch**, đồng thời tối ưu bộ nhớ và tốc độ CPU.

---

### 1. Thiết kế Dockerfile & Tối ưu tốc độ ONNX Runtime

File `backend/worker/Dockerfile` sử dụng base image `public.ecr.aws/lambda/python:3.12` (Amazon Linux 2023), cài đặt `libgomp` (OpenMP cho `onnxruntime`) và `expat` (`libexpat.so.1` cho GDAL/`rasterio`), đồng thời kiểm tra import ngay lúc build Docker để phát hiện sớm lỗi thiếu thư viện C++:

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

#### Tối ưu worker

Dockerfile trên là bản trích lược. Khi build, dùng bản có sẵn trong kho mã nguồn. Với `INFERENCE_STRIDE=240`, worker căn vùng ảnh cuối theo mép ảnh và xử lý bốn vùng mỗi batch. Các phiên ONNX được nạp khi cần. Trong thử nghiệm, thời gian chạy EMSR239 khi Lambda đã khởi động giảm từ 35,0 xuống 11,3 giây, còn EMSR214 giảm từ 113,5 xuống 31,6 giây. Bộ nhớ đỉnh ghi nhận ở các lần đo là 1.495–1.676 MB. Thời gian thực tế có thể khác tùy môi trường.

---

### Bước 1: Tạo Amazon ECR Repository & Lifecycle giữ tối đa 2 Image

```powershell
aws ecr create-repository --profile $AWS_PROFILE --region $AWS_REGION --repository-name wildfire-inference-worker
$ECR_URI = "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/wildfire-inference-worker"

$ecrLifecycle = '{"rules":[{"rulePriority":1,"description":"Keep latest 2 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":2},"action":{"type":"expire"}}]}'
[System.IO.File]::WriteAllText("$LabDir\ecr_lc.json", $ecrLifecycle, (New-Object System.Text.UTF8Encoding $false))
aws ecr put-lifecycle-policy --profile $AWS_PROFILE --region $AWS_REGION --repository-name wildfire-inference-worker --lifecycle-policy-text "file://$LabDir\ecr_lc.json"
```

*Nhấn vào ảnh để phóng to.*

<div class="workshop-shots">

![Quy tắc ECR giữ hai image gần nhất](/images/5-Workshop/5.4-Container-Lambda-AI/01_ecr_lifecycle.png)
Quy tắc **Expire** áp dụng cho mọi tag và giữ lại hai image mới nhất trong repository.

</div>

---

### Bước 2: Build Docker (`linux/amd64`, `--provenance=false`) & Push lên ECR

> **Quan trọng:** AWS Lambda Container Image yêu cầu tắt BuildKit provenance (`--provenance=false`), nếu không sẽ báo lỗi manifest khi tạo Lambda.

```powershell
docker build --platform linux/amd64 --provenance=false -t wildfire-inference-worker:latest backend/worker

aws ecr get-login-password --profile $AWS_PROFILE --region $AWS_REGION |
  docker login --username AWS --password-stdin "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

docker tag wildfire-inference-worker:latest "${ECR_URI}:latest"
docker push "${ECR_URI}:latest"
```

<div class="workshop-shots">

![Repository wildfire-inference-worker với image mang tag latest](/images/5-Workshop/5.4-Container-Lambda-AI/02_ecr_image.png)
Trong **Images**, kiểm tra tag `latest` và thời điểm tạo. ECR hiển thị 611,73 MB cho bản build này.

</div>

---

### Bước 3: Tạo Lambda Worker (`3,008 MB`, `300s`) & Gắn SQS Trigger

Worker đọc `SNS_ALERT_TOPIC_ARN` để gửi thông báo diện tích. Dùng topic cảnh báo cháy tại đây và dành `$SNS_OPS_ARN` cho CloudWatch ở mục 5.6. Namespace của metric phải khớp policy IAM của worker.

```powershell
$WORKER_ROLE_ARN = "arn:aws:iam::${AWS_ACCOUNT_ID}:role/WildfireWorkerLambdaRole"

# Tạo Log Group giữ log 14 ngày
aws logs create-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-inference-worker"
aws logs put-retention-policy --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-inference-worker" --retention-in-days 14

# Tạo Lambda Container Image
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

# Gắn SQS Event Source Mapping với giới hạn đồng thời MaximumConcurrency=2
aws lambda create-event-source-mapping --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-inference-worker `
  --event-source-arn $SQS_ARN `
  --batch-size 1 `
  --scaling-config "MaximumConcurrency=2"
```

<div class="workshop-shots">

![Lambda worker có 3.008 MB bộ nhớ và thời gian chờ 5 phút](/images/5-Workshop/5.4-Container-Lambda-AI/03_lambda_worker.png)
Trong **General configuration**, kiểm tra bộ nhớ 3.008 MB và thời gian chờ 5 phút.

![Ngưỡng cảnh báo và cấu hình suy luận của worker](/images/5-Workshop/5.4-Container-Lambda-AI/04_lambda_worker_env.png)
Trong **Environment variables**, kiểm tra ngưỡng 10 ha, batch size 4, stride 240 và namespace `WildfirePlatform`.

</div>

Trước khi chạy ảnh, kiểm tra mapping chuyển sang `Enabled` và giới hạn đồng thời là 2. Nếu Lambda chưa nhận được role mới, kiểm tra trust policy, đợi IAM cập nhật và chỉ chạy lại lệnh tạo bị lỗi.

```powershell
aws lambda list-event-source-mappings --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-inference-worker --event-source-arn $SQS_ARN `
  --query "EventSourceMappings[].{State:State,Max:ScalingConfig.MaximumConcurrency}"
```

<div class="workshop-shots">

![Trigger SQS đã bật trên Lambda worker](/images/5-Workshop/5.4-Container-Lambda-AI/05_lambda_sqs_trigger.png)
Mở **Triggers → SQS → Details**. Trạng thái là **Enabled**, mỗi batch có một thông điệp và **Maximum concurrency** bằng 2.

</div>

{{% notice warning %}}
**Bài học gỡ lỗi thực tế (Troubleshooting):**
<br>1. Nếu dùng base image `python:3.11` (Amazon Linux 2, `glibc 2.26`), `pip` sẽ cố biên dịch NumPy 2.x từ mã nguồn gây lỗi thiếu trình biên dịch `cc`. Chuyển sang **`python:3.12` (AL2023, `glibc 2.34`)** kèm `--only-binary=:all:` giải quyết triệt để.
<br>2. AL2023 tối giản không cài sẵn `libexpat.so.1` khiến `rasterio` lỗi `Runtime.ImportModuleError` khi chạy thật — khắc phục bằng `dnf install -y expat` và test `import rasterio, worker_handler` ngay trong `Dockerfile`.
{{% /notice %}}
