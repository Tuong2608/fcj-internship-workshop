---
title: "Bài viết kỹ thuật"
date: 2026-12-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### Kinh nghiệm triển khai hệ thống phát hiện cháy rừng trên AWS

Ba bài viết chia sẻ kinh nghiệm của nhóm khi đưa hệ thống phân vùng vết cháy lên AWS. Bản trên website bổ sung chi tiết triển khai, mã cấu hình và số liệu kiểm thử. Mỗi mục có đường dẫn đến bài gốc của người đăng trên AWS Study Group.

* Nhóm thực hiện gồm **Trần Quang Toản** và **Trần Văn Tưởng**.
* **Kho mã nguồn tham chiếu:** [Wirefire_Detect / aws-serverless-deploy](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

### Bài viết và tác giả

1. **[Chạy ONNX trên AWS Lambda – Từ 113,5 giây xuống 31,6 giây cho một ảnh vệ tinh](3.1-blog1/)**
   * Trần Quang Toản · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375215703243388/)
   * Khi xử lý EMSR214, số mảnh ảnh mỗi mô hình cần chạy giảm từ 81 xuống 25. Bài viết giải thích cách chia ảnh, điều chỉnh batch size và cấu hình ONNX Runtime.
2. **[Dùng S3 Presigned URL để tải ảnh vệ tinh 58,36 MB khi API Gateway chỉ nhận 10 MB](3.2-blog2/)**
   * Trần Văn Tưởng · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375213479910277/)
   * Tệp đi từ trình duyệt đến S3 qua Presigned PUT. API Gateway nhận thông tin tác vụ, còn CloudFront dùng OAC để đọc giao diện từ bucket riêng tư.
3. **[Vì sao CloudWatch và CloudFront chiếm 85% dự toán của một ứng dụng AI chạy trên Lambda?](3.3-blog3/)**
   * Trần Văn Tưởng · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375318319899793/)
   * CloudWatch và CloudFront chiếm 2,73 USD trong dự toán 3,20 USD/tháng. Bài viết giải thích cách đọc số liệu AWS Budgets và theo dõi chi phí khi chạy 100 ảnh mỗi tháng.
