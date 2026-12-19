---
title: "Blog 2 - S3 Presigned PUT & CloudFront OAC"
date: 2026-12-08
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

## Dùng S3 Presigned URL để tải ảnh vệ tinh 58,36 MB khi API Gateway chỉ nhận 10 MB

> **Trần Văn Tưởng** · [Bài gốc trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375213479910277/)
>
> **Mã nguồn minh họa:** [toane54111/Wirefire_Detect (aws-serverless-deploy)](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

![Kiến trúc Regional S3 Presigned PUT và Amazon CloudFront OAC](/images/3-BlogsPosted/blog2_presigned_cloudfront_oac.png)

---

### 1. Bài toán thực tế khi đưa ứng dụng AI xử lý tệp lớn lên Cloud

Với tệp GeoTIFF hiển thị **58,36 MB** trên giao diện, trình duyệt chỉ gửi khoảng 100 byte JSON đến `POST /upload-url` để khai báo tên tệp và mô hình. Lambda tạo `job_id` và trả về URL ký sẵn. Trình duyệt dùng URL này để gửi toàn bộ ảnh thẳng đến S3.

Nhờ tách hai bước này, tệp ảnh không đi qua HTTP API có giới hạn 10 MB hay lượt gọi Lambda đồng bộ có giới hạn 6 MB. Khi thanh tiến độ đạt 100%, trình duyệt vẫn cần chờ S3 xác nhận PUT thành công. Tác vụ phân vùng ảnh hoàn tất sau đó.

Ở chiều ngược lại, nếu host giao diện **Web SPA** bằng **S3 Static Website Hosting** công khai toàn bộ bucket, người dùng bên ngoài có thể truy cập thẳng endpoint S3 (chỉ hỗ trợ HTTP, thiếu cache Edge Location và làm lộ bề mặt tấn công).

---

### 2. Luồng kiến trúc trên sơ đồ (Bước 1 → 7)

Hệ thống tách rạch ròi giữa **Control Plane** (chỉ gửi JSON ~100 byte qua API Gateway) và **Data Plane** (upload trực tiếp tệp lớn từ trình duyệt lên S3), đồng thời giữ **100% S3 bucket ở trạng thái Private**:

1. **Bước (1) — Truy cập SPA qua HTTPS:** Trình duyệt người dùng tải giao diện từ **Amazon CloudFront** (`https://de8jw87y3dcyx.cloudfront.net`).
2. **Bước (2) — Đọc Private S3 qua CloudFront OAC:** CloudFront tự động ký yêu cầu bằng **Origin Access Control (SigV4)** để đọc file tĩnh từ `frontend-bucket` (bật `Block all public access = ON`). Mọi truy cập trực tiếp vào URL S3 gốc đều bị chặn bằng **`HTTP 403 Forbidden`**.
3. **Bước (3) — Xin URL upload nhẹ (~100 byte):** Trình duyệt gửi JSON metadata (`filename`, `model_mode`) tới `POST /upload-url` với **CORS khóa cứng đúng origin CloudFront**.
4. **Bước (4) — Proxy Invoke siêu nhẹ:** HTTP API v2 gọi `wildfire-api-handler` (chỉ dùng Python chuẩn + `boto3`, không phụ thuộc gói bên thứ ba).
5. **Bước (5) — Theo dõi trạng thái & Ký Regional SigV4 URL:** Lambda kiểm tra đuôi `.tif`/`.tiff`, loại bỏ path traversal bằng `Path(filename).name`, lưu trạng thái `PENDING_UPLOAD` (TTL 7 ngày) vào **Amazon DynamoDB** (`WildfireJobs`) và trả về **Regional S3 Presigned PUT URL** hiệu lực **300 giây**.
6. **Bước (6) — Direct Presigned PUT (24–60 MB):** Trình duyệt dùng `XMLHttpRequest` tải trực tiếp file GeoTIFF lên `data-bucket` (`uploads/<job_id>/<filename>`) kèm thanh tiến trình thực tế — **bỏ qua hoàn toàn giới hạn 10 MB của API Gateway**.
7. **Bước (7) — Kích hoạt AI Worker bất đồng bộ:** Ngay khi ghi tệp xong, **S3 Event Notification** (`prefix=uploads/`, nhận cả `.tif` và `.tiff`) đẩy sự kiện vào **Amazon SQS** (`wildfire-inference-queue`). Khi suy luận xong, ảnh kết quả và báo cáo JSON cũng được cấp quyền đọc tạm qua **Presigned GET URL** (hiệu lực **1 giờ**).

---

### 3. Bốn cạm bẫy thực chiến & Cách xử lý triệt để

#### 3.1. Lỗi `HTTP 307 Temporary Redirect` trên S3 Bucket mới tạo tại `ap-southeast-1`
Trong 24 giờ đầu sau khi tạo S3 bucket mới ngoài `us-east-1`, khởi tạo `boto3.client("s3")` mặc định sẽ sinh URL dạng global (`<bucket>.s3.amazonaws.com`). Khi trình duyệt `PUT` tệp 24–60 MB vào URL này, S3 trả về **`307 Temporary Redirect`** — làm gãy CORS preflight hoặc đứt luồng TLS (`SSLEOFError`).

**Khắc phục triệt để trong `backend/api/api_handler.py`:** Ép tường minh Regional Endpoint và chuẩn chữ ký `s3v4`:

```python
from botocore.config import Config
import boto3, os

AWS_REGION = os.environ.get("AWS_REGION", "ap-southeast-1")
s3_client = boto3.client(
    "s3",
    region_name=AWS_REGION,
    endpoint_url=f"https://s3.{AWS_REGION}.amazonaws.com",
    config=Config(signature_version="s3v4"),
)

upload_url = s3_client.generate_presigned_url(
    "put_object",
    Params={
        "Bucket": DATA_BUCKET,
        "Key": f"uploads/{job_id}/{filename}",
        "ContentType": "image/tiff",
    },
    ExpiresIn=300,
)
```

#### 3.2. Khớp tuyệt đối header `Content-Type` để tránh `403 SignatureDoesNotMatch`
Vì `api_handler.py` đã ký kèm `"ContentType": "image/tiff"`, phía trình duyệt bắt buộc phải gắn đúng header `Content-Type: image/tiff` trong lệnh `PUT` (`xhr.setRequestHeader("Content-Type", "image/tiff")`), đồng thời cấu hình S3 CORS cho phép `PUT`, `GET`, `HEAD` và `ExposeHeaders: ["ETag"]`.

#### 3.3. Áp dụng Least Privilege IAM cho Lambda ký Presigned URL
Presigned URL thừa hưởng trực tiếp quyền từ IAM Role đã ký nó. Trong `WildfireApiLambdaRole`, chúng tôi chỉ cấp:
* `s3:PutObject` giới hạn trên `arn:aws:s3:::<DATA_BUCKET>/uploads/*`
* `s3:GetObject` giới hạn trên `arn:aws:s3:::<DATA_BUCKET>/results/*` và `/samples/*`

Một [URL ký sẵn của S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) cho phép thực hiện đúng thao tác đã ký với khóa đối tượng cụ thể. URL PUT có thể sử dụng lại khi còn hiệu lực và ghi đè đối tượng cùng khóa. Vì vậy, API tạo khóa riêng cho từng tác vụ trong `uploads/` và cấp URL GET riêng cho kết quả.

#### 3.4. Cấu hình CloudFront OAC và CORS
1. Bật **`Block all public access = ON`** (cả 4 cờ) trên S3 `frontend-bucket`.
2. Tạo **CloudFront OAC** (`SigningProtocol=sigv4`, `SigningBehavior=always`, `OriginAccessControlOriginType=s3`).
3. Chỉ cấp `s3:GetObject` cho `cloudfront.amazonaws.com` với điều kiện khóa cứng **`AWS:SourceArn`**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::wildfire-frontend-<ACCOUNT_ID>-apse1/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

4. Khóa chặt **CORS** trên cả HTTP API Gateway, biến `CORS_ALLOW_ORIGIN` của Lambda và S3 Data Bucket chỉ cho phép đúng origin `https://de8jw87y3dcyx.cloudfront.net` (loại bỏ hoàn toàn wildcard `*`), kết hợp Stage Throttling `10 req/s` (`burst=20`).

CORS giới hạn quyền đọc phản hồi của trình duyệt theo origin. API công khai vẫn cần cơ chế xác thực và phân quyền nếu dùng với dữ liệu riêng.

---

### 4. Kết quả kiểm chứng thực tế trên AWS (`ap-southeast-1`)

| Hạng mục kiểm thử | Cấu hình / Tệp thử nghiệm | Kết quả thực đo |
| :--- | :--- | :--- |
| **Truy cập SPA qua CloudFront HTTPS** | `https://de8jw87y3dcyx.cloudfront.net/` (`index.html`, `config.js`) | **`HTTP 200 OK`** (HTTPS tự động, cache Edge) |
| **Truy cập trực tiếp S3 Frontend URL** | Truy cập thẳng endpoint S3 `frontend-bucket` | **`HTTP 403 Forbidden (AccessDenied)`** |
| **Direct Presigned PUT (`EMSR214`)** | GeoTIFF 12 kênh **`24.08 MiB`** (`s3.ap-southeast-1.amazonaws.com`) | **Thành công trong `11.32s`**, không 307 Redirect |
| **Direct Presigned PUT (cảnh lớn)** | GeoTIFF 12 kênh **`58.36 MiB`** (`1527 × 1127 px`) | **Thành công**, gửi thẳng tới S3 |
| **Kiểm soát CORS Production** | Header `Access-Control-Allow-Origin` trên HTTP API v2 | Khóa duy nhất origin CloudFront, không dùng `*` |

Giao diện và bài Facebook ghi “MB”. Mã giao diện chia số byte cho 1.048.576 nên bảng trên dùng đơn vị MiB. Chẳng hạn, ảnh EMSR214 có 25.250.378 byte, tương đương 24,08 MiB.

Thời gian **11,32 giây** chỉ tính lần tải EMSR214 lên S3. Nhóm thử ảnh 58,36 MiB trong một lần khác. Nếu kết nối thường ngắt khi gần tải xong, có thể dùng multipart upload để chỉ gửi lại phần bị gián đoạn.
