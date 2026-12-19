---
title: "Workshop"
date: 2026-12-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Map burned areas in Sentinel-2 imagery with serverless AI on AWS

In this workshop you will deploy a web application in **Singapore (`ap-southeast-1`)**. A forest monitoring team can select a sample or upload a 12-band Sentinel-2 L2A GeoTIFF, compare three segmentation methods on a map, and review the estimated area in hectares.

The application processes images supplied by the user. It does not continuously watch a satellite feed. An alert flags a scene for review after processing. The mapped area alone cannot confirm an active fire.

1. **Serve the map.** CloudFront uses Origin Access Control (OAC) to read a private S3 frontend bucket over HTTPS.
2. **Upload an image.** API Gateway invokes an API Lambda that issues a short-lived, signed URL. The browser uploads the GeoTIFF directly to the data bucket.
3. **Process the job.** SQS buffers requests for a Lambda worker packaged in ECR. The worker compares U-Net and UPerNet using ONNX Runtime with a spectral baseline (V3).
4. **Review results.** The worker writes overlays to S3 and job details to DynamoDB. With all three models enabled, a U-Net estimate of **10 ha or more** triggers an SNS notification. CloudWatch tracks processing and failures.

**Completion check.** In section 5.6, demonstrate an alert, a completed job below the threshold, and a rejected three-band image. Compare each result with AWS records before cleaning up in section 5.7.

Opening the live application can start a sample job and send a test notification if there is no cached result. Use the local preview in section 5.2 to explore without sending requests to AWS.

{{% notice info %}}
**Demo and workshop resources**
<br>• **Live Web App (CloudFront OAC):** [https://de8jw87y3dcyx.cloudfront.net](https://de8jw87y3dcyx.cloudfront.net)
<br>• **Sample from Vietnam** · [Download the Hoàng Liên, Sa Pa satellite image (.tif, 11.91 MiB)](https://raw.githubusercontent.com/toane54111/Wirefire_Detect/main/aws-serverless-deploy/sample_data/VN_HoangLien_SaPa_20240306_S2L2A.tif)
<br>• **HTTP API Endpoint (`ap-southeast-1`):** `https://hzvklrur5j.execute-api.ap-southeast-1.amazonaws.com`
<br>• **GitHub Repository:** [Wirefire_Detect / aws-serverless-deploy](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)
<br>• **AWS Pricing Calculator (Public):** [FCAJ Wildfire Serverless Platform Estimate](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) · [budget_estimation.pdf](/attachments/budget_estimation.pdf)
{{% /notice %}}

#### Try the Hoàng Liên image

1. Download the Hoàng Liên image above, then open the **Live Web App**.
2. In **Analysis**, go to **Image source** and select **Upload your own .tif**. Hoàng Liên is separate from the four built-in samples.
3. Click **Choose a .tif file**, select the downloaded file, then click **Upload to S3 & Analyze** once.
4. Wait for the map to show the predicted burn area and check the estimate. In our test, U-Net estimated **252.60 ha**. See [section 5.6, step 3](5.6-monitoring-testing/#step-3-analyze-the-hoàng-liên-scene-from-vietnam) for results from all three methods.

#### Workshop Contents (7 Modules)

1. [Architecture Overview & Data Flows](5.1-workshop-overview/)
2. [Prerequisites & Local Verification](5.2-prerequisites/)
3. [Storage, Queues, Database, SNS & Least-Privilege IAM](5.3-storage-queue-database/)
4. [ONNX Lambda Container & Amazon ECR](5.4-container-lambda-ai/)
5. [HTTP API Gateway, CloudFront OAC & Web GIS Frontend](5.5-api-cloudfront-frontend/)
6. [CloudWatch Monitoring, E2E Testing & Vietnam Wildfire Demo](5.6-monitoring-testing/)
7. [Complete Resource Clean-up](5.7-cleanup/)
