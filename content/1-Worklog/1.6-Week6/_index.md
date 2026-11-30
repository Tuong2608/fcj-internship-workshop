---
title: "Week 6 Worklog"
date: 2026-11-06
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Daily Worklog — Self-Study (02–06 November 2026)

**Topic:** Remote self-study reviewing multi-tier architecture, exploring Amazon S3 and Amazon CloudWatch, and studying FCAJ internship rules and the Hugo report template.

### Activities

- **Reviewing Week 5 multi-tier architecture:**
  - Consolidated how VPC, Public/Private Subnets, Application Load Balancer, EC2 Auto Scaling Group, and Amazon RDS connect together.
  - Documented Security Group chaining patterns (allowing traffic only from ALB to EC2, and from EC2 to RDS) and resource teardown order to avoid unintended billing.
- **Self-studying Amazon S3 & Amazon CloudWatch:**
  - **Amazon S3:** Studied bucket organization, access control via Bucket Policies, Static Website Hosting, Versioning, and S3 Lifecycle rules for transitioning or expiring old objects to optimize storage costs.
  - **Amazon CloudWatch:** Studied collecting application logs with CloudWatch Logs, tracking CPU and network metrics, and configuring Alarms for operational and billing thresholds.
- **Reviewing FCAJ rules and Workshop report template:**
  - Read the FCAJ internship guidelines and scoring rubric (05/11/2026 version) to track office attendance, community event, blog, and technical Workshop requirements.
  - Cloned and explored the `fcj-workshop-template` Hugo repository locally, getting familiar with `content/`, `static/images/`, and the bilingual `_index.vi.md` / `_index.md` convention.

### Results and lessons learned

- Understood Amazon S3's role for both scalable unstructured object storage and low-cost static website hosting.
- Learned how CloudWatch Logs and Alarms provide automated visibility into system health instead of relying solely on manual console checks.
- Mapped out the grading rubric and the 7 required report sections to keep weekly records structured.

### References

1. [Amazon S3 User Guide](https://docs.aws.amazon.com/s3/)
2. [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/cloudwatch/)
3. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)
4. [FCAJ Rules and Guidelines](https://hcm-rules.awsfcaj.com/)

---

## Weekly Worklog — 02–06 November 2026

### Weekly objectives

- Reinforce foundational knowledge of VPC, EC2, ALB, Auto Scaling, and RDS from the previous weeks.
- Complete self-study modules on object storage (Amazon S3) and monitoring (Amazon CloudWatch).
- Understand the FCAJ reporting workflow, bilingual Markdown structure, and evaluation criteria.

### Activities completed

| Date | Activity | Reference |
|---|---|---|
| 02–03 November 2026 | Self-reviewed multi-tier architecture (VPC, ALB, EC2 Auto Scaling, RDS) and safe resource cleanup ordering. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 04–05 November 2026 | Self-studied Amazon S3 (Static Website Hosting, Bucket Policy, Lifecycle) and Amazon CloudWatch (Logs, Metrics, Alarms). | [Amazon S3 Docs](https://docs.aws.amazon.com/s3/) |
| 06 November 2026 | Reviewed FCAJ internship rules and tested the local Hugo environment with the bilingual report template. | [FCAJ Rules](https://hcm-rules.awsfcaj.com/) |

### Weekly results

- Consolidated foundational AWS networking, compute, and database concepts ahead of the CLI automation session.
- Prepared the local Hugo/Markdown documentation environment and completed worklog entries for the first five weeks.
- Clarified security and cost-optimization baselines (Least Privilege IAM, no hard-coded credentials) for the upcoming Workshop project.

### Areas for further study

- Practice automating resource creation and cleanup via AWS CLI instead of manual Console clicks.
- Explore Serverless services such as AWS Lambda and Amazon SQS to prepare for Workshop topic selection.
