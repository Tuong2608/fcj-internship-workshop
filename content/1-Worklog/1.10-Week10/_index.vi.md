---
title: "Worklog Tuần 10"
date: 2026-12-05
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Daily Worklog — Thứ Hai, 30/11/2026 (Buổi 7 tại văn phòng)

**Nội dung:** Tìm hiểu các bài học tiếp theo trong nhóm Explore AWS Services trên First Cloud Journey, hoàn thiện trang báo cáo cá nhân trên GitHub Pages và trao đổi triển khai đồ án Workshop cùng bạn Trần Quang Toản.

### Công việc đã thực hiện

- **Tìm hiểu các bài giảng còn lại trong lộ trình First Cloud Journey:**
  - **Hybrid DNS Management with Amazon Route 53 (`000010`):** Tìm hiểu cách quản lý tên miền, Public/Private Hosted Zone, các chính sách định tuyến (Routing Policies) và cơ chế phân giải DNS lai giữa hạ tầng tại chỗ và AWS.
  - **In-Memory Caching with Amazon ElastiCache (`000061`):** Nghiên cứu mô hình bộ nhớ đệm Redis/Memcached để giảm tải truy vấn cho cơ sở dữ liệu và cải thiện độ trễ phản hồi.
  - **Serverless Automation with AWS Lambda (`000022`):** Ôn tập và đào sâu cơ chế kích hoạt hàm Lambda theo sự kiện, giới hạn bộ nhớ/thời gian chạy và mô hình tính phí theo lượt gọi.
- **Triển khai trang báo cáo Hugo & làm việc nhóm về Workshop:**
  - Cập nhật thông tin cá nhân, ảnh đại diện (`avatar.png`), chỉnh `config.toml` (`canonifyURLs = true`) và đẩy mã nguồn lên GitHub Pages (`tuong2608.github.io/fcj-internship-workshop`) kiểm chứng workflow build thành công.
  - Trao đổi với bạn Trần Quang Toản rà soát mã nguồn bài toán phát hiện cháy rừng trên ảnh vệ tinh 12 kênh quang phổ, thống nhất định dạng đầu vào và đầu ra để đưa lên môi trường AWS.

---

## Daily Worklog — Thứ Ba, 01/12/2026 (Buổi 8 tại văn phòng)

**Nội dung:** Học các chuyên đề bảo mật và độ tin cậy trong mục Optimizing the System trên First Cloud Journey, đồng thời vẽ sơ đồ kiến trúc AWS cho Workshop nhóm.

### Công việc đã thực hiện

- **Tìm hiểu các bài giảng về Security & Reliability:**
  - **S3 Security Best Practices (`000069`) & Private Access to S3 with VPC Endpoints (`000111`):** Nghiên cứu các biện pháp bảo vệ dữ liệu S3 như Block Public Access, Bucket Policy, mã hóa dữ liệu và truy cập S3 nội bộ qua Gateway Endpoint.
  - **IAM Policies and Conditions (`000044`):** Tìm hiểu cách viết IAM Policy chi tiết kèm điều kiện (`Condition`) nhằm tuân thủ nghiêm ngặt nguyên tắc quyền tối thiểu (Least Privilege).
  - **Messaging Systems with SQS and SNS (`000077`):** Tìm hiểu cơ chế tách lớp xử lý bất đồng bộ bằng hàng đợi SQS (kèm Dead-Letter Queue) kết hợp phát thông báo cảnh báo qua Amazon SNS.
- **Thiết kế kiến trúc Workshop nhóm:**
  - Phối hợp cùng Trần Quang Toản phác thảo sơ đồ AWS Architecture trên draw.io bằng bộ AWS Architecture Icons mới nhất, đối chiếu từng thành phần theo 5 trụ cột AWS Well-Architected Framework.

---

## Daily Worklog — Thứ Sáu, 04/12/2026 (Buổi 9 tại văn phòng)

**Nội dung:** Nghiên cứu nhóm bài giảng Container & Serverless nâng cao và phối hợp chuẩn bị phần Proposal cùng dự toán chi phí cho Workshop.

### Công việc đã thực hiện

- **Tìm hiểu các bài giảng về Containerization & Serverless Backend:**
  - **Containerization with Docker (`000015`):** Ôn tập quy trình đóng gói ứng dụng và thư viện xử lý ảnh Python bằng Dockerfile, tối ưu kích thước image.
  - **Container Orchestration with Amazon ECS & Fargate (`000067`):** Tìm hiểu cách vận hành container không cần quản lý máy chủ với AWS Fargate và so sánh chi phí với AWS Lambda Container Image.
  - **Serverless Backend with Lambda, S3, and DynamoDB (`000078`):** Nghiên cứu luồng kết nối chuẩn giữa API Gateway, Lambda, S3 và DynamoDB để áp dụng trực tiếp vào hệ thống phát hiện cháy rừng của nhóm.
- **Triển khai Workshop & Proposal:**
  - Trao đổi cùng Trần Quang Toản phương án đóng gói pipeline xử lý ảnh 12 kênh quang phổ chạy trên CPU, lên dàn ý chi tiết cho mục Proposal và bắt đầu nhập thông số ước tính trên **AWS Pricing Calculator**.

---

## Daily Worklog — Thứ Bảy, 05/12/2026 (Event 1: AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City)

**Nội dung:** Tham dự sự kiện **AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City** tại tầng 26 Bitexco Financial Tower và thi thực hành **Build Time** 90 phút.

### Công việc đã thực hiện

- Tham gia đầy đủ chương trình từ 09:00 tại tầng 26 Bitexco Financial Tower, theo dõi phần chia sẻ cập nhật xu hướng AI-SDLC từ AWS re:Invent 2026.
- Trực tiếp tham gia thử thách thực hành **Build Time** (90 phút, từ 09:55 đến 11:25): sử dụng **Kiro** kết hợp quy trình **AgentWorks** trên laptop cá nhân để xây dựng ứng dụng web shop fullstack cho **Take Ownership** (cửa hàng bán laptop, điện thoại và máy tính bảng tân trang), thực hiện tối thiểu 5 commit trải đều theo thời gian, viết `SUBMISSION.md`, push bài lên GitHub public và nộp form đúng hạn 11:30.
- Ghi nhận các kinh nghiệm áp dụng quy trình AgentWorks/AI-SDLC vào việc phát triển nhanh và kiểm soát lịch sử commit cho mục `4-EventParticipated`.

### Kết quả và bài học trong tuần

- Hoàn thành thêm 3 buổi làm việc tại văn phòng (nâng tổng số lên 9/10 buổi) và sự kiện đầu tiên (1/3 Event).
- Bổ sung hệ thống kiến thức về Route 53, ElastiCache, bảo mật S3/IAM, SQS/SNS, Docker và ECS/Fargate trong lộ trình First Cloud Journey.
- Chốt được kiến trúc mục tiêu và quy trình phối hợp triển khai Workshop giữa hai thành viên trong nhóm.

### Tài liệu tham khảo

1. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)
2. [Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com/)
3. [In-Memory Caching with Amazon ElastiCache](https://000061.awsfcaj.com/)
4. [Serverless Automation with AWS Lambda](https://000022.awsfcaj.com/)
5. [S3 Security Best Practices](https://000069.awsfcaj.com/)
6. [Messaging Systems with SQS and SNS](https://000077.awsfcaj.com/)
7. [Containerization with Docker](https://000015.awsfcaj.com/)
8. [Container Orchestration with Amazon ECS and AWS Fargate](https://000067.awsfcaj.com/)
9. [Serverless Backend with Lambda, S3, and DynamoDB](https://000078.awsfcaj.com/)

---

## Weekly Worklog — 30/11–05/12/2026

### Mục tiêu trong tuần

- Hoàn thành thêm 3 buổi lên văn phòng và tham gia Event 1.
- Nghiên cứu các bài giảng còn lại về mạng, bảo mật, hàng đợi thông điệp, container và Serverless trên First Cloud Journey.
- Phối hợp cùng bạn cùng nhóm dựng kiến trúc draw.io và chuẩn bị nội dung Proposal, bảng dự toán chi phí Workshop.

### Công việc đã thực hiện

| Ngày | Nội dung | Tài liệu |
|---|---|---|
| 30/11/2026 | **Buổi 7 (Văn phòng):** Học Route 53 (`000010`), ElastiCache (`000061`), Lambda (`000022`); deploy báo cáo Hugo lên GitHub Pages và rà soát code bài toán cháy rừng cùng Trần Quang Toản. | [Route 53](https://000010.awsfcaj.com/), [Lambda](https://000022.awsfcaj.com/) |
| 01/12/2026 | **Buổi 8 (Văn phòng):** Học S3 Security (`000069`), IAM Conditions (`000044`), VPC Endpoints (`000111`), SQS/SNS (`000077`) và phác thảo kiến trúc draw.io cho Workshop. | [S3 Security](https://000069.awsfcaj.com/), [SQS & SNS](https://000077.awsfcaj.com/) |
| 04/12/2026 | **Buổi 9 (Văn phòng):** Học Docker (`000015`), ECS/Fargate (`000067`), Serverless Backend (`000078`); chuẩn bị đóng gói pipeline 12 kênh phổ, lên dàn ý Proposal và AWS Pricing Calculator. | [Docker](https://000015.awsfcaj.com/), [ECS & Fargate](https://000067.awsfcaj.com/) |
| 05/12/2026 | **Event 1:** Tham dự **AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City** tại tầng 26 Bitexco, thi **Build Time** 90 phút xây web shop Take Ownership với **Kiro** & **AgentWorks** và push GitHub public. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |

### Kết quả đạt được

- Đạt 9/10 buổi văn phòng và 1/3 sự kiện theo chỉ tiêu thực tập.
- Đã triển khai thành công website báo cáo thực tập song ngữ trực tuyến trên GitHub Pages.
- Hình thành rõ thiết kế kiến trúc Serverless/Container và bảng phân chia đầu việc triển khai Workshop của nhóm.

### Nội dung cần củng cố

- Tiếp tục học các bài còn lại về CloudFormation, giám sát CloudWatch/X-Ray, tối ưu chi phí và triển khai thực tế hệ thống Workshop ở Tuần 11.
- Tham dự đủ các sự kiện cộng đồng còn lại để hoàn thành chỉ tiêu 3/3 Event.
