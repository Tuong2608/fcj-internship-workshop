---
title: "Tổng quan kiến trúc"
date: 2026-12-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Bài toán và lựa chọn thiết kế

- **Dung lượng đầu vào.** Một số tệp GeoTIFF mẫu lớn hơn 20 MB. Tải trực tiếp lên S3 giúp tránh gửi dữ liệu ảnh qua HTTP API và Lambda API.
- **Kích thước môi trường chạy.** Riêng hai mô hình ONNX đã chiếm khoảng 261 MiB. Container image của Lambda cho phép đóng gói thêm GDAL, Rasterio và ONNX Runtime.
- **Nhu cầu không liên tục.** Hàng đợi tách tốc độ tải ảnh khỏi tốc độ suy luận. Tài nguyên tính toán chạy theo yêu cầu, trong khi lưu trữ và giám sát vẫn có thể phát sinh phí giữa các lần chạy.
- **Báo động giả.** Với ảnh không cháy `EMSR214`, V3 báo 309,93 ha còn U-Net báo 7,34 ha. Ví dụ này cho thấy lý do cần so sánh mô hình và kiểm thử cả hai phía của ngưỡng cảnh báo.

### 2. Sơ đồ kiến trúc giải pháp trên AWS

![AWS Serverless Wildfire Architecture](/images/5-Workshop/5.1-Workshop-overview/wildfire_architecture.png)

#### Các dịch vụ AWS và vai trò trong hệ thống

| Dịch vụ AWS | Tài nguyên / Cấu hình chính | Vai trò trong kiến trúc |
| :--- | :--- | :--- |
| **Amazon CloudFront + OAC** | HTTPS | Phân phối website và ký yêu cầu tới nguồn S3. Truy cập ẩn danh trực tiếp vào S3 frontend phải trả HTTP 403. |
| **Amazon S3 (2 Private Buckets)** | `frontend-bucket` & `data-bucket` (`ap-southeast-1`) | Lưu giao diện tĩnh; lưu ảnh mẫu (`samples/`), ảnh upload tạm (`uploads/`, xóa sau 1 ngày) và kết quả PNG/`report.json` (`results/`, xóa sau 7 ngày). |
| **Amazon API Gateway** | `wildfire-http-api` (10 yêu cầu/giây, burst 20) | Chuyển yêu cầu HTTP đến Lambda. CORS cho phép trình duyệt gọi từ origin CloudFront. |
| **AWS Lambda (API Layer)** | `wildfire-api-handler` (Python 3.12 ZIP, 256 MB, 15s) | Xử lý `/health`, `/samples`, `/upload-url`, `/analyze-sample`, `/jobs`, `/jobs/{job_id}`; ký **S3 Presigned PUT/GET URL** bằng SigV4 theo vùng. |
| **Amazon SQS + DLQ** | `wildfire-inference-queue` và `wildfire-inference-dlq` | Lưu tác vụ chờ xử lý và cô lập thông điệp thất bại sau hai lần nhận. |
| **Amazon ECR + Lambda Container** | `wildfire-inference-worker` (Python 3.12 AL2023, 3008 MB, 300s) | Đóng gói `onnxruntime` + `rasterio` + 2 mô hình ONNX (~583 MiB nén), không PyTorch; giới hạn đồng thời `MaximumConcurrency=2`. |
| **Amazon DynamoDB** | Bảng `WildfireJobs` (On-Demand + TTL) | Lưu trạng thái job, diện tích cháy của 3 mô hình, tọa độ Google Maps và danh sách tối đa 50 cụm cháy lớn nhất. |
| **Amazon SNS** | `wildfire-alert-topic` và `wildfire-ops-alarm-topic` | Tách thông báo diện tích vượt ngưỡng khỏi cảnh báo vận hành CloudWatch. |
| **Amazon CloudWatch + AWS Budgets** | 4 Custom Metrics (`WildfirePlatform`), 2 Alarms, Budget `$5` | Giám sát độ trễ AI, diện tích cháy, số lượng ảnh lỗi, giữ Log 14 ngày và cảnh báo ngân sách ở ngưỡng 80% ($4). |
| **AWS IAM** | `WildfireApiLambdaRole` & `WildfireWorkerLambdaRole` | Tách biệt 2 Execution Role theo nguyên tắc **quyền tối thiểu (Least Privilege)** giới hạn theo từng prefix S3 và ARN cụ thể. |

---

### 3. Theo dõi một tác vụ từ đầu đến cuối

1. **Ảnh mẫu.** Trình duyệt kiểm tra `GET /jobs` để tìm kết quả đã hoàn tất. Nếu chưa có hoặc người dùng yêu cầu chạy lại, `POST /analyze-sample` tạo bản ghi `QUEUED` trong DynamoDB và gửi vào SQS một thông điệp trỏ tới `samples/<filename>`.
2. **Ảnh tải lên.** `POST /upload-url` nhận `filename` và `model_mode`. API tạo bản ghi `PENDING_UPLOAD` và cấp URL ký sẵn để PUT vào `uploads/<job_id>/<filename>` trong 300 giây. Yêu cầu PUT phải có `Content-Type: image/tiff`. Sự kiện tạo đối tượng S3 gửi tác vụ vào SQS.
3. **Xử lý và phục hồi.** Worker đặt trạng thái `PROCESSING` rồi kiểm tra phần mở rộng, 12 kênh, kích thước tối đa 2.000 pixel mỗi chiều và dải phản xạ. Khi xử lý thành công, worker ghi các tệp PNG và `report.json` vào `results/<job_id>/`, gửi SNS nếu dự đoán chính đạt 10 ha, rồi lưu `COMPLETED`. Chế độ `all` lấy U-Net làm mô hình chính. Nếu chạy riêng một mô hình, hệ thống dùng chính mô hình đó. Giao diện gọi định kỳ `GET /jobs/{job_id}` để lấy trạng thái và liên kết kết quả có chữ ký.

Ảnh 3 kênh dẫn đến trạng thái `FAILED` và lỗi `ValidationError`. Worker ghi `InvalidImageCount` ở lần nhận thất bại đầu tiên rồi ném lại ngoại lệ để SQS thử lại. DynamoDB có thể báo lỗi trước khi thông điệp vào DLQ khá lâu.

### 4. Đối chiếu 5 Trụ cột AWS Well-Architected Framework

| Trụ cột | Cách kiến trúc đáp ứng |
| :--- | :--- |
| **Operational Excellence** | Giữ log 14 ngày, theo dõi bốn metric tùy chỉnh và chuyển hai cảnh báo tới topic vận hành. |
| **Security** | Chặn truy cập công khai S3, giới hạn policy frontend theo ARN của distribution và tách hai role Lambda. Liên kết kết quả có chữ ký hết hạn sau một giờ. |
| **Reliability** | Giới hạn trigger SQS ở hai worker đồng thời. Thử lại tác vụ lỗi và kiểm tra DLQ. Cờ `alert_sent` giúp giảm gửi trùng nhưng chưa đảm bảo mỗi thông báo chỉ gửi đúng một lần. |
| **Performance Efficiency** | Dùng ONNX Runtime với `INFERENCE_STRIDE=240` và mỗi batch gồm bốn vùng ảnh. Đối chiếu thời gian và bộ nhớ với số đo ở mục 5.6. |
| **Cost Optimization** | Tính toán theo yêu cầu, đặt hạn lưu ảnh, giới hạn số image ECR và giám sát ngân sách tháng. |

**Phạm vi demo.** HTTP API được mở công khai. CORS chỉ kiểm soát truy cập từ trình duyệt. Dùng ảnh mẫu công khai và hộp thư thử nghiệm. Trước khi xử lý ảnh riêng tư, cần xác thực người dùng và giới hạn quyền truy cập theo chủ sở hữu tác vụ.
