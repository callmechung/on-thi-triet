# Ôn thi Triết học (SP1031)

Ứng dụng trắc nghiệm ôn thi môn Triết học Mác - Lênin (có sẵn 40 câu Chương 3, hỗ trợ nhập thêm chương mới từ Gemini).

Mở `index.html` trực tiếp bằng trình duyệt để sử dụng.

## Tính năng chính
- **Chế độ học (không lặp câu)**:
  - **Tất cả (trộn)**: trộn toàn bộ câu hỏi của mọi chương.
  - **Từng chương**: làm trọn bộ câu hỏi trong một chương.
  - **Từng mục nhỏ**: làm trọn bộ câu hỏi theo từng mục nhỏ trong chương.
  - Cập nhật rõ số câu đúng/sai theo thời gian thực và tổng kết đánh giá chi tiết sau khi hoàn thành toàn bộ số câu.
- **Bỏ qua câu & gửi phản hồi**: khi gặp câu hỏi không phù hợp hoặc ngoài phạm vi thi, có thể bấm **Bỏ qua / Báo câu**, chọn lý do và ghi chú thêm; câu bị bỏ qua sẽ không tính điểm, tự động ẩn khỏi các lần học/thi thử sau, có thể xem/khôi phục trong **Thư viện** và copy phản hồi gửi Gemini đối chiếu lại ĐCMH.
- **Tổng hợp lỗi sai gửi Gemini**: tự động gom các câu làm sai thành đoạn prompt sẵn sàng copy dán vào Gemini để yêu cầu giải thích (website chỉ chấm đúng/sai, không giải thích đáp án).
- **Thi thử & Thư viện**: thi thử tính giờ theo toàn bộ hoặc từng chương, tra cứu nhanh đáp án và quản lý câu đã bỏ qua.
- **Nhập & quản lý đề từ Gemini (NotebookLM / ĐCMH)**: mở tab **Nhập đề**, copy câu lệnh mẫu ưu tiên trích xuất trực tiếp từ file ĐCMH trong NotebookLM để tránh hallucinate, dán kết quả để thêm chương mới, và xoá dễ dàng các bộ đề đã thêm nếu thêm nhầm (ngay trong **Nhập đề**, **Học**, hoặc **Cài đặt**).
