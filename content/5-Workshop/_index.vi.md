---
title: "Workshop"
date: 2026-12-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Khoanh vùng cháy trên ảnh Sentinel-2 bằng AI serverless trên AWS

Trong bài thực hành này, bạn sẽ triển khai một ứng dụng web tại **Singapore (`ap-southeast-1`)**. Đội giám sát rừng có thể chọn ảnh mẫu hoặc tải lên tệp GeoTIFF Sentinel-2 L2A 12 kênh, so sánh ba phương pháp phân vùng trên bản đồ và xem diện tích ước tính theo hecta.

Ứng dụng xử lý ảnh người dùng cung cấp. Hệ thống chưa tự động theo dõi ảnh vệ tinh liên tục. Cảnh báo sau khi xử lý giúp chọn ảnh cần kiểm tra thêm. Riêng diện tích dự đoán chưa đủ để kết luận có đám cháy đang diễn ra.

1. **Phân phối giao diện.** CloudFront dùng Origin Access Control (OAC) để đọc giao diện từ bucket S3 riêng tư qua HTTPS.
2. **Tải ảnh lên.** API Gateway gọi Lambda API để cấp URL có chữ ký và thời hạn ngắn. Trình duyệt tải GeoTIFF trực tiếp lên bucket dữ liệu.
3. **Xử lý ảnh.** SQS lưu yêu cầu chờ Lambda worker xử lý. Worker dùng container image trên ECR, chạy U-Net và UPerNet bằng ONNX Runtime rồi so sánh với phương pháp chỉ số phổ V3.
4. **Đọc kết quả.** Worker lưu ảnh lớp phủ trên S3 và thông tin tác vụ trong DynamoDB. Khi chạy cả ba mô hình, dự đoán của U-Net **từ 10 ha trở lên** kích hoạt thông báo SNS. CloudWatch ghi nhận hiệu năng và lỗi.

**Tiêu chí hoàn thành.** Ở mục 5.6, kiểm chứng ba trường hợp gồm ảnh kích hoạt cảnh báo, ảnh dưới ngưỡng và ảnh 3 kênh bị từ chối. Đối chiếu từng kết quả với dữ liệu trên AWS trước khi dọn tài nguyên ở mục 5.7.

Khi mở ứng dụng trực tuyến, hệ thống có thể tự chạy ảnh mẫu và gửi thông báo thử nếu chưa có kết quả lưu sẵn. Để xem giao diện mà không gọi AWS, dùng bản chạy cục bộ ở mục 5.2.

{{% notice info %}}
**Bản demo và tài liệu thực hành**
<br>• **Live Web App (CloudFront OAC):** [https://de8jw87y3dcyx.cloudfront.net](https://de8jw87y3dcyx.cloudfront.net)
<br>• **Ảnh mẫu Việt Nam** · [Tải ảnh vệ tinh Hoàng Liên, Sa Pa (.tif, 11,91 MiB)](https://raw.githubusercontent.com/toane54111/Wirefire_Detect/main/aws-serverless-deploy/sample_data/VN_HoangLien_SaPa_20240306_S2L2A.tif)
<br>• **HTTP API Endpoint (`ap-southeast-1`):** `https://hzvklrur5j.execute-api.ap-southeast-1.amazonaws.com`
<br>• **Mã nguồn GitHub:** [Wirefire_Detect / aws-serverless-deploy](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)
<br>• **AWS Pricing Calculator (Công khai):** [FCAJ Wildfire Serverless Platform Estimate](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) · [budget_estimation.pdf](/attachments/budget_estimation.pdf)
{{% /notice %}}

#### Thử nhanh với ảnh Hoàng Liên

1. Tải ảnh Hoàng Liên ở trên về máy, sau đó mở **Live Web App**.
2. Trong **Phân tích ảnh**, tìm **Nguồn ảnh** và chọn **Upload ảnh .tif của bạn**. Ảnh Hoàng Liên nằm ngoài danh sách bốn ảnh mẫu.
3. Bấm **Chọn file .tif**, chọn tệp vừa tải rồi bấm **Upload lên S3 & Phân tích** một lần.
4. Chờ bản đồ hiển thị vùng nghi cháy và xem diện tích ước tính. Trong lần thử của nhóm, U-Net cho kết quả **252,60 ha**. Xem thêm kết quả của cả ba phương pháp ở [mục 5.6, bước 3](5.6-monitoring-testing/#bước-3-phân-tích-ảnh-hoàng-liên-tại-việt-nam).

#### Nội dung chi tiết (7 phần)

1. [Tổng quan kiến trúc & Luồng dữ liệu](5.1-workshop-overview/)
2. [Chuẩn bị môi trường & Kiểm thử cục bộ](5.2-prerequisites/)
3. [Tạo tầng Lưu trữ, Hàng đợi, Cơ sở dữ liệu, SNS & IAM](5.3-storage-queue-database/)
4. [Đóng gói Lambda Container ONNX & Đẩy lên Amazon ECR](5.4-container-lambda-ai/)
5. [Triển khai API Gateway, CloudFront OAC & Giao diện Web GIS](5.5-api-cloudfront-frontend/)
6. [Giám sát CloudWatch, Kiểm thử E2E & Demo Cháy rừng Việt Nam](5.6-monitoring-testing/)
7. [Dọn dẹp toàn bộ tài nguyên (Clean-up)](5.7-cleanup/)
