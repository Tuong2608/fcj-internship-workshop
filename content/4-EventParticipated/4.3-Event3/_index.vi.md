---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: The Software Factory: What It Means for the Next Generation

### Thông tin chung

- **Tên sự kiện:** The Software Factory: What It Means for the Next Generation
- **Đơn vị / Người tổ chức:** Durrow Jones & First Cloud AI Journey (FCAJ) (host trên Luma: Dương Phúc Khang, Thien Lu; khoảng 118 người tham dự)
- **Thời gian:** 09:00 - 12:00 (GMT+7), Thứ Bảy ngày 19/12/2026
- **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 Hải Triều, Quận 1, TP. Hồ Chí Minh
- **Vai trò tham gia:** Người tham dự (Attendee)

### Mục đích của sự kiện

- Nhìn lại sự thay đổi của quy trình phát triển phần mềm khi chuyển từ viết code thủ công sang quy trình có AI hỗ trợ và AI Agent điều phối.
- Phân tích cách vận hành mô hình "Software Factory" gồm quản lý ngữ cảnh, kiểm chứng kết quả, kiểm soát triển khai và vai trò giám sát của kỹ sư.
- Bàn về giới hạn thực tế của tự động hóa hoàn toàn và những năng lực cốt lõi thế hệ kỹ sư phần mềm tiếp theo cần giữ vững.

### Nội dung nổi bật từ 4 phiên chia sẻ

#### Session 01: Beyond Traditional Software Development
- Điểm lại hành trình chuyển dịch từ lập trình có AI gợi ý code sang quy trình làm việc dạng agent (agentic workflows).
- So sánh cách làm cũ tập trung vào việc từng cá nhân tự gõ code với cách làm mới nơi kỹ sư thiết kế luồng công việc, giao tác vụ và kiểm soát chất lượng đầu ra của AI.

#### Session 02: Inside the Software Factory
- Phân tích cấu trúc bên trong một dây chuyền phát triển phần mềm có AI hỗ trợ, xoay quanh các AI agent, lớp điều phối (orchestration) và quản lý ngữ cảnh (context management).
- Nhấn mạnh các khâu không thể bỏ qua gồm kiểm chứng (verification), kiểm soát triển khai (deployment controls), vòng phản hồi (feedback loops) và vai trò giám sát trực tiếp của con người.

#### Session 03: The Dark Factory: Possibilities and Limitations
- Thảo luận về mô hình "Dark Factory" hướng tới sản xuất phần mềm gần như tự chủ hoàn toàn.
- Đặt lên bàn cân sự đánh đổi giữa tốc độ tự động hóa với chất lượng, độ tin cậy và khả năng bảo trì về lâu dài, chỉ rõ những tác vụ tự động hóa chạy tốt và những điểm hệ thống rất dễ gãy nếu thiếu người rà soát.

#### Session 04: The Next Generation of Software Engineers
- Tập trung vào kỹ năng sinh viên và kỹ sư trẻ cần xây dựng khi AI viết code ngày càng nhanh: tư duy hệ thống (systems thinking) vượt ra ngoài cú pháp lập trình.
- Nhấn mạnh năng lực đánh giá kỹ thuật (engineering judgement), tinh thần làm chủ hệ thống (system ownership) và trách nhiệm đối với mã nguồn hoặc kiến trúc mình đưa lên môi trường thật.

*(Ghi chú thời lượng: Theo lịch gốc sự kiện còn có Session 05 "Industry Perspectives: Reality Beyond the Hype", tuy nhiên phần chia sẻ và thảo luận ở 4 phiên đầu khá sâu nên chương trình kết thúc khi hết giờ sau Session 04.)*

### Bài học rút ra & Liên hệ với thực tập / Workshop

- **Kiểm chứng thực tế quan trọng hơn tốc độ sinh code:** Trong dự án Workshop phát hiện cháy rừng trên ảnh vệ tinh 12 kênh của nhóm, tụi mình không dùng thẳng kết quả hay sơ đồ sinh tự động mà phải kiểm tra đối chiếu từng tài nguyên AWS chạy thật, từ IAM Policy, S3 Lifecycle, CloudWatch Alarms đến từng dòng thông điệp lỗi trong DLQ.
- **Giữ quyền làm chủ kiến trúc và chi phí:** Hiểu rõ luồng dữ liệu, ranh giới bảo mật và các đánh đổi (ví dụ chọn Lambda Container ONNX thay cho EC2 GPU để giảm chi phí chờ, hay dùng SQS `MaximumConcurrency = 2` thay cho `ReservedConcurrency`) chính là cách thể hiện tư duy hệ thống và trách nhiệm kỹ thuật khi làm việc trong môi trường có AI hỗ trợ.

### Cảm nhận cá nhân sau sự kiện

Buổi **The Software Factory: What It Means for the Next Generation** sáng 19/12 khép lại đúng 3/3 sự kiện thực tập của mình tại Bitexco với một chủ đề rất sát thời điểm hiện tại. Sau khi nghe 4 phiên liên tiếp, điều mình nhớ nhất là dù công cụ AI phát triển nhanh đến đâu, người kỹ sư vẫn phải là người nắm chắc bức tranh hệ thống, biết đặt câu hỏi kiểm chứng và chịu trách nhiệm khi có sự cố ngoài thực tế. Nhờ đó mình cũng nhìn lại toàn bộ quy trình làm đồ án 12 tuần qua theo một góc nhìn thực tế và chủ động hơn.

### Hình ảnh tham gia sự kiện

![Ảnh check-in tại The Software Factory: What It Means for the Next Generation (19/12/2026)](/images/4-EventParticipated/event3-checkin.jpg)
