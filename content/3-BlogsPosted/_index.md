---
title: "Technical blogs"
date: 2026-12-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### Lessons from deploying the wildfire detection system on AWS

These three articles describe our experience deploying the burn scar mapping system on AWS. The website includes implementation details, configuration examples and test results. Each entry links to the contributor’s original post in AWS Study Group.

* Project team members are **Trần Quang Toản** and **Trần Văn Tưởng**.
* **Reference Repository:** [Wirefire_Detect / aws-serverless-deploy](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

### Articles and authors

1. **[Running ONNX on AWS Lambda – From 113.5 to 31.6 seconds for one satellite scene](3.1-blog1/)**
   * Trần Quang Toản · [Original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375215703243388/)
   * On EMSR214, the number of tiles per model fell from 81 to 25. The article explains how we changed tiling, batch size and ONNX Runtime settings.
2. **[Uploading a 58.36 MB satellite image with an S3 presigned URL despite the 10 MB API Gateway limit](3.2-blog2/)**
   * Trần Văn Tưởng · [Original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375213479910277/)
   * The browser uploads directly to S3 through a presigned PUT. API Gateway handles metadata and CloudFront uses OAC to serve the frontend from a private bucket.
3. **[Why do CloudWatch and CloudFront account for 85% of a Lambda AI application’s estimated cost?](3.3-blog3/)**
   * Trần Văn Tưởng · [Original Facebook post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375318319899793/)
   * CloudWatch and CloudFront account for USD 2.73 of the USD 3.20 monthly estimate. The article explains how to interpret AWS Budgets and track costs for a workload of 100 scenes per month.
