---
title: "Blog 3 - Tối ưu Chi phí Serverless & Gỡ lỗi"
date: 2026-12-09
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Vì sao CloudWatch và CloudFront chiếm 85% dự toán của một ứng dụng AI chạy trên Lambda?

> **Trần Văn Tưởng** · [Bài gốc trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375318319899793/)
>
> **Dự toán công khai:** [AWS Pricing Calculator ($3.20/tháng)](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) · **Mã nguồn:** [toane54111/Wirefire_Detect](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

![Luồng xử lý ảnh Sentinel-2, cảnh báo hàng đợi lỗi và dự toán AWS theo tháng](/images/3-BlogsPosted/blog3_cost_optimization_architecture.png)

*Hình 1. Trong dự toán 3,20 USD/tháng, phần màu hồng là CloudWatch (1,47 USD) và phần màu tím là CloudFront (1,26 USD).*

---

### 1. Giả định và dự toán chi phí

Nhóm dự toán 100 ảnh Sentinel-2 mỗi tháng tại Singapore, trung bình 15 giây xử lý mỗi ảnh trên Lambda 3.008 MB và 10 GB truyền ra qua CloudFront. Phương án GPU giả định máy chủ hoạt động liên tục cả tháng. Hai phương án có thời gian sử dụng và cách tính phí khác nhau.

| Kịch bản triển khai (`ap-southeast-1`) | Thành phần tính toán & mạng | Chi phí ước tính / tháng | Ghi chú thực tế |
| :--- | :--- | :--- | :--- |
| **EC2 GPU chạy liên tục** | `g4dn.xlarge` + NAT Gateway + RDS | Khoảng 440–485 USD | Chi phí tham khảo cho cấu hình giả định |
| **Serverless Scale-to-Zero (List Price)** | [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) (100 cảnh/tháng + 1 GB dự phòng S3/ECR/DDB) | **$3.20 / tháng** (`$38.40 / năm`) | Không EC2, không NAT Gateway (`$0`), không RDS idle |

Với 100 ảnh mỗi tháng, CloudWatch (1,47 USD) và CloudFront (1,26 USD) chiếm **2,73 / 3,20 USD, tương đương 85,3%**. Phần còn lại là 0,47 USD. [Bản dự toán ngày 01/12/2026](/attachments/budget_estimation.pdf) dùng giả định 10 GB truyền ra và 50.000 yêu cầu HTTPS cho giao diện. Trình duyệt tải ảnh đầu vào trực tiếp lên S3 nên cần đối chiếu lưu lượng giao diện với số liệu thực tế trước khi điều chỉnh dự toán.

Tại thời điểm chụp AWS Budgets, chi phí đã ghi nhận là 0,00 USD và dự báo cả tháng là 0,15 USD. Con số dự báo dựa trên mức dùng của tài khoản trong kỳ. Mức 3,20 USD ở trên là dự toán cho khối lượng công việc nhóm nhập vào Calculator.

![AWS Budgets hiển thị chi phí thực tế, dự báo tháng 12 và ngưỡng gửi email](/images/5-Workshop/5.6-Monitoring-Testing/02_budget_monthly.png)

*Hình 2. Nhóm đặt ngân sách 5 USD/tháng và nhận email khi chi phí thực tế vượt 4 USD (80%).*

Dữ liệu chi phí có độ trễ. Các tài nguyên vẫn tiếp tục chạy sau khi AWS Budgets gửi cảnh báo.

---

### 2. Kiểm soát chi phí và theo dõi lỗi

#### Giới hạn lưu lượng và số lượt xử lý đồng thời
* **Chặn tràn request ngay tại cửa ngõ:** Bật **API Gateway Stage Throttling** (`10 req/s`, `burst=20`) và đẩy mọi tác vụ nặng sang hàng đợi bất đồng bộ.
* Đặt `MaximumConcurrency=2` cho nguồn SQS để giới hạn số lần gọi worker đồng thời. Tăng bước trượt và tối ưu ONNX Runtime giúp rút ngắn thời gian xử lý. Khi tính chi phí Lambda, nhóm kiểm tra bộ nhớ cấu hình và `Billed Duration`. Thông số `maxReceiveCount` của SQS quy định số lần nhận một tin nhắn trước khi chuyển vào DLQ.

#### Cảnh báo khi có tin nhắn trong hàng đợi lỗi

Trong lần thử với ảnh 3 kênh thay vì 12 kênh, worker phát hiện lỗi sau khoảng 0,2 giây. Nhóm chỉ ghi nhận `InvalidImageCount` ở lần nhận đầu tiên (`receive_count == 1`). Khi số lần nhận vượt `maxReceiveCount`, SQS chuyển tin nhắn sang `wildfire-inference-dlq`.

Ở hàng dưới cùng của Hình 1, CloudWatch theo dõi số tin nhắn đang chờ trong DLQ. Nhóm dùng cùng chủ đề SNS `wildfire-ops-alarm-topic` để nhận email từ hai cảnh báo `WildfireInferenceDLQNotEmpty` và `WildfireWorkerErrors`.

![Lịch sử cảnh báo WildfireInferenceDLQNotEmpty trong CloudWatch](/images/5-Workshop/5.6-Monitoring-Testing/14_dlq_alarm_history.png)

*Hình 3. Lúc 07:51:18 UTC ngày 14/12/2026, cảnh báo DLQ chuyển từ **OK** sang **In alarm** và CloudWatch gửi thông báo đến SNS thành công.*

#### Thời hạn lưu trữ dữ liệu
Nhóm đặt thời hạn lưu trữ riêng cho từng dịch vụ.

* **Amazon S3 Lifecycle (`iam/s3-lifecycle-uploads.json`):** Đặt thời hạn cho ảnh GeoTIFF gốc trong `uploads/` là **1 ngày** và ảnh kết quả `results/` là **7 ngày**.
* **Amazon DynamoDB (On-Demand):** Bật **TTL 7 ngày** tự động dọn bản ghi job cũ miễn phí.
* **Amazon ECR Lifecycle:** Chỉ giữ tối đa **2 image mới nhất** (`583 MiB`/image), tự động xóa bản push nháp cũ.
* **Amazon CloudWatch Logs:** Đặt retention cố định **14 ngày** thay vì giữ vô thời hạn (`Never Expire`).

```json
{
  "Rules": [
    {
      "ID": "ExpireRawUploadsAfter1Day",
      "Status": "Enabled",
      "Filter": { "Prefix": "uploads/" },
      "Expiration": { "Days": 1 }
    },
    {
      "ID": "ExpireProcessedResultsAfter7Days",
      "Status": "Enabled",
      "Filter": { "Prefix": "results/" },
      "Expiration": { "Days": 7 }
    }
  ]
}
```

![Hai quy tắc S3 Lifecycle đang bật trên bucket dữ liệu](/images/5-Workshop/5.3-Storage-Queue-Database/03_s3_lifecycle.png)

*Hình 4. Quy tắc cho `uploads/` đặt thời hạn 1 ngày, còn `results/` là 7 ngày. Khi nhóm kiểm tra DLQ, ảnh gốc có thể đã hết hạn.*

---

### 3. Năm bài học gỡ lỗi thực chiến đáng giá nhất tại `ap-southeast-1`

1. **Image `python:3.11` (AL2) ép biên dịch NumPy 2.x từ mã nguồn:** Base image AL2 (`glibc 2.26`) không khớp wheel dựng sẵn nên `pip` cố biên dịch từ nguồn và văng lỗi thiếu trình biên dịch `cc`. **Giải pháp:** Chuyển sang `public.ecr.aws/lambda/python:3.12` (AL2023) kèm `--only-binary=:all:`.
2. **Lỗi `Runtime.ImportModuleError: libexpat.so.1` với `rasterio`/GDAL:** Image AL2023 tối giản lược bỏ sẵn thư viện `expat` và `libgomp`. **Giải pháp:** Cài thêm `dnf install -y libgomp expat` và chạy kiểm tra `RUN python3 -c "import rasterio, onnxruntime, worker_handler"` ngay trong `Dockerfile`.
3. **Lỗi Lambda 10s INIT timeout & `Runtime.OutOfMemory` tại trần mềm `3,008 MB`:** Nạp sẵn 2 mô hình ONNX ở tầng global kèm CPU arena mặc định khiến RAM vượt quá `3,008 MB`. **Giải pháp:** Lazy-load ONNX Session bên trong `handler()`, tắt `enable_cpu_mem_arena = False` và đặt `batch_size = 4` → pha INIT còn **`1.77s`** và đỉnh RAM hạ an toàn còn **`1,495–1,676 MB`**.
4. **Lỗi `HTTP 307 Temporary Redirect` khi Presigned PUT vào S3 bucket mới:** Khởi tạo `boto3.client("s3")` mặc định tạo URL global gây gãy CORS/TLS với ảnh 24–60 MB trong 24 giờ đầu. **Giải pháp:** Gắn cứng `endpoint_url="https://s3.ap-southeast-1.amazonaws.com"` và `Config(signature_version="s3v4")`.
5. **Xác minh tài khoản CloudFront.** Nhóm gặp yêu cầu xác minh tài khoản khi tạo distribution. Trong lúc chờ, nhóm dùng Amplify để thử giao diện và sau đó triển khai CloudFront với OAC trên tài khoản đã xác minh.
