---
title: "Worklog Tuần 7"
date: 2026-11-10
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Daily Worklog — Thứ Ba, 10/11/2026 (Buổi 5)

**Nội dung:** Tổng kết hệ thống hóa 14 bài lab nền tảng và thực hành chuyên sâu bài Lab 15: Thao tác dòng lệnh tự động hóa hạ tầng với AWS CLI (Lab 000011).

### Công việc đã thực hiện

- **Tổng hợp & củng cố kiến thức 14 bài lab nền tảng:**
  - Hệ thống lại kiến thức về quản lý tài khoản, thiết lập ngân sách AWS Budgets, quy trình phân quyền IAM, hạ tầng mạng VPC, máy chủ EC2, vai trò IAM Role cho EC2, môi trường phát triển Cloud9, lưu trữ web tĩnh S3, cơ sở dữ liệu quan hệ RDS, giải pháp tinh gọn Lightsail & Lightsail Containers, tự động mở rộng quy mô EC2 Auto Scaling và giám sát CloudWatch.
  - Phân tích và đúc kết kinh nghiệm xử lý các lỗi thường gặp trong cấu hình mạng, bảo mật Security Group và thứ tự phụ thuộc tài nguyên.

- **Thực hành chuyên sâu bài Lab 15: Command Line Operations with AWS CLI:**
  - **Môi trường & Cấu hình CLI:** Làm chủ môi trường AWS CloudShell và Linux terminal; tìm hiểu kiến trúc AWS CLI v2; cấu hình Default Profile (`aws-cli-user`) và Named Profile (`devops`) bằng `aws configure`.
  - **Cơ chế lưu trữ định danh:** Phân tích cấu trúc thư mục ẩn `~/.aws/` với hai tệp tin cốt lõi `~/.aws/credentials` (lưu Access Key/Secret Key theo từng block profile) và `~/.aws/config` (lưu region `ap-southeast-1` và output format `json`). Nắm vững cơ chế chuyển đổi danh tính linh hoạt bằng cờ `--profile`.
  - **Quản trị Amazon S3 qua CLI:** Thực hành quy chuẩn lệnh tương tự Linux: tạo thùng chứa `aws s3 mb`, tải tệp tin `aws s3 cp`, liệt kê danh sách đối tượng `aws s3 ls`, kiểm tra phân quyền truy cập đa danh tính thông qua profile `devops`, dọn dẹp đối tượng `aws s3 rm` và xóa bucket `aws s3 rb`.
  - **Tích hợp dịch vụ thông báo Amazon SNS qua CLI:** Khởi tạo SNS Topic (`aws sns create-topic`), đăng ký người nhận thông báo qua giao thức Email (`aws sns subscribe`), xác thực quyền nhận tin (Subscription Confirmation) và phát tán thông điệp (`aws sns publish`) thời gian thực từ terminal.
  - **Quản lý tài khoản và phân quyền AWS IAM qua CLI:** Tự động hóa quy trình quản trị người dùng: tạo User Group (`dev-group`), tạo User (`intern-dev`), gán người dùng vào nhóm (`add-user-to-group`), kiểm tra phân quyền và thực hiện quy trình thu hồi/xóa tài nguyên IAM an toàn.
  - **Đỉnh cao thực hành — Tự động hóa hạ tầng (Infrastructure as Code qua CLI):** Xây dựng kịch bản Bash kết hợp AWS CLI để khởi tạo trọn gói toàn bộ hệ sinh thái mạng và máy chủ từ con số 0 mà không cần thao tác thủ công trên giao diện web:
    - Tạo VPC độc lập dải mạng `10.0.0.0/16`.
    - Tạo Public Subnet dải mạng `10.0.1.0/24` tại Availability Zone `ap-southeast-1a`.
    - Khởi tạo Internet Gateway (IGW) và liên kết (`attach`) vào VPC.
    - Tạo Route Table, cấu hình Default Route `0.0.0.0/0` trỏ ra IGW và gắn kết (`associate`) vào Subnet.
    - Tạo Security Group cấu hình Stateful Firewall mở cổng SSH (22) và HTTP (80).
    - Lấy tự động AMI ID mới nhất của Amazon Linux 2023 từ AWS Systems Manager (SSM) Parameter Store và kích hoạt máy chủ EC2 với Public IP tự động.
    - Truy vấn và xuất bảng trạng thái máy chủ bằng lệnh `aws ec2 describe-instances` với bộ lọc `--query` và định dạng `--output table`.
  - **Tự động hóa dọn dẹp hạ tầng (Cleanup Automation):** Viết và thực thi kịch bản gỡ bỏ tài nguyên theo đúng thứ tự phụ thuộc (hủy EC2 ➔ xóa SG ➔ gỡ liên kết & xóa Route Table ➔ gỡ & xóa IGW ➔ xóa Subnet ➔ xóa VPC) nhằm đảm bảo hệ thống sạch sẽ và phát sinh chi phí 0 đồng.

### Kết quả và bài học

- Nắm vững tư duy tự động hóa hạ tầng (Infrastructure as Code - IaC), hiểu rõ bản chất mọi thao tác trên AWS Management Console thực chất đều là các lời gọi API RESTful mà AWS CLI có thể thực hiện chính xác, nhanh chóng và lặp lại được.
- Hiểu cách thức hoạt động của Named Profile trong môi trường doanh nghiệp thực tế, hỗ trợ kỹ sư DevOps dễ dàng quản lý đa tài khoản và đa môi trường (Dev/Staging/Production).
- Nắm vững kỹ thuật trích xuất dữ liệu JSON từ CLI bằng `--query` (cú pháp JMESPath) và lưu vào biến môi trường Bash (`export`), làm nền tảng viết các kịch bản CI/CD và triển khai hạ tầng tự động.
- Nâng cao ý thức bảo mật: hiểu rõ tầm quan trọng của việc bảo vệ cặp khóa Access Key / Secret Access Key và quy trình dọn dẹp tài nguyên triệt để sau khi kết thúc thực nghiệm.

### Tài liệu tham khảo

1. [Command Line Operations with AWS CLI](https://000011.awsfcaj.com/vi/)
2. [AWS CLI Command Reference - EC2, S3, SNS, IAM](https://docs.aws.amazon.com/cli/latest/reference/)
3. [The First Cloud Journey Learning Path](https://cloudjourney.awsfcaj.com/)

---

## Weekly Worklog — 09–13/11/2026

### Mục tiêu trong tuần

- Củng cố toàn bộ kiến thức 14 bài lab nền tảng về Compute, Storage, Database, Networking, Security và Monitoring trên AWS.
- Nâng cấp kỹ năng vận hành từ giao diện đồ họa (GUI Console) sang giao diện dòng lệnh (CLI) và tự động hóa kịch bản Shell/Bash.
- Nắm vững kiến trúc mạng VPC, cách thức định tuyến, bảo mật và cấp phát máy chủ EC2 tự động qua dòng lệnh.
- Chuẩn bị nền tảng để triển khai các bài lab nâng cao về Mạng phân phối nội dung toàn cầu (Amazon CloudFront CDN), Lưu trữ chia sẻ (Amazon EFS) và Bảo mật hạ tầng mạng.

### Công việc đã thực hiện

| Ngày | Nội dung | Tài liệu |
|---|---|---|
| 10/11/2026 | **Buổi 5 (Sáng):** Đánh giá và hệ thống hóa 14 bài lab nền tảng trong lộ trình First Cloud Journey. Lập tài liệu kiến trúc tham chiếu và đúc kết kinh nghiệm xử lý lỗi hạ tầng mạng/bảo mật. | [First Cloud Journey](https://cloudjourney.awsfcaj.com/) |
| 10/11/2026 | **Buổi 5 (Chiều):** Thực hành chuyên sâu Lab 15: Cài đặt và cấu hình AWS CLI v2, quản lý Named Profiles, thao tác S3/SNS/IAM qua dòng lệnh. | [AWS CLI Operations](https://000011.awsfcaj.com/vi/) |
| 10/11/2026 | **Buổi 5 (Chiều):** Xây dựng kịch bản Bash tự động hóa khởi tạo toàn bộ hạ tầng mạng VPC, Internet Gateway, Route Table, Security Group và máy chủ EC2; viết kịch bản dọn dẹp tài nguyên tự động. | [AWS CLI Operations](https://000011.awsfcaj.com/vi/) |

### Kết quả đạt được

- Chuyển đổi thành công phong cách làm việc từ thao tác thủ công trên AWS Console sang tư duy lập trình tự động hóa dòng lệnh (CLI Automation).
- Thành thạo việc tạo, quản lý và xác thực nhiều danh tính AWS trên cùng một máy chủ thông qua Named Profile.
- Tự tay viết được kịch bản Bash cấp phát hoàn chỉnh một mạng VPC kèm máy chủ EC2 sẵn sàng chạy ứng dụng chỉ trong chưa đầy 1 phút.
- Hiểu sâu sắc mối quan hệ phụ thuộc giữa các thành phần mạng (VPC ➔ Subnet ➔ IGW ➔ Route Table ➔ Security Group ➔ EC2) và quy trình tháo dỡ hạ tầng an toàn, tối ưu chi phí.

### Nội dung cần củng cố

- Rèn luyện thêm các biểu thức truy vấn nâng cao với JMESPath (`--query`) trên AWS CLI để trích xuất dữ liệu phức tạp từ các dịch vụ lớn.
- Tìm hiểu các công cụ Infrastructure as Code chuyên nghiệp hơn (như AWS CloudFormation, Terraform) được xây dựng dựa trên nguyên lý tương tự các API CLI.
- Chuẩn bị cho bài học tiếp theo: Lab 16 (000094) về giải pháp tăng tốc website với Amazon CloudFront CDN kết hợp Amazon S3 và bảo mật với Origin Access Control (OAC).
