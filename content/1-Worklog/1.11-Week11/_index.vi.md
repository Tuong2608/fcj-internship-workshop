---
title: "Worklog Tuần 11"
date: 2026-12-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Daily Worklog — Tự học, Làm Workshop nhóm & Tham dự Event 2 (07–13/12/2026)

**Nội dung:** Không lên văn phòng trong tuần 11; tập trung tự học các bài giảng còn lại trên First Cloud Journey về IaC, giám sát, quản trị chi phí, hiện đại hóa ứng dụng và AI/ML, phối hợp với bạn Trần Quang Toản triển khai thực tế hệ thống Workshop và tham dự sự kiện Cloud Mastery (FCAJ x FPT).

### Công việc đã thực hiện

- **Tự học các bài giảng còn lại trong lộ trình First Cloud Journey (07–10/12/2026):**
  - *Operations & Cost Optimization:* Tìm hiểu **Infrastructure as Code with AWS CloudFormation (`000037`)**, **Cost and Usage Management (`000064`)**, **Monitoring Serverless Applications (`000085`)** và **Distributed Tracing with X-Ray and CloudWatch (`000140`)** để áp dụng cơ chế thu thập log, metric và theo dõi chi phí thực tế cho hệ thống nhóm.
  - *Application Modernization & AI/ML:* Nghiên cứu **Event-Driven Architecture (`000054`)**, **Event Processing with SQS and SNS (`000083`)**, **Deployment Automation with AWS SAM (`000080`)** và **Machine Learning with Amazon SageMaker (`000200`)** nhằm đối chiếu chi phí giữa SageMaker endpoint chạy liên tục với mô hình Serverless dùng Lambda Container Image.
- **Phối hợp triển khai Workshop nhóm cùng Trần Quang Toản (08–12/12/2026):**
  - Dựng và kết nối luồng xử lý End-to-End trên AWS gồm S3 Raw/Processed, CloudFront (OAC), API Gateway cấp S3 Presigned URL, SQS kèm DLQ, Lambda Container Image trên ECR, DynamoDB, SNS gửi email cảnh báo cháy và CloudWatch Logs/Alarms.
  - Thực hiện chạy thử với bộ ảnh vệ tinh 12 kênh quang phổ mẫu, chụp lại các ảnh thao tác Console từng bước đúng quy chuẩn FCAJ và thống nhất dàn bài cho 3 bài Blog dùng chung cùng mục Proposal / Tối ưu chi phí.
- **Tham dự Event 2: Cloud Mastery x FCAJ: CloudOps (Thứ Bảy, 12/12/2026 tại Tầng 26 Bitexco):**
  - Tham gia đầy đủ 4 phiên chia sẻ về CloudOps doanh nghiệp do Đại học FPT và FCAJ phối hợp tổ chức: Shift-Left Security với Snyk và các chiến lược deploy zero-downtime (Rolling, Blue/Green, Canary, Feature Flag); tự động hóa CloudOps với Backstage, Chaos Engineering trên AWS FIS và hướng tới Agentic Ops; kết nối đa tài khoản với VPC Peering, AWS Transit Gateway, Inspection VPC và Hybrid Cloud; phân tích sự cố sập AZ (Gray Failure, RTO/RPO/SLO, Static Stability, ARC Zonal Shift) cùng phần minigame tương tác "Đồng lòng diệt Boss".
  - Chụp ảnh check-in rõ mặt hợp lệ tại sự kiện (đạt 2/3 Event) và ghi chép nội dung trọng tâm để hoàn thiện mục `4-EventParticipated`.

### Kết quả và bài học

- Hoàn thành toàn bộ nhóm kiến thức trọng tâm còn lại trong tài liệu ôn tập First Cloud Journey về IaC, giám sát ứng dụng Serverless, kiến trúc hướng sự kiện và quản trị chi phí.
- Hiểu rõ lý do chọn AWS Lambda Container Image thay cho Amazon SageMaker endpoint cố định cho bài toán xử lý ảnh 12 kênh theo lượt gửi để giảm chi phí chờ về gần mức 0.
- Ghi nhận đủ minh chứng hợp lệ cho Event thứ hai (**Cloud Mastery — FCAJ x FPT**).

### Tài liệu tham khảo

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

## Weekly Worklog — 07–13/12/2026

### Mục tiêu trong tuần

- Tự hoàn thành các bài giảng còn lại trong tài liệu ôn tập First Cloud Journey (CloudFormation, Cost Management, Monitoring/X-Ray, Event-Driven, AWS SAM, SageMaker).
- Phối hợp cùng Trần Quang Toản triển khai chạy thử toàn bộ pipeline Workshop trên AWS và ghi lại tư liệu hình ảnh.
- Tham dự sự kiện Cloud Mastery (FCAJ x FPT).

### Công việc đã thực hiện

| Ngày | Nội dung | Tài liệu |
|---|---|---|
| 07–08/12/2026 | Tự học AWS CloudFormation (`000037`), Cost and Usage Management (`000064`), Monitoring Serverless (`000085`) và X-Ray/CloudWatch (`000140`). | [CloudFormation](https://000037.awsfcaj.com/), [Monitoring Serverless](https://000085.awsfcaj.com/) |
| 09–10/12/2026 | Tự học Event-Driven Architecture (`000054`), SQS/SNS (`000083`), AWS SAM (`000080`) và Amazon SageMaker (`000200`) để đối chiếu tối ưu chi phí cho đồ án. | [Event-Driven](https://000054.awsfcaj.com/), [SageMaker](https://000200.awsfcaj.com/) |
| 11–12/12/2026 | Làm việc cùng Trần Quang Toản kiểm thử luồng xử lý ảnh vệ tinh 12 kênh trên AWS, lưu ảnh chụp các bước và chuẩn bị nội dung Blogs, Proposal. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 12/12/2026 | **Event 2:** Tham dự **Cloud Mastery x FCAJ: CloudOps** tại tầng 26 Bitexco (4 phiên CloudOps thực chiến: Shift-Left Security, AWS FIS Chaos Engineering, VPC Peering/Transit Gateway, Multi-AZ Static Stability & ARC Zonal Shift), chụp ảnh check-in rõ mặt. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả đạt được

- Đạt 2/3 Event và hoàn tất phần triển khai thử nghiệm kỹ thuật cho Workshop nhóm trong tuần làm việc từ xa.
- Tích lũy đủ ảnh chụp thực hành và số liệu cấu hình để chuyển sang giai đoạn hoàn thiện tài liệu song ngữ trong tuần cuối.

### Nội dung cần củng cố

- Lên văn phòng thêm 1 buổi đầu Tuần 12 để hoàn tất 10/10 buổi Office.
- Rà soát bảo mật, đối chiếu Production với sơ đồ draw.io `.xml`, hoàn thiện toàn bộ website báo cáo và tham dự Event thứ 3 trước hạn nộp 20/12.
