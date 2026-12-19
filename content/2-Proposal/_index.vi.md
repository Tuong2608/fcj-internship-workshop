---
title: "Bản đề xuất"
date: 2026-12-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Nền tảng AI Địa không gian Serverless Phát hiện & Cảnh báo Sớm Cháy rừng từ Ảnh Vệ tinh Sentinel-2
*Kiến trúc AWS Event-Driven Scale-to-Zero kết hợp ONNX Runtime (U-Net & UPerNet) và Baseline V3*

---

### 1. Tóm tắt điều hành (Executive Summary)

Cháy rừng gây thiệt hại nặng nề về hệ sinh thái, cơ sở hạ tầng và tính mạng con người, nhưng việc khoanh vùng diện tích cháy từ ảnh vệ tinh đa phổ (12 kênh Sentinel-2 L2A) bằng các phương pháp chỉ số quang phổ truyền thống (như NBR/NDWI) thường gặp tỷ lệ báo động giả cao ở vùng đất trống, đô thị và mặt nước. Trong khi đó, việc triển khai mô hình Học sâu (Deep Learning) trên máy chủ GPU chạy 24/7 lại phát sinh chi phí hạ tầng lớn (**~$384 – $440/tháng**), không phù hợp với đặc thù dữ liệu vệ tinh chụp theo chu kỳ sự kiện (5 ngày/lần).

Tại `ap-southeast-1`, nhóm triển khai hệ thống khoanh vùng **vết cháy nghi ngờ** trên ảnh Sentinel-2 L2A 12 kênh. Worker Lambda chạy Baseline V3, U-Net và UPerNet ResNet50. Hai mô hình học sâu được xuất sang ONNX và đóng gói cùng ONNX Runtime trong một container lưu tại Amazon ECR.

Trình duyệt tải GeoTIFF trực tiếp lên S3 bằng URL ký sẵn. SQS chuyển tác vụ cho worker, DynamoDB lưu trạng thái và CloudWatch ghi nhận lỗi. Ở chế độ `all`, hệ thống dùng diện tích do U-Net ước tính để quyết định gửi email qua SNS khi đạt ngưỡng 10 ha. Người dùng xem kết quả trên giao diện do CloudFront phân phối từ S3 qua OAC. Cảnh báo giúp ưu tiên ảnh cần kiểm tra, chưa đủ để xác nhận có đám cháy đang diễn ra.

* **Live Demo (Amazon CloudFront + Private S3 OAC):** https://de8jw87y3dcyx.cloudfront.net
* **Mã nguồn triển khai AWS (GitHub):** https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy

#### Phân công theo từng phần của workshop

| Hạng mục | Trần Quang Toản | Trần Văn Tưởng |
| :--- | :--- | :--- |
| **Xử lý và hiển thị ảnh** | Chuẩn bị ảnh Sentinel-2, chuyển U-Net và UPerNet sang ONNX, tối ưu cách chia ảnh và chạy suy luận trên CPU. | Xây dựng giao diện bản đồ để so sánh ảnh gốc với mặt nạ của từng mô hình, xem diện tích và các cụm nghi cháy. |
| **Tải ảnh và nhận kết quả** | Viết API tạo tác vụ, ký URL tải ảnh lên S3 và trả về trạng thái, đường dẫn kết quả theo `job_id`. | Tích hợp API vào giao diện, hiển thị tiến độ tải ảnh và kết quả xử lý, cấu hình CORS cho trình duyệt. |
| **Triển khai trên AWS** | Đóng gói worker bằng Docker, đẩy image lên ECR, cấu hình Lambda và xử lý lỗi khởi tạo, bộ nhớ và chuyển hướng S3. | Cấu hình IAM, S3, CloudFront OAC, SQS, DLQ và DynamoDB. Thiết lập giám sát bằng CloudWatch và thông báo qua SNS. |
| **Kiểm thử và tài liệu** | Đo thời gian xử lý trên Lambda, đối chiếu kết quả theo mã tác vụ, vẽ sơ đồ draw.io và rà lại các lệnh trong bài thực hành. | Kiểm thử chéo trên giao diện và AWS Console, thu thập ảnh minh chứng, lập dự toán và hoàn thiện hướng dẫn triển khai. |

Cả hai cùng kiểm tra ba tình huống trong [mục 5.6](../5-workshop/5.6-monitoring-testing/). Với mỗi ảnh, nhóm đối chiếu kết quả trên giao diện với trạng thái tác vụ, thông báo SNS hoặc bản ghi lỗi trong DLQ.

Liên hệ nhóm qua `tranquangtoandalat@gmail.com` (Toản) và `23110170@student.hcmute.edu.vn` (Tưởng).

---

### 2. Tuyên bố vấn đề (Problem Statement)

#### Vấn đề hiện tại
1. **Hạn chế về độ chính xác của chỉ số quang phổ truyền thống:** Công thức ngưỡng NBR/NDWI truyền thống dễ nhầm lẫn đất trống, vùng đô thị hoặc bóng mây là vùng cháy (trên cảnh thực nghiệm không cháy `EMSR214_AOI06_04`, Baseline V3 báo động giả tới **309.93 ha**).
2. **Nút thắt khi đưa ứng dụng AI cục bộ lên Cloud:**
   * Ứng dụng Streamlit truyền thống cần máy chủ chạy WebSocket 24/7, gây lãng phí chi phí khi không có người dùng.
   * Ảnh vệ tinh Sentinel-2 L2A 12 kênh có dung lượng thực tế từ **7 MB đến hơn 60 MB**, vượt quá giới hạn payload cứng **10 MB của API Gateway** và **6 MB của AWS Lambda**.
   * Thư viện `PyTorch` + `rasterio`/GDAL + trọng số mô hình vượt xa giới hạn **250 MB** của gói Lambda ZIP tiêu chuẩn.
3. **Thiếu cơ chế tự động cảnh báo và cô lập dữ liệu lỗi:** Chưa có luồng bất đồng bộ chống nghẽn khi nhiều cảnh ảnh tải lên cùng lúc, chưa tự động cô lập ảnh sai chuẩn (ví dụ ảnh RGB 3 kênh thay vì 12 kênh Sentinel-2) và chưa có cảnh báo vận hành/kiểm lâm tự động.

#### Giải pháp đề xuất
Xây dựng kiến trúc **Serverless Event-Driven** trên AWS (`ap-southeast-1`) giải quyết triệt để từng nút thắt:
* **Tối ưu suy luận trên CPU.** Với cùng cách chia ảnh EMSR239, mặt nạ ONNX của từng mô hình trùng với mặt nạ PyTorch tương ứng. Nhóm giữ trọng số FP32, đổi bước trượt từ 128 thành 240 pixel, xử lý tối đa 4 mảnh một lượt, bật `ORT_ENABLE_ALL` và tắt CPU memory arena. Khi đã nạp sẵn mô hình, thời gian xử lý EMSR239 và EMSR214 giảm lần lượt khoảng 3,1 và 3,6 lần.
* **Vượt giới hạn upload 10 MB bằng S3 Presigned PUT:** API Gateway (HTTP API v2) + Lambda ZIP nhẹ (`wildfire-api-handler`) cấp URL có chữ ký SigV4 endpoint theo vùng (`s3.ap-southeast-1.amazonaws.com`) để trình duyệt tải thẳng file `.tif`/`.tiff` lên `s3://<data-bucket>/uploads/`.
* **Tách rời & chịu lỗi bằng SQS + DLQ:** Sự kiện `s3:ObjectCreated:*` trên prefix `uploads/` (và lệnh chạy mẫu từ API) đẩy thông điệp vào `wildfire-inference-queue` kích hoạt `wildfire-inference-worker` (`BatchSize=1`, `MaximumConcurrency=2`). Các file hỏng/sai 12 band bị chặn ở tầng kiểm tra 3 lớp và cô lập sang `wildfire-inference-dlq` (`maxReceiveCount=2`), kích hoạt **CloudWatch Alarm**.
* **Cảnh báo sớm thông minh & chống báo giả:** Worker sử dụng diện tích dự đoán của U-Net làm chuẩn kích hoạt **Amazon SNS** khi diện tích cháy ≥ 10 ha (kèm cờ `alert_sent` chống gửi trùng và liên kết Google Maps), triệt tiêu báo động giả trên vùng đô thị (`EMSR214`: U-Net chỉ `7.34 ha < 10 ha`, UPerNet `0.00 ha`).

#### Lợi ích và Hiệu quả đầu tư (ROI)
* **Chi phí theo tải.** Với 100 ảnh mỗi tháng, AWS Pricing Calculator ước tính 3,20 USD/tháng. Để so sánh, phương án tham khảo dùng EC2 GPU và cơ sở dữ liệu chạy liên tục có chi phí giả định khoảng 440 USD/tháng. Mức chênh lệch phụ thuộc vào cấu hình và lượng ảnh thực tế.
* **Tự động dọn rác & kiểm soát ngân sách:** S3 Lifecycle xóa tự động ảnh thô `uploads/` sau **1 ngày** và kết quả `results/` sau **7 ngày**, đồng bộ với **DynamoDB TTL**, ECR Lifecycle giữ tối đa **2 image**, CloudWatch Log Retention **14 ngày** và cảnh báo **AWS Budgets (`FCAJ-Wildfire-Monthly-5USD`)**.

---

### 3. Kiến trúc giải pháp (Solution Architecture)

![AWS Serverless Wildfire Architecture](/images/2-Proposal/wildfire_architecture.png)

#### Danh mục dịch vụ AWS sử dụng
* **Amazon CloudFront + Origin Access Control (OAC)** *(Global)*: Phân phối giao diện Web SPA (Tabler + Leaflet + Plotly) qua HTTPS, cache tại Edge và chặn hoàn toàn truy cập trực tiếp vào S3 frontend (kiểm chứng trực tiếp S3 trả `HTTP 403`).
* **AWS IAM** *(Global)*: Tách biệt 2 Execution Role theo nguyên tắc đặc quyền tối thiểu (`WildfireApiLambdaRole` và `WildfireWorkerLambdaRole`), không lưu khóa truy cập cứng trong mã nguồn.
* **Amazon S3 (2 Private Buckets — `ap-southeast-1`):**
  * `frontend-bucket`: Lưu tài nguyên Web tĩnh, chỉ cho phép đọc từ CloudFront OAC.
  * `data-bucket`: Lưu `samples/` (dữ liệu mẫu), `uploads/` (xóa sau 1 ngày), `results/` (PNG lớp phủ & `report.json`, xóa sau 7 ngày).
* **Amazon API Gateway (HTTP API v2):** Cung cấp REST API chi phí thấp với Stage Throttling (`10 req/s`, Burst `20`) và CORS khóa chặt theo origin CloudFront.
* **AWS Lambda (`wildfire-api-handler` — Python 3.12 ZIP, 256 MB, 15s):** Xử lý `/health`, `/samples`, `/upload-url`, `/analyze-sample`, `/jobs`, `/jobs/{job_id}` và sinh S3 Presigned PUT/GET URL (SigV4 regional).
* **Amazon SQS (`wildfire-inference-queue` & `wildfire-inference-dlq`):** Hàng đợi bất đồng bộ tách rời tầng nhận file và tầng AI, cô lập file lỗi sau 2 lần thử (`maxReceiveCount=2`).
* **Amazon ECR + AWS Lambda Container (`wildfire-inference-worker` — Python 3.12 AL2023, `x86_64`, 3008 MB, 300s):** Chạy suy luận đa mô hình (U-Net ONNX, UPerNet ONNX, Baseline V3) không cần PyTorch, giới hạn song song qua SQS Event Source Mapping `MaximumConcurrency=2`.
* **Amazon DynamoDB (`WildfireJobs` — On-Demand + TTL):** Lưu trạng thái job (`PENDING_UPLOAD` → `QUEUED` → `PROCESSING` → `COMPLETED`/`FAILED`), diện tích cháy và top 50 cụm cháy lớn nhất.
* **Amazon SNS (2 Topics tách biệt):** `wildfire-alert-topic` gửi email cảnh báo cháy rừng song ngữ (≥ 10 ha) và `wildfire-ops-alarm-topic` nhận cảnh báo sự cố từ CloudWatch.
* **Amazon CloudWatch:** Thu thập Log (lưu 14 ngày), 4 Custom Metrics trong namespace `WildfirePlatform` (`InferenceLatencyMs`, `BurnedAreaHectares`, `ProcessedJobsCount`, `InvalidImageCount`) và 2 Alarms (`WildfireInferenceDLQNotEmpty`, `WildfireWorkerErrors`).

---

### 4. Triển khai kỹ thuật & Kết quả thực nghiệm thực tế

#### Đánh giá mô hình trên tập kiểm thử Wildfires-CEMS

Nhóm gộp pixel của **99 ảnh** để tính Precision, Recall, F1 và IoU. Riêng sai số tuyệt đối trung bình về diện tích (MAE) được tính trên **88 ảnh có vùng cháy trong nhãn gốc**. Đây là kết quả đánh giá ngoại tuyến với cửa sổ 256 × 256, bước trượt 128 pixel và ngưỡng 0,5.

| Phương pháp | Số tham số | Precision | Recall | F1-Score | IoU | Area MAE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline V3 (NBR + NDWI)** | 0 (Rule-based) | 82.54% | 75.66% | 78.95% | 65.22% | 434.13 ha |
| **UPerNet ResNet50** | 37.31M | **90.49%** | 91.64% | **91.06%** | **83.59%** | **166.49 ha** |
| **U-Net** | 31.04M | 81.16% | **95.25%** | 87.64% | 78.00% | 321.37 ha |

**Vì sao chọn U-Net để cảnh báo?** UPerNet có F1 cao nhất khi gộp tất cả pixel. Khi mỗi ảnh có vùng cháy được tính trọng số như nhau, IoU trung bình của U-Net là **0,6800**, so với **0,6366** của UPerNet. Kiểm định Wilcoxon ghép cặp trên IoU của 88 ảnh cho `p = 0,0121`. U-Net cũng có recall cao hơn. Nhóm dùng U-Net cho cảnh báo trong chế độ `all` và giữ UPerNet để đối chiếu diện tích.

[Kết quả tổng hợp](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_danh_gia_tong_hop/ket_qua_so.txt) · [IoU theo ảnh](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_danh_gia_tong_hop/per_image.csv) · [Diện tích từng ảnh](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_dien_tich/thong_ke_dien_tich.csv)

#### Đo thời gian trên Lambda tại Singapore (3.008 MB)

Bảng dưới dùng thời gian xử lý ảnh của worker. Cấu hình sau tối ưu dùng `stride=240` và `batch_size=4`. Với EMSR214, worker mất 31,61 giây, còn `Duration` của Lambda là 32,39 giây. Bảng này đo tốc độ, chưa đánh giá lại độ chính xác trên toàn bộ 99 ảnh ở cấu hình mới.

| Kịch bản / Ảnh vệ tinh | Kích thước | Trước tối ưu (`stride=128`) | Sau tối ưu (`stride=240`) | Tăng tốc | RAM đỉnh Lambda | Kết quả phân vùng (U-Net / UPerNet) | Cảnh báo SNS |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| `EMSR239_AOI01_01` (Cold / Warm — Cháy lớn) | `7.2 MB` (`656×647`) | `56.1s` / `35.0s` | **`11.9s` / `11.3s`** | **3.11× – 4.70×** | `1,495 MB` / `3,008 MB` | `1,187.90 ha` / `1,148.51 ha` (V3 `1,113.15 ha`) | **Có (`True`)** |
| `EMSR214_AOI06_04` (Direct S3 PUT — Không cháy) | `24.08 MiB` (`1184×1137`) | `113.5s` | **`31.6s`** | **3.59×** | `1,627 MB` / `3,008 MB` | `7.34 ha` / `0.00 ha` (V3 báo giả `309.93 ha`) | **Không (`False`)** |
| Ảnh thực nghiệm lớn (`1527×1127`) | `58.36 MiB` | `138.7s` | **`44.6s`** | **3.11×** | `1,676 MB` / `3,008 MB` | `13,642.37 ha` (sai lệch `+0.04%` so với `stride=128`) | **Có (`True`)** |
| **Hoàng Liên Sơn, Sa Pa, Lào Cai (`03/2024`)** *(Ảnh Việt Nam thực tế từ AWS Open Data)* | `11.91 MB` (`646×645`) | — | **`~12s`** (`5.7s` cục bộ) | — | `~1,500 MB` | `252.60 ha` / `214.96 ha` (V3 `105.30 ha`) | **Có (`True`)** |
| `invalid_3band_corrupted.tif` (Ảnh lỗi 3 kênh) | `0.21 MB` | — | **`0.20s`** | — | — | Bị chặn với `ValidationError`, ghi `InvalidImageCount` | **Cô lập DLQ** |

---

### 5. Lộ trình & Mốc triển khai (Timeline)

* **Tuần 1 – Tuần 7 (Nền tảng & Kiến trúc AWS):** Thực hành bài bản các dịch vụ cốt lõi (IAM & Permission Boundaries, VPC, EC2/AMI/SSM, S3, Lightsail, ALB/ASG/RDS, DynamoDB, ElastiCache Redis, CloudFront CDN, Managed Microsoft AD, Service Screener v2, SQS/SNS, CloudWatch) và đánh giá tính khả thi của đề tài cháy rừng Sentinel-2.
* **Tuần 8 (Đóng gói AI sang Serverless cục bộ):** Chốt kiến trúc Serverless Event-Driven, xuất trọng số U-Net & UPerNet sang ONNX Runtime không PyTorch, xây dựng lõi `inference_core.py`, API/Worker handlers và vượt qua `local_smoke_test.py`.
* **Tuần 9 (Triển khai thực tế AWS CloudFront OAC & Tối ưu tốc độ):** Thiết kế lại Web GIS Workbench (Tabler + Leaflet + Plotly), vẽ sơ đồ AWS4 trên `draw.io`, triển khai trọn vẹn hạ tầng lên `ap-southeast-1` kèm **CloudFront + OAC**, tối ưu suy luận ONNX nhanh gấp `3.1×–3.6×`, vượt qua 3 kịch bản E2E + ảnh cháy rừng Hoàng Liên Sơn (Sa Pa) và đồng bộ GitHub.
* **Tuần 10–12.** Hoàn thiện dự toán, báo cáo song ngữ, bảy phần thực hành và ba bài viết kỹ thuật. Kiểm tra bản dựng Hugo, đường dẫn công khai và hai tệp nộp nhóm `summary.md`, `wildfire-aws-architecture.xml`. Dọn tài nguyên thử nghiệm sau khi hoàn tất demo.

---

### 6. Ước tính ngân sách & Tối ưu chi phí (Cost Estimation & Optimization)

* **Link AWS Pricing Calculator chính thức (Public Share):** [FCAJ Wildfire Serverless Platform (ap-southeast-1)](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be)
* **Bản xuất PDF đính kèm:** [budget_estimation.pdf](/attachments/budget_estimation.pdf)

Kịch bản dự toán tại Singapore gồm **100 ảnh/tháng**, mỗi ảnh cần trung bình 15 giây xử lý với Lambda 3.008 MB. Các giả định khác gồm 2.000 lượt gọi API Lambda, 5.000 yêu cầu HTTP API và 10 GB truyền ra qua CloudFront. Phí thực trả tùy mức sử dụng và quyền lợi từng tài khoản.

| Dịch vụ AWS | Thông số ước tính / tháng trên AWS Pricing Calculator | Dự toán (USD/tháng) |
| :--- | :--- | :---: |
| **AWS Lambda (Worker + API)** | Worker: 100 req (3,008 MB, 15s) + API: 2,000 req (256 MB, 150ms) | $0.00 |
| **Amazon ECR** | 1 GB image lưu trữ / tháng (thực tế 0.57 GiB, Lifecycle giữ tối đa 2 image) | $0.10 |
| **Amazon S3 (2 Buckets)** | 1 GB S3 Standard + 500 PUT + 5,000 GET (Lifecycle `uploads/` 1d, `results/` 7d) | $0.03 |
| **Amazon CloudFront (OAC)** | 10 GB data transfer out (Asia Pacific) + 50,000 HTTPS requests | $1.26 |
| **Amazon API Gateway (HTTP API)** | 5,000 requests/tháng | $0.01 |
| **Amazon DynamoDB (On-Demand)** | 1 GB storage + 1,000 Writes + 5,000 Reads/tháng + TTL | $0.28 |
| **Amazon SQS (Main + DLQ)** | 0.13 triệu requests/tháng (`130,000` gồm long-polling) | $0.05 |
| **Amazon SNS (Email)** | 100 thông báo Email/Email-JSON/tháng | $0.00 |
| **Amazon CloudWatch** | 4 Custom Metrics, 2 Alarms, 0.1 GB Logs (retention 14 ngày) | $1.47 |
| **Tổng mỗi tháng** | 100 ảnh | **$3.20** |
| **Tổng 12 tháng** | Giữ nguyên mức sử dụng | **$38.40** |

#### Các biện pháp Tối ưu Chi phí (Cost Optimization) đã áp dụng
1. **Scale-to-Zero Compute & Tối ưu CPU `stride=240`:** Loại bỏ máy chủ GPU/CPU chạy 24/7 và NAT Gateway (~$32/tháng), đồng thời giảm `3.1×–3.6×` thời gian chạy Lambda giúp tiết kiệm trực tiếp GB-seconds tiêu thụ trên mỗi ảnh.
2. **Quản trị vòng đời dữ liệu tự động:** S3 Lifecycle xóa ảnh `.tif` thô sau 1 ngày & ảnh kết quả sau 7 ngày, đồng bộ với DynamoDB TTL; ECR Lifecycle chỉ giữ 2 image; CloudWatch Logs retention 14 ngày.
3. **Kiểm soát rủi ro vượt ngân sách:** Đặt `MaximumConcurrency = 2` trên SQS Event Source Mapping, Stage Throttling `10 req/s` trên HTTP API và thiết lập **AWS Budgets (`FCAJ-Wildfire-Monthly-5USD`)** gửi cảnh báo email tự động khi chi phí chạm 80% ngưỡng $5.

---

### 7. Đánh giá rủi ro & Phương án giảm thiểu (Risk Assessment)

| Rủi ro | Mức ảnh hưởng | Xác suất | Chiến lược giảm thiểu đã triển khai |
| :--- | :---: | :---: | :--- |
| **Tràn bộ nhớ Lambda (`OOM`) hoặc quá 10s INIT timeout** | Cao | Trung bình | Tối ưu `SLIDING_STRIDE=240`, `batch_size=4`, tắt CPU memory arena của ONNX Runtime (`enable_cpu_mem_arena=False`), lazy-load phiên ONNX (giảm Init xuống `1.8s` và đỉnh RAM thực tế **`1,495 – 1,676 MB / 3,008 MB`**). |
| **Lỗi `307 Temporary Redirect` trên bucket S3 mới tạo khi Presigned PUT** | Trung bình | Cao | Khởi tạo boto3 S3 client với `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` và `Config(signature_version="s3v4")` để upload trực tiếp 24–60 MB qua TLS ổn định. |
| **Ảnh tải lên vượt quá 10 MB hoặc sai định dạng 12 kênh** | Cao | Cao | Dùng S3 Presigned PUT URL vượt giới hạn 10 MB của API Gateway; kiểm tra 3 lớp chặn ảnh hỏng và đẩy vào **SQS DLQ + CloudWatch Alarm**. |
| **Spam request làm phát sinh chi phí Lambda bất thường** | Trung bình | Thấp | Bật HTTP API Stage Throttling (`10 req/s`), khóa `MaximumConcurrency = 2` trên SQS trigger và bật **AWS Budgets ($5/tháng)**. |
| **Lộ dữ liệu hoặc truy cập trái phép S3 Bucket / giới hạn CloudFront theo tài khoản** | Cao | Thấp | Khóa `Block all public access = ON` trên cả 2 bucket, dùng CloudFront OAC cho Frontend (`HTTP 403` trực tiếp), Presigned GET hết hạn 1 giờ cho kết quả, IAM Least-Privilege tách 2 role, duy trì quy trình triển khai tái lập trên tài khoản đã xác minh CloudFront. |

---

### 8. Kết quả kỳ vọng & Đạt được (Outcomes)

* **Kết quả thử nghiệm.** Ở ngưỡng 10 ha, worker gửi thông báo SNS cho EMSR239 và ảnh Hoàng Liên. Với EMSR214, ước tính 7,34 ha của U-Net nằm dưới ngưỡng nên worker không gửi thông báo. Ảnh thiếu kênh bị từ chối và có thể truy vết qua log và DLQ.
* **Về giá trị học thuật & thực tiễn:** Xây dựng tài liệu hướng dẫn thực hành (Hands-on Workshop) song ngữ hoàn chỉnh có thể tái sử dụng cho các bài toán Viễn thám/AI trên AWS với chi phí chờ gần như bằng $0.
