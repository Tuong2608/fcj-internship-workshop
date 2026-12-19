---
title: "Storage, Queues, DB & IAM"
date: 2026-12-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

In this module, you will provision the private object storage layer, asynchronous SQS/DLQ buffers, DynamoDB job tracker, SNS alerting topics, and least-privilege IAM execution roles.

---

### Step 1: Create Private S3 Buckets & Data Lifecycle Rules

Both S3 buckets enforce `BlockPublicAccess = ALL`. Apply S3 Lifecycle rules on the data bucket to expire temporary raw uploads (`uploads/`) after **1 day** and derived artifacts (`results/`) after **7 days**:

```powershell
# 1. Create Private Data Bucket
aws s3api create-bucket --profile $AWS_PROFILE --region $AWS_REGION `
  --bucket $DATA_BUCKET --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --profile $AWS_PROFILE --bucket $DATA_BUCKET `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 2. Create Private Frontend Bucket (CloudFront OAC bucket policy added in Section 5.5)
aws s3api create-bucket --profile $AWS_PROFILE --region $AWS_REGION `
  --bucket $FRONTEND_BUCKET --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3api put-public-access-block --profile $AWS_PROFILE --bucket $FRONTEND_BUCKET `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# 3. Apply Lifecycle Policy & upload Sentinel-2 sample scenes
aws s3api put-bucket-lifecycle-configuration --profile $AWS_PROFILE `
  --bucket $DATA_BUCKET --lifecycle-configuration file://iam/s3-lifecycle-uploads.json

aws s3 sync sample_data/ "s3://$DATA_BUCKET/samples/" --exclude "*" --include "EMSR*.tif" --include "invalid_3band_corrupted.tif" --profile $AWS_PROFILE
```

*Select a screenshot to enlarge it.*

<div class="workshop-shots">

![All public access is blocked on the S3 data bucket](/images/5-Workshop/5.3-Storage-Queue-Database/01_s3_data_private.png)
Under **Permissions**, check that **Block all public access** is **On** for the data bucket.

![All public access is blocked on the S3 frontend bucket](/images/5-Workshop/5.3-Storage-Queue-Database/02_s3_frontend_private.png)
Check the same setting on the frontend bucket. Section 5.5 gives CloudFront access through OAC.

![Two lifecycle rules on the data bucket](/images/5-Workshop/5.3-Storage-Queue-Database/03_s3_lifecycle.png)
Under **Management**, both rules are **Enabled**. Uploads expire after one day and results after seven days.

</div>

The sample button reads four EMSR images and the fault-test button reads `samples/invalid_3band_corrupted.tif`. Keep the Sa Pa image locally for the upload test. Only writes to `uploads/` trigger inference.

```powershell
aws s3 ls "s3://$DATA_BUCKET/samples/" --profile $AWS_PROFILE
```

<div class="workshop-shots">

![Four Sentinel-2 scenes and the three-band validation fixture](/images/5-Workshop/5.3-Storage-Queue-Database/04_s3_samples.png)
The `samples/` prefix contains four EMSR scenes and the test file `invalid_3band_corrupted.tif`.

</div>

---

### Step 2: Create Amazon DynamoDB Table (`WildfireJobs`) with TTL

Use **On-Demand (`PAY_PER_REQUEST`)** billing for true Scale-to-Zero pricing and enable **Time to Live (TTL) on `ttl`**:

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

![WildfireJobs table with job_id as the partition key](/images/5-Workshop/5.3-Storage-Queue-Database/05_dynamodb_jobs.png)
The `WildfireJobs` table is **Active** with **On-demand** capacity and a String partition key named `job_id`.

![DynamoDB TTL uses the ttl attribute](/images/5-Workshop/5.3-Storage-Queue-Database/06_dynamodb_ttl.png)
Under **Time to Live (TTL)**, look for **On** and the lowercase attribute `ttl`.

</div>

---

### Step 3: Create Amazon SQS + DLQ & S3 Event Notifications

Create the Dead-Letter Queue (`wildfire-inference-dlq`) first, then create `wildfire-inference-queue` with `VisibilityTimeout = 360s` (> `300s` worker timeout) and `maxReceiveCount = 2`:

The following helper resolves the three placeholders used by the SQS and IAM policies. Run it once in this session. Use the names in the lab because the policy templates already contain the queue, table and topic names.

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

The lab uses a short retry cycle to make the DLQ visible during a session. The two receives include the initial delivery. For a production workload with a 300-second function timeout and no batching window, [AWS recommends](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) a visibility timeout of at least 1,800 seconds and at least five receives.

```powershell
# 1. Create DLQ & Main Queue
$DLQ_URL = (aws sqs create-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-name wildfire-inference-dlq --query QueueUrl --output text).Trim()
Start-Sleep -Seconds 1
$DLQ_ARN = (aws sqs get-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION --queue-url $DLQ_URL --attribute-names QueueArn --query "Attributes.QueueArn" --output text).Trim()

$redrive = @{ deadLetterTargetArn = $DLQ_ARN; maxReceiveCount = 2 } | ConvertTo-Json -Compress
$sqsAttrs = @{ VisibilityTimeout = "360"; ReceiveMessageWaitTimeSeconds = "20"; RedrivePolicy = $redrive } | ConvertTo-Json
[System.IO.File]::WriteAllText("$LabDir\sqs_attrs.json", $sqsAttrs, (New-Object System.Text.UTF8Encoding $false))

$SQS_URL = (aws sqs create-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-name wildfire-inference-queue --attributes "file://$LabDir\sqs_attrs.json" --query QueueUrl --output text).Trim()
Start-Sleep -Seconds 1
$SQS_ARN = (aws sqs get-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION --queue-url $SQS_URL --attribute-names QueueArn --query "Attributes.QueueArn" --output text).Trim()

# 2. Allow S3 bucket to publish ObjectCreated notifications to SQS
$sqsPol = Resolve-WildfirePolicy "iam/sqs-s3-policy.json"
[System.IO.File]::WriteAllText("$LabDir\sqs_pol.json", (@{ Policy = $sqsPol } | ConvertTo-Json), (New-Object System.Text.UTF8Encoding $false))
aws sqs set-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION --queue-url $SQS_URL --attributes "file://$LabDir\sqs_pol.json"

# 3. Configure S3 Event Notification filtered by prefix uploads/ (supports both .tif and .tiff)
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

S3 checks the destination while saving this configuration. If the queue policy is still propagating, check the ARN, account and region, then retry only the final `put-bucket-notification-configuration` command.

<div class="workshop-shots">

![Main queue settings showing a six-minute visibility timeout](/images/5-Workshop/5.3-Storage-Queue-Database/07_sqs_queue_settings.png)
The **default visibility timeout** is six minutes. The screenshot shows a **receive message wait time** of 0 seconds. The lab command sets that separate value to 20 seconds.

![SQS redrive to wildfire-inference-dlq after two receives](/images/5-Workshop/5.3-Storage-Queue-Database/08_sqs_redrive.png)
Under **Dead-letter queue**, verify the destination `wildfire-inference-dlq` and a **Maximum receives** value of 2.

![Access policy section on the SQS Queue policies tab](/images/5-Workshop/5.3-Storage-Queue-Database/09_sqs_s3_policy.png)
Open **Queue policies → Access policy**. Scroll down to `Statement` to check `sqs:SendMessage` and the source bucket conditions.

![S3 forwards object creation events under uploads/ to the inference queue](/images/5-Workshop/5.3-Storage-Queue-Database/10_s3_upload_event.png)
Under S3 **Event notifications**, verify **All object create events**, the `uploads/` filter and the `wildfire-inference-queue` destination.

</div>

#### Check the S3 test event before enabling the worker

S3 sends a [test message](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) without the `Records` array the worker expects. On this new, otherwise empty lab queue, acknowledge only the test message for your data bucket. If none appears, inspect the notification configuration and retry this check before section 5.4. Never purge the queue.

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

### Step 4: Create Two Amazon SNS Topics & Confirm Subscriptions

Separate **wildfire alert emails** (`wildfire-alert-topic`) from **CloudWatch operations alarms** (`wildfire-ops-alarm-topic`):

```powershell
$SNS_ALERT_ARN = (aws sns create-topic --profile $AWS_PROFILE --region $AWS_REGION --name wildfire-alert-topic --query TopicArn --output text).Trim()
$SNS_OPS_ARN   = (aws sns create-topic --profile $AWS_PROFILE --region $AWS_REGION --name wildfire-ops-alarm-topic --query TopicArn --output text).Trim()

aws sns subscribe --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_ALERT_ARN --protocol email --notification-endpoint $ALERT_EMAIL
aws sns subscribe --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_OPS_ARN   --protocol email --notification-endpoint $ALERT_EMAIL
```

> **Required Action:** Open `$ALERT_EMAIL` and click **Confirm subscription** on both AWS Notification emails so SNS alerts deliver live.

<div class="workshop-shots">

![Confirmed SNS email subscriptions for area and operational alerts](/images/5-Workshop/5.3-Storage-Queue-Database/11_sns_subscriptions.png)
In **SNS → Subscriptions**, both topics show the **EMAIL** protocol and **Confirmed** status.

</div>

---

### Step 5: Provision Two Least-Privilege IAM Execution Roles

Isolate API permissions from Worker permissions:
* `WildfireApiLambdaRole`: Scoped to read `samples/` & `results/`, write `uploads/`, update `WildfireJobs`, and send messages to `wildfire-inference-queue`.
* `WildfireWorkerLambdaRole`: Scoped to read `samples/` & `uploads/`, write `results/`, update `WildfireJobs`, consume SQS, publish CloudWatch metrics under `WildfirePlatform`, and publish alerts solely to `wildfire-alert-topic`.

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


**Checkpoint.** Both subscription ARNs should be confirmed. If you see `PendingConfirmation`, open the corresponding message in your test inbox. Check that each role has its own inline policy.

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

![Execution role and inline policy for the API Lambda](/images/5-Workshop/5.3-Storage-Queue-Database/12_iam_api_role.png)
`WildfireApiLambdaRole` has one inline policy. The demo calls it `WildfireApiLeastPrivilegePolicy`. The lab uses `WildfireApiPolicy`.

![Execution role and inline policy for the inference worker](/images/5-Workshop/5.3-Storage-Queue-Database/13_iam_worker_role.png)
`WildfireWorkerLambdaRole` has a separate policy. The demo calls it `WildfireWorkerLeastPrivilegePolicy`. The lab uses `WildfireWorkerPolicy`.

</div>
