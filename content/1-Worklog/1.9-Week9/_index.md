---
title: "Week 9 Worklog"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

## Daily Worklog — Self-Study & Team Planning (23–26 November 2026)

**Topic:** Reviewing updated FCAJ submission rules and grading rubric, finalizing the team's 12-band satellite wildfire detection Workshop topic, and drafting the preliminary AWS architecture.

### Activities

- **Reviewing updated FCAJ submission rules & scoring rubric (updated 23–24 November 2026):**
  - Checked the latest requirements on `hcm-rules.awsfcaj.com`: individual bilingual report submission on **FCAJ Portal** alongside group submission (`.md` summary without images + draw.io `.xml`) on **FCAJ Submission**.
  - Noted the split between shared group sections (`Proposal`, `Workshop`, `3 Blogs`) and individual sections (`Worklog`, `3 Events` with clear check-in photos, `Self-Evaluation`, `Sharing & Feedback`), plus zero-score conditions (missing Cost, missing Demo, or 100% AI-generated diagrams).
- **Team planning & Workshop topic selection (with Trần Quang Toản):**
  - Agreed to adapt the team's Digital Image Processing course project, **Wildfire Detection from 12-Band Multispectral Satellite Imagery**, into an end-to-end cloud solution on AWS.
  - Defined system inputs (12-band satellite imagery), outputs (fire segmentation mask, confidence metrics, automated alerts), and task division between both team members.
- **Preliminary AWS Well-Architected design & cost research:**
  - Sketched an event-driven Serverless architecture: **Amazon S3 + CloudFront (OAC)** for the demo frontend, **API Gateway + Lambda** issuing **S3 Presigned URLs** for uploads into the Raw Bucket, **Amazon SQS (+ DLQ)** for reliable queuing, **AWS Lambda Container Image (Amazon ECR)** running CPU-based 12-band inference, **Amazon DynamoDB** for detection metadata, **Amazon SNS** for email fire alerts, and **Amazon CloudWatch** for logs and alarms.
  - Explored **AWS Pricing Calculator** and S3 Lifecycle rules to keep costs minimal compared to always-on EC2 GPU instances.

### Results and lessons learned

- Finalized a practical, non-trivial Workshop topic that leverages existing domain work in satellite image processing while applying cloud-native AWS patterns.
- Built a clear 3-week execution roadmap (27 November – 20 December) covering remaining office attendance, community events, blog posts, and Workshop delivery.
- Understood why Lambda Container Images on ECR are better suited than standard Lambda zip packages or idle EC2 GPU servers for heavy geospatial/image-processing dependencies.

### References

1. [FCAJ Project Requirements](https://hcm-rules.awsfcaj.com/project)
2. [FCAJ Submission Guide](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission)
3. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
4. [AWS Pricing Calculator](https://calculator.aws/)

---

## Weekly Worklog — 23–27 November 2026

### Weekly objectives

- Review all recent updates to FCAJ submission channels, section rules, and the grading rubric.
- Finalize the team's Workshop topic, split responsibilities, and draft a preliminary architecture aligned with the AWS Well-Architected Framework.

### Activities completed

| Date | Activity | Reference |
|---|---|---|
| 23–24 November 2026 | Reviewed updated scoring rubric, FCAJ Portal & FCAJ Submission guidelines, and group vs. individual section rules. | [FCAJ Submission Guide](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission) |
| 25 November 2026 | Met with teammate Trần Quang Toản to finalize the **12-Band Satellite Wildfire Detection** topic and divide responsibilities. | [FCAJ Project Rules](https://hcm-rules.awsfcaj.com/project) |
| 26 November 2026 | Drafted the Serverless architecture (S3, CloudFront, API Gateway, SQS/DLQ, Lambda Container/ECR, DynamoDB, SNS, CloudWatch) and explored AWS Pricing Calculator. | [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### Weekly results

- Completed topic scoping and re-aligned all internship worklogs accurately to the weekly calendar.
- Established a concrete target architecture ready for manual draw.io diagramming and AWS deployment in the coming weeks.

### Areas for further study

- Draw the complete architecture `.xml` manually in draw.io using the latest official AWS Architecture Icons.
- Benchmark and optimize the 12-band image processing pipeline to run cleanly within Lambda Container CPU and memory limits.
