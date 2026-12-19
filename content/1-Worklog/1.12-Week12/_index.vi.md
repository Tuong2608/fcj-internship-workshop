---
title: "Worklog Tuần 12"
date: 2026-12-19
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

## Daily Worklog — Thứ Hai, 14/12/2026 (Buổi 10 tại văn phòng)

**Nội dung:** Hoàn tất buổi làm việc thứ 10/10 tại văn phòng, ôn tập các chuyên đề bảo mật, CI/CD và phân tích dữ liệu nâng cao trên First Cloud Journey, đồng thời rà soát kỹ thuật Workshop cùng bạn Trần Quang Toản trước tuần nộp bài.

### Công việc đã thực hiện

- **Tìm hiểu các bài giảng nâng cao cuối cùng trong lộ trình First Cloud Journey:**
  - **Security Compliance with AWS Security Hub (`000018`), Encryption with AWS KMS (`000033`) & Credentials Management with AWS Secrets Manager (`000096`):** Hệ thống lại chuẩn kiểm tra tuân thủ bảo mật, mã hóa dữ liệu lưu trữ và nguyên tắc tuyệt đối không hard-code khóa truy cập trong mã nguồn.
  - **CI/CD for Serverless Applications (`000084`):** Tìm hiểu quy trình tự động hóa kiểm thử và triển khai ứng dụng Serverless.
  - **Serverless Analytics with Amazon Athena (`000106`):** Tìm hiểu cách truy vấn dữ liệu log/kết quả lưu trên Amazon S3 bằng SQL không cần dựng máy chủ.
- **Rà soát và hoàn thiện Workshop cùng Trần Quang Toản:**
  - Kiểm tra đối chiếu hệ thống thực tế với barem chấm điểm FCAJ: rà soát IAM Role theo nguyên tắc Least Privilege, xác nhận không lộ credentials trên GitHub, đối chiếu tài nguyên chạy thật khớp đúng với sơ đồ draw.io `.xml`.
  - Kiểm tra CloudWatch Logs/Alarms, hoàn thiện số liệu bảng AWS Pricing Calculator và danh sách các bước Clean-up dọn dẹp tài nguyên sau thực hành.
  - Chụp và che thông tin nhạy cảm (Account ID, email, ARN) trên 44 ảnh AWS Console minh chứng cho mục Workshop; chạy thử cảnh cháy rừng Hoàng Liên Sơn, Sa Pa (`VN_HoangLien_SaPa_20240306_S2L2A.tif`) với kết quả `252.60 ha` và xác nhận cảnh báo email SNS.

### Kết quả và bài học

- Chính thức hoàn thành đủ **10/10 buổi làm việc tại văn phòng** đúng quy định chuyên cần của chương trình FCAJ.
- Nắm chắc các bước kiểm tra bảo mật cuối cùng (IAM, KMS, Secrets Manager, Security Hub) và đảm bảo tính đồng nhất giữa sơ đồ kiến trúc và sản phẩm chạy thực tế.

### Tài liệu tham khảo

1. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)
2. [Security Compliance with AWS Security Hub](https://000018.awsfcaj.com/)
3. [Encryption with AWS Key Management Service (KMS)](https://000033.awsfcaj.com/)
4. [Credentials Management with AWS Secrets Manager](https://000096.awsfcaj.com/)
5. [CI/CD for Serverless Applications](https://000084.awsfcaj.com/)
6. [Serverless Analytics with Amazon Athena](https://000106.awsfcaj.com/)
7. [Barem chấm điểm FCAJ](https://hcm-rules.awsfcaj.com/scoring)

---

## Weekly Worklog — 14–20/12/2026

### Mục tiêu trong tuần

- Hoàn thành buổi văn phòng thứ 10 (14/12/2026) và tham dự Event 3 vào thứ Bảy (19/12/2026) để chốt đủ 10/10 buổi Office và 3/3 Event.
- Hoàn thiện toàn bộ website báo cáo song ngữ (Proposal, Blogs, Events, Workshop kèm video Demo/Cost/Clean-up, Self-Evaluation, Feedback), file summary `.md` và file kiến trúc `.xml`.
- Nộp bài đầy đủ trên FCAJ Portal và FCAJ Submission trước hạn chót **20/12/2026**.

### Công việc đã thực hiện & Kế hoạch trong tuần

| Ngày | Nội dung | Trạng thái / Tài liệu |
|---|---|---|
| 14/12/2026 | **Buổi 10 (Văn phòng):** Học các bài còn lại về Security Hub (`000018`), KMS (`000033`), Secrets Manager (`000096`), CI/CD Serverless (`000084`), Athena (`000106`); rà soát bảo mật, CloudWatch và Cost Workshop cùng Trần Quang Toản; chụp 44 ảnh AWS Console (đã che thông tin nhạy cảm) và chạy thử cảnh Hoàng Liên Sơn (`VN_HoangLien_SaPa_20240306_S2L2A.tif`, `252.60 ha`). | Đã hoàn thành — [Security Hub](https://000018.awsfcaj.com/), [FCAJ Scoring](https://hcm-rules.awsfcaj.com/scoring) |
| 15-18/12/2026 | Kiểm duyệt lại toàn bộ ảnh chụp minh chứng, biên tập và đăng Blog 2 và Blog 3 lên AWS Study Group. | Đã hoàn thành |
| 19/12/2026 | **Event 3 (Thứ Bảy):** Tham dự *The Software Factory: What It Means for the Next Generation* tại tầng 26 Bitexco (Sessions 01 đến 04), chụp ảnh check-in rõ mặt để chốt đủ 3/3 Event; ghép hoàn chỉnh phần chung nhóm (`2-Proposal`, `3-BlogsPosted`, `5-Workshop`), cập nhật `4.3-Event3` và kiểm tra toàn bộ site Hugo song ngữ trên GitHub Pages. | Đã hoàn thành |
| 20/12/2026 | Nộp link báo cáo cá nhân trên FCAJ Portal và đại diện nhóm nộp `summary.md` + `wildfire-aws-architecture.xml` trên FCAJ Submission trước hạn chót. | Sẵn sàng nộp (hạn 20/12) |

### Kết quả đạt được (tính đến 19/12/2026)

- Đã hoàn tất đủ **10/10 buổi làm việc tại văn phòng**, **3/3 Event có ảnh check-in rõ mặt**, và **3/3 bài Blog** đã đăng trên AWS Study Group.
- Website báo cáo song ngữ Việt/Anh (Proposal, Blogs, Events, 7 phần Workshop kèm ảnh, dự toán chi phí PDF, Self-Evaluation và Feedback) đã hoàn chỉnh và kiểm tra live trên GitHub Pages.

### Nội dung cuối cùng ngày 20/12/2026

- Nộp link cá nhân trên FCAJ Portal (`Workshop Submission`, bỏ trống ô PDF) và nộp bộ `summary.md` + `wildfire-aws-architecture.xml` trên FCAJ Submission.
