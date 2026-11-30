---
title: "Worklog Tuần 8"
date: 2026-11-20
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Daily Worklog — Thứ Sáu, 20/11/2026

**Nội dung:** Thực hành 4 bài lab trong lộ trình First Cloud Journey (Amazon CloudFront + S3 OAC, Amazon DynamoDB qua Console/CLI/Python, AWS Service Screener v2, CloudFront Multi-Origin & Lambda@Edge), xử lý sự cố mạng Default VPC `blackhole`, đồng thời tìm hiểu quy trình làm Workshop AWS bằng Hugo.

### Công việc đã thực hiện

- **Bài 16 (`000094`): Amazon CloudFront + S3 (OAC):**
  - Tạo Private S3 bucket tại `ap-southeast-1` (giữ `Block all public access = ON`, bật Bucket Versioning) và upload tệp `index.html`.
  - Tạo CloudFront Distribution trên giao diện Wizard 6 bước mới, bật Origin Access Control (OAC) để giới hạn quyền đọc từ S3 bucket và cấu hình `Default root object` là `index.html`.
  - Kiểm chứng truy cập HTTPS qua tên miền CloudFront, kiểm tra header bộ nhớ đệm (`X-Cache: Hit from cloudfront`) cùng trạm biên tại Việt Nam (`X-Amz-Cf-Pop`), và ghi nhận quy trình hủy `Free plan`, Disable rồi Delete khi dọn dẹp distribution.

- **Bài 17 (`000060`): Cơ sở dữ liệu NoSQL Amazon DynamoDB:**
  - **Web Console:** Tạo bảng `Music` (`Artist` làm Partition Key, `SongTitle` làm Sort Key), thêm dữ liệu không cố định lược đồ (bài hát thứ ba bổ sung thuộc tính `Year`), thực hành `Query` theo Partition Key so với `Scan`, đồng thời khắc phục lỗi kiểm tra cú pháp của trình soạn thảo `JSON view` bằng cách chuyển sang chế độ `Form`.
  - **AWS CLI (CloudShell):** Tạo bảng `MusicCLI` ở chế độ `PAY_PER_REQUEST` để tránh lỗi trùng tên bảng `Music` trong tài liệu gốc, thực hiện `put-item` theo chuẩn DynamoDB JSON, `get-item --consistent-read`, `update-item`, `query` rồi xóa cả hai bảng sau khi kiểm thử.
  - **Python (`boto3`):** Tạo bảng `Movies` (`year` kiểu Number, `title` kiểu String), tự tạo tệp dữ liệu mẫu `moviedata.json` do tài liệu gốc thiếu liên kết tải, xử lý lỗi kiểu `float` của Python bằng `decimal.Decimal` và `parse_float=Decimal`, thực hành CRUD, Atomic Counter (cộng `+1` điểm rating), truy vấn theo năm `2013` và xóa bảng sau khi hoàn tất.

- **Bài 18 (`000101`): AWS Service Screener v2:**
  - Cài đặt môi trường ảo Python trong thư mục `/tmp` trên CloudShell để tránh đầy hạn mức 1 GB của `$HOME`.
  - Chạy quét chỉ đọc các dịch vụ `iam`, `s3`, `ec2` (bao gồm VPC, Security Group, NACL) và `rds` tại `ap-southeast-1` (ghi nhận `vpc` nằm trong module `ec2`, không tách thành module riêng).
  - Tải `output.zip` về máy để đọc Dashboard HTML đối chiếu AWS Well-Architected Framework và các chuẩn CIS, NIST, FTR (29 tài nguyên, 102 rules; 0 cảnh báo mức High ở Cost Optimization và Performance Efficiency; các cảnh báo chính thuộc nhóm Security về IAM, EC2 và S3 Account Public Access Block).

- **Bài 19 (`000130`): CloudFront Multi-Origin & Lambda@Edge:**
  - Tạo 2 Private S3 buckets (Primary và Secondary) bằng AWS CLI, sau đó triển khai EC2 `t3.micro` (Amazon Linux 2023) chạy Node.js Express API ở cổng 80 bằng `systemd` để thay cho script Node.js 14 cũ không tương thích AL2023.
  - Xử lý lỗi `ERR_CONNECTION_TIMED_OUT` dù Security Group đã mở cổng 80 và 22: dùng AWS CLI kiểm tra Route Table của Default VPC (`vpc-09c97cdf92adfbbe3`), phát hiện route `0.0.0.0/0` ở trạng thái `blackhole` do Internet Gateway cũ bị gỡ bỏ; tạo và gắn Internet Gateway mới, cập nhật lại route và kiểm tra endpoint `/api` trả về JSON động thành công.
  - Gắn đủ 3 Origins (Primary S3, Secondary S3, EC2 DNS chạy `HTTP only`) vào CloudFront Distribution; ghi nhận gói `Free plan` khóa tính năng `Origin groups` (cần chuyển về `Pay as you go` để sử dụng), đọc nắm nguyên lý Origin Failover cùng 4 quy tắc của Lambda@Edge (tạo tại `us-east-1`, publish version cố định, không hỗ trợ VPC/Environment Variables/Layers, phải gỡ liên kết và chờ thu hồi bản sao trước khi xóa), rồi terminate EC2 và xóa 2 S3 buckets.

- **Tìm hiểu kiến trúc Serverless và quy trình viết Workshop bằng Hugo (16–20/11/2026):**
  - Tự học các dịch vụ Serverless gồm Amazon API Gateway, S3 Presigned URL cho upload tệp lớn, Amazon SQS kèm Dead-Letter Queue và AWS Lambda Container Image trên Amazon ECR.
  - Xem và ghi chú video hướng dẫn làm Workshop của AWS Study Group: bộ công cụ VS Code (`Markdown All in One`, `Markdown TOC`), Snagit (chụp PNG 1920x1080 đánh số thứ tự bước, Chrome 100% zoom, ẩn Bookmarks Bar), draw.io với bộ AWS Architecture Icons, cấu trúc thư mục `content/`, `static/images/`, `config.toml`, front matter và các shortcode Hugo (`note`, `info`, `tip`, `warning`, `attachments`).

### Kết quả và bài học

- Hiểu cách kết hợp CloudFront, OAC và Private S3 để tăng tốc phân phối nội dung mà không mở công khai bucket, đồng thời nắm lưu ý hủy `Free plan` trước khi tắt và xóa distribution trên giao diện mới.
- Phân biệt rõ cách thiết kế khóa chính DynamoDB (Partition Key, Sort Key), sự khác nhau giữa `Query` và `Scan`, cơ chế Strongly Consistent Read (`--consistent-read`) và lý do phải dùng `Decimal` thay cho `float` trong `boto3`.
- Đọc được báo cáo kiểm toán tự động của AWS Service Screener v2 để nhận diện các rủi ro bảo mật ở IAM, EC2 và S3 Account Public Access Block trong khi vẫn giữ chi phí ở mức an toàn.
- Rèn luyện kỹ năng gỡ lỗi mạng thực tế trên AWS qua việc kiểm tra Security Group, Route Table và khôi phục Internet Gateway cho route `blackhole`, cùng cách cấu hình dịch vụ bằng `systemd` trên Amazon Linux 2023.
- Nắm quy chuẩn trình bày, chụp ảnh và cấu trúc Hugo của một bài Workshop AWS chuẩn FCAJ trước khi bước vào giai đoạn dựng đồ án nhóm.

### Tài liệu tham khảo

1. [Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com/vi/)
2. [NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com/vi/)
3. [AWS Service Screener v2](https://000101.awsfcaj.com/)
4. [Edge Computing with CloudFront and Lambda@Edge](https://000130.awsfcaj.com/)
5. [Hướng dẫn làm workshop AWS - AWS Study Group](https://www.youtube.com/watch?v=mXRqgMr_97U)
6. [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/cloudfront/)
7. [AWS Lambda Developer Guide (Container Images)](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)

---

## Weekly Worklog — 16–20/11/2026

### Mục tiêu trong tuần

- Thực hành phân phối và bảo mật nội dung web với Amazon CloudFront (OAC, Multi-Origin) và tìm hiểu các dịch vụ Serverless (DynamoDB, API Gateway, Lambda Container Image trên ECR, SQS).
- Thực hành kiểm toán cấu hình tài khoản AWS theo Well-Architected Framework bằng AWS Service Screener v2.
- Nắm quy trình, công cụ và chuẩn trình bày để xây dựng bài Workshop AWS bằng Hugo.

### Công việc đã thực hiện

| Ngày | Nội dung | Tài liệu |
|---|---|---|
| 16–17/11/2026 | Tự học lý thuyết Amazon CloudFront CDN, Origin Access Control (OAC) và cơ chế caching tại Edge Locations. | [Amazon CloudFront Docs](https://docs.aws.amazon.com/cloudfront/) |
| 18–19/11/2026 | Tìm hiểu kiến trúc Serverless cho bài toán thực tế (API Gateway, S3 Presigned URL, SQS/DLQ, Lambda Container Image trên Amazon ECR). | [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) |
| 20/11/2026 | Thực hành trọn vẹn Lab 16 (CloudFront + Private S3 OAC), Lab 17 (DynamoDB qua Console, CLI, Python `boto3`), Lab 18 (AWS Service Screener v2), thực hành Multi-Origin và gỡ lỗi `blackhole` Route Table trong Lab 19 (CloudFront + EC2 + Lambda@Edge) cùng video hướng dẫn làm Workshop Hugo của AWS Study Group. | [CloudFront Lab](https://000094.awsfcaj.com/vi/), [DynamoDB Lab](https://000060.awsfcaj.com/vi/), [Service Screener Lab](https://000101.awsfcaj.com/), [Lambda@Edge Lab](https://000130.awsfcaj.com/) |

### Kết quả đạt được

- Hoàn thành các bài thực hành trọng tâm gồm CloudFront + OAC, DynamoDB (Console, CLI, `boto3`), Service Screener v2 và phần Multi-Origin của Lab 19 với toàn bộ tài nguyên đã được dọn dẹp sau khi kiểm thử.
- Chuẩn bị được nền tảng kỹ thuật về Serverless và CloudFront để thiết kế kiến trúc cho dự án nhóm trong tuần tiếp theo.
- Thành thạo thêm quy trình chẩn đoán sự cố kết nối VPC từ lớp Security Group xuống Route Table và Internet Gateway.
- Hệ thống hóa đầy đủ bộ công cụ viết Workshop bằng Hugo (VS Code, Snagit, draw.io, shortcodes và quy tắc chụp ảnh).

### Nội dung cần củng cố

- Thảo luận với thành viên nhóm để chốt đề tài Workshop phù hợp tiêu chí tối thiểu 3 dịch vụ AWS và có sản phẩm demo chạy thực tế.
- Thực hành vẽ sơ đồ kiến trúc bằng draw.io theo đúng bộ AWS Architecture Icons mới nhất.
- Ôn lại và xử lý các cảnh báo Security từ báo cáo AWS Service Screener v2 như bật S3 Account Public Access Block và MFA cho IAM user.
