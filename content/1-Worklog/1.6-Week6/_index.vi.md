---
title: "Worklog Tuần 6"
date: 2026-11-06
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Daily Worklog — Tự học trực tuyến (02–06/11/2026)

**Nội dung:** Tự học và ôn tập kiến trúc nhiều tầng tại nhà, tìm hiểu chuyên sâu Amazon S3, Amazon CloudWatch và đọc kỹ bộ quy định, cấu trúc báo cáo Workshop của FCAJ.

### Công việc đã thực hiện

- **Ôn tập kiến thức tuần 5 (Multi-tier architecture):**
  - Tự hệ thống lại sơ đồ kết nối giữa VPC, Public/Private Subnet, Application Load Balancer, EC2 Auto Scaling Group và Amazon RDS.
  - Ghi chú lại các điểm dễ nhầm lẫn khi cấu hình Security Group theo tầng (chỉ mở traffic từ Security Group của ALB vào EC2, và từ EC2 vào RDS) cùng thứ tự dọn dẹp tài nguyên để không phát sinh phí ngoài ý muốn.
- **Tự học và thực hành Amazon S3 & Amazon CloudWatch:**
  - **Amazon S3:** Tìm hiểu cách tổ chức bucket, phân quyền bằng Bucket Policy, tính năng Static Website Hosting, quản lý phiên bản (Versioning) và quy tắc vòng đời dữ liệu (Lifecycle Policy) để chuyển hoặc xóa object cũ nhằm tối ưu chi phí lưu trữ.
  - **Amazon CloudWatch:** Tìm hiểu cách thu thập log ứng dụng qua CloudWatch Logs, theo dõi chỉ số CPU/Network qua Metrics và thiết lập Alarm gửi cảnh báo ngưỡng tài nguyên hoặc ngân sách.
- **Nghiên cứu quy định và template báo cáo thực tập FCAJ:**
  - Đọc kỹ tài liệu hướng dẫn và barem chấm điểm FCAJ (phiên bản cập nhật 05/11/2026) để nắm rõ các điều kiện về số buổi văn phòng, sự kiện, bài blog và yêu cầu kỹ thuật đối với Workshop.
  - Clone và chạy thử cấu trúc template `fcj-workshop-template` bằng Hugo tại máy cá nhân, làm quen với tổ chức thư mục `content/`, `static/images/` và quy ước song ngữ `_index.vi.md` / `_index.md`.

### Kết quả và bài học

- Hiểu rõ vai trò của Amazon S3 trong cả hai bài toán: lưu trữ dữ liệu phi cấu trúc quy mô lớn và host trang web tĩnh chi phí thấp.
- Biết cách gắn CloudWatch Logs và Alarms vào hệ thống để theo dõi sức khỏe dịch vụ thay vì chỉ kiểm tra thủ công trên Console.
- Nắm được khung chấm điểm và cấu trúc 7 mục bắt buộc của báo cáo thực tập để chủ động chuẩn bị dữ liệu qua từng tuần.

### Tài liệu tham khảo

1. [Amazon S3 User Guide](https://docs.aws.amazon.com/s3/)
2. [Amazon CloudWatch User Guide](https://docs.aws.amazon.com/cloudwatch/)
3. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)
4. [Cẩm nang nội quy và barem đánh giá FCAJ](https://hcm-rules.awsfcaj.com/)

---

## Weekly Worklog — 02–06/11/2026

### Mục tiêu trong tuần

- Củng cố lại toàn bộ kiến thức về VPC, EC2, ALB, Auto Scaling và RDS đã học ở các tuần trước.
- Tự hoàn thành các nội dung tự học về lưu trữ đối tượng (Amazon S3) và giám sát hệ thống (Amazon CloudWatch).
- Nắm rõ quy trình viết báo cáo và barem chấm điểm của chương trình FCAJ.

### Công việc đã thực hiện

| Ngày | Nội dung | Tài liệu |
|---|---|---|
| 02–03/11/2026 | Tự ôn tập lại kiến trúc Multi-tier (VPC, ALB, EC2 Auto Scaling, RDS) và quy trình dọn dẹp tài nguyên an toàn. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 04–05/11/2026 | Tự học Amazon S3 (Static Website Hosting, Bucket Policy, Lifecycle) và Amazon CloudWatch (Logs, Metrics, Alarms). | [Amazon S3 Docs](https://docs.aws.amazon.com/s3/) |
| 06/11/2026 | Đọc quy định thực tập FCAJ và cài đặt thử môi trường Hugo với template báo cáo song ngữ. | [FCAJ Rules](https://hcm-rules.awsfcaj.com/) |

### Kết quả đạt được

- Hoàn thành phần ôn tập nền tảng chuẩn bị cho buổi tổng hợp kiến thức và thực hành dòng lệnh vào tuần kế tiếp.
- Thiết lập sẵn môi trường viết báo cáo Markdown/Hugo trên máy cá nhân và điền hoàn chỉnh nhật ký của 5 tuần đầu.
- Nắm vững tiêu chí về bảo mật (Least Privilege, không hard-code credentials) và tối ưu chi phí cho đồ án sắp tới.

### Nội dung cần củng cố

- Thực hành chuyển các thao tác tạo tài nguyên từ AWS Console sang AWS CLI để tăng tốc quá trình triển khai.
- Tìm hiểu thêm các dịch vụ Serverless như AWS Lambda và Amazon SQS để chuẩn bị chọn đề tài Workshop.
