---
title: "Resource Clean-up"
date: 2026-12-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### 1. Review the resources to remove

Save the results, logs, screenshots and email evidence before cleanup. Wait for grading if the live site is your only demonstration. The commands below delete the lab's data, images and resources, including both buckets and their contents.

Use the session from sections 5.2–5.6. If you closed it, restore the profile, region, account ID and resource variables from your own deployment records. Recreate the temporary directory as in section 5.2 if needed. Check each identifier against the AWS Console. For a partial deployment, skip resources that were never created. Stop if any resource is shared.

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

### 2. Remove the lab resources in order

Run the next block only after reviewing the account, resource IDs and the fixed service names below. If a waiter times out, check the resource status and resume at the interrupted step.

```powershell
if ((Read-Host "Type DELETE $activeAccount to remove this lab") -cne "DELETE $activeAccount") {
    throw "Cleanup cancelled"
}
# 1. Disable & delete Amazon CloudFront Distribution + Origin Access Control (OAC)
$etag = (aws cloudfront get-distribution-config --profile $AWS_PROFILE --id $CF_ID --query ETag --output text).Trim()
$cfg  = aws cloudfront get-distribution-config --profile $AWS_PROFILE --id $CF_ID --query DistributionConfig --output json | ConvertFrom-Json
$cfg.Enabled = $false
[System.IO.File]::WriteAllText("$LabDir\cf_disable.json", ($cfg | ConvertTo-Json -Depth 12), (New-Object System.Text.UTF8Encoding $false))
aws cloudfront update-distribution --profile $AWS_PROFILE --id $CF_ID --if-match $etag --distribution-config "file://$LabDir\cf_disable.json" | Out-Null

Write-Host "Waiting for CloudFront distribution to disable and deploy (may take a few minutes)..."
aws cloudfront wait distribution-deployed --profile $AWS_PROFILE --id $CF_ID

$etag2 = (aws cloudfront get-distribution-config --profile $AWS_PROFILE --id $CF_ID --query ETag --output text).Trim()
aws cloudfront delete-distribution --profile $AWS_PROFILE --id $CF_ID --if-match $etag2

$oacEtag = (aws cloudfront get-origin-access-control --profile $AWS_PROFILE --id $OAC_ID --query ETag --output text).Trim()
aws cloudfront delete-origin-access-control --profile $AWS_PROFILE --id $OAC_ID --if-match $oacEtag

# 2. Delete Amazon API Gateway (HTTP API v2)
aws apigatewayv2 delete-api --profile $AWS_PROFILE --region $AWS_REGION --api-id $API_ID

# 3. Remove SQS Event Source Mapping & delete both Lambda functions
$esmUuids = aws lambda list-event-source-mappings --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-inference-worker --event-source-arn $SQS_ARN --query "EventSourceMappings[].UUID" --output text
foreach ($u in ($esmUuids -split "\s+")) {
    if ($u -and $u -ne "None") { aws lambda delete-event-source-mapping --profile $AWS_PROFILE --region $AWS_REGION --uuid $u | Out-Null }
}
aws lambda delete-function --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-inference-worker
aws lambda delete-function --profile $AWS_PROFILE --region $AWS_REGION --function-name wildfire-api-handler

# 4. Delete CloudWatch Alarms & Log Groups
aws cloudwatch delete-alarms --profile $AWS_PROFILE --region $AWS_REGION --alarm-names WildfireInferenceDLQNotEmpty WildfireWorkerErrors
aws logs delete-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-inference-worker"
aws logs delete-log-group --profile $AWS_PROFILE --region $AWS_REGION --log-group-name "/aws/lambda/wildfire-api-handler"

# 5. Empty (rb --force) & delete both S3 Buckets
aws s3 rb "s3://$DATA_BUCKET"     --force --profile $AWS_PROFILE
aws s3 rb "s3://$FRONTEND_BUCKET" --force --profile $AWS_PROFILE

# 6. Force-delete ECR Repository, DynamoDB Table, SQS Queues & SNS Topics
aws ecr delete-repository --profile $AWS_PROFILE --region $AWS_REGION --repository-name wildfire-inference-worker --force
aws dynamodb delete-table --profile $AWS_PROFILE --region $AWS_REGION --table-name WildfireJobs
aws sqs delete-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-url $SQS_URL
aws sqs delete-queue --profile $AWS_PROFILE --region $AWS_REGION --queue-url $DLQ_URL
aws sns delete-topic --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_ALERT_ARN
aws sns delete-topic --profile $AWS_PROFILE --region $AWS_REGION --topic-arn $SNS_OPS_ARN

# 7. Detach inline policies & delete both IAM Roles
aws iam delete-role-policy --profile $AWS_PROFILE --role-name WildfireApiLambdaRole    --policy-name WildfireApiPolicy
aws iam delete-role        --profile $AWS_PROFILE --role-name WildfireApiLambdaRole
aws iam delete-role-policy --profile $AWS_PROFILE --role-name WildfireWorkerLambdaRole --policy-name WildfireWorkerPolicy
aws iam delete-role        --profile $AWS_PROFILE --role-name WildfireWorkerLambdaRole

# 8. Delete AWS Budget
aws budgets delete-budget --profile $AWS_PROFILE --region us-east-1 --account-id $AWS_ACCOUNT_ID --budget-name FCAJ-Wildfire-Monthly-5USD
```

---

### 3. Verify cleanup

Check the lists below for the specific names and IDs used in this lab. Other resources in the account should remain untouched. Allow time for deletions to propagate. Also check that both IAM roles, both topics, both Lambda log groups, alarms and the budget are gone. Review billing after the next reporting update. Deletion does not cancel charges already incurred.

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
