---
title: "Week 8 Worklog"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Daily Worklog — Friday, 20 November 2026

**Topic:** Completing four hands-on First Cloud Journey labs (Amazon CloudFront + S3 OAC, Amazon DynamoDB via Console/CLI/Python, AWS Service Screener v2, CloudFront Multi-Origin & Lambda@Edge), troubleshooting a Default VPC `blackhole` route, and studying the AWS Study Group Hugo Workshop workflow.

### Activities

- **Lab 16 (`000094`): Amazon CloudFront + S3 (OAC):**
  - Created a private S3 bucket in `ap-southeast-1` (with `Block all public access` enabled and Bucket Versioning turned on) and uploaded `index.html`.
  - Built a CloudFront distribution using the 6-step console wizard, enabled Origin Access Control (OAC) to restrict S3 reads to CloudFront, and set `Default root object` to `index.html`.
  - Verified HTTPS access via the CloudFront domain, inspected cache and Vietnamese edge headers (`X-Cache: Hit from cloudfront` and `X-Amz-Cf-Pop`), and learned the cleanup order requiring cancelling the `Free plan` before disabling and deleting a distribution.

- **Lab 17 (`000060`): NoSQL Database Essentials with Amazon DynamoDB:**
  - **Web Console:** Created the `Music` table (`Artist` as Partition Key, `SongTitle` as Sort Key), inserted schemaless items (adding a `Year` attribute to the third song), ran `Query` lookups versus `Scan`, and bypassed a `JSON view` schema validator issue by switching to the `Form` editor.
  - **AWS CLI (CloudShell):** Created a `MusicCLI` table in `PAY_PER_REQUEST` mode to avoid colliding with the existing `Music` table from the lab guide, ran `put-item` with DynamoDB JSON syntax, `get-item --consistent-read`, `update-item`, and `query`, then deleted both tables.
  - **Python (`boto3`):** Created the `Movies` table (`year` as Number, `title` as String), generated a sample `moviedata.json` file missing from the lab instructions, handled Python `float` incompatibility using `decimal.Decimal` and `parse_float=Decimal`, ran CRUD operations, an atomic counter (`+1` rating), and a year `2013` query before deleting the table.

- **Lab 18 (`000101`): AWS Service Screener v2:**
  - Set up a Python virtual environment inside `/tmp` on AWS CloudShell to avoid exceeding the 1 GB `$HOME` quota.
  - Executed a read-only audit scan across `iam`, `s3`, `ec2` (which also covers VPC, Security Groups, and NACLs), and `rds` in `ap-southeast-1` (noting that `vpc` is part of the `ec2` module rather than a standalone service flag).
  - Downloaded `output.zip` and reviewed the generated HTML dashboard mapped to the AWS Well-Architected Framework and CIS, NIST, and FTR checks (29 resources scanned, 102 rules executed; 0 High findings in Cost Optimization and Performance Efficiency; main Security findings related to IAM, EC2, and S3 Account Public Access Block).

- **Lab 19 (`000130`): CloudFront Multi-Origin & Lambda@Edge:**
  - Provisioned two private S3 buckets (Primary and Secondary) via AWS CLI and launched a `t3.micro` EC2 instance (Amazon Linux 2023) running a Node.js Express API on port 80 managed by `systemd`, replacing the legacy Node.js 14 script incompatible with AL2023.
  - Diagnosed an `ERR_CONNECTION_TIMED_OUT` error even with Security Group ports 80 and 22 open: inspected the Default VPC (`vpc-09c97cdf92adfbbe3`) route table via AWS CLI, discovered the `0.0.0.0/0` route was in `blackhole` state because the previous Internet Gateway had been removed, created and attached a new Internet Gateway, updated the route, and verified the `/api` endpoint returned dynamic JSON.
  - Attached all three origins (Primary S3, Secondary S3, and EC2 DNS over `HTTP only`) to a CloudFront distribution; noted that the `Free plan` locks `Origin groups` (requiring `Pay as you go`), reviewed Origin Failover rules and the four Lambda@Edge constraints (`us-east-1` deployment, fixed numbered versions, no VPC/env vars/layers, and unlinking plus waiting for replica cleanup before deletion), then terminated the EC2 instance and deleted both S3 buckets.

- **Self-studying Serverless patterns and the Hugo Workshop workflow (16–20 November 2026):**
  - Studied event-driven Serverless components including Amazon API Gateway, S3 Presigned URLs for large uploads, Amazon SQS with Dead-Letter Queues, and AWS Lambda Container Images hosted on Amazon ECR.
  - Watched and documented the AWS Study Group Workshop tutorial covering VS Code extensions (`Markdown All in One`, `Markdown TOC`), Snagit screenshot conventions (PNG at 1920x1080, numbered callouts, Chrome at 100% zoom without the Bookmarks Bar), draw.io with official AWS Architecture Icons, Hugo directory layout (`content/`, `static/images/`, `config.toml`), front matter, and theme shortcodes (`note`, `info`, `tip`, `warning`, `attachments`).

### Results and lessons learned

- Learned how CloudFront, OAC, and private S3 buckets work together to speed up static web delivery while keeping buckets private, along with the plan cancellation step needed before disabling and deleting distributions.
- Clarified DynamoDB primary key modeling (Partition Key and Sort Key), `Query` versus `Scan` performance trade-offs, Strongly Consistent Reads (`--consistent-read`), and using `Decimal` instead of `float` in `boto3`.
- Practiced interpreting automated AWS Service Screener v2 audit dashboards to pinpoint IAM, EC2, and S3 account-level security improvements while keeping cloud spend under control.
- Built practical VPC troubleshooting experience by tracing connectivity failures from Security Groups down to a `blackhole` Route Table entry and restoring the Internet Gateway, alongside configuring services with `systemd` on Amazon Linux 2023.
- Learned the formatting, diagramming, screenshot, and Hugo conventions expected for an FCAJ Workshop before starting the team project.

### References

1. [Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com/vi/)
2. [NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com/vi/)
3. [AWS Service Screener v2](https://000101.awsfcaj.com/)
4. [Edge Computing with CloudFront and Lambda@Edge](https://000130.awsfcaj.com/)
5. [AWS Workshop Authoring Guide - AWS Study Group](https://www.youtube.com/watch?v=mXRqgMr_97U)
6. [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/cloudfront/)
7. [AWS Lambda Developer Guide (Container Images)](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)

---

## Weekly Worklog — 16–20 November 2026

### Weekly objectives

- Practice content delivery and static origin protection with Amazon CloudFront (OAC, Multi-Origin) and study core Serverless services (DynamoDB, API Gateway, Lambda Container Images on ECR, SQS).
- Run an automated Well-Architected configuration audit across the AWS account using AWS Service Screener v2.
- Learn the tooling, layout, and documentation standards needed to build an AWS Workshop site with Hugo.

### Activities completed

| Date | Activity | Reference |
|---|---|---|
| 16–17 November 2026 | Self-studied Amazon CloudFront CDN fundamentals, Origin Access Control (OAC), and edge caching behavior. | [Amazon CloudFront Docs](https://docs.aws.amazon.com/cloudfront/) |
| 18–19 November 2026 | Studied Serverless patterns for practical workloads (API Gateway, S3 Presigned URLs, SQS/DLQ, Lambda Container Images on Amazon ECR). | [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) |
| 20 November 2026 | Completed Lab 16 (CloudFront + Private S3 OAC), Lab 17 (DynamoDB via Console, CLI, and Python `boto3`), Lab 18 (AWS Service Screener v2), Lab 19 Multi-Origin setup and VPC `blackhole` troubleshooting, and studied the AWS Study Group Hugo Workshop guide. | [CloudFront Lab](https://000094.awsfcaj.com/vi/), [DynamoDB Lab](https://000060.awsfcaj.com/vi/), [Service Screener Lab](https://000101.awsfcaj.com/), [Lambda@Edge Lab](https://000130.awsfcaj.com/) |

### Weekly results

- Completed hands-on exercises covering CloudFront + OAC, DynamoDB (Console, CLI, `boto3`), Service Screener v2, and Lab 19 Multi-Origin setup with all test resources cleaned up afterward.
- Built the Serverless and CloudFront technical foundation required to design the team's Workshop architecture in Week 9.
- Strengthened network debugging skills by diagnosing and fixing a broken Default VPC Internet Gateway route (`blackhole`).
- Prepared the complete documentation toolchain (VS Code extensions, Hugo conventions, Snagit rules, and draw.io with official AWS icons).

### Areas for further study

- Align with teammate to finalize a real-world Workshop topic using at least three AWS services with a working live demo.
- Draft the system architecture diagram in draw.io using the latest official AWS icon set.
- Review and remediate the Security findings flagged by AWS Service Screener v2, including S3 Account Public Access Block and IAM MFA.
