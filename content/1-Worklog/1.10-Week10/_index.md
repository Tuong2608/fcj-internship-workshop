---
title: "Week 10 Worklog"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Daily Worklog — Monday, 30 November 2026 (Session 7 at Bitexco Office)

**Topic:** Studying remaining Explore AWS Services modules on First Cloud Journey, deploying the personal internship report site to GitHub Pages, and coordinating Workshop project scope with teammate Trần Quang Toản.

### Activities

- **Studying remaining First Cloud Journey modules:**
  - **Hybrid DNS Management with Amazon Route 53 (`000010`):** Studied hosted zones, routing policies, and hybrid DNS resolution between on-premises networks and AWS VPCs.
  - **In-Memory Caching with Amazon ElastiCache (`000061`):** Reviewed Redis/Memcached caching patterns to reduce database query load and improve response latency.
  - **Serverless Automation with AWS Lambda (`000022`):** Deepened understanding of event-driven Lambda triggers, memory/timeout limits, and pay-per-request pricing.
- **Deploying the Hugo site & Workshop team coordination:**
  - Updated personal student profile, added `avatar.png`, configured `config.toml` (`canonifyURLs = true`), and verified a clean GitHub Pages deployment at `tuong2608.github.io/fcj-internship-workshop`.
  - Reviewed the 12-band multispectral satellite wildfire detection codebase with Trần Quang Toản to align input/output formats for AWS deployment.

---

## Daily Worklog — Tuesday, 1 December 2026 (Session 8 at Bitexco Office)

**Topic:** Studying Security and Reliability modules in the Optimizing the System track and drafting the team's AWS Architecture diagram in draw.io.

### Activities

- **Studying Security & Reliability modules:**
  - **S3 Security Best Practices (`000069`) & Private Access to S3 with VPC Endpoints (`000111`):** Reviewed Block Public Access, Bucket Policies, encryption, and private S3 traffic via Gateway VPC Endpoints.
  - **IAM Policies and Conditions (`000044`):** Learned how to write fine-grained IAM policies with Condition keys following the Least Privilege principle.
  - **Messaging Systems with SQS and SNS (`000077`):** Studied asynchronous decoupling with Amazon SQS queues (including Dead-Letter Queues) paired with Amazon SNS alerts.
- **Drafting the Workshop Architecture diagram:**
  - Collaborated with Trần Quang Toản to draw the AWS Architecture diagram manually in draw.io using the latest official AWS Architecture Icons, mapping each component to the five AWS Well-Architected pillars.

---

## Daily Worklog — Friday, 4 December 2026 (Session 9 at Bitexco Office)

**Topic:** Studying Container and Serverless Backend modules and preparing the team Proposal and AWS cost estimation.

### Activities

- **Studying Containerization & Serverless Backend modules:**
  - **Containerization with Docker (`000015`):** Reviewed packaging Python image-processing dependencies with Dockerfiles and minimizing image layers.
  - **Container Orchestration with Amazon ECS & Fargate (`000067`):** Explored serverless container execution with AWS Fargate and compared its cost profile against AWS Lambda Container Images.
  - **Serverless Backend with Lambda, S3, and DynamoDB (`000078`):** Studied the end-to-end integration pattern between API Gateway, Lambda, S3, and DynamoDB for the wildfire detection pipeline.
- **Workshop & Proposal preparation:**
  - Coordinated with Trần Quang Toản on containerizing the 12-band processing workflow for CPU execution, outlining the `Proposal` section, and starting cost estimates in **AWS Pricing Calculator**.

---

## Daily Worklog — Saturday, 5 December 2026 (Event 1: AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City)

**Topic:** Attending **AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City** at Bitexco Floor 26 and competing in the 90-minute **Build Time** challenge.

### Activities

- Attended the event starting at 09:00 on the 26th floor of Bitexco Financial Tower, covering AI-SDLC highlights from AWS re:Invent 2026.
- Competed individually in the 90-minute **Build Time** challenge (09:55–11:25): built a full-stack web shop for **Take Ownership** (refurbished laptops, phones, and tablets) using **Kiro** and the **AgentWorks** workflow, maintained at least 5 spaced commits across the window, authored `SUBMISSION.md`, pushed to a public GitHub repository before 11:25, and submitted the form by 11:30.
- Documented key AI-SDLC and rapid prototyping takeaways for `4-EventParticipated`.

### Results and lessons learned

- Completed three additional Bitexco office sessions (reaching 9/10 required sessions) and the first community event (1/3 Events).
- Consolidated knowledge across Route 53, ElastiCache, S3/IAM security, SQS/SNS decoupling, Docker, and ECS/Fargate.
- Established the target Workshop architecture and task split between both team members.

### References

1. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)
2. [Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com/)
3. [In-Memory Caching with Amazon ElastiCache](https://000061.awsfcaj.com/)
4. [Serverless Automation with AWS Lambda](https://000022.awsfcaj.com/)
5. [S3 Security Best Practices](https://000069.awsfcaj.com/)
6. [Messaging Systems with SQS and SNS](https://000077.awsfcaj.com/)
7. [Containerization with Docker](https://000015.awsfcaj.com/)
8. [Container Orchestration with Amazon ECS and AWS Fargate](https://000067.awsfcaj.com/)
9. [Serverless Backend with Lambda, S3, and DynamoDB](https://000078.awsfcaj.com/)

---

## Weekly Worklog — 30 November–05 December 2026

### Weekly objectives

- Complete three office sessions and attend Event 1.
- Study remaining First Cloud Journey modules covering DNS, caching, security, messaging, containers, and Serverless backends.
- Collaborate on the draw.io architecture diagram, Proposal outline, and initial AWS Pricing Calculator estimates.

### Activities completed

| Date | Activity | Reference |
|---|---|---|
| 30 November 2026 | **Session 7 (Office):** Studied Route 53 (`000010`), ElastiCache (`000061`), and Lambda (`000022`); deployed the bilingual Hugo report to GitHub Pages and reviewed the wildfire codebase with Trần Quang Toản. | [Route 53](https://000010.awsfcaj.com/), [Lambda](https://000022.awsfcaj.com/) |
| 01 December 2026 | **Session 8 (Office):** Studied S3 Security (`000069`), IAM Conditions (`000044`), VPC Endpoints (`000111`), and SQS/SNS (`000077`); drafted the Workshop draw.io architecture diagram. | [S3 Security](https://000069.awsfcaj.com/), [SQS & SNS](https://000077.awsfcaj.com/) |
| 04 December 2026 | **Session 9 (Office):** Studied Docker (`000015`), ECS/Fargate (`000067`), and Serverless Backend (`000078`); worked on containerizing the 12-band workflow, Proposal structure, and AWS Pricing Calculator. | [Docker](https://000015.awsfcaj.com/), [ECS & Fargate](https://000067.awsfcaj.com/) |
| 05 December 2026 | **Event 1:** Attended **AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City** at Bitexco Floor 26 and completed the 90-minute **Build Time** full-stack shop challenge with **Kiro** & **AgentWorks**. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Weekly results

- Reached 9/10 office sessions and 1/3 community events.
- Published the bilingual Hugo internship report live on GitHub Pages.
- Defined the team's Serverless/Container architecture and aligned the Proposal and cost-estimation plan.

### Areas for further study

- Cover remaining First Cloud Journey modules on CloudFormation, CloudWatch/X-Ray observability, cost management, and end-to-end Workshop implementation in Week 11.
- Attend the remaining community events to fulfill the 3-event requirement.
