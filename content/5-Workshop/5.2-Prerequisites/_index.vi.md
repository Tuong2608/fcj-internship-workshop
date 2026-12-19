---
title: "Chuẩn bị & Kiểm thử cục bộ"
date: 2026-12-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### 1. Chuẩn bị môi trường thực hành

Dùng **PowerShell 7.4 trở lên trên Windows**. Chạy lần lượt các khối lệnh trong cùng một phiên, bắt đầu từ thư mục có thể tạo bản clone mới. Giữ phiên này đến hết mục 5.7 để dùng lại mã định danh tài nguyên.

| Thành phần | Cách kiểm tra |
|---|---|
| Git và [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage) | `git --version` và `git lfs version` |
| Python 3.11 hoặc 3.12 để kiểm thử cục bộ | `python --version`. Image Lambda dùng Python 3.12. |
| Docker Desktop chạy Linux container | `docker version` hiển thị server đang chạy. Image sẽ được build cho `linux/amd64`. |
| AWS CLI v2 và profile thực hành | `aws --version`. Đăng nhập theo phương thức của tài khoản và dùng profile riêng, ví dụ `fcaj`. |
| Hộp thư thử nghiệm của bạn | Xác nhận cả hai đăng ký SNS. Chỉ dùng dữ liệu thử nghiệm trên bản demo công khai. |

Dùng môi trường riêng tại **Singapore (`ap-southeast-1`)**. Trước khi bắt đầu, kiểm tra không có tài nguyên trùng tên với các mục 5.3–5.7. Người triển khai cần quyền tạo, cấu hình, xem và xóa tài nguyên thực hành thuộc S3, SQS, SNS, DynamoDB, CloudWatch, ECR, Lambda, API Gateway, CloudFront và Budgets. Cần có quyền quản lý hai IAM role cùng policy của bài lab và chuyển role cho Lambda (`iam:PassRole`). Kiểm tra tài khoản có thể tạo CloudFront và chạy worker Lambda 3.008 MB. Dùng profile triển khai riêng và giữ thông tin xác thực ngoài kho mã nguồn.

### 2. Tải mã nguồn & Kiểm tra cấu trúc dự án

Clone repository mã nguồn dự án và di chuyển vào thư mục triển khai AWS:

```powershell
$ErrorActionPreference = "Stop"
$PSNativeCommandUseErrorActionPreference = $true
git lfs install
git clone https://github.com/toane54111/Wirefire_Detect.git
Set-Location -LiteralPath .\Wirefire_Detect\aws-serverless-deploy
git lfs pull

foreach ($name in "unet_sentinel2.onnx", "upernet_sentinel2.onnx") {
    $model = Get-Item -LiteralPath ".\backend\worker\models\$name"
    if ($model.Length -lt 100MB) { throw "Check Git LFS for $name" }
    "{0} ({1:N2} MiB)" -f $model.Name, ($model.Length / 1MB)
}
```

Kiểm tra nhanh các thành phần đã được đóng gói sẵn trong thư mục `aws-serverless-deploy/`:
* `backend/worker/models/`: Hai mô hình ONNX đơn tệp `unet_sentinel2.onnx` (`118.41 MiB`) và `upernet_sentinel2.onnx` (`142.35 MiB`).
* `backend/worker/`: `Dockerfile` (`Python 3.12 AL2023`), `inference_core.py`, `worker_handler.py`.
* `backend/api/`: `api_handler.py`, `sample_manifest.json` (4 ảnh có thể chọn và 1 tệp lỗi có chủ đích).
* `iam/`: Các file JSON Policy chuẩn Least-Privilege, S3 CORS và S3 Lifecycle.
* `sample_data/`: 4 cảnh Copernicus EMS Sentinel-2 L2A + 1 cảnh thực tế Việt Nam (`VN_HoangLien_SaPa_20240306_S2L2A.tif`) + 1 tệp lỗi 3 kênh (`invalid_3band_corrupted.tif`) để test DLQ.
* `frontend/`: Web GIS Workbench (Tabler v1.7.5 + Leaflet v1.9.4 + Plotly v2.35.2 đóng gói offline trong `vendor/`) kèm `demo_cache/`.

---

### 3. Kiểm thử suy luận cục bộ

Tạo môi trường Python mới không có PyTorch. Bộ kiểm thử chạy các mô hình ONNX thật, mô phỏng các dịch vụ AWS và cập nhật `frontend/demo_cache/`. Đoạn lệnh dưới chuyển đường dẫn Linux `/tmp` của Lambda sang thư mục tạm trên Windows trong phạm vi kiểm thử.

```powershell
python -m venv .venv
$PythonExe = (Resolve-Path .\.venv\Scripts\python.exe).Path
& $PythonExe -m pip install -r backend\worker\requirements.txt
@'
from pathlib import Path
from tempfile import TemporaryDirectory
from unittest.mock import patch
from scripts import local_smoke_test as suite
import worker_handler

with TemporaryDirectory() as tmp:
    def local_path(value):
        return Path(tmp) if value == "/tmp" else Path(value)
    with patch.object(worker_handler, "Path", local_path):
        suite.main()
'@ | & $PythonExe -X utf8 -
```

Thông báo lỗi và traceback của `bad-job-99` là kết quả mong đợi. Kiểm tra dòng xác nhận thành công ở cuối.

Kết quả mong đợi:
* `EMSR239_AOI01_01`: U-Net `1,187.90 ha`, UPerNet `1,148.51 ha`, V3 `1,113.15 ha`, `alert_triggered=True`.
* `EMSR214_AOI06_04`: U-Net `7.34 ha`, UPerNet `0.00 ha` (khác biệt hoàn toàn mức báo giả `309.93 ha` của V3), `alert_triggered=False`.
* `invalid_3band_corrupted.tif`: bị chặn ngay với `ValidationError`.
* Thông báo cuối cùng: **`ALL PHASE 1 UPGRADED SMOKE TESTS PASSED!`**.

Bạn cũng có thể xem trước giao diện Web Dashboard ở chế độ Demo Cache cục bộ ngay lập tức:

```powershell
& $PythonExe -m http.server 8080 --bind 127.0.0.1 -d frontend
```

Mở [bản xem trước](http://127.0.0.1:8080/), sau đó nhấn **Ctrl+C** trong PowerShell để dừng. Bản xem trước dùng kết quả lưu sẵn. Muốn tải ảnh và gửi cảnh báo thật, bạn cần triển khai lên AWS.

### 4. Chuẩn bị phiên triển khai

Thay tên profile và email bên dưới. Kiểm tra tài khoản và vùng hiển thị trước khi tiếp tục. Lưu mã tài nguyên, URL của hàng đợi và ARN của topic để dọn dẹp. Bài thực hành có thể phát sinh chi phí.

```powershell
$AWS_PROFILE = "fcaj"
$AWS_REGION = "ap-southeast-1"
$ALERT_EMAIL = "your-email@example.com"
if ($ALERT_EMAIL -eq "your-email@example.com") { throw "Set ALERT_EMAIL first" }

$env:AWS_REGION = $AWS_REGION
$env:AWS_DEFAULT_OUTPUT = "json"
$env:AWS_PAGER = ""
$AWS_ACCOUNT_ID = (aws sts get-caller-identity --profile $AWS_PROFILE --query Account --output text).Trim()
if ($AWS_ACCOUNT_ID -notmatch '^\d{12}$') { throw "Check your AWS profile" }

$DATA_BUCKET = "wildfire-data-$AWS_ACCOUNT_ID-apse1"
$FRONTEND_BUCKET = "wildfire-frontend-$AWS_ACCOUNT_ID-apse1"
$LabDir = [System.IO.Directory]::CreateTempSubdirectory("wildfire-").FullName

Write-Host "Account: $AWS_ACCOUNT_ID | Region: $AWS_REGION"
Write-Host "Buckets: $DATA_BUCKET | $FRONTEND_BUCKET"
Write-Host "Temporary lab files: $LabDir"
```
