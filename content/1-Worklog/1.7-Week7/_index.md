---
title: "Week 7 Worklog"
date: 2026-11-10
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Daily Worklog — Tuesday, 10 November 2026 (Session 5)

**Topic:** Reviewing and consolidating the 14 foundational AWS labs, and practicing advanced infrastructure automation with AWS CLI (Lab 000011).

### Activities

- **Synthesizing & consolidating 14 foundational labs:**
  - Reviewed core concepts across account administration, budget monitoring (AWS Budgets), access governance (IAM), virtual networking (VPC), elastic compute (EC2), instance profiles (IAM Roles for EC2), cloud IDE (Cloud9), object storage (S3 Static Hosting), managed relational databases (RDS), lightweight compute (Lightsail & Lightsail Containers), auto-scaling architectures (EC2 Auto Scaling), and infrastructure observability (CloudWatch).
  - Summarized lessons learned and troubleshooting patterns for common networking, security group, and resource dependency pitfalls.

- **In-depth practical execution of Lab 15: Command Line Operations with AWS CLI:**
  - **Environment & CLI Setup:** Worked with AWS CloudShell and Linux terminal; studied AWS CLI v2 architecture; configured both the Default Profile (`aws-cli-user`) and a Named Profile (`devops`) using `aws configure`.
  - **Credentials Storage Mechanics:** Inspected the hidden `~/.aws/` directory and analyzed the roles of `~/.aws/credentials` (storing Access Keys and Secret Keys under profile stanzas) and `~/.aws/config` (storing region `ap-southeast-1` and output format `json`). Mastered switching identity contexts dynamically using the `--profile` flag.
  - **Managing Amazon S3 via CLI:** Practiced Linux-like storage commands: bucket creation (`aws s3 mb`), file upload (`aws s3 cp`), object listing (`aws s3 ls`), identity-based authorization checks via the `devops` profile, object removal (`aws s3 rm`), and bucket deletion (`aws s3 rb`).
  - **Integrating Amazon SNS via CLI:** Created an SNS Topic (`aws sns create-topic`), configured email subscription (`aws sns subscribe`), completed subscription confirmation, and published real-time notification messages (`aws sns publish`) directly from the terminal.
  - **Managing AWS IAM via CLI:** Automated identity administration workflows: created User Groups (`dev-group`), provisioned Users (`intern-dev`), attached users to groups (`add-user-to-group`), verified membership, and safely removed/deleted IAM test resources.
  - **Highlight — Infrastructure as Code (IaC) via CLI Automation:** Built a Bash script leveraging the AWS CLI to provision an entire end-to-end cloud networking and compute environment from scratch without touching the web console:
    - Created an isolated VPC with CIDR `10.0.0.0/16`.
    - Created a Public Subnet with CIDR `10.0.1.0/24` in Availability Zone `ap-southeast-1a`.
    - Provisioned an Internet Gateway (IGW) and attached it to the VPC.
    - Created a custom Route Table, configured a default route `0.0.0.0/0` targeting the IGW, and associated it with the subnet.
    - Configured a Security Group opening inbound SSH (port 22) and HTTP (port 80).
    - Dynamically retrieved the latest Amazon Linux 2023 AMI ID via AWS Systems Manager (SSM) Parameter Store and launched an EC2 instance with an auto-assigned public IP.
    - Queried and displayed instance status and public IP in structured tabular format using `--query` and `--output table`.
  - **Automated Cleanup:** Authored and executed an automated teardown script respecting reverse dependency ordering (terminate EC2 ➔ delete SG ➔ disassociate & delete Route Table ➔ detach & delete IGW ➔ delete Subnet ➔ delete VPC) ensuring a pristine environment with zero recurring costs.

### Results and lessons learned

- Mastered the mindset of Infrastructure as Code (IaC), understanding that all AWS Management Console actions translate to RESTful API calls that can be fully scripted, version-controlled, and automated via the AWS CLI.
- Understood the practical utility of Named Profiles in enterprise settings for managing multi-account and multi-environment setups (Dev/Staging/Production).
- Acquired proficiency in JSON filtering with `--query` (JMESPath syntax) and piping values into Bash environment variables (`export`) to build cohesive automation scripts.
- Reinforced cloud cost optimization and security habits: safely handling API credentials and executing systematic resource cleanups post-experimentation.

### References

1. [Command Line Operations with AWS CLI](https://000011.awsfcaj.com/vi/)
2. [AWS CLI Command Reference - EC2, S3, SNS, IAM](https://docs.aws.amazon.com/cli/latest/reference/)
3. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)

---

## Weekly Worklog — 09–13 November 2026

### Weekly objectives

- Consolidate all foundational knowledge across Compute, Storage, Database, Networking, Security, and Monitoring on AWS.
- Elevate operational skills from web GUI administration to command-line automation (CLI) and Shell scripting.
- Master VPC networking architecture, routing, security, and programmatic EC2 provisioning.
- Prepare the foundation for upcoming advanced labs on Content Delivery Networks (Amazon CloudFront CDN), Shared File Storage (Amazon EFS), and Network Security.

### Activities completed

| Date | Activity | Reference |
|---|---|---|
| 10 November 2026 | **Session 5 (Morning):** Evaluated and structured key takeaways from the 14 foundational First Cloud Journey labs. Documented reference architecture and error-handling best practices. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 10 November 2026 | **Session 5 (Afternoon):** Completed Lab 15 on AWS CLI: installed and configured CLI v2, managed Named Profiles, operated S3, SNS, and IAM programmatically. | [AWS CLI Operations](https://000011.awsfcaj.com/vi/) |
| 10 November 2026 | **Session 5 (Afternoon):** Authored an automated Bash script to provision a complete VPC network, Internet Gateway, Route Table, Security Group, and EC2 instance; implemented an automated resource cleanup script. | [AWS CLI Operations](https://000011.awsfcaj.com/vi/) |

### Weekly results

- Successfully shifted from manual console-based management to a programmatic, automated CLI-driven workflow.
- Proficient in configuring and managing multiple authenticated AWS identities on a single machine using Named Profiles.
- Successfully automated the end-to-end provisioning of a functional VPC network and EC2 server in under one minute using Bash scripts.
- Gained deep insight into cloud resource dependency lifecycles and safe teardown procedures to eliminate lingering costs.

### Areas for further study

- Deepen mastery of advanced JMESPath query expressions (`--query`) to parse complex payloads from large AWS services.
- Explore production-grade Infrastructure as Code frameworks (such as AWS CloudFormation and Terraform) built upon similar API fundamentals.
- Prepare for the next milestone: Lab 16 (000094) on accelerating web delivery using Amazon CloudFront CDN integrated with Amazon S3 and secured with Origin Access Control (OAC).
