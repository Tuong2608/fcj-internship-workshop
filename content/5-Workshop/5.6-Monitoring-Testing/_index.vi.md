---
title: "Giám sát, Kiểm thử & Demo VN"
date: 2026-12-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Trong phần cuối trước khi dọn tài nguyên, chúng ta thiết lập hệ thống giám sát **CloudWatch Alarms + AWS Budgets**, chạy kiểm thử thực tế 3 kịch bản (bao gồm cả lỗi DLQ) và kiểm chứng trên **ảnh vệ tinh cháy rừng thực tế tại Việt Nam**.

---

### Bước 1: Thiết lập CloudWatch Alarms & Ngân sách AWS Budgets

Ngân sách theo dõi tổng chi phí của tài khoản. Khi chi phí thực tế trong tháng vượt **4 USD** (80% của 5 USD), hệ thống gửi email. Ngân sách không tự dừng tài nguyên. [AWS Budgets](https://docs.aws.amazon.com/cli/latest/reference/budgets/create-budget.html) yêu cầu mảng các nhóm thông báo kể cả khi chỉ có một nhóm.

```powershell
# 1. Alarm cảnh báo khi có tin nhắn lỗi rơi vào SQS Dead-Letter Queue
aws cloudwatch put-metric-alarm --profile $AWS_PROFILE --region $AWS_REGION `
  --alarm-name WildfireInferenceDLQNotEmpty `
  --namespace AWS/SQS --metric-name ApproximateNumberOfMessagesVisible `
  --dimensions Name=QueueName,Value=wildfire-inference-dlq `
  --statistic Maximum --period 60 --evaluation-periods 1 --treat-missing-data notBreaching `
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold `
  --alarm-actions $SNS_OPS_ARN

# 2. Alarm cảnh báo khi Lambda Worker phát sinh lỗi (bao gồm ValidationError)
aws cloudwatch put-metric-alarm --profile $AWS_PROFILE --region $AWS_REGION `
  --alarm-name WildfireWorkerErrors `
  --namespace AWS/Lambda --metric-name Errors `
  --dimensions Name=FunctionName,Value=wildfire-inference-worker `
  --statistic Sum --period 300 --evaluation-periods 1 --treat-missing-data notBreaching `
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold `
  --alarm-actions $SNS_OPS_ARN

# 3. AWS Budgets cảnh báo khi chi phí chạm 80% ngưỡng $5/tháng
# Ngân sách áp dụng cho tài khoản. Ngưỡng thông báo không giới hạn chi tiêu.
$budget = @{
  BudgetName = "FCAJ-Wildfire-Monthly-5USD"
  BudgetLimit = @{ Amount = "5"; Unit = "USD" }
  TimeUnit = "MONTHLY"
  BudgetType = "COST"
} | ConvertTo-Json -Depth 3
$notifications = @(@{
  Notification = @{ NotificationType = "ACTUAL"; ComparisonOperator = "GREATER_THAN"; Threshold = 80; ThresholdType = "PERCENTAGE" }
  Subscribers  = @(@{ SubscriptionType = "EMAIL"; Address = $ALERT_EMAIL })
})
$notif = ConvertTo-Json -InputObject $notifications -Depth 5
[System.IO.File]::WriteAllText("$LabDir\budget.json", $budget, (New-Object System.Text.UTF8Encoding $false))
[System.IO.File]::WriteAllText("$LabDir\budget_notif.json", $notif, (New-Object System.Text.UTF8Encoding $false))
aws budgets create-budget --profile $AWS_PROFILE --region us-east-1 --account-id $AWS_ACCOUNT_ID `
  --budget "file://$LabDir\budget.json" --notifications-with-subscribers "file://$LabDir\budget_notif.json"
```

*Nhấn vào ảnh để phóng to.*

<div class="workshop-shots">

![Hai cảnh báo theo dõi lỗi worker và thông điệp trong DLQ](/images/5-Workshop/5.6-Monitoring-Testing/01_cloudwatch_alarms.png)
CloudWatch đã bật hành động cho cả hai alarm. Ảnh dùng chu kỳ 1 phút cho `WildfireWorkerErrors`, còn lệnh trong bài dùng 5 phút.

![AWS Budgets hiển thị 1/1 email đã xác minh và ngưỡng cảnh báo 80%](/images/5-Workshop/5.6-Monitoring-Testing/02_budget_monthly.png)
Mở thư xác minh của AWS Budgets, xác nhận địa chỉ nhận cảnh báo rồi kiểm tra trạng thái **Verified** trong mục **Email verification**. Với ngân sách 5 USD/tháng, cảnh báo được gửi khi chi phí thực tế vượt 4 USD (80%).

</div>

---

### Bước 2. Chạy ba bài kiểm thử và kiểm tra kết quả

Dùng `$API_ENDPOINT` và `$CF_URL` của bạn ở mục 5.5. Kiểm tra trigger SQS đã bật và cả hai đăng ký email thử nghiệm đã xác nhận. Các lệnh sau tạo tác vụ và có thể gửi thông báo thật. Chạy mỗi bài một lần. Website có thể tự chạy EMSR239 nếu chưa có kết quả lưu sẵn.

#### Gửi tác vụ bằng PowerShell

Yêu cầu đầu tiên đưa ảnh mẫu vào hàng đợi. Hai yêu cầu tiếp theo tải tệp với đúng loại nội dung được ký. Mỗi URL PUT hết hạn sau năm phút. Đoạn lệnh chỉ hiển thị mã tác vụ để tránh chia sẻ URL có chữ ký.

```powershell
function Send-WildfireImage([string]$Path) {
    $file = Get-Item -LiteralPath $Path
    $body = @{ filename = $file.Name; model_mode = "all" } | ConvertTo-Json
    $ticket = Invoke-RestMethod -Method Post -Uri "$API_ENDPOINT/upload-url" `
      -Body $body -ContentType "application/json"
    $null = Invoke-RestMethod -Method Put -Uri $ticket.upload_url `
      -InFile $file.FullName -ContentType "image/tiff"
    return $ticket.job_id
}

$testStart = [DateTimeOffset]::UtcNow.ToUnixTimeMilliseconds()
$fire = Invoke-RestMethod -Method Post -Uri "$API_ENDPOINT/analyze-sample" `
  -ContentType "application/json" `
  -Body '{"sample_id":"EMSR239_AOI01_01","model_mode":"all"}'
$fireId = $fire.job_id
$clearId = Send-WildfireImage ".\sample_data\EMSR214_AOI06_04_S2L2A.tif"
$invalidId = Send-WildfireImage ".\sample_data\invalid_3band_corrupted.tif"
Write-Host "EMSR239 = $fireId | EMSR214 = $clearId | 3-band = $invalidId"
```

<div class="workshop-shots">

![Ảnh EMSR214 được tải lên thư mục theo mã tác vụ](/images/5-Workshop/5.6-Monitoring-Testing/03_s3_clear_upload.png)
Trong `uploads/`, tìm thư mục trùng với `$clearId`. Ví dụ này dùng mã bắt đầu bằng `31390d77` cho ảnh EMSR214.

</div>

#### Kiểm tra trạng thái và dữ liệu đã ghi

Chỉ chạy lại **khối lệnh đọc kết quả dưới đây** tới khi hai ảnh hợp lệ có trạng thái `COMPLETED` và ảnh 3 kênh có trạng thái `FAILED`. Khi thử lại, trạng thái có thể tạm trở về `PROCESSING`. Dùng cùng mã tác vụ để đối chiếu phản hồi API với bản ghi DynamoDB và kiểm tra báo cáo, ảnh mặt nạ trên S3 cho các tác vụ thành công.

```powershell
function Get-WildfireResult([string]$JobId) {
    $job = Invoke-RestMethod -Uri "$API_ENDPOINT/jobs/$JobId"
    $job | Select-Object job_id, status, primary_model, burned_area_ha, `
      alert_triggered, alert_sent, inference_ms, error_type, error_message
    $key = @{ job_id = @{ S = $JobId } } | ConvertTo-Json -Depth 3
    Set-Content -LiteralPath "$LabDir\job-key.json" -Value $key -Encoding utf8NoBOM
    aws dynamodb get-item --profile $AWS_PROFILE --region $AWS_REGION `
      --table-name WildfireJobs --consistent-read --key "file://$LabDir\job-key.json" `
      --query "Item.{Id:job_id.S,State:status.S,Area:burned_area_ha.N,Sent:alert_sent.BOOL,Error:error_type.S}"
    if ($job.status -eq "COMPLETED") {
        aws s3 ls "s3://$DATA_BUCKET/results/$JobId/" --profile $AWS_PROFILE
    }
}

foreach ($id in $fireId, $clearId, $invalidId) {
    Get-WildfireResult -JobId $id
}
```

Trong **DynamoDB → Explore items → WildfireJobs**, chọn **Query** và nhập từng mã `job_id` từ bước gửi tác vụ. Các ví dụ dưới đây dùng tám ký tự đầu để đối chiếu giữa các ảnh. Khi truy vấn, hãy nhập mã đầy đủ của bạn.

<div class="workshop-shots">

![Tác vụ EMSR239 hoàn tất và gửi cảnh báo đến SNS](/images/5-Workshop/5.6-Monitoring-Testing/04_job_fire.png)
**EMSR239** · Tác vụ `44336b58…` đã `COMPLETED`. U-Net ước tính 1.187,90 ha và `alert_sent=true`.

![Báo cáo, ảnh RGB và ba mặt nạ của tác vụ EMSR239 trên S3](/images/5-Workshop/5.6-Monitoring-Testing/05_s3_fire_results.png)
**Kết quả trên S3** · Thư mục `results/44336b58…/` của cùng tác vụ có `report.json`, `rgb.png` và ba mặt nạ phân vùng.

![Tác vụ EMSR214 hoàn tất dưới ngưỡng gửi cảnh báo](/images/5-Workshop/5.6-Monitoring-Testing/06_job_clear.png)
**EMSR214** · Mã `31390d77…` khớp với tệp đã tải lên. Diện tích 7,34 ha thấp hơn ngưỡng 10 ha nên `alert_sent=false`.

![Tác vụ ảnh ba kênh thất bại ở bước kiểm tra đầu vào](/images/5-Workshop/5.6-Monitoring-Testing/07_job_invalid.png)
**Ảnh ba kênh** · Dòng dữ liệu của `959721bd…` có `status=FAILED` và `error_type=ValidationError`. Thanh xanh phía trên cho biết truy vấn DynamoDB đã chạy xong.

</div>

#### Đối chiếu với lần chạy tham chiếu

Bảng dùng số liệu đã lưu trong `deployment-outputs-cloudfront.json`. Đánh giá theo trạng thái và ngưỡng cảnh báo. Thời gian tùy thuộc môi trường chạy.

| Bài thử | Kết quả mong đợi trong DynamoDB | Số đo tham chiếu | Kiểm tra thông báo |
|---|---|---|---|
| Ảnh mẫu EMSR239 | `COMPLETED`, U-Net ≥ 10 ha | 1.187,90 ha, xử lý trong 11,93 giây | `alert_sent=true`. Đối chiếu mã tác vụ với email trong hộp thư thử nghiệm. |
| Tải lên EMSR214 | `COMPLETED`, U-Net < 10 ha | U-Net 7,34 ha, UPerNet 0 ha, V3 309,93 ha, xử lý trong 31,61 giây | `alert_sent=false`. Ở chế độ `all`, riêng kết quả V3 không quyết định cảnh báo. |
| Tải ảnh 3 kênh | `FAILED`, `error_type=ValidationError` | Lambda chạy trong 0,20 giây ở lần đo tham chiếu | Kiểm tra lỗi worker, sau đó kiểm tra DLQ. |

`alert_triggered` ghi nhận kết quả so sánh với ngưỡng. `alert_sent` ghi nhận thao tác gửi đến SNS thành công. Kiểm tra riêng việc nhận thư. Nếu thử bằng giao diện, mở `$CF_URL`, chọn ảnh mẫu hoặc tải tệp ở **AWS Cloud Ops & Upload** rồi ghi mã tác vụ. Nút thử ảnh lỗi dùng tệp mẫu trên S3 từ mục 5.3 nên đường đi ban đầu khác với tải trực tiếp bằng PUT.

<div class="workshop-shots">

![Email cảnh báo EMSR239 đã đến hộp thư thử nghiệm](/images/5-Workshop/5.6-Monitoring-Testing/08_fire_email.png)
**Hộp thư thử nghiệm** · Email SNS ghi mã `44336b58…`, tên ảnh EMSR239, diện tích 1.187,90 ha và ngưỡng 10 ha.

![Ảnh EMSR239 và mặt nạ dự đoán của U-Net trên Web GIS](/images/5-Workshop/5.6-Monitoring-Testing/09_fire_webgis.png)
**Web GIS** · Chế độ **AWS Cloud Live** hiển thị ảnh EMSR239 gốc bên trái và vùng U-Net dự đoán màu đỏ bên phải.

</div>

#### Kiểm tra CloudWatch và DLQ

```powershell
aws logs filter-log-events --profile $AWS_PROFILE --region $AWS_REGION `
  --log-group-name "/aws/lambda/wildfire-inference-worker" --start-time $testStart `
  --filter-pattern "REPORT" --query "events[].message" --output text
aws logs filter-log-events --profile $AWS_PROFILE --region $AWS_REGION `
  --log-group-name "/aws/lambda/wildfire-inference-worker" --start-time $testStart `
  --filter-pattern "ValidationError" --query "events[].message" --output text
aws cloudwatch list-metrics --profile $AWS_PROFILE --region $AWS_REGION `
  --namespace WildfirePlatform --query "Metrics[].MetricName"
aws cloudwatch describe-alarms --profile $AWS_PROFILE --region $AWS_REGION `
  --alarm-names WildfireInferenceDLQNotEmpty WildfireWorkerErrors `
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue}"
aws sqs get-queue-attributes --profile $AWS_PROFILE --region $AWS_REGION `
  --queue-url $DLQ_URL --attribute-names ApproximateNumberOfMessages
```

<div class="workshop-shots">

![Thời gian và mức sử dụng bộ nhớ của một lần chạy Lambda](/images/5-Workshop/5.6-Monitoring-Testing/10_worker_report.png)
**Thời gian chạy** · Dòng `REPORT` của lần gọi này ghi 49,53 giây và bộ nhớ đỉnh 1.601 MB. Thời gian có thể khác lần chạy tham chiếu.

![Log worker giải thích lỗi số kênh của ảnh thử nghiệm](/images/5-Workshop/5.6-Monitoring-Testing/11_worker_validation.png)
**Lỗi đầu vào** · Log của `959721bd…` cho biết worker cần 12 kênh nhưng tệp chỉ có 3.

![Các metric của WildfirePlatform và số ảnh đầu vào không hợp lệ](/images/5-Workshop/5.6-Monitoring-Testing/12_cloudwatch_metrics.png)
Trong namespace `WildfirePlatform`, biểu đồ `InvalidImageCount` ghi nhận một ảnh lỗi trong khoảng thời gian đã chọn.

</div>

Trong CloudWatch, tìm `InferenceLatencyMs`, `BurnedAreaHectares`, `ProcessedJobsCount` và `InvalidImageCount`. Xem lịch sử nếu cảnh báo đã trở về OK. Với thời gian ẩn thông điệp 360 giây và hai lần nhận, cần đợi khoảng 12 phút hoặc lâu hơn để thông điệp vào DLQ. Trong SQS Console, đối chiếu mã tác vụ lỗi với đường dẫn đối tượng S3 trong thông điệp. Giữ lại thông điệp để kiểm tra.

<div class="workshop-shots">

![Khóa S3 trong DLQ khớp với tác vụ ảnh ba kênh bị lỗi](/images/5-Workshop/5.6-Monitoring-Testing/13_dlq_message.png)
**Thông điệp trong DLQ** · Khóa `uploads/959721bd…/invalid_3band_corrupted.tif` khớp với mã tác vụ trong DynamoDB và log worker.

![CloudWatch ghi nhận cảnh báo DLQ và hành động SNS thành công ngày 14/12/2026](/images/5-Workshop/5.6-Monitoring-Testing/14_dlq_alarm_history.png)
**Lịch sử cảnh báo** · Lúc 07:51:18 UTC ngày 14/12/2026, `WildfireInferenceDLQNotEmpty` chuyển từ **OK** sang **In alarm**. Cùng thời điểm đó, CloudWatch ghi nhận đã gửi thông báo thành công tới topic SNS `wildfire-ops-alarm-topic`. Đối chiếu khóa S3 trong thông điệp DLQ để xác định tác vụ lỗi.

</div>

### Bước 3. Phân tích ảnh Hoàng Liên tại Việt Nam

[Tải ảnh Hoàng Liên, Sa Pa (.tif, 11,91 MiB)](https://raw.githubusercontent.com/toane54111/Wirefire_Detect/main/aws-serverless-deploy/sample_data/VN_HoangLien_SaPa_20240306_S2L2A.tif) · GeoTIFF Sentinel-2 L2A 12 kênh, chụp ngày **06/03/2024**.

**Thử trên web.** Mở [bản demo](https://de8jw87y3dcyx.cloudfront.net). Trong **Phân tích ảnh**, chọn **Nguồn ảnh** → **Upload ảnh .tif của bạn** → **Chọn file .tif**. Chọn tệp vừa tải, bấm **Upload lên S3 & Phân tích** một lần rồi chờ kết quả trên bản đồ.

**Kiểm thử trên AWS của bạn bằng PowerShell.** Nếu đã tải mã nguồn ở mục 5.2, bạn đã có cùng tệp trong `sample_data/`. Chạy `Send-WildfireImage` một lần. Nếu tác vụ đang xử lý, chỉ chạy lại `Get-WildfireResult -JobId $vnId` để xem trạng thái.

```powershell
$vnId = Send-WildfireImage ".\sample_data\VN_HoangLien_SaPa_20240306_S2L2A.tif"
Get-WildfireResult -JobId $vnId
```

<div class="workshop-shots">

![Kết quả xử lý cảnh Hoàng Liên trong bảng WildfireJobs](/images/5-Workshop/5.6-Monitoring-Testing/15_job_hoang_lien.png)
**Hoàng Liên** · Bản ghi trong `WildfireJobs` cho thấy U-Net ước tính 252,60 ha, tác vụ `COMPLETED` và `alert_sent=true`.

</div>

Kết quả tham chiếu gồm **252,60 ha** theo U-Net (9 cụm), **214,96 ha** theo UPerNet (6 cụm) và **105,30 ha** theo V3 (12 cụm). Ước tính của mô hình chính vượt ngưỡng cảnh báo. Đây là dự đoán của mô hình. Liên kết bản đồ trỏ tới tâm ảnh. Nếu muốn tải một bản cắt riêng từ Earth Search, dùng lệnh tùy chọn bên dưới. Ảnh được chọn có thể thay đổi theo danh mục dữ liệu.

```powershell
& $PythonExe scripts/download_vietnam_wildfire.py --preset hoanglien_2024 `
  --output "$LabDir\hoanglien-refresh.tif"
```

![Hoang Lien National Park Wildfire Segmentation](/images/5-Workshop/5.6-Monitoring-Testing/vn_hoanglien_segmentation.png)
*(Minh họa từ trái sang phải, trên xuống dưới: Ảnh vệ tinh True-Color Sentinel-2 Hoàng Liên Sơn, kết quả phân vùng U-Net, UPerNet ResNet50 và Baseline V3.)*

---

### Bước 4: Đối chiếu Dự toán Chi phí (AWS Pricing Calculator)

* **Link AWS Pricing Calculator công khai:** [FCAJ Wildfire Serverless Platform (ap-southeast-1)](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be)
* **Bản xuất PDF:** [budget_estimation.pdf](/attachments/budget_estimation.pdf)

![AWS Pricing Calculator Summary](/images/5-Workshop/5.6-Monitoring-Testing/pricing_calculator_summary.png)

Dự toán chia sẻ ngày 01/12/2026 là **3,20 USD/tháng** hoặc **38,40 USD cho 12 tháng**. Giả định mỗi tháng xử lý 100 ảnh, mỗi dịch vụ S3, ECR và DynamoDB lưu 1 GB, CloudFront truyền 10 GB. Chi phí thực tế phụ thuộc mức sử dụng và ưu đãi của tài khoản.

Để hạn chế chi phí duy trì, đặt hạn lưu một ngày cho ảnh tải lên và bảy ngày cho kết quả, giữ hai image ECR và lưu log 14 ngày. Xem [bảng dự toán chi tiết](../../2-proposal/) và lưu minh chứng kiểm thử trước khi dọn tài nguyên.
