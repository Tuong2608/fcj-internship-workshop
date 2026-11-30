---
title: "Worklog Tuần 9"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

## Daily Worklog — Tự học & Thảo luận nhóm (23–26/11/2026)

**Nội dung:** Cập nhật quy định nộp bài và barem chấm điểm mới nhất của FCAJ, cùng thành viên nhóm chốt đề tài Workshop phát hiện cháy rừng trên ảnh vệ tinh 12 kênh quang phổ và thiết kế kiến trúc sơ bộ trên AWS.

### Công việc đã thực hiện

- **Rà soát quy định nộp bài & barem mới (cập nhật 23–24/11/2026):**
  - Kiểm tra lại các yêu cầu trên `hcm-rules.awsfcaj.com`: nộp song song link báo cáo cá nhân trên **FCAJ Portal** và bộ file nhóm (`.md` summary không ảnh + `.xml` sơ đồ draw.io) trên **FCAJ Submission**.
  - Ghi nhận rõ phân tách phần làm chung của nhóm (`Proposal`, `Workshop`, `3 bài Blogs`) và phần cá nhân tự viết (`Worklog`, `3 Events` có ảnh check-in rõ mặt, `Self-Evaluation`, `Feedback`), cùng các mốc khóa điểm (thiếu Cost, thiếu Demo, hoặc dùng sơ đồ AI tạo 100%).
- **Thảo luận nhóm & chốt đề tài Workshop (cùng Trần Quang Toản):**
  - Thống nhất chuyển hóa đề tài đồ án xử lý ảnh số **Phát hiện cháy rừng trên ảnh vệ tinh 12 kênh quang phổ** thành một giải pháp đám mây hoàn chỉnh trên AWS.
  - Xác định phạm vi bài toán, đầu vào dữ liệu ảnh vệ tinh đa phổ, kết quả đầu ra (ảnh phân vùng cháy, chỉ số tin cậy, cảnh báo tự động) và chia nhóm đầu việc giữa hai thành viên.
- **Nghiên cứu kiến trúc theo AWS Well-Architected Framework & Dự toán chi phí:**
  - Phác thảo kiến trúc Serverless xử lý bất đồng bộ: **Amazon S3 + CloudFront (OAC)** cho giao diện demo, **API Gateway + Lambda** cấp **S3 Presigned URL** tải ảnh lên Raw Bucket, **Amazon SQS (+ DLQ)** điều phối hàng đợi, **AWS Lambda Container Image (Amazon ECR)** chạy pipeline xử lý 12 kênh quang phổ trên CPU, **Amazon DynamoDB** lưu kết quả, **Amazon SNS** gửi cảnh báo cháy qua email và **Amazon CloudWatch** giám sát log/alarm.
  - Làm quen với **AWS Pricing Calculator** và thiết lập S3 Lifecycle Policy nhằm giữ chi phí vận hành tối ưu nhất so với việc chạy EC2/GPU liên tục.

### Kết quả và bài học

- Chốt được đề tài Workshop có tính thực tế cao, tận dụng tốt nền tảng đồ án xử lý ảnh số sẵn có nhưng thiết kế lại theo hướng cloud-native trên AWS.
- Lập được kế hoạch hành động cho 3 tuần cuối (27/11 – 20/12) để hoàn thành đồng thời cả chỉ tiêu chuyên cần (đủ 10 buổi văn phòng, 3 sự kiện, 3 bài blog) và sản phẩm Workshop hoàn chỉnh.
- Hiểu rõ lý do nên dùng Lambda Container Image thay cho EC2 GPU hay Lambda zip thông thường khi đóng gói các thư viện xử lý ảnh vệ tinh nặng.

### Tài liệu tham khảo

1. [Quy định Project & Nội dung báo cáo FCAJ](https://hcm-rules.awsfcaj.com/project)
2. [Hướng dẫn nộp bài trên FCAJ Submission](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission)
3. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
4. [AWS Pricing Calculator](https://calculator.aws/)

---

## Weekly Worklog — 23–27/11/2026

### Mục tiêu trong tuần

- Cập nhật đầy đủ thay đổi mới nhất về quy chế nộp bài và barem chấm điểm FCAJ.
- Chốt đề tài Workshop nhóm, phân công công việc và lên thiết kế kiến trúc sơ bộ tuân thủ 5 trụ cột AWS Well-Architected.

### Công việc đã thực hiện

| Ngày | Nội dung | Tài liệu |
|---|---|---|
| 23–24/11/2026 | Đọc cập nhật mới về barem chấm điểm, quy định FCAJ Portal & FCAJ Submission và cơ cấu phần nhóm/cá nhân. | [FCAJ Submission Guide](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission) |
| 25/11/2026 | Họp nhóm cùng Trần Quang Toản chốt đề tài **Phát hiện cháy rừng trên ảnh vệ tinh 12 kênh quang phổ** và phân chia nhiệm vụ. | [FCAJ Project Rules](https://hcm-rules.awsfcaj.com/project) |
| 26/11/2026 | Thiết kế kiến trúc Serverless sơ bộ (S3, CloudFront, API Gateway, SQS/DLQ, Lambda Container/ECR, DynamoDB, SNS, CloudWatch) và tìm hiểu AWS Pricing Calculator. | [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

### Kết quả đạt được

- Hoàn tất giai đoạn chuẩn bị đề tài và sắp xếp lại toàn bộ Worklog đúng theo lịch tuần thực tế.
- Có bản thiết kế kiến trúc mục tiêu rõ ràng để bắt đầu vẽ sơ đồ trên draw.io và triển khai thử nghiệm ở tuần kế tiếp.

### Nội dung cần củng cố

- Tự vẽ hoàn chỉnh file kiến trúc `.xml` trên draw.io bằng bộ AWS Architecture Icons mới nhất.
- Tối ưu kích thước model/pipeline xử lý ảnh 12 kênh quang phổ để chạy ổn định trên môi trường CPU của Lambda Container Image.
