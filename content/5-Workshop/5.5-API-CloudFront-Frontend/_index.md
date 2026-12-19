---
title: "API Gateway, CloudFront OAC & Web UI"
date: 2026-12-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

In this module, you will deploy the **HTTP API Gateway + Lambda API Handler**, provision **Amazon CloudFront + Origin Access Control (OAC)** to securely serve the Web GIS Workbench over HTTPS from a private S3 bucket, and lock down CORS to the CloudFront origin.

---

### Step 1: Package & Deploy Lambda API Handler (`Python 3.12 ZIP`, `256 MB`)

> **Regional S3 SigV4 Note:** Newly created S3 buckets in `ap-southeast-1` may temporarily return `HTTP 307 Temporary Redirect` on the global `*.s3.amazonaws.com` hostname during their first 24 hours, breaking browser CORS preflights and large (> 24 MB) TLS uploads. `api_handler.py` explicitly configures `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` with `Config(signature_version="s3v4")`.

```powershell
# 1. Package API Lambda source
New-Item -ItemType Directory -Path "$LabDir\api_pkg" -Force | Out-Null
Copy-Item backend/api/api_handler.py, backend/api/sample_manifest.json "$LabDir\api_pkg\" -Force
Compress-Archive -Path "$LabDir\api_pkg\*" -DestinationPath "$LabDir\api_handler.zip" -Force

# 2. Create 14-day Log Group & Lambda Function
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

*Select a screenshot to enlarge it.*

<div class="workshop-shots">

![Memory and timeout for the API Lambda](/images/5-Workshop/5.5-API-CloudFront-Frontend/01_lambda_api.png)
The `wildfire-api-handler` function uses 256 MB and a 15-second timeout. The diagram also shows the API Gateway connection added in step 2.

</div>

---

### Step 2: Provision Amazon API Gateway (HTTP API v2) & Stage Throttling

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

# Create $default stage with AutoDeploy and rate limiting (10 req/s, Burst 20)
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

![Six HTTP API routes for the image analysis workflow](/images/5-Workshop/5.5-API-CloudFront-Frontend/02_api_routes.png)
Expand **Routes** to check all four GET routes and both POST routes.

![API Gateway routes sample analysis to the API Lambda](/images/5-Workshop/5.5-API-CloudFront-Frontend/03_api_integration.png)
Under **Integrations**, `POST /analyze-sample` invokes `wildfire-api-handler` with payload format 2.0.

![Automatic deployment enabled for the default stage](/images/5-Workshop/5.5-API-CloudFront-Frontend/04_api_stage.png)
The `$default` stage has **Automatic Deployment** enabled. Use your own **Invoke URL** to test the API in step 5.

</div>

---

### Step 3: Create CloudFront OAC + Distribution & Lock S3 Frontend Policy

Create a SigV4 **Origin Access Control (OAC)** bound to `$FRONTEND_BUCKET`, enforce HTTPS (`redirect-to-https`), and apply a Bucket Policy granting read access **exclusively to this CloudFront Distribution ARN**:

```powershell
# 1. Create CloudFront OAC
$oacCfg = @{
  Name                          = "WildfireFrontendOAC"
  Description                   = "OAC for private Wildfire Frontend S3 bucket"
  SigningProtocol               = "sigv4"
  SigningBehavior               = "always"
  OriginAccessControlOriginType = "s3"
} | ConvertTo-Json
[System.IO.File]::WriteAllText("$LabDir\oac.json", $oacCfg, (New-Object System.Text.UTF8Encoding $false))
$OAC_ID = (aws cloudfront create-origin-access-control --profile $AWS_PROFILE --origin-access-control-config "file://$LabDir\oac.json" --query "OriginAccessControl.Id" --output text).Trim()

# 2. Create CloudFront Distribution pointing to Private S3 Origin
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

# 3. Restrict S3 Frontend Bucket Policy to CloudFront Distribution SourceArn only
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

![CloudFront distribution serving the Web GIS application](/images/5-Workshop/5.5-API-CloudFront-Frontend/05_cloudfront_distribution.png)
Under **General**, find the distribution domain name and check that **Default root object** is `index.html`.

![Origin access control selected for the CloudFront S3 origin](/images/5-Workshop/5.5-API-CloudFront-Frontend/06_cloudfront_oac.png)
The demo S3 origin uses the OAC named `wildfire-frontend-oac`. The lab command names it `WildfireFrontendOAC`.

![Frontend bucket policy scopes read access to the CloudFront distribution](/images/5-Workshop/5.5-API-CloudFront-Frontend/07_s3_frontend_policy.png)
In the frontend bucket policy, match `AWS:SourceArn` to the new distribution ARN. The policy grants `s3:GetObject`.

</div>

---

### Step 4: Enforce Strict Origin CORS & Sync Web GIS Frontend

Use the same `$CF_URL` origin (no trailing slash) for Lambda, API Gateway and the data bucket. The [S3 CORS rules](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-cors.html) must be an array, even for one rule. Upload the live `config.js` from the temporary directory so the local preview stays in demo mode.

```powershell
# 1. Update API Lambda Env, HTTP API CORS, and Data Bucket CORS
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

# 2. Publish the live configuration separately from the local preview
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

![HTTP API CORS allows the CloudFront web origin](/images/5-Workshop/5.5-API-CloudFront-Frontend/08_api_cors.png)
HTTP API CORS allows `GET`, `POST` and `OPTIONS` from the CloudFront HTTPS origin.

![Data bucket CORS allows image uploads from the CloudFront application](/images/5-Workshop/5.5-API-CloudFront-Frontend/09_s3_data_cors.png)
The data bucket allows `PUT`, `GET` and `HEAD` from the same origin.

![Web application files published to the frontend bucket](/images/5-Workshop/5.5-API-CloudFront-Frontend/10_s3_frontend_files.png)
After the sync, look for `index.html`, `app.js` and `config.js` at the root of the frontend bucket.

</div>

---

### Step 5: Verify CloudFront OAC Security & API Health

Once CloudFront Distribution status reaches `Deployed`, verify end-to-end origin isolation:

```powershell
# 1. CloudFront HTTPS access -> must return HTTP 200
curl.exe -s -o NUL -w "CloudFront HTTPS status: %{http_code}`n" "$CF_URL/"

# 2. Direct S3 Frontend Origin -> must return HTTP 403 Forbidden (proving OAC isolation)
curl.exe -s -o NUL -w "Direct Private S3 status: %{http_code}`n" "https://$S3_DOMAIN/index.html"

# 3. Verify API /health & CORS Access-Control-Allow-Origin header
curl.exe -i -s -H "Origin: $CF_URL" "$API_ENDPOINT/health"
```


Confirm HTTP 200 on CloudFront, HTTP 403 on the unsigned S3 request and the expected origin in the API response. Verify the API configuration below before opening the site. If the site already served a previous version, refresh the cached `/config.js` in CloudFront and reload the page.

<div class="workshop-shots">

![CloudFront, direct S3 access and API health checks](/images/5-Workshop/5.5-API-CloudFront-Frontend/11_http_checks.png)
This example uses `curl.exe -I` to inspect headers. CloudFront returns 200, direct S3 access returns 403 and `/health` returns 200 with the expected `Access-Control-Allow-Origin`.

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

Expect four EMSR scenes and `INVALID_3BAND_TEST`. Configure alarms in section 5.6 before loading the site. The first page view can enqueue a job.
