---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: Cloud Mastery x FCAJ: CloudOps

### Event Information

- **Event Name:** Cloud Mastery x FCAJ (Topic: Practical CloudOps, co-hosted by FPT University and First Cloud AI Journey)
- **Date & Time:** Saturday morning, 12 December 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, District 1, Ho Chi Minh City
- **Role:** Attendee

### Event Objectives

- Share practical CloudOps workflows used in production enterprise environments.
- Introduce Shift-Left Security practices and zero-downtime deployment strategies.
- Demonstrate operational automation, Chaos Engineering on AWS, and multi-account VPC networking patterns.
- Examine real-world Availability Zone (AZ) failure modes and how architectures stay resilient under partial outages.

### Host & Speakers

- **MC:** Xuân An
- **Duy Khánh** (NAB): *From Secure Code to Safe Release*
- **Phúc Khang** (FCAJ Member): *Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS*
- **Lê Lực** (LPC Co., Ltd) & **Duy Khiêm** (Styl Solutions): *VPC Peering & Transit Gateway: Connecting the Sky*
- **Đỗ Hoàng Hiếu** (LPC Co., Ltd): *Collapse or Survive: When an Availability Zone (AZ) Goes Down*

### Key Highlights from the 4 Sessions

#### 1. From Secure Code to Safe Release (Duy Khánh, NAB)
- Outlined enterprise CloudOps practices centered on **Shift-Left Security**, integrating vulnerability scanning tools such as **Snyk** directly into developer workflows and CI pipelines rather than leaving security checks until release time.
- Covered zero-downtime release strategies including **Rolling**, **Blue/Green**, and **Canary** deployments combined with **Feature Flags** for fast, controlled rollbacks.

#### 2. Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS (Phúc Khang, FCAJ Member)
- Addressed operational bottlenecks caused by CloudOps teams handling repetitive manual requests.
- Walked through a three-stage automation lifecycle:
  - **Build:** self-service developer portals with **Backstage** and ephemeral per-Pull-Request environments.
  - **Break:** controlled fault injection using **AWS Fault Injection Service (AWS FIS)**.
  - **Heal:** closed-loop automated detection and remediation moving toward **Agentic Ops**.

#### 3. VPC Peering & Transit Gateway: Connecting the Sky (Lê Lực, LPC & Duy Khiêm, Styl Solutions)
- Presented strict multi-account network isolation requirements in banking environments.
- Contrasted when to use direct **VPC Peering** (smaller topologies, lower cost) versus **AWS Transit Gateway** (large hub-and-spoke networks across many VPCs and accounts).
- Discussed **Inspection VPCs** for centralized traffic filtering and **Hybrid Cloud** connectivity via VPN or AWS Direct Connect to balance security and cost.

#### 4. Collapse or Survive: When an Availability Zone (AZ) Goes Down (Đỗ Hoàng Hiếu, LPC Co., Ltd)
- Explained why architectures that appear Multi-AZ on paper can still fail in production, highlighting **Gray Failures** where components degrade intermittently rather than failing cleanly.
- Reviewed **RTO**, **RPO**, and **SLO** targets, **Static Stability** (surviving an AZ outage without relying on control-plane scaling during the incident), and shifting traffic away from an impaired AZ with **AWS ARC Zonal Shift**.

#### Interactive Closing Game: "Đồng lòng diệt Boss"
- The event closed with nearly 200 students answering rapid-fire CloudOps questions on an interactive quiz game built internally by the FCAJ team, reinforcing the morning's topics in an energetic format.

### Key Takeaways & Application to Our Workshop

- **Shift-Left Security:** Strictly verify that our 12-band satellite wildfire detection codebase and infrastructure templates contain zero hard-coded Access Keys or secrets, using scoped IAM Roles under Least Privilege.
- **Reliability & Fault Handling:** Decoupling S3 image uploads from heavy processing via **Amazon SQS with a Dead-Letter Queue (DLQ)** and **CloudWatch Alarms** prevents lost jobs when malformed imagery or sudden bursts occur.
- **Network & Cost Trade-offs:** Apply enterprise networking patterns proportionally, keeping our Serverless pipeline lean and cost-efficient instead of over-engineering unnecessary VPC transit layers.

### Personal Reflection

Attending **Cloud Mastery x FCAJ: CloudOps** on 12 December helped bridge the gap between getting a single lab working on a personal AWS account and operating reliable production workloads. Before this session, I mostly focused on whether an architecture produced the expected output, without thinking much about intermittent gray failures or automated security checks at the code level.

The talks on Static Stability, AWS FIS chaos testing, and multi-account networking gave me concrete ideas to evaluate our own team's Workshop against the Reliability and Operational Excellence pillars. The closing quiz game with nearly 200 peers also made the concepts stick much better.

### Event Photos

![Check-in photo at Cloud Mastery x FCAJ: CloudOps (12 December 2026)](/images/4-EventParticipated/event2-checkin.jpg)
