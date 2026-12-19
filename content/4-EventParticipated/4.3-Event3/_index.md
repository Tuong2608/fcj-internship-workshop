---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: The Software Factory: What It Means for the Next Generation

### Event Information

- **Event Name:** The Software Factory: What It Means for the Next Generation
- **Organizers:** Durrow Jones & First Cloud AI Journey (FCAJ) (Luma hosts: Dương Phúc Khang, Thien Lu; ~118 attendees)
- **Date & Time:** 09:00 - 12:00 (GMT+7), Saturday, 19 December 2026
- **Location:** 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, District 1, Ho Chi Minh City
- **Role:** Attendee

### Event Objectives

- Examine the shift from individual manual coding toward AI-assisted and agentic software development workflows.
- Walk through how a "Software Factory" organizes agents, orchestration, context management, verification, and human oversight.
- Discuss the realistic limits of full automation and the engineering skills the next generation needs to build.

### Key Highlights from Sessions 01 to 04

#### Session 01: Beyond Traditional Software Development
- Reviewed the evolution from basic AI code completion to agentic workflows.
- Highlighted how software engineering is shifting from purely individual coding toward designing workflows, delegating bounded tasks, and reviewing system outcomes.

#### Session 02: Inside the Software Factory
- Explored the building blocks of an AI-assisted delivery pipeline: agents, orchestration layers, and structured context management.
- Emphasized verification steps, deployment controls, feedback loops, and why human oversight remains necessary in automated software production.

#### Session 03: The Dark Factory: Possibilities and Limitations
- Examined the concept of largely autonomous software production and its practical trade-offs.
- Weighed automation speed against code quality, reliability, and long-term maintainability, pointing out where automation performs well and where it breaks down without review.

#### Session 04: The Next Generation of Software Engineers
- Focused on building systems thinking beyond writing syntax.
- Encouraged stronger engineering judgement, clear system ownership, and technical accountability when working alongside AI tools.

*(Schedule note: Session 05, "Industry Perspectives: Reality Beyond the Hype", was listed on the original agenda, but the event reached the end of its time slot right after Session 04.)*

### Key Takeaways & Application to Our Workshop

- **Verification matters more than generation speed:** On our team's 12-band Sentinel-2 wildfire detection Workshop, every IAM policy, S3 lifecycle rule, CloudWatch alarm, DLQ message, and architecture diagram was verified directly against live AWS resources instead of trusting generated defaults.
- **System ownership and technical judgement:** Choosing between architectural trade-offs (for instance, Lambda Container ONNX over an idle EC2 GPU, or SQS `MaximumConcurrency = 2` instead of function-level `ReservedConcurrency`) reflects the systems thinking and accountability emphasized throughout the event.

### Personal Reflection

Attending **The Software Factory: What It Means for the Next Generation** on 19 December completed my 3/3 required internship events at Bitexco. The four sessions offered a grounded view of how AI fits into software engineering without exaggerating full autonomy. Walking away, the main takeaway for me was clear: AI tools speed up execution, yet engineers still have to understand the architecture, verify outputs against reality, and own what goes to production.

### Event Photos

![Check-in photo at The Software Factory: What It Means for the Next Generation (19 December 2026)](/images/4-EventParticipated/event3-checkin.jpg)
