# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án

**Chọn phương án B.**

---

## Lý do lựa chọn phương án B

- Antigravity có thể **index toàn bộ project Guai-api**, giúp AI hiểu được mối liên hệ giữa các file thay vì chỉ đọc từng file riêng lẻ.
- AI có khả năng theo dõi toàn bộ luồng xử lý từ **Controller → Service → Repository → Security Filter**, nên dễ tái hiện đúng nghiệp vụ.
- Có thể phân tích được các thành phần bảo mật như **JWT Security Filter**, quyền truy cập và điều kiện xác thực.
- Prompt yêu cầu AI đóng vai **System Analyst**, từ đó tạo ra tài liệu theo đúng cấu trúc SRS gồm:
  - Pre-conditions
  - Main Flow
  - Exceptions
- Giảm thời gian đọc và tổng hợp thủ công, đồng thời hạn chế bỏ sót các bước trong quy trình thanh toán.
- Đây là cách khai thác đúng sức mạnh của Antigravity trong Session 10: **phân tích toàn bộ codebase và hiểu ngữ cảnh dự án lớn**.

---

## Lý do không chọn phương án A

- Copilot chỉ phân tích tốt **đoạn code hoặc file đang mở**.
- Người dùng phải mở và hỏi từng file riêng, rất mất thời gian.
- AI không nắm được toàn bộ luồng nghiệp vụ giữa nhiều thành phần.
- Người dùng phải tự tổng hợp thông tin từ nhiều câu trả lời khác nhau.
- Dễ xảy ra **context loss** vì mỗi lần hỏi chỉ có một phần ngữ cảnh.

---

## Lý do không chọn phương án C

- Phải sao chép thủ công nhiều file, tốn thời gian.
- ChatGPT/Gemini chỉ nhìn thấy những đoạn code được dán vào, không hiểu toàn bộ project.
- Nếu thiếu một file hoặc một class liên quan, AI có thể phân tích sai luồng nghiệp vụ.
- Giới hạn độ dài prompt khiến không thể đưa toàn bộ mã nguồn lớn vào một lần.
- Nguy cơ **context loss** rất cao khi phải chia code thành nhiều lần gửi.

---

## Kết luận

Phương án **B** là lựa chọn tối ưu vì Antigravity có khả năng phân tích toàn bộ mã nguồn, giữ được đầy đủ ngữ cảnh giữa các thành phần của hệ thống và tự động tổng hợp thành tài liệu SRS chính xác, đầy đủ hơn so với hai phương án còn lại.