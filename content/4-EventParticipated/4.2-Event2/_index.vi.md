---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: Cloud Mastery x FCAJ: CloudOps

### Thông tin chung

- **Tên sự kiện:** Cloud Mastery x FCAJ (Chủ đề: CloudOps thực chiến, phối hợp giữa Đại học FPT và First Cloud AI Journey)
- **Thời gian:** Sáng Thứ Bảy, ngày 12/12/2026
- **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 Hải Triều, Quận 1, TP. Hồ Chí Minh
- **Vai trò tham gia:** Người tham dự (Attendee)

### Mục đích của sự kiện

- Chia sẻ quy trình vận hành hệ thống Cloud (CloudOps) thực tế tại các doanh nghiệp quy mô lớn.
- Trang bị tư duy bảo mật sớm trong quy trình phát triển (Shift-Left Security) và các chiến lược phát hành phần mềm không gián đoạn.
- Hướng dẫn tự động hóa vận hành, thử nghiệm chịu lỗi chủ động (Chaos Engineering) và thiết kế mạng đa tài khoản trên AWS.
- Phân tích các tình huống lỗi thực tế khi một Availability Zone gặp sự cố và cách giữ hệ thống ổn định.

### MC và Diễn giả

- **MC:** Xuân An
- **Duy Khánh** (NAB): *From Secure Code to Safe Release*
- **Phúc Khang** (FCAJ Member): *Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS*
- **Lê Lực** (LPC Co., Ltd) & **Duy Khiêm** (Styl Solutions): *VPC Peering & Transit Gateway: Connecting the Sky*
- **Đỗ Hoàng Hiếu** (LPC Co., Ltd): *Collapse or Survive: Khi một Availability Zone (AZ) sập*

### Nội dung nổi bật từ 4 phiên chia sẻ

#### 1. From Secure Code to Safe Release (Duy Khánh, NAB)
- Giới thiệu bức tranh vận hành CloudOps tại doanh nghiệp quy mô lớn, nhấn mạnh **Shift-Left Security**: tích hợp công cụ quét lỗ hổng bảo mật như **Snyk** ngay từ giai đoạn lập trình và CI thay vì đợi đến lúc sắp triển khai mới kiểm tra.
- Trình bày các chiến lược đưa tính năng mới ra production mà không gây downtime gồm **Rolling**, **Blue/Green**, **Canary** kết hợp **Feature Flag** để kiểm soát rủi ro và rollback nhanh khi có sự cố.

#### 2. Build, Heal, Break: The Journey Toward Autonomous Cloud Operations on AWS (Phúc Khang, FCAJ Member)
- Phân tích tình trạng quá tải khi đội CloudOps phải xử lý lặp đi lặp lại các yêu cầu thủ công.
- Đề xuất vòng đời tự động hóa gồm 3 bước:
  - **Build:** dựng nền tảng tự phục vụ với **Backstage** và tự động tạo môi trường tạm theo từng Pull Request.
  - **Break:** chủ động kiểm thử khả năng chịu lỗi có kiểm soát (Chaos Engineering) bằng **AWS Fault Injection Service (AWS FIS)**.
  - **Heal:** xây dựng vòng lặp tự phát hiện và tự phục hồi sự cố, tiến tới **Agentic Ops**.

#### 3. VPC Peering & Transit Gateway: Connecting the Sky (Lê Lực, LPC & Duy Khiêm, Styl Solutions)
- Đặt bài toán thực tế từ môi trường ngân hàng với yêu cầu tách biệt chặt chẽ giữa nhiều AWS Account.
- So sánh cụ thể trường hợp nên nối trực tiếp bằng **VPC Peering** (ít VPC, chi phí thấp, cấu hình đơn giản) và khi nào cần chuyển sang trạm trung chuyển **AWS Transit Gateway** (mạng lưới lớn nhiều VPC/tài khoản).
- Kết hợp **Inspection VPC** kiểm soát lưu lượng tập trung và kết nối **Hybrid Cloud** qua VPN hoặc AWS Direct Connect để cân bằng giữa bảo mật và chi phí vận hành.

#### 4. Collapse or Survive: Khi một Availability Zone (AZ) sập (Đỗ Hoàng Hiếu, LPC Co., Ltd)
- Chỉ ra những tình huống khiến hệ thống được thiết kế Multi-AZ trên giấy nhưng vẫn sập ngoài thực tế, đặc biệt là các **"lỗi xám" (Gray Failure)** khi dịch vụ chưa chết hẳn mà chập chờn hoặc nghẽn cục bộ.
- Giải thích mối liên hệ giữa các chỉ số **RTO**, **RPO**, **SLO**, nguyên tắc dự phòng tĩnh **Static Stability** (hệ thống vẫn trụ vững mà không cần gọi control plane để scale thêm tài nguyên ngay lúc AZ đang lỗi) và cách điều hướng lưu lượng thoát khỏi AZ gặp sự cố bằng **AWS ARC Zonal Shift**.

#### Hoạt động tương tác cuối buổi: Đại chiến "Đồng lòng diệt Boss"
- Cuối chương trình, gần 200 sinh viên cùng tham gia trò chơi trả lời câu hỏi kiến thức trên nền tảng do chính đội ngũ FCAJ phát triển. Các câu hỏi xoay quanh bài học vừa nghe giúp kiểm tra lại độ hiểu bài ngay tại hội trường trong không khí rất sôi nổi.

### Bài học rút ra & Áp dụng vào Workshop nhóm

- **Bảo mật từ lúc viết code (Shift-Left):** Rà soát chặt mã nguồn repo XLAS và hạ tầng Workshop nhóm để không lọt Access Key, Secret Key hoặc mật khẩu vào GitHub; áp dụng IAM Role theo quyền tối thiểu thay cho user key tĩnh.
- **Tư duy chịu lỗi và độ tin cậy (Reliability):** Khi thiết kế pipeline phát hiện cháy rừng trên ảnh vệ tinh 12 kênh quang phổ, việc tách tầng xử lý bất đồng bộ qua **Amazon SQS kèm Dead-Letter Queue (DLQ)** và thiết lập **CloudWatch Alarms** giúp hệ thống không bị mất yêu cầu khi hàm xử lý quá tải hoặc gặp lỗi ảnh đầu vào.
- **Cân nhắc bài toán mạng và chi phí:** Hiểu rõ khi nào hệ thống cần VPC phức tạp (như Transit Gateway ở doanh nghiệp lớn) và khi nào nên giữ kiến trúc tinh gọn để tránh lãng phí chi phí hạ tầng không cần thiết cho bài toán Serverless của nhóm.

### Cảm nhận cá nhân sau sự kiện

Buổi **Cloud Mastery x FCAJ: CloudOps** sáng 12/12 giúp mình hình dung rõ khoảng cách giữa việc làm một bài lab AWS chạy được trên tài khoản cá nhân với việc vận hành hệ thống thật trong doanh nghiệp. Trước đây khi làm đồ án hay thực hành lab, mình thường chỉ quan tâm hệ thống có chạy ra kết quả đúng hay không, ít khi nghĩ tới kịch bản một AZ bị lỗi chập chờn hay quy trình kiểm soát bảo mật tự động ngay từ Pull Request.

Phần chia sẻ về Gray Failure, Static Stability và cách dùng AWS FIS để chủ động kiểm thử lỗi làm mình thấy rất thực tế, đặc biệt khi đối chiếu với trụ cột Reliability và Operational Excellence trong barem chấm Workshop. Ngoài phần kiến thức từ 4 diễn giả, trò chơi diệt Boss cùng gần 200 bạn sinh viên ở cuối buổi cũng giúp không khí hội trường rất hào hứng và nhớ bài lâu hơn.

### Hình ảnh tham gia sự kiện

![Ảnh check-in tại Cloud Mastery x FCAJ: CloudOps (12/12/2026)](/images/4-EventParticipated/event2-checkin.jpg)
