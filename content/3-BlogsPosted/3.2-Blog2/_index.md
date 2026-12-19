---
title: "Blog 2 - S3 Presigned PUT & CloudFront OAC"
date: 2026-12-08
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Uploading a 58.36 MB satellite image with an S3 presigned URL despite the 10 MB API Gateway limit

> **Trần Văn Tưởng** · [Original AWS Study Group post](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375213479910277/)
>
> **Source Code:** [toane54111/Wirefire_Detect (aws-serverless-deploy)](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

![Presigned URL request, Sentinel-2 upload to S3 and results from Lambda](/images/3-BlogsPosted/blog2_presigned_cloudfront_oac.png)

*Figure 1. The middle purple arrows show the request for a presigned URL. The green arrow shows the 58.36 MB GeoTIFF going straight from the browser to S3.*

---

### 1. The Large-Payload & Static Hosting Problem on Serverless AWS

For the GeoTIFF shown as **58.36 MB** in the interface, the browser sent about 100 bytes of JSON to `POST /upload-url` with the filename and model selection. Lambda created a `job_id` and returned a presigned URL. The browser then sent the image directly to S3.

This separation keeps the image outside the 10 MB HTTP API payload limit and the 6 MB synchronous Lambda request limit. At 100% upload progress, the browser still has to wait for a successful S3 PUT response. Image processing finishes later.

On the frontend delivery side, exposing an S3 bucket via public **S3 Static Website Hosting** leaks direct bucket endpoints over plain HTTP, lacks global edge caching, and widens the attack surface.

---

### 2. From loading the web app to downloading the results

In Figure 1, CloudFront reads the web app from one bucket. The second bucket holds the input images and results. Both buckets have **Block Public Access** enabled.

1. **HTTPS SPA Request:** End users load the web application over HTTPS from **Amazon CloudFront** (`https://de8jw87y3dcyx.cloudfront.net`).
2. **OAC SigV4 Origin Read:** CloudFront signs origin requests using **Origin Access Control (SigV4)** to read static assets from `frontend-bucket` (`Block all public access = ON`). An anonymous request directly to the S3 endpoint is rejected with **`HTTP 403 Forbidden`**.
3. **Lightweight Upload Handshake (~100 bytes):** The SPA sends a tiny JSON body (`filename`, `model_mode`) to `POST /upload-url` under strict CloudFront-origin CORS.
4. API Gateway passes the JSON payload to the `wildfire-api-handler` Lambda function.
5. **Job Tracking & Regional SigV4 Signing:** The Lambda validates `.tif`/`.tiff` extensions, strips path traversal via `Path(filename).name`, writes a `PENDING_UPLOAD` item (7-day TTL) into **Amazon DynamoDB** (`WildfireJobs`), and returns a **300-second Regional S3 Presigned PUT URL**.
6. **Direct Presigned PUT (24–60 MB):** The browser uploads the GeoTIFF directly to `data-bucket` (`uploads/<job_id>/<filename>`) via `XMLHttpRequest` with live upload progress — completely **bypassing API Gateway's 10 MB cap**.
7. **Asynchronous Worker Trigger:** As soon as the upload finishes, **S3 Event Notifications** (`prefix=uploads/`, matching both `.tif` and `.tiff`) enqueue a message into **Amazon SQS** (`wildfire-inference-queue`). Finished PNG overlays and JSON reports are later served via **1-hour Presigned GET URLs**, keeping both buckets 100% private.

---

### 3. Four Production Pitfalls & Permanent Fixes

#### 3.1. Fixing `HTTP 307 Temporary Redirect` on Newly Created Buckets in `ap-southeast-1`
Within the first 24 hours of provisioning a regional S3 bucket outside `us-east-1`, a default `boto3.client("s3")` generates global-style URLs (`<bucket>.s3.amazonaws.com`). Large browser `PUT` uploads receive **`307 Temporary Redirect`**, breaking CORS preflight checks and triggering TLS `SSLEOFError` failures.

**Permanent Fix in `backend/api/api_handler.py`:** Enforce the regional endpoint and `s3v4` signature explicitly:

```python
from botocore.config import Config
import boto3, os

AWS_REGION = os.environ.get("AWS_REGION", "ap-southeast-1")
s3_client = boto3.client(
    "s3",
    region_name=AWS_REGION,
    endpoint_url=f"https://s3.{AWS_REGION}.amazonaws.com",
    config=Config(signature_version="s3v4"),
)

upload_url = s3_client.generate_presigned_url(
    "put_object",
    Params={
        "Bucket": DATA_BUCKET,
        "Key": f"uploads/{job_id}/{filename}",
        "ContentType": "image/tiff",
    },
    ExpiresIn=300,
)
```

#### 3.2. Enforcing Exact `Content-Type` Header Matching
Because `"ContentType": "image/tiff"` is bound into the SigV4 signature, the browser MUST send `Content-Type: image/tiff` (`xhr.setRequestHeader("Content-Type", "image/tiff")`) on the `PUT` request — otherwise S3 immediately rejects it with `403 SignatureDoesNotMatch`. S3 CORS must also explicitly allow `PUT`, `GET`, `HEAD` and expose `ETag`.

#### 3.3. Least-Privilege IAM Scoping on the Presigned URL Signer
A Presigned URL inherits the exact permissions of the IAM Role that signed it. `WildfireApiLambdaRole` scopes:
* `s3:PutObject` exclusively to `arn:aws:s3:::<DATA_BUCKET>/uploads/*`
* `s3:GetObject` exclusively to `arn:aws:s3:::<DATA_BUCKET>/results/*` and `/samples/*`

An [S3 presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) authorizes the signed operation for a specific object key. A valid PUT URL can be reused and can overwrite the same key. Our API creates a unique key per job under `uploads/` and uses separate GET URLs for results.

#### 3.4. Configuring CloudFront OAC and CORS
1. Enable **`Block all public access = ON`** (all 4 flags) on `frontend-bucket`.
2. Provision **CloudFront OAC** (`SigningProtocol=sigv4`, `SigningBehavior=always`, `OriginAccessControlOriginType=s3`).
3. Lock the S3 Bucket Policy strictly to `cloudfront.amazonaws.com` conditioned on **`AWS:SourceArn`**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::wildfire-frontend-<ACCOUNT_ID>-apse1/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

4. Lock **CORS** across HTTP API Gateway, Lambda `CORS_ALLOW_ORIGIN`, and the S3 Data Bucket strictly to `https://de8jw87y3dcyx.cloudfront.net` (eliminating wildcard `*`), paired with API stage throttling (`10 req/s`, `burst=20`).

CORS limits which origins can read responses in a browser. A public API still needs authentication and authorization before handling private data.

![S3 bucket policy granting CloudFront read access to the web app](/images/3-BlogsPosted/blog2_s3_bucket_policy.png)

*Figure 2. The `AWS:SourceArn` condition restricts CloudFront’s `s3:GetObject` permission to the team’s distribution.*

---

### 4. Live AWS Verification Results (`ap-southeast-1`)

![Three curl checks for CloudFront, S3 and the API](/images/3-BlogsPosted/blog2_http_checks.png)

*Figure 3. The CloudFront home page and `/health` both returned HTTP 200. An anonymous request for `index.html` directly from S3 returned HTTP 403 as expected.*

| Verification Check | Target / Payload | Verified Production Result |
| :--- | :--- | :--- |
| **CloudFront HTTPS Delivery** | `https://de8jw87y3dcyx.cloudfront.net/` (`index.html`, `config.js`) | **`HTTP 200 OK`** (automatic HTTPS + edge caching) |
| **Direct S3 Frontend Access** | Direct request to `frontend-bucket` S3 endpoint | **`HTTP 403 Forbidden (AccessDenied)`** |
| **Direct Presigned PUT (`EMSR214`)** | 12-band GeoTIFF **`24.08 MiB`** (`s3.ap-southeast-1.amazonaws.com`) | **Successful upload in `11.32s`**, zero 307 Redirects |
| **Direct Presigned PUT (Large Scene)** | 12-band GeoTIFF **`58.36 MiB`** (`1527 × 1127 px`) | **Successful upload**, sent directly to S3 |
| **CORS check** | Call `/health` with the web app’s `Origin` | **`HTTP 200 OK`**, `Access-Control-Allow-Origin` matches the CloudFront origin |

The interface and the Facebook post label file sizes as “MB”. The interface divides the byte count by 1,048,576, so the table uses MiB. For example, the EMSR214 file contains 25,250,378 bytes, or 24.08 MiB.

The **11.32 seconds** measured only the EMSR214 upload to S3. The 58.36 MiB scene was a separate test. If connections often fail near the end of a transfer, multipart upload lets the client retry individual parts.
