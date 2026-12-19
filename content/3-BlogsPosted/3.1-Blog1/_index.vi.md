---
title: "Blog 1 - PyTorch sang ONNX trên AWS Lambda"
date: 2026-12-08
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

## Từ 113,5 giây xuống 31,6 giây cho một ảnh vệ tinh

> **Trần Quang Toản** · [Bài gốc trên AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375215703243388/)

![Blog 1 ONNX Lambda Architecture](/images/3-BlogsPosted/blog1_onnx_lambda_architecture.png)

---

### 1. Vì sao không nên đưa nguyên PyTorch lên AWS Lambda?

Với ảnh EMSR214 khoảng 24 MiB, worker Lambda ban đầu mất gần hai phút dù đã nạp mô hình. Khi đưa U-Net và UPerNet ResNet50 lên Lambda, nhóm cần giải quyết ba vấn đề.
1. **Kích thước quá khổ:** Riêng `PyTorch` + thư viện GIS (`rasterio`/GDAL) + 2 trọng số mô hình đã vượt xa giới hạn **250 MB** của Lambda ZIP, đẩy image Docker phình trên 4–5 GB và làm cold-start rất chậm.
2. **Bộ nhớ và khởi tạo.** Worker của nhóm được cấu hình 3.008 MB. Nạp cả hai mô hình ngay khi import có thể làm tăng bộ nhớ đỉnh và kéo dài thời gian khởi tạo.
3. **Chi phí khi chờ ảnh.** Ảnh đến theo đợt, nên nhóm chọn chạy worker khi có tác vụ để tránh duy trì máy GPU liên tục.

---

### 2. Luồng kiến trúc đóng gói & suy luận theo sơ đồ (Bước 1 → 7)

1. **`(1) export_onnx.py + docker push`:** Từ máy phát triển cục bộ (`Local Dev Workstation`), chuyển trọng số PyTorch (`.pth`) sang 2 tệp ONNX đơn tệp, đóng gói Docker image nền `Python 3.12 AL2023` không PyTorch và đẩy lên **Amazon ECR**.
2. **`(2) Pull Container Image`:** **AWS Lambda Container (`wildfire-inference-worker`, `3,008 MB`, Timeout `300s`)** kéo image gọn chỉ **`583 MiB`** từ Amazon ECR.
3. **`(3) S3 Event`:** Khi có ảnh vệ tinh GeoTIFF 12 kênh tải lên **Amazon S3**, S3 Event Notification tự động gửi thông điệp vào **Amazon SQS**.
4. **SQS và Lambda.** Lambda đọc một tin nhắn mỗi lượt từ SQS. Nhóm đặt `MaximumConcurrency=2` cho nguồn này. Worker cần xử lý được trường hợp nhận lại tin nhắn.
5. **Xử lý ảnh.** Worker tải GeoTIFF vào `/tmp`. Ở chế độ `all`, worker lần lượt chạy Baseline V3, U-Net và UPerNet rồi lưu ảnh kết quả và báo cáo JSON lên S3.
6. **`(6) Save Burned Area`:** Lưu diện tích cháy (hecta), danh sách cụm cháy và trạng thái job vào **Amazon DynamoDB (`WildfireJobs`)**.
7. **`(7) Metrics & RAM Logs`:** Đẩy Custom Metrics (`InferenceLatencyMs`, `BurnedAreaHectares`...) và telemetry bộ nhớ về **Amazon CloudWatch**.

---

### 3. Bốn kỹ thuật tối ưu cốt lõi trên Lambda CPU `3,008 MB`

#### (a) Xuất mô hình ONNX đơn tệp không phụ thuộc PyTorch
* Chuyển đổi `U-Net` (`118.41 MiB`) và `UPerNet` (`142.35 MiB`) sang ONNX đơn tệp, loại bỏ hoàn toàn `torch` khỏi `requirements.txt`.
* Với cùng cách chia ảnh EMSR239, mặt nạ đầu ra của từng mô hình ONNX trùng từng pixel với bản PyTorch tương ứng.

#### (b) Base Image `Python 3.12 (AL2023)` & Cài đủ thư viện C++
* Chuyển từ `python:3.11` (AL2, `glibc 2.26` hay ép biên dịch NumPy 2.x từ mã nguồn) sang `public.ecr.aws/lambda/python:3.12` (AL2023, `glibc 2.34`) kèm `--only-binary=:all:`.
* Bổ sung `libgomp` (OpenMP cho `onnxruntime`) và **`expat`** (`libexpat.so.1` bắt buộc cho `rasterio`/GDAL) cùng lệnh kiểm tra `import` ngay trong `Dockerfile`.

#### (c) Tránh 10s INIT Timeout & OOM bằng Lazy-Load + Tắt Memory Arena
* Tắt CPU memory arena (`opts.enable_cpu_mem_arena = False`), đặt `ORT_INTRA_THREADS = 2`, `INFERENCE_BATCH_SIZE = 4` và **lazy-load** phiên ONNX bên trong `handler()`:

```python
opts = ort.SessionOptions()
opts.graph_optimization_level = ort.GraphOptimizationLevel.ORT_ENABLE_ALL
opts.enable_cpu_mem_arena = False
opts.intra_op_num_threads = 2
```

* Pha INIT rút gọn chỉ còn **`1.77 giây`**, và RAM đỉnh luôn nằm gọn trong **`1,495 – 1,676 MB / 3,008 MB`**.

#### (d) Cửa sổ trượt căn biên thông minh (`SLIDING_STRIDE=240` + `ORT_ENABLE_ALL`)
* Hàm `_smart_grid_starts` dùng bước trượt 240 pixel và căn mảnh cuối sát mép ảnh. Với EMSR214, số mảnh 256 × 256 cho mỗi mô hình giảm từ 81 xuống 25. Với EMSR239, số mảnh giảm từ 25 xuống 9.
* Chạy lại U-Net trên máy với hai cách chia ảnh cho IoU trung bình **99,49%** trên hai ảnh này. Chỉ số này đo mức trùng nhau của hai bộ mặt nạ. Để đo độ chính xác cần so sánh với nhãn gốc.

---

### 4. Kết quả thực đo trực tiếp trên AWS Lambda (`3,008 MB`, `ap-southeast-1`)

| Ảnh kiểm thử Sentinel-2 L2A | Trước tối ưu (`stride=128`) | Sau tối ưu (`stride=240`) | Tăng tốc | RAM đỉnh Lambda | Kết quả phân vùng (U-Net) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `EMSR239_AOI01_01` (`7.2 MB`, `656×647`) | `56.1s` (Cold) / `35.0s` (Warm) | **`11.9s` / `11.3s`** | **3.11× – 4.70×** | `1,495 MB` / `3,008 MB` | `1,187.90 ha` (Gửi cảnh báo SNS) |
| `EMSR214_AOI06_04` (`24.08 MiB`, `1184×1137`) | `113.5s` | **`31.6s`** | **3.59×** | `1,627 MB` / `3,008 MB` | `7.34 ha` (UPerNet `0.00 ha` — không báo giả) |
| Ảnh thực nghiệm lớn (`58.4 MB`, `1527×1127`) | `138.7s` | **`44.6s`** | **3.11×** | `1,676 MB` / `3,008 MB` | `13,642.37 ha` (`+0.04%` so với `stride=128`) |

### 5. Khi nào nên và không nên dùng kiến trúc này?
* Lambda phù hợp với ảnh đến theo đợt khi người dùng có thể chờ vài chục giây. Với EMSR214, worker ghi nhận 31,61 giây, còn Lambda `Duration` là 32,39 giây. Khi dự toán, cần xem `Billed Duration`, bộ nhớ cấu hình và chi phí các dịch vụ liên quan.
* **Không nên dùng:** Tác vụ suy luận thời gian thực siêu thấp (`< 50–100 ms` liên tục 24/7) hoặc mô hình LLM khổng lồ bắt buộc chạy GPU — khi đó **Amazon SageMaker Real-Time Endpoint** hoặc **ECS/EKS GPU** phù hợp hơn.

### Tài liệu tham khảo

[Lambda container images](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) · [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) · [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) · [ONNX Runtime](https://onnxruntime.ai/docs/api/python/api_summary.html)
