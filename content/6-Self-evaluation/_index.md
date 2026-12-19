---
title: "Self-Assessment"
date: 2026-12-19
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at **Amazon Web Services Viet Nam Company Limited** through the **First Cloud AI Journey (FCAJ)** program from **01/10/2026** to **01/01/2027**, I had the opportunity to connect university cloud concepts with practical hands-on engineering on AWS. Alongside completing the First Cloud Journey lab track (covering IAM, VPC, EC2, RDS, Auto Scaling, AWS CLI automation, CloudFront OAC, DynamoDB, and Service Screener v2), I attended local technical events and teamed up with Trần Quang Toản to design and build an AWS Workshop for **wildfire detection from 12-band multispectral satellite imagery**.

Over these three months, I strengthened my skills in Serverless architecture design, network and permission troubleshooting, cost-conscious resource management, bilingual technical documentation with Hugo and Markdown, and collaborative project delivery.

Below is an objective self-assessment across the internship evaluation criteria:

| No. | Criteria | Description | Good | Fair | Average | Remarks |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Domain understanding, practical application, tool proficiency, work quality | ☐ | ✅ | ☐ | Built a solid command of core AWS services (VPC, IAM, S3, CloudFront, DynamoDB, Lambda, SQS, SNS, CloudWatch) and adapted an image-processing workload to Serverless, though advanced operational services still need deeper practice. |
| 2 | **Ability to learn** | Absorbing new concepts and picking up new tools quickly | ✅ | ☐ | ☐ | Completed foundational labs on schedule and kept up remote self-study during off-office weeks, quickly picking up Bash CLI scripting, `boto3`, and Hugo. |
| 3 | **Proactiveness** | Taking initiative and resolving tasks independently | ☐ | ✅ | ☐ | Tracked rules proactively, deployed the GitHub Pages site early, and debugged lab issues independently (such as a `blackhole` route table and AL2023 compatibility), though I started attending community events rather late. |
| 4 | **Sense of responsibility** | Completing tasks on time and maintaining quality | ✅ | ☐ | ☐ | Completed 10/10 office sessions, maintained consistent weekly worklogs across all 12 weeks, and stayed aligned with team milestones. |
| 5 | **Discipline** | Adhering to schedules, rules, and workplace processes | ✅ | ☐ | ☐ | Consistently followed booking cutoffs before 17:00, security desk check-in windows, dual Portal check-in/check-out rules, dress code, and Bitexco Floor 26 workspace conduct. |
| 6 | **Progressive mindset** | Openness to feedback and continuous improvement | ✅ | ☐ | ☐ | Regularly audited work against the FCAJ scoring rubric and mentor feedback, fixing formatting, screenshot standards, and IAM security details promptly. |
| 7 | **Communication** | Presenting ideas and reporting progress clearly | ☐ | ✅ | ☐ | Documented worklogs and event reports clearly in both Vietnamese and English, while continuing to sharpen concise live technical presentation skills. |
| 8 | **Teamwork** | Collaborating effectively with teammates | ✅ | ☐ | ☐ | Maintained clear task division with Trần Quang Toản (Sentinel-2 processing, ONNX optimization, job API, and Docker/ECR/Lambda worker on his side; Web GIS map interface, API/CORS integration, IAM/S3/CloudFront OAC/SQS/DLQ/DynamoDB/CloudWatch/SNS setup, joint testing, console evidence, cost estimation, and Hugo documentation on mine). |
| 9 | **Professional conduct** | Respecting peers, mentors, and the workplace environment | ✅ | ☐ | ☐ | Maintained courteous, professional behavior toward admins, mentors, building staff, and fellow interns throughout office days and community events. |
| 10 | **Problem-solving skills** | Diagnosing issues and proposing practical solutions | ☐ | ✅ | ☐ | Debugged real issues during labs (restoring a missing Internet Gateway on Default VPC, fixing `Decimal` type mismatches in DynamoDB, and selecting Lambda Container Images over EC2 GPUs to eliminate idle compute cost). |
| 11 | **Contribution to Workshop / Project** | Work impact, practical improvements, team contribution | ✅ | ☐ | ☐ | Helped translate our 12-band satellite wildfire detection coursework into an event-driven Serverless AWS pipeline, built the bilingual Hugo report site, and verified alignment with the Well-Architected pillars. |
| 12 | **Overall** | General evaluation of the entire internship period | ✅ | ☐ | ☐ | A well-rounded internship that strengthened my practical AWS skills, workplace discipline, and readiness for real engineering teams. |

### Areas for Improvement

* **Earlier pacing across the semester:** In the first half of the internship, I focused heavily on individual labs while postponing community events and Workshop scoping, creating a denser workload in the final three weeks. Spreading milestones more evenly from month one will be a priority in future projects.
* **Infrastructure as Code depth:** Move beyond Console workflows and standalone AWS CLI scripts toward authoring complete, repeatable stacks with AWS CloudFormation, AWS SAM, or Terraform.
* **CloudOps resilience & English technical writing:** Apply enterprise resilience practices (deeper observability, handling gray failures) learned at the Cloud Mastery event while further polishing natural English technical writing.
