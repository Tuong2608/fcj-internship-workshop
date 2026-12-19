---
title: "Lưu trữ, Hàng đợi, CSDL & IAM"
date: 2026-12-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Trong phần này, bạn sẽ khởi tạo toàn bộ tầng dữ liệu, hàng đợi bất đồng bộ, thông báo cảnh báo và phân quyền tối thiểu theo đúng sơ đồ kiến trúc.

---

### Bước 1: Tạo 2 S3 Bucket riêng tư & Vòng đời dữ liệu (Lifecycle)

Cả hai bucket đều bật `BlockPublicAccess` 100%. Sau đó áp dụng quy tắc tự động xóa ảnh `.tif` thô trong `uploads/` sau **1 ngày** và ảnh kết quả `results/` sau **7 ngày** (nhằm tối ưu chi phí lưu trữ):

```powershell
# 1. Tạo Data Bucket và khóa hoàn toàn truy cập công khai
aws s3api create-bucket --profile $AWS_PROFILE --region $AWS_REGION `
  --bucket $DATA_BUCKET --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --profile $AWS_PROFILE --bucket $DATA_BUCKET `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 2. Tạo Frontend Bucket (chỉ cho CloudFront OAC đọc ở Bước 5.5)
aws s3api create-bucket --profile $AWS_PROFILE --region $AWS_REGION `
  --bucket $FRONTEND_BUCKET --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --profile $AWS_PROFILE --bucket $FRONTEND_BUCKET `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 3. Áp dụng S3 Lifecycle Policy & upload bộ ảnh mẫu Sentinel-2
aws s3api put-bucket-lifecycle-configuration --profile $AWS_PROFILE `
  --bucket $DATA_BUCKET --lifecycle-configuration file://iam/s3-lifecycle-uploads.json

aws s3 sync sample_data/ "s3://$DATA_BUCKET/samples/" --exclude "*" --include "EMSR*.tif" --include "invalid_3band_corrupted.tif" --profile $AWS_PROFILE
```

*Nhấn vào ảnh để phóng to.*

<div class="workshop-shots">

![Bucket dữ liệu S3 bật chặn toàn bộ truy cập công khai](/images/5-Workshop/5.3-Storage-Queue-Database/01_s3_data_private.png)
Trong **Permissions**, kiểm tra **Block all public access** của bucket dữ liệu ở trạng thái **On**.

![Bucket frontend S3 bật chặn toàn bộ truy cập công khai](/images/5-Workshop/5.3-Storage-Queue-Database/02_s3_frontend_private.png)
Kiểm tra cùng thiết lập trên bucket frontend. CloudFront sẽ đọc dữ liệu qua OAC ở mục 5.5.

![Hai quy tắc vòng đời trên bucket dữ liệu](/images/5-Workshop/5.3-Storage-Queue-Database/03_s3_lifecycle.png)
Trong **Management**, cả hai quy tắc đều ở trạng thái **Enabled**. Tệp tải lên hết hạn sau 1 ngày, kết quả sau 7 ngày.

</div>

Nút chọn ảnh dùng bốn tệp EMSR. Nút thử lỗi cần tệp `samples/invalid_3band_corrupted.tif`. Giữ ảnh Sa Pa trên máy để thử chức năng tải lên. Chỉ thao tác ghi vào `uploads/` mới kích hoạt suy luận qua S3.

```powershell
aws s3 ls "s3://$DATA_BUCKET/samples/" --profile $AWS_PROFILE
```

<div class="workshop-shots">

![Bốn ảnh Sentinel-2 và tệp ba kênh dùng để thử lỗi](/images/5-Workshop/5.3-Storage-Queue-Database/04_s3_samples.png)
Thư mục `samples/` có năm tệp, gồm bốn ảnh EMSR và tệp `invalid_3band_corrupted.tif` để thử lỗi.

</div>

---

### Bước 2: Tạo bảng Amazon DynamoDB (`WildfireJobs`) + TTL

Sử dụng chế độ thanh toán **On-Demand (`PAY_PER_REQUEST`)** để trả đúng theo lượt đọc/ghi (Scale-to-Zero) và bật **TTL trên thuộc tính `ttl`** để tự động dọn bản ghi cũ:

```powershell
aws dynamodb create-table --profile $AWS_PROFILE --region $AWS_REGION `
  --table-name WildfireJobs `
  --attribute-definitions AttributeName=job_id,AttributeType=S `
  --key-schema AttributeName=job_id,KeyType=HASH `
  --billing-mode PAY_PER_REQUEST

aws dynamodb wait table-exists --profile $AWS_PROFILE --region $AWS_REGION --table-name WildfireJobs

aws dynamodb update-time-to-live --profile $AWS_PROFILE --region $AWS_REGION `
  --table-name WildfireJobs --time-to-live-specification "Enabled=true,AttributeName=ttl"
```

<div class="workshop-shots">

![Bảng WildfireJobs dùng khóa phân vùng job_id](/images/5-Workshop/5.3-Storage-Queue-Database/05_dynamodb_jobs.png)
Bảng `WildfireJobs` đã **Active**, dùng chế độ **On-demand** và khóa `job_id` kiểu String.

![DynamoDB dùng thuộc tính ttl để xác định thời điểm hết hạn](/images/5-Workshop/5.3-Storage-Queue-Database/06_dynamodb_ttl.png)
Trong **Time to Live (TTL)**, kiểm tra trạng thái **On** và thuộc tính `ttl` viết thường.

</div>

---

### Bước 3: Tạo Amazon SQS + DLQ & Gắn sự kiện S3 Event Notification

Tạo Dead-Letter Queue (`wildfire-inference-dlq`) trước, sau đó tạo hàng đợi chính (`wildfire-inference-queue`) với `VisibilityTimeout = 360s` (lớn hơn Timeout `300s` của Worker) và `maxReceiveCount = 2`:

Hàm sau thay ba biến trong các mẫu policy SQS và IAM. Chạy hàm một lần trong phiên hiện tại. Giữ nguyên tên tài nguyên của bài lab vì mẫu đã có sẵn tên hàng đợi, bảng và topic.

```powershell
function Resolve-WildfirePolicy([string]$Path) {
    $policy = Get-Content -LiteralPath $Path -Raw -Encoding utf8
    $policy = $policy.Replace("<AWS_REGION>", $AWS_REGION)
    $policy = $policy.Replace("<AWS_ACCOUNT_ID>", $AWS_ACCOUNT_ID)
    $policy = $policy.Replace("<DATA_BUCKET_NAME>", $DATA_BUCKET)
    if ($policy -match '<[A-Z_]+>') { throw "Unresolved field in $Path" }
    $null = $policy | ConvertFrom-Json
    return $policy
}
```

Bài lab rút ngắn thời gian thử lại để bạn quan sát được DLQ trong buổi thực hành. Hai lần nhận đã bao gồm lần đầu. Với hệ thống vận hành thực tế có timeout Lambda 300 giây và không có thời gian chờ gom batch, [AWS khuyến nghị](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) visibility timeout tối thiểu 1.800 giây và tối thiểu năm lần nhận.

```powershell
# 1. Tạo DLQ & Queue chính
$DLQ_URL = (aws sqs create-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-name wildfire-inference-dlq --query QueueUrl --output text).Trim()
Start-Sleep -Seconds 1
$DLQ_ARN = (aws sqs get-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION --queue-url $DLQ_URL --attribute-names QueueArn --query "Attributes.QueueArn" --output text).Trim()

$redrive = @{ deadLetterTargetArn = $DLQ_ARN; maxReceiveCount = 2 } | ConvertTo-Json -Compress
$sqsAttrs = @{ VisibilityTimeout = "360"; ReceiveMessageWaitTimeSeconds = "20"; RedrivePolicy = $redrive } | ConvertTo-Json
[System.IO.File]::WriteAllText("$LabDir\sqs_attrs.json", $sqsAttrs, (New-Object System.Text.UTF8Encoding $false))

$SQS_URL = (aws sqs create-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-name wildfire-inference-queue --attributes "file://$LabDir\sqs_attrs.json" --query QueueUrl --output text).Trim()
Start-Sleep -Seconds 1
$SQS_ARN = (aws sqs get-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION --queue-url $SQS_URL --attribute-names QueueArn --query "Attributes.QueueArn" --output text).Trim()

# 2. Cấp quyền cho S3 gửi event vào SQS
$sqsPol = Resolve-WildfirePolicy "iam/sqs-s3-policy.json"
[System.IO.File]::WriteAllText("$LabDir\sqs_pol.json", (@{ Policy = $sqsPol } | ConvertTo-Json), (New-Object System.Text.UTF8Encoding $false))
aws sqs set-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION --queue-url $SQS_URL --attributes "file://$LabDir\sqs_pol.json"

# 3. Gắn S3 Event Notification trên prefix uploads/ (nhận cả .tif và .tiff)
$s3Notif = @{
  QueueConfigurations = @(@{
    QueueArn = $SQS_ARN
    Events   = @("s3:ObjectCreated:*")
    Filter   = @{ Key = @{ FilterRules = @(@{ Name = "prefix"; Value = "uploads/" }) } }
  })
} | ConvertTo-Json -Depth 10
[System.IO.File]::WriteAllText("$LabDir\s3_notif.json", $s3Notif, (New-Object System.Text.UTF8Encoding $false))
Start-Sleep -Seconds 5
aws s3api put-bucket-notification-configuration --profile $AWS_PROFILE --bucket $DATA_BUCKET --notification-configuration "file://$LabDir\s3_notif.json"
```

S3 kiểm tra đích khi lưu cấu hình. Nếu policy của SQS chưa có hiệu lực, kiểm tra ARN, tài khoản, vùng rồi chạy lại riêng lệnh `put-bucket-notification-configuration` cuối cùng.

<div class="workshop-shots">

![Cấu hình hàng đợi chính với thời gian ẩn thông điệp 6 phút](/images/5-Workshop/5.3-Storage-Queue-Database/07_sqs_queue_settings.png)
**Default visibility timeout** là 6 phút. Trong ảnh, **Receive message wait time** là 0 giây. Lệnh trong bài đặt thời gian chờ nhận tin là 20 giây.

![SQS chuyển tác vụ lỗi sang wildfire-inference-dlq sau hai lần nhận](/images/5-Workshop/5.3-Storage-Queue-Database/08_sqs_redrive.png)
Trong **Dead-letter queue**, kiểm tra đích `wildfire-inference-dlq` và **Maximum receives** bằng 2.

![Vị trí mục Access policy trên tab Queue policies của SQS](/images/5-Workshop/5.3-Storage-Queue-Database/09_sqs_s3_policy.png)
Mở **Queue policies → Access policy**. Cuộn xuống phần `Statement` để kiểm tra quyền `sqs:SendMessage` và điều kiện nguồn của bucket.

![S3 gửi sự kiện tạo đối tượng trong uploads/ tới hàng đợi suy luận](/images/5-Workshop/5.3-Storage-Queue-Database/10_s3_upload_event.png)
Trong **Event notifications** của S3, kiểm tra **All object create events**, bộ lọc `uploads/` và đích `wildfire-inference-queue`.

</div>

#### Kiểm tra sự kiện thử của S3 trước khi bật worker

S3 gửi [thông điệp thử](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) không có mảng `Records` mà worker cần. Trên hàng đợi vừa tạo và chưa có tác vụ, chỉ xác nhận xóa thông điệp thử của bucket dữ liệu trong bài. Nếu chưa thấy, kiểm tra lại cấu hình thông báo và chạy lại bước kiểm tra trước mục 5.4. Không xóa toàn bộ hàng đợi.

```powershell
$probe = aws sqs receive-message --profile $AWS_PROFILE --region $AWS_REGION `
  --queue-url $SQS_URL --wait-time-seconds 20 --max-number-of-messages 1 `
  --visibility-timeout 30 --output json | ConvertFrom-Json
if (-not $probe.Messages) { throw "No S3 test event received. Check the bucket notification." }
$msg = $probe.Messages[0]
$eventBody = $msg.Body | ConvertFrom-Json
if ($eventBody.Event -ne "s3:TestEvent" -or $eventBody.Bucket -ne $DATA_BUCKET) {
    throw "Unexpected message. Left it on the queue."
}
aws sqs delete-message --profile $AWS_PROFILE --region $AWS_REGION `
  --queue-url $SQS_URL --receipt-handle $msg.ReceiptHandle
```

---

### Bước 4: Tạo 2 Amazon SNS Topics & Xác nhận Email

Tách riêng topic **cảnh báo cháy rừng** (`wildfire-alert-topic`) và topic **cảnh báo vận hành CloudWatch** (`wildfire-ops-alarm-topic`):

```powershell
$SNS_ALERT_ARN = (aws sns create-topic --profile $AWS_PROFILE --region $AWS_REGION --name wildfire-alert-topic --query TopicArn --output text).Trim()
$SNS_OPS_ARN   = (aws sns create-topic --profile $AWS_PROFILE --region $AWS_REGION --name wildfire-ops-alarm-topic --query TopicArn --output text).Trim()

aws sns subscribe --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_ALERT_ARN --protocol email --notification-endpoint $ALERT_EMAIL
aws sns subscribe --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_OPS_ARN   --protocol email --notification-endpoint $ALERT_EMAIL
```

> **Hành động bắt buộc:** Mở hộp thư `$ALERT_EMAIL` và bấm **Confirm subscription** trên cả 2 email **AWS Notification** vừa nhận để SNS có thể gửi cảnh báo thật.

<div class="workshop-shots">

![Hai đăng ký email SNS cho cảnh báo diện tích và vận hành](/images/5-Workshop/5.3-Storage-Queue-Database/11_sns_subscriptions.png)
Trong **SNS → Subscriptions**, cả hai dòng có giao thức **EMAIL** và trạng thái **Confirmed**.

</div>

---

### Bước 5: Tạo 2 IAM Roles theo nguyên tắc Quyền Tối Thiểu (Least Privilege)

Tạo hai vai trò thực thi riêng biệt thay vì dùng chung một Role rộng quyền:
* `WildfireApiLambdaRole`: chỉ được phép đọc `samples/` + `results/`, ghi `uploads/`, ghi nhận trạng thái lên bảng `WildfireJobs` và gửi message vào `wildfire-inference-queue`.
* `WildfireWorkerLambdaRole`: chỉ được đọc `samples/` + `uploads/`, ghi `results/`, cập nhật `WildfireJobs`, nhận/xóa message SQS, đẩy Custom Metric vào riêng namespace `WildfirePlatform`, và publish lên riêng `wildfire-alert-topic`.

```powershell
# 1. API Lambda Role
aws iam create-role --profile $AWS_PROFILE --role-name WildfireApiLambdaRole `
  --assume-role-policy-document file://iam/api-lambda-trust-policy.json
$apiPerm = Resolve-WildfirePolicy "iam/api-lambda-permissions.json"
[System.IO.File]::WriteAllText("$LabDir\api_perm.json", $apiPerm, (New-Object System.Text.UTF8Encoding $false))
aws iam put-role-policy --profile $AWS_PROFILE --role-name WildfireApiLambdaRole --policy-name WildfireApiPolicy --policy-document "file://$LabDir\api_perm.json"

# 2. Worker Lambda Role
aws iam create-role --profile $AWS_PROFILE --role-name WildfireWorkerLambdaRole `
  --assume-role-policy-document file://iam/worker-lambda-trust-policy.json
$wrkPerm = Resolve-WildfirePolicy "iam/worker-lambda-permissions.json"
[System.IO.File]::WriteAllText("$LabDir\wrk_perm.json", $wrkPerm, (New-Object System.Text.UTF8Encoding $false))
aws iam put-role-policy --profile $AWS_PROFILE --role-name WildfireWorkerLambdaRole --policy-name WildfireWorkerPolicy --policy-document "file://$LabDir\wrk_perm.json"
```


**Đối chiếu.** Cả hai đăng ký phải có ARN sau khi xác nhận. Nếu thấy `PendingConfirmation`, mở thư tương ứng trong hộp thư thử nghiệm. Kiểm tra mỗi role có inline policy riêng.

```powershell
foreach ($topic in $SNS_ALERT_ARN, $SNS_OPS_ARN) {
    aws sns list-subscriptions-by-topic --profile $AWS_PROFILE --region $AWS_REGION `
      --topic-arn $topic --query "Subscriptions[].SubscriptionArn"
}
foreach ($role in "WildfireApiLambdaRole", "WildfireWorkerLambdaRole") {
    aws iam list-role-policies --profile $AWS_PROFILE --role-name $role
}
```

<div class="workshop-shots">

![Vai trò thực thi và policy riêng của Lambda API](/images/5-Workshop/5.3-Storage-Queue-Database/12_iam_api_role.png)
Role `WildfireApiLambdaRole` có một inline policy. Bản demo đặt tên `WildfireApiLeastPrivilegePolicy`, lệnh trong bài dùng `WildfireApiPolicy`.

![Vai trò thực thi và policy riêng của worker suy luận](/images/5-Workshop/5.3-Storage-Queue-Database/13_iam_worker_role.png)
Role `WildfireWorkerLambdaRole` có policy riêng. Bản demo dùng `WildfireWorkerLeastPrivilegePolicy`, lệnh trong bài dùng `WildfireWorkerPolicy`.

</div>
