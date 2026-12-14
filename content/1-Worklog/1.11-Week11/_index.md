---
title: "Week 11 Worklog"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Daily Worklog — Remote Study, Team Workshop & Event 2 (07–13 December 2026)

**Topic:** Remote study week without Bitexco office visits; completing remaining First Cloud Journey modules on IaC, observability, cost management, application modernization, and AI/ML, implementing the AWS Workshop pipeline with teammate Trần Quang Toản, and attending the Cloud Mastery (FCAJ x FPT) event.

### Activities

- **Studying remaining First Cloud Journey modules (07–10 December 2026):**
  - *Operations & Cost Optimization:* Studied **Infrastructure as Code with AWS CloudFormation (`000037`)**, **Cost and Usage Management (`000064`)**, **Monitoring Serverless Applications (`000085`)**, and **Distributed Tracing with X-Ray and CloudWatch (`000140`)** to apply structured logging, metrics, and budget tracking to the team system.
  - *Application Modernization & AI/ML:* Reviewed **Event-Driven Architecture (`000054`)**, **Event Processing with SQS and SNS (`000083`)**, **Deployment Automation with AWS SAM (`000080`)**, and **Machine Learning with Amazon SageMaker (`000200`)** to compare always-on SageMaker endpoint pricing against our on-demand Lambda Container Image approach.
- **Team Workshop implementation with Trần Quang Toản (08–12 December 2026):**
  - Integrated and tested the end-to-end AWS wildfire detection pipeline (S3 Raw/Processed, CloudFront OAC, API Gateway with S3 Presigned URLs, SQS + DLQ, Lambda Container Image on ECR, DynamoDB, SNS email alerts, and CloudWatch Logs/Alarms).
  - Tested inference with sample 12-band satellite imagery, captured step-by-step Console screenshots per FCAJ standards, and aligned the shared Blog topics and Proposal/Cost Optimization sections.
- **Attending Event 2: Cloud Mastery x FCAJ: CloudOps (Saturday, 12 December 2026 at Bitexco Floor 26):**
  - Attended four enterprise CloudOps sessions co-hosted by FPT University and FCAJ: Shift-Left Security with Snyk and zero-downtime release strategies (Rolling, Blue/Green, Canary, Feature Flags); autonomous CloudOps with Backstage, Chaos Engineering on AWS FIS, and Agentic Ops; multi-account networking comparing VPC Peering vs. AWS Transit Gateway, Inspection VPC, and Hybrid Cloud (VPN/Direct Connect); and AZ failure resilience covering Gray Failure, RTO/RPO/SLO, Static Stability, and ARC Zonal Shift, followed by the interactive "Đồng lòng diệt Boss" quiz (~200 students).
  - Captured a valid clear-face check-in photo (reaching 2/3 Events) and recorded technical takeaways for `4-EventParticipated`.

### Results and lessons learned

- Completed the remaining First Cloud Journey curriculum covering IaC, serverless observability, event-driven integration, and cost optimization.
- Validated why AWS Lambda Container Images provide a far lower idle cost than dedicated SageMaker endpoints for periodic 12-band satellite image processing.
- Secured valid check-in proof and notes for Event 2 (**Cloud Mastery — FCAJ x FPT**).

### References

1. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)
2. [Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
3. [Cost and Usage Management](https://000064.awsfcaj.com/)
4. [Monitoring Serverless Applications](https://000085.awsfcaj.com/)
5. [Distributed Tracing with X-Ray and CloudWatch](https://000140.awsfcaj.com/)
6. [Event-Driven Architecture](https://000054.awsfcaj.com/)
7. [Event Processing with SQS and SNS](https://000083.awsfcaj.com/)
8. [Deployment Automation with AWS SAM](https://000080.awsfcaj.com/)
9. [Machine Learning with Amazon SageMaker](https://000200.awsfcaj.com/)

---

## Weekly Worklog — 07–13 December 2026

### Weekly objectives

- Finish studying the remaining First Cloud Journey modules (CloudFormation, Cost Management, Monitoring/X-Ray, Event-Driven, AWS SAM, SageMaker).
- Build and test the team's AWS Workshop pipeline with Trần Quang Toản and gather lab screenshots.
- Attend the Cloud Mastery (FCAJ x FPT) event.

### Activities completed

| Date | Activity | Reference |
|---|---|---|
| 07–08 December 2026 | Self-studied AWS CloudFormation (`000037`), Cost and Usage Management (`000064`), Monitoring Serverless (`000085`), and X-Ray/CloudWatch (`000140`). | [CloudFormation](https://000037.awsfcaj.com/), [Monitoring Serverless](https://000085.awsfcaj.com/) |
| 09–10 December 2026 | Self-studied Event-Driven Architecture (`000054`), SQS/SNS (`000083`), AWS SAM (`000080`), and Amazon SageMaker (`000200`) to benchmark cost optimization options. | [Event-Driven](https://000054.awsfcaj.com/), [SageMaker](https://000200.awsfcaj.com/) |
| 11–12 December 2026 | Collaborated with Trần Quang Toản to test the 12-band wildfire pipeline on AWS, capture step-by-step screenshots, and prepare shared Blogs and Proposal content. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 12 December 2026 | **Event 2:** Attended **Cloud Mastery x FCAJ: CloudOps** at Bitexco Floor 26 (Shift-Left Security, AWS FIS Chaos Engineering, VPC Peering/Transit Gateway, Multi-AZ Static Stability & ARC Zonal Shift) and captured clear-face check-in proof. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Weekly results

- Reached 2/3 required events and completed initial end-to-end AWS testing for the Workshop project.
- Gathered Console screenshots and configuration outputs needed to finalize bilingual Workshop documentation in Week 12.

### Areas for further study

- Complete the 10th office session early in Week 12.
- Audit security and architecture parity against the draw.io `.xml`, finalize all report sections, and attend Event 3 before the 20 December submission deadline.
