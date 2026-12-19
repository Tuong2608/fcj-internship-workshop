---
title: "API Gateway, CloudFront OAC & Web GIS"
date: 2026-12-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Trong phần này, bạn triển khai tầng **HTTP API Gateway + Lambda API Handler**, tạo **Amazon CloudFront + Origin Access Control (OAC)** phân phối Web GIS Workbench qua HTTPS từ S3 Private, và khóa chặt CORS theo domain CloudFront.

---

### Bước 1: Đóng gói & Triển khai Lambda API Handler (`Python 3.12 ZIP`, `256 MB`)

> **Lưu ý SigV4 Regional Endpoint:** Khi mới tạo S3 bucket ở `ap-southeast-1`, endpoint global `*.s3.amazonaws.com` thường trả về `HTTP 307 Temporary Redirect` trong 24 giờ đầu, làm gãy CORS preflight hoặc lỗi TLS khi trình duyệt upload ảnh lớn > 24 MB. Trong `api_handler.py`, S3 client bắt buộc cấu hình `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` và `Config(signature_version="s3v4")`.

```powershell
# 1. Đóng gói mã nguồn Lambda API
New-Item -ItemType Directory -Path "$LabDir\api_pkg" -Force | Out-Null
Copy-Item backend/api/api_handler.py, backend/api/sample_manifest.json "$LabDir\api_pkg\" -Force
Compress-Archive -Path "$LabDir\api_pkg\*" -DestinationPath "$LabDir\api_handler.zip" -Force

# 2. Tạo Log Group (retention 14 ngày) & Lambda Function
$API_ROLE_ARN = "arn:aws:iam::${AWS_ACCOUNT_ID}:role/WildfireApiLambdaRole"
aws logs create-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-api-handler"
aws logs put-retention-policy --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-api-handler" --retention-in-days 14

aws lambda create-function --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-api-handler `
  --runtime python3.12 --handler api_handler.handler `
  --role $API_ROLE_ARN `
  --zip-file "fileb://$LabDir\api_handler.zip" `
  --timeout 15 --memory-size 256

aws lambda wait function-active-v2 --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-api-handler
```

*Nhấn vào ảnh để phóng to.*

<div class="workshop-shots">

![Bộ nhớ và thời gian chờ của Lambda API](/images/5-Workshop/5.5-API-CloudFront-Frontend/01_lambda_api.png)
Hàm `wildfire-api-handler` dùng 256 MB và timeout 15 giây. Sơ đồ trong ảnh đã có kết nối API Gateway được tạo ở bước 2.

</div>

---

### Bước 2: Tạo Amazon API Gateway (HTTP API v2) & Stage Throttling

```powershell
$API_LAMBDA_ARN = (aws lambda get-function --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-api-handler --query "Configuration.FunctionArn" --output text).Trim()

$API_ID = (aws apigatewayv2 create-api --profile $AWS_PROFILE --region $AWS_REGION `
  --name wildfire-http-api --protocol-type HTTP --query ApiId --output text).Trim()
$API_ENDPOINT = "https://$API_ID.execute-api.$AWS_REGION.amazonaws.com"

$INTEG_ID = (aws apigatewayv2 create-integration --profile $AWS_PROFILE --region $AWS_REGION `
  --api-id $API_ID --integration-type AWS_PROXY --integration-uri $API_LAMBDA_ARN `
  --payload-format-version "2.0" --query IntegrationId --output text).Trim()

foreach ($route in @("GET /health", "GET /samples", "POST /upload-url", "POST /analyze-sample", "GET /jobs", "GET /jobs/{job_id}")) {
    aws apigatewayv2 create-route --profile $AWS_PROFILE --region $AWS_REGION `
      --api-id $API_ID --route-key $route --target "integrations/$INTEG_ID" | Out-Null
}

# Tạo Stage $default bật AutoDeploy & giới hạn Throttling chống spam (10 req/s, Burst 20)
aws apigatewayv2 create-stage --profile $AWS_PROFILE --region $AWS_REGION `
  --api-id $API_ID --stage-name '$default' --auto-deploy `
  --default-route-settings "ThrottlingRateLimit=10,ThrottlingBurstLimit=20"

aws lambda add-permission --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-api-handler `
  --statement-id AllowHttpApiInvoke --action lambda:InvokeFunction `
  --principal apigateway.amazonaws.com `
  --source-arn "arn:aws:execute-api:${AWS_REGION}:${AWS_ACCOUNT_ID}:${API_ID}/*/*"

Write-Host "API Endpoint: $API_ENDPOINT"
```

<div class="workshop-shots">

![Sáu route của HTTP API phục vụ phân tích ảnh](/images/5-Workshop/5.5-API-CloudFront-Frontend/02_api_routes.png)
Mở rộng cây **Routes** để kiểm tra bốn phương thức GET và hai phương thức POST.

![API Gateway chuyển yêu cầu phân tích ảnh mẫu tới Lambda API](/images/5-Workshop/5.5-API-CloudFront-Frontend/03_api_integration.png)
Trong **Integrations**, `POST /analyze-sample` gọi `wildfire-api-handler` với payload phiên bản 2.0.

![Stage mặc định bật triển khai tự động](/images/5-Workshop/5.5-API-CloudFront-Frontend/04_api_stage.png)
Stage `$default` đã bật **Automatic Deployment**. Dùng **Invoke URL** của chính bạn để kiểm tra API ở bước 5.

</div>

---

### Bước 3: Tạo CloudFront OAC + Distribution & Khóa S3 Frontend Bucket Policy

Tạo **Origin Access Control (OAC)** chuẩn SigV4, gắn với `$FRONTEND_BUCKET`, bật ép buộc HTTPS (`redirect-to-https`) và cấp quyền **chỉ cho phép Distribution vừa tạo** đọc từ S3:

```powershell
# 1. Tạo CloudFront OAC
$oacCfg = @{
  Name                          = "WildfireFrontendOAC"
  Description                   = "OAC for private Wildfire Frontend S3 bucket"
  SigningProtocol               = "sigv4"
  SigningBehavior               = "always"
  OriginAccessControlOriginType = "s3"
} | ConvertTo-Json
[System.IO.File]::WriteAllText("$LabDir\oac.json", $oacCfg, (New-Object System.Text.UTF8Encoding $false))
$OAC_ID = (aws cloudfront create-origin-access-control --profile $AWS_PROFILE --origin-access-control-config "file://$LabDir\oac.json" --query "OriginAccessControl.Id" --output text).Trim()

# 2. Tạo CloudFront Distribution trỏ về Private S3 Origin
$S3_DOMAIN = "$FRONTEND_BUCKET.s3.$AWS_REGION.amazonaws.com"
$cfCfg = @{
  CallerReference   = "wildfire-cf-$(Get-Date -Format 'yyyyMMddHHmmss')"
  Comment           = "Wildfire AI Web GIS Workbench (CloudFront + OAC)"
  Enabled           = $true
  DefaultRootObject = "index.html"
  Origins           = @{
    Quantity = 1
    Items    = @(@{
      Id                    = "S3FrontendOrigin"
      DomainName            = $S3_DOMAIN
      OriginAccessControlId = $OAC_ID
      S3OriginConfig        = @{ OriginAccessIdentity = "" }
    })
  }
  DefaultCacheBehavior = @{
    TargetOriginId       = "S3FrontendOrigin"
    ViewerProtocolPolicy = "redirect-to-https"
    AllowedMethods       = @{ Quantity = 2; Items = @("GET", "HEAD"); CachedMethods = @{ Quantity = 2; Items = @("GET", "HEAD") } }
    CachePolicyId        = "658327ea-f89d-4fab-a63d-7e88639e58f6"
    Compress             = $true
  }
} | ConvertTo-Json -Depth 10
[System.IO.File]::WriteAllText("$LabDir\cf_dist.json", $cfCfg, (New-Object System.Text.UTF8Encoding $false))

$CF_INFO = aws cloudfront create-distribution --profile $AWS_PROFILE --distribution-config "file://$LabDir\cf_dist.json" --output json | ConvertFrom-Json
$CF_ID = $CF_INFO.Distribution.Id
$CF_ARN = $CF_INFO.Distribution.ARN
$CF_URL = "https://$($CF_INFO.Distribution.DomainName)"

# 3. Gắn S3 Bucket Policy chỉ cho phép CloudFront Distribution ARN truy cập (chặn direct S3)
$fePolicy = @{
  Version   = "2012-10-17"
  Statement = @(@{
    Sid       = "AllowCloudFrontServicePrincipalReadOnly"
    Effect    = "Allow"
    Principal = @{ Service = "cloudfront.amazonaws.com" }
    Action    = "s3:GetObject"
    Resource  = "arn:aws:s3:::$FRONTEND_BUCKET/*"
    Condition = @{ StringEquals = @{ "AWS:SourceArn" = $CF_ARN } }
  })
} | ConvertTo-Json -Depth 6
[System.IO.File]::WriteAllText("$LabDir\fe_policy.json", $fePolicy, (New-Object System.Text.UTF8Encoding $false))
aws s3api put-bucket-policy --profile $AWS_PROFILE --bucket $FRONTEND_BUCKET --policy "file://$LabDir\fe_policy.json"

Write-Host "CloudFront Live URL: $CF_URL (Distribution ID: $CF_ID)"
```

<div class="workshop-shots">

![CloudFront phân phối giao diện Web GIS của workshop](/images/5-Workshop/5.5-API-CloudFront-Frontend/05_cloudfront_distribution.png)
Trong **General**, lấy tên miền của distribution và kiểm tra **Default root object** là `index.html`.

![Thiết lập Origin access control của origin S3 trên CloudFront](/images/5-Workshop/5.5-API-CloudFront-Frontend/06_cloudfront_oac.png)
Origin S3 trong bản demo dùng OAC `wildfire-frontend-oac`. Lệnh trong bài tạo OAC tên `WildfireFrontendOAC`.

![Bucket frontend giới hạn quyền đọc theo distribution CloudFront](/images/5-Workshop/5.5-API-CloudFront-Frontend/07_s3_frontend_policy.png)
Trong policy của bucket frontend, đối chiếu `AWS:SourceArn` với ARN của distribution vừa tạo. Quyền đọc là `s3:GetObject`.

</div>

---

### Bước 4: Khóa chặt CORS & Đồng bộ Web GIS Frontend

Đặt cùng origin `$CF_URL` (không thêm dấu gạch chéo cuối) cho Lambda, API Gateway và bucket dữ liệu. [Cấu hình CORS của S3](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-cors.html) yêu cầu một mảng ngay cả khi chỉ có một quy tắc. Tải `config.js` từ thư mục tạm lên S3 để bản xem trước trên máy vẫn dùng chế độ demo.

```powershell
# 1. Cập nhật Env Lambda API + CORS HTTP API + CORS S3 Data Bucket
$apiEnv = @{ Variables = @{ DATA_BUCKET = $DATA_BUCKET; JOBS_TABLE = "WildfireJobs"; SQS_QUEUE_URL = $SQS_URL; CORS_ALLOW_ORIGIN = $CF_URL } } | ConvertTo-Json -Depth 3
[System.IO.File]::WriteAllText("$LabDir\api_env.json", $apiEnv, (New-Object System.Text.UTF8Encoding $false))
aws lambda update-function-configuration --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-api-handler --environment "file://$LabDir\api_env.json"
aws lambda wait function-updated-v2 --profile $AWS_PROFILE --region $AWS_REGION `
  --function-name wildfire-api-handler

$apiCors = @{ AllowOrigins = @($CF_URL); AllowMethods = @("GET", "POST", "OPTIONS"); AllowHeaders = @("Content-Type", "Authorization") } | ConvertTo-Json
[System.IO.File]::WriteAllText("$LabDir\api_cors.json", $apiCors, (New-Object System.Text.UTF8Encoding $false))
aws apigatewayv2 update-api --profile $AWS_PROFILE --region $AWS_REGION --api-id $API_ID --cors-configuration "file://$LabDir\api_cors.json"

$s3CorsRules = @(Get-Content -LiteralPath iam/s3-cors.json -Raw | ConvertFrom-Json)
$s3CorsRules[0].AllowedOrigins = @($CF_URL)
[System.IO.File]::WriteAllText("$LabDir\s3_cors.json", (@{ CORSRules = @($s3CorsRules) } | ConvertTo-Json -Depth 5), (New-Object System.Text.UTF8Encoding $false))
aws s3api put-bucket-cors --profile $AWS_PROFILE --bucket $DATA_BUCKET --cors-configuration "file://$LabDir\s3_cors.json"

# 2. Tải cấu hình trực tuyến lên riêng để giữ nguyên bản chạy cục bộ
$liveCfg = @"
window.WILDFIRE_CONFIG = {
  API_BASE_URL: "$API_ENDPOINT",
  DEMO_MODE: false,
  ALERT_THRESHOLD_HA: 10.0,
};
"@
Set-Content -LiteralPath "$LabDir\config.js" -Value $liveCfg -Encoding utf8NoBOM
aws s3 sync frontend/ "s3://$FRONTEND_BUCKET/" --exclude "config.js" --profile $AWS_PROFILE
aws s3 cp "$LabDir\config.js" "s3://$FRONTEND_BUCKET/config.js" --profile $AWS_PROFILE `
  --content-type "application/javascript" --cache-control "no-cache"
aws cloudfront wait distribution-deployed --profile $AWS_PROFILE --id $CF_ID
```

<div class="workshop-shots">

![HTTP API cho phép origin của giao diện CloudFront](/images/5-Workshop/5.5-API-CloudFront-Frontend/08_api_cors.png)
CORS của HTTP API cho phép `GET`, `POST` và `OPTIONS` từ origin HTTPS của CloudFront.

![CORS của bucket dữ liệu cho phép tải ảnh từ giao diện CloudFront](/images/5-Workshop/5.5-API-CloudFront-Frontend/09_s3_data_cors.png)
CORS của bucket dữ liệu dùng cùng origin và cho phép `PUT`, `GET`, `HEAD`.

![Các tệp giao diện đã đồng bộ lên bucket frontend](/images/5-Workshop/5.5-API-CloudFront-Frontend/10_s3_frontend_files.png)
Sau khi đồng bộ, kiểm tra `index.html`, `app.js` và `config.js` ở thư mục gốc của bucket frontend.

</div>

---

### Bước 5: Xác minh bảo mật CloudFront OAC & API `/health`

Đợi Distribution chuyển sang trạng thái `Deployed` rồi kiểm tra bảo mật 2 chiều:

```powershell
# 1. Truy cập qua CloudFront -> phải trả HTTP 200
curl.exe -s -o NUL -w "CloudFront HTTPS status: %{http_code}`n" "$CF_URL/"

# 2. Truy cập trực tiếp S3 Frontend Origin -> phải trả HTTP 403 Forbidden (chứng minh OAC hoạt động)
curl.exe -s -o NUL -w "Direct Private S3 status: %{http_code}`n" "https://$S3_DOMAIN/index.html"

# 3. Kiểm tra API /health & CORS header
curl.exe -i -s -H "Origin: $CF_URL" "$API_ENDPOINT/health"
```


Kiểm tra CloudFront trả HTTP 200, yêu cầu không ký tới S3 trả HTTP 403 và phản hồi API có đúng origin. Kiểm tra cấu hình API bằng lệnh sau trước khi mở website. Nếu website từng phục vụ phiên bản cũ, làm mới bộ nhớ đệm của `/config.js` trên CloudFront rồi tải lại trang.

<div class="workshop-shots">

![Kết quả kiểm tra CloudFront, truy cập S3 trực tiếp và API health](/images/5-Workshop/5.5-API-CloudFront-Frontend/11_http_checks.png)
Ví dụ dùng `curl.exe -I` để xem header. CloudFront trả 200, S3 trực tiếp trả 403 và `/health` trả 200 với đúng `Access-Control-Allow-Origin`.

</div>

```powershell
$health = Invoke-RestMethod -Uri "$API_ENDPOINT/health"
if ($health.status -ne "healthy" -or -not $health.data_bucket_configured -or
    -not $health.sqs_configured -or $health.jobs_table -ne "WildfireJobs") {
    throw "Check Lambda API environment variables"
}
$manifest = Invoke-RestMethod -Uri "$API_ENDPOINT/samples"
$manifest.samples | Select-Object id, s3_key, is_error_test
```

Danh sách phải có bốn ảnh EMSR và `INVALID_3BAND_TEST`. Hãy cấu hình cảnh báo ở mục 5.6 trước khi mở website vì lần truy cập đầu tiên có thể tạo tác vụ.
