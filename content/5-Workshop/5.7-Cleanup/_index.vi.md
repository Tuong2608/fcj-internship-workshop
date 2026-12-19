---
title: "Dọn dẹp tài nguyên"
date: 2026-12-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### 1. Xác định tài nguyên cần dọn

Lưu kết quả, log, ảnh chụp màn hình và email minh chứng trước khi dọn dẹp. Nếu website đang chạy là minh chứng demo duy nhất, hãy đợi chấm xong. Các lệnh dưới đây sẽ xóa dữ liệu, image và tài nguyên của bài lab, bao gồm cả hai bucket và toàn bộ nội dung.

Dùng phiên PowerShell từ mục 5.2–5.6. Nếu đã đóng phiên, khôi phục profile, vùng, mã tài khoản và biến tài nguyên từ thông tin triển khai của bạn. Tạo lại thư mục tạm như ở mục 5.2 nếu cần. Kiểm tra từng mã tài nguyên trên AWS Console. Nếu chỉ triển khai một phần, bỏ qua các tài nguyên chưa tạo. Dừng lại nếu có tài nguyên dùng chung.

```powershell
$ErrorActionPreference = "Stop"
$PSNativeCommandUseErrorActionPreference = $true
$required = "AWS_PROFILE","AWS_REGION","AWS_ACCOUNT_ID","LabDir","CF_ID","OAC_ID","API_ID",
            "DATA_BUCKET","FRONTEND_BUCKET","SQS_URL","DLQ_URL","SQS_ARN","SNS_ALERT_ARN","SNS_OPS_ARN"
foreach ($name in $required) {
    $value = Get-Variable -Name $name -ValueOnly -ErrorAction Stop
    if ([string]::IsNullOrWhiteSpace($value)) { throw "Missing $name" }
    Write-Host "$name = $value"
}
$activeAccount = (aws sts get-caller-identity --profile $AWS_PROFILE --query Account --output text).Trim()
if ($activeAccount -ne $AWS_ACCOUNT_ID -or $AWS_REGION -ne "ap-southeast-1" -or
    $DATA_BUCKET -ne "wildfire-data-$activeAccount-apse1" -or
    $FRONTEND_BUCKET -ne "wildfire-frontend-$activeAccount-apse1") {
    throw "Account, region or bucket mismatch"
}
if (-not (Test-Path -LiteralPath $LabDir -PathType Container)) { throw "Check LabDir" }
```

### 2. Dọn các tài nguyên theo thứ tự

Chỉ chạy khối tiếp theo sau khi đối chiếu tài khoản, mã tài nguyên và các tên cố định bên dưới. Nếu lệnh chờ hết thời gian, kiểm tra trạng thái tài nguyên rồi tiếp tục từ bước bị gián đoạn.

```powershell
if ((Read-Host "Type DELETE $activeAccount to remove this lab") -cne "DELETE $activeAccount") {
    throw "Cleanup cancelled"
}
# 1. Tắt và xóa Amazon CloudFront Distribution + Origin Access Control (OAC)
$etag = (aws cloudfront get-distribution-config --profile $AWS_PROFILE --id $CF_ID --query ETag --output text).Trim()
$cfg  = aws cloudfront get-distribution-config --profile $AWS_PROFILE --id $CF_ID --query DistributionConfig --output json | ConvertFrom-Json
$cfg.Enabled = $false
[System.IO.File]::WriteAllText("$LabDir\cf_disable.json", ($cfg | ConvertTo-Json -Depth 12), (New-Object System.Text.UTF8Encoding $false))
aws cloudfront update-distribution --profile $AWS_PROFILE --id $CF_ID --if-match $etag --distribution-config "file://$LabDir\cf_disable.json" | Out-Null

Write-Host "Đang chờ CloudFront tắt hoàn toàn (có thể mất vài phút)..."
aws cloudfront wait distribution-deployed --profile $AWS_PROFILE --id $CF_ID

$etag2 = (aws cloudfront get-distribution-config --profile $AWS_PROFILE --id $CF_ID --query ETag --output text).Trim()
aws cloudfront delete-distribution --profile $AWS_PROFILE --id $CF_ID --if-match $etag2

$oacEtag = (aws cloudfront get-origin-access-control --profile $AWS_PROFILE --id $OAC_ID --query ETag --output text).Trim()
aws cloudfront delete-origin-access-control --profile $AWS_PROFILE --id $OAC_ID --if-match $oacEtag

# 2. Xóa Amazon API Gateway (HTTP API v2)
aws apigatewayv2 delete-api --profile $AWS_PROFILE --region $AWS_REGION --api-id $API_ID

# 3. Gỡ SQS Event Source Mapping & xóa 2 Lambda Functions
$esmUuids = aws lambda list-event-source-mappings --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-inference-worker --event-source-arn $SQS_ARN --query "EventSourceMappings[].UUID" --output text
foreach ($u in ($esmUuids -split "\s+")) {
    if ($u -and $u -ne "None") { aws lambda delete-event-source-mapping --profile $AWS_PROFILE --region $AWS_REGION --uuid $u | Out-Null }
}
aws lambda delete-function --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-inference-worker
aws lambda delete-function --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-api-handler

# 4. Xóa 2 CloudWatch Alarms & 2 Log Groups
aws cloudwatch delete-alarms --profile $AWS_PROFILE --region $AWS_REGION --alarm-names WildfireInferenceDLQNotEmpty WildfireWorkerErrors
aws logs delete-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-inference-worker"
aws logs delete-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-api-handler"

# 5. Làm trống (rb --force) & xóa cả 2 S3 Buckets
aws s3 rb "s3://$DATA_BUCKET"     --force --profile $AWS_PROFILE
aws s3 rb "s3://$FRONTEND_BUCKET" --force --profile $AWS_PROFILE

# 6. Xóa ECR Repository, DynamoDB Table, 2 SQS Queues & 2 SNS Topics
aws ecr delete-repository --profile $AWS_PROFILE --region $AWS_REGION --repository-name wildfire-inference-worker --force
aws dynamodb delete-table --profile $AWS_PROFILE --region $AWS_REGION --table-name WildfireJobs
aws sqs delete-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-url $SQS_URL
aws sqs delete-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-url $DLQ_URL
aws sns delete-topic --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_ALERT_ARN
aws sns delete-topic --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_OPS_ARN

# 7. Gỡ Inline Policies & xóa 2 IAM Roles
aws iam delete-role-policy --profile $AWS_PROFILE --role-name WildfireApiLambdaRole    --policy-name WildfireApiPolicy
aws iam delete-role        --profile $AWS_PROFILE --role-name WildfireApiLambdaRole
aws iam delete-role-policy --profile $AWS_PROFILE --role-name WildfireWorkerLambdaRole --policy-name WildfireWorkerPolicy
aws iam delete-role        --profile $AWS_PROFILE --role-name WildfireWorkerLambdaRole

# 8. Xóa AWS Budget
aws budgets delete-budget --profile $AWS_PROFILE --region us-east-1 --account-id $AWS_ACCOUNT_ID --budget-name FCAJ-Wildfire-Monthly-5USD
```

---

### 3. Xác minh sau khi dọn dẹp

Đối chiếu danh sách dưới đây với tên và mã tài nguyên của bài thực hành. Giữ nguyên các tài nguyên khác trong tài khoản. Đợi hệ thống cập nhật sau khi xóa. Kiểm tra thêm hai IAM role, hai topic SNS, hai nhóm log Lambda, các alarm và ngân sách. Xem lại chi phí sau kỳ cập nhật tiếp theo. Những khoản phí đã phát sinh vẫn được tính.

```powershell
aws s3 ls --profile $AWS_PROFILE | Select-String "wildfire"
aws ecr describe-repositories --profile $AWS_PROFILE --region $AWS_REGION --query "repositories[].repositoryName"
aws lambda list-functions --profile $AWS_PROFILE --region $AWS_REGION --query "Functions[].FunctionName"
aws cloudfront list-distributions --profile $AWS_PROFILE --query "DistributionList.Items[].{Id:Id,Domain:DomainName,Status:Status}"
aws apigatewayv2 get-apis --profile $AWS_PROFILE --region $AWS_REGION --query "Items[].ApiId"
aws cloudfront list-origin-access-controls --profile $AWS_PROFILE --query "OriginAccessControlList.Items[].Id"
aws dynamodb list-tables --profile $AWS_PROFILE --region $AWS_REGION --query "TableNames"
aws sqs list-queues --profile $AWS_PROFILE --region $AWS_REGION --queue-name-prefix wildfire-inference-
```
