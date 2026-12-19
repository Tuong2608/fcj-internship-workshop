---
title: "Monitoring, Testing & VN Demo"
date: 2026-12-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

In this verification module, you will configure **CloudWatch Alarms + AWS Budgets**, execute 3 live End-to-End tests (including DLQ/error handling), and validate the pipeline on **real Sentinel-2 wildfire imagery from Vietnam**.

---

### Step 1: Configure CloudWatch Alarms & AWS Budgets

The budget monitors total account costs. It sends an email when actual monthly costs exceed **$4** (80% of $5). It cannot stop resources. [AWS Budgets](https://docs.aws.amazon.com/cli/latest/reference/budgets/create-budget.html) expects an array of notification groups even when only one group is configured.

```powershell
# 1. Alarm when any failed message lands in SQS Dead-Letter Queue
aws cloudwatch put-metric-alarm --profile $AWS_PROFILE --region $AWS_REGION `
  --alarm-name WildfireInferenceDLQNotEmpty `
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible `
  --dimensions Name=QueueName,Value=wildfire-inference-dlq `
  --statistic Maximum --period 60 --evaluation-periods 1 --treat-missing-data notBreaching `
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold `
  --alarm-actions $SNS_OPS_ARN

# 2. Alarm when Lambda Worker emits runtime/validation Errors
aws cloudwatch put-metric-alarm --profile $AWS_PROFILE --region $AWS_REGION `
  --alarm-name WildfireWorkerErrors `
  --namespace AWS/Lambda --metric-name Errors `
  --dimensions Name=FunctionName,Value=wildfire-inference-worker `
  --statistic Sum --period 300 --evaluation-periods 1 --treat-missing-data notBreaching `
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold `
  --alarm-actions $SNS_OPS_ARN

# 3. Monthly AWS Budget (notify above 80% of $5)
# This budget covers the account. The threshold only triggers a notification.
$budget = @{
  BudgetName = "FCAJ-Wildfire-Monthly-5USD"
  BudgetLimit = @{ Amount = "5"; Unit = "USD" }
  TimeUnit = "MONTHLY"
  BudgetType = "COST"
} | ConvertTo-Json -Depth 3
$notifications = @(@{
  Notification = @{ NotificationType = "ACTUAL"; ComparisonOperator = "GREATER_THAN"; Threshold = 80; ThresholdType = "PERCENTAGE" }
  Subscribers  = @(@{ SubscriptionType = "EMAIL"; Address = $ALERT_EMAIL })
})
$notif = ConvertTo-Json -InputObject $notifications -Depth 5
[System.IO.File]::WriteAllText("$LabDir\budget.json", $budget, (New-Object System.Text.UTF8Encoding $false))
[System.IO.File]::WriteAllText("$LabDir\budget_notif.json", $notif, (New-Object System.Text.UTF8Encoding $false))
aws budgets create-budget --profile $AWS_PROFILE --region us-east-1 --account-id $AWS_ACCOUNT_ID `
  --budget "file://$LabDir\budget.json" --notifications-with-subscribers "file://$LabDir\budget_notif.json"
```

*Select a screenshot to enlarge it.*

<div class="workshop-shots">

![CloudWatch alarms for worker errors and messages in the DLQ](/images/5-Workshop/5.6-Monitoring-Testing/01_cloudwatch_alarms.png)
CloudWatch actions are enabled for both alarms. The screenshot uses a one-minute period for `WildfireWorkerErrors`. The lab command uses five minutes.

![AWS Budgets shows one verified email address and an 80% alert threshold](/images/5-Workshop/5.6-Monitoring-Testing/02_budget_monthly.png)
Open the AWS Budgets verification email, confirm the recipient address and check for **Verified** under **Email verification**. With a monthly budget of USD 5, the alert triggers when actual costs exceed USD 4 (80%).

</div>

---

### Step 2. Run three tests and verify the results

Use your own `$API_ENDPOINT` and `$CF_URL` from section 5.5. Check that the SQS mapping is enabled and both test inbox subscriptions are confirmed. These tests create jobs and can send real notifications. Run each test once. The website may run EMSR239 automatically if it has no cached result.

#### Submit the jobs from PowerShell

The first request queues a sample. The next two upload files with the exact signed content type. Each PUT URL expires in five minutes. The script keeps the URLs out of the displayed results.

```powershell
function Send-WildfireImage([string]$Path) {
    $file = Get-Item -LiteralPath $Path
    $body = @{ filename = $file.Name; model_mode = "all" } | ConvertTo-Json
    $ticket = Invoke-RestMethod -Method Post -Uri "$API_ENDPOINT/upload-url" `
      -Body $body -ContentType "application/json"
    $null = Invoke-RestMethod -Method Put -Uri $ticket.upload_url `
      -InFile $file.FullName -ContentType "image/tiff"
    return $ticket.job_id
}

$testStart = [DateTimeOffset]::UtcNow.ToUnixTimeMilliseconds()
$fire = Invoke-RestMethod -Method Post -Uri "$API_ENDPOINT/analyze-sample" `
  -ContentType "application/json" `
  -Body '{"sample_id":"EMSR239_AOI01_01","model_mode":"all"}'
$fireId = $fire.job_id
$clearId = Send-WildfireImage ".\sample_data\EMSR214_AOI06_04_S2L2A.tif"
$invalidId = Send-WildfireImage ".\sample_data\invalid_3band_corrupted.tif"
Write-Host "EMSR239 = $fireId | EMSR214 = $clearId | 3-band = $invalidId"
```

<div class="workshop-shots">

![EMSR214 uploaded under its job-specific S3 prefix](/images/5-Workshop/5.6-Monitoring-Testing/03_s3_clear_upload.png)
Under `uploads/`, find the folder matching `$clearId`. In this example the EMSR214 job ID starts with `31390d77`.

</div>

#### Check status and inspect the underlying records

Repeat **only this read-only block** until both valid jobs are `COMPLETED` and the three-band job is `FAILED`. A retry can temporarily change it back to `PROCESSING`. Compare the API response with the DynamoDB item for each ID and check the S3 report and masks for completed jobs.

```powershell
function Get-WildfireResult([string]$JobId) {
    $job = Invoke-RestMethod -Uri "$API_ENDPOINT/jobs/$JobId"
    $job | Select-Object job_id, status, primary_model, burned_area_ha, `
      alert_triggered, alert_sent, inference_ms, error_type, error_message
    $key = @{ job_id = @{ S = $JobId } } | ConvertTo-Json -Depth 3
    Set-Content -LiteralPath "$LabDir\job-key.json" -Value $key -Encoding utf8NoBOM
    aws dynamodb get-item --profile $AWS_PROFILE --region $AWS_REGION `
      --table-name WildfireJobs --consistent-read --key "file://$LabDir\job-key.json" `
      --query "Item.{Id:job_id.S,State:status.S,Area:burned_area_ha.N,Sent:alert_sent.BOOL,Error:error_type.S}"
    if ($job.status -eq "COMPLETED") {
        aws s3 ls "s3://$DATA_BUCKET/results/$JobId/" --profile $AWS_PROFILE
    }
}

foreach ($id in $fireId, $clearId, $invalidId) {
    Get-WildfireResult -JobId $id
}
```

In **DynamoDB → Explore items → WildfireJobs**, select **Query** and enter each `job_id` returned when you submitted the jobs. The examples below show the first eight characters to help match screenshots. Use your full ID for the query.

<div class="workshop-shots">

![EMSR239 completed and published an alert to SNS](/images/5-Workshop/5.6-Monitoring-Testing/04_job_fire.png)
**EMSR239** · Job `44336b58…` is `COMPLETED`. U-Net estimated 1,187.90 ha and `alert_sent=true`.

![Report, RGB image and three masks for the EMSR239 job in S3](/images/5-Workshop/5.6-Monitoring-Testing/05_s3_fire_results.png)
**S3 results** · The matching `results/44336b58…/` prefix holds `report.json`, `rgb.png` and three segmentation masks.

![EMSR214 completed below the alert threshold](/images/5-Workshop/5.6-Monitoring-Testing/06_job_clear.png)
**EMSR214** · Job `31390d77…` matches the uploaded file. The estimate of 7.34 ha is below 10 ha, so `alert_sent=false`.

![Three-band image job failed input validation](/images/5-Workshop/5.6-Monitoring-Testing/07_job_invalid.png)
**Three-band image** · The row for `959721bd…` shows `status=FAILED` and `error_type=ValidationError`. The green banner refers to the DynamoDB query completing.

</div>

#### Compare with the reference run

These results come from `deployment-outputs-cloudfront.json`. Use the expected state and threshold as acceptance criteria. Times depend on the execution environment.

| Test | Expected result in DynamoDB | Reference measurement | Notification check |
|---|---|---|---|
| EMSR239 sample | `COMPLETED`, U-Net ≥ 10 ha | 1,187.90 ha, 11.93 s processing | `alert_sent=true`. Match the job ID with the message in the test inbox. |
| EMSR214 upload | `COMPLETED`, U-Net < 10 ha | U-Net 7.34 ha, UPerNet 0 ha, V3 309.93 ha, 31.61 s processing | `alert_sent=false`. V3 alone does not decide the alert in `all` mode. |
| Three-band upload | `FAILED`, `error_type=ValidationError` | 0.20 s Lambda duration in the recorded run | Check worker errors and then the DLQ. |

`alert_triggered` records the threshold decision. `alert_sent` records a successful publish to SNS. Check inbox delivery separately. For the web alternative, open `$CF_URL`, select a sample or upload the file in **AWS Cloud Ops & Upload**, and record the job ID. The fault-test button uses the S3 sample from section 5.3 and exercises a different entry path from a direct PUT.

<div class="workshop-shots">

![EMSR239 alert received in the test inbox](/images/5-Workshop/5.6-Monitoring-Testing/08_fire_email.png)
**Test inbox** · The SNS email shows job `44336b58…`, the EMSR239 scene, an area of 1,187.90 ha and the 10 ha threshold.

![Original EMSR239 scene and predicted U-Net mask in the Web GIS application](/images/5-Workshop/5.6-Monitoring-Testing/09_fire_webgis.png)
**Web GIS** · In **AWS Cloud Live** mode, the original EMSR239 scene appears on the left and the U-Net prediction in red on the right.

</div>

#### Inspect CloudWatch and the DLQ

```powershell
aws logs filter-log-events --profile $AWS_PROFILE --region $AWS_REGION `
  --log-group-name "/aws/lambda/wildfire-inference-worker" --start-time $testStart `
  --filter-pattern "REPORT" --query "events[].message" --output text
aws logs filter-log-events --profile $AWS_PROFILE --region $AWS_REGION `
  --log-group-name "/aws/lambda/wildfire-inference-worker" --start-time $testStart `
  --filter-pattern "ValidationError" --query "events[].message" --output text
aws cloudwatch list-metrics --profile $AWS_PROFILE --region $AWS_REGION `
  --namespace WildfirePlatform --query "Metrics[].MetricName"
aws cloudwatch describe-alarms --profile $AWS_PROFILE --region $AWS_REGION `
  --alarm-names WildfireInferenceDLQNotEmpty WildfireWorkerErrors `
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue}"
aws sqs get-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION `
  --queue-url $DLQ_URL --attribute-names ApproximateNumberOfMessages
```

<div class="workshop-shots">

![Runtime and memory use for a worker Lambda invocation](/images/5-Workshop/5.6-Monitoring-Testing/10_worker_report.png)
**Runtime** · This invocation’s `REPORT` line records 49.53 seconds and 1,601 MB of peak memory. Timings vary between runs.

![Worker log shows why the three-band input failed validation](/images/5-Workshop/5.6-Monitoring-Testing/11_worker_validation.png)
**Input error** · The log for `959721bd…` shows that the worker expected 12 bands and received 3.

![WildfirePlatform metrics and invalid input count](/images/5-Workshop/5.6-Monitoring-Testing/12_cloudwatch_metrics.png)
In the `WildfirePlatform` namespace, `InvalidImageCount` shows one invalid input in the selected interval.

</div>

In CloudWatch, look for `InferenceLatencyMs`, `BurnedAreaHectares`, `ProcessedJobsCount` and `InvalidImageCount`. Check the alarm history if an alarm has already returned to OK. With a 360-second visibility timeout and two receives, allow roughly 12 minutes or longer for redrive. In the SQS console, match the failed job ID in the message's S3 object key. Leave the message available for inspection.

<div class="workshop-shots">

![The DLQ message contains the S3 key of the failed three-band job](/images/5-Workshop/5.6-Monitoring-Testing/13_dlq_message.png)
**DLQ message** · The key `uploads/959721bd…/invalid_3band_corrupted.tif` matches the job ID in DynamoDB and the worker log.

![CloudWatch shows the DLQ alarm and a successful SNS action on 14 December 2026](/images/5-Workshop/5.6-Monitoring-Testing/14_dlq_alarm_history.png)
**Alarm history** · At 07:51:18 UTC on 14 December 2026, `WildfireInferenceDLQNotEmpty` changed from **OK** to **In alarm**. At the same time, CloudWatch recorded a successful notification to the SNS topic `wildfire-ops-alarm-topic`. Match the S3 key in the DLQ message to identify the failed job.

</div>

### Step 3. Analyze the Hoàng Liên scene from Vietnam

[Download the Hoàng Liên, Sa Pa image (.tif, 11.91 MiB)](https://raw.githubusercontent.com/toane54111/Wirefire_Detect/main/aws-serverless-deploy/sample_data/VN_HoangLien_SaPa_20240306_S2L2A.tif) · A 12-band Sentinel-2 L2A GeoTIFF captured on **6 March 2024**.

**Try the web demo.** Open the [live application](https://de8jw87y3dcyx.cloudfront.net). In **Analysis**, select **Image source** → **Upload your own .tif** → **Choose a .tif file**. Select the downloaded file, click **Upload to S3 & Analyze** once and wait for the map to show the results.

**Test your own AWS deployment with PowerShell.** If you cloned the repository in section 5.2, the same file is already in `sample_data/`. Run `Send-WildfireImage` once. While the job is running, repeat only `Get-WildfireResult -JobId $vnId` to check its status.

```powershell
$vnId = Send-WildfireImage ".\sample_data\VN_HoangLien_SaPa_20240306_S2L2A.tif"
Get-WildfireResult -JobId $vnId
```

<div class="workshop-shots">

![Hoàng Liên scene result in the WildfireJobs table](/images/5-Workshop/5.6-Monitoring-Testing/15_job_hoang_lien.png)
**Hoàng Liên** · The `WildfireJobs` record shows a U-Net estimate of 252.60 ha, `COMPLETED` status and `alert_sent=true`.

</div>

Reference estimates are **252.60 ha** for U-Net (9 clusters), **214.96 ha** for UPerNet (6) and **105.30 ha** for V3 (12). The primary estimate exceeds the alert threshold. These numbers are model predictions. The map link points to the image center. To fetch a separate crop from Earth Search, optionally run the downloader below. The selected image can vary as the catalog changes.

```powershell
& $PythonExe scripts/download_vietnam_wildfire.py --preset hoanglien_2024 `
  --output "$LabDir\hoanglien-refresh.tif"
```

![Hoang Lien National Park Wildfire Segmentation](/images/5-Workshop/5.6-Monitoring-Testing/vn_hoanglien_segmentation.png)
*(Grid left-to-right, top-to-bottom: Sentinel-2 True-Color RGB over Hoang Lien National Park, U-Net overlay, UPerNet ResNet50 overlay, and Baseline V3 overlay.)*

---

### Step 4: Cost Estimation Reconciliation (AWS Pricing Calculator)

* **Public AWS Pricing Calculator Link:** [FCAJ Wildfire Serverless Platform (ap-southeast-1)](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be)
* **Exported PDF:** [budget_estimation.pdf](/attachments/budget_estimation.pdf)

![AWS Pricing Calculator Summary](/images/5-Workshop/5.6-Monitoring-Testing/pricing_calculator_summary.png)

The shared estimate dated 1 December 2026 is **USD 3.20 per month** or **USD 38.40 for 12 months**. It assumes 100 scenes per month, 1 GB each for S3, ECR and DynamoDB, and 10 GB of CloudFront data transfer. Actual charges depend on usage and account benefits.

To limit ongoing charges, expire uploads after one day and results after seven days, retain only two ECR images and keep logs for 14 days. Check the [detailed cost breakdown](../../2-proposal/) and save your test evidence before cleanup.
