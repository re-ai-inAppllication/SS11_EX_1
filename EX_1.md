# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01)

- **Phương án lựa chọn:** Phương án B
- **Lý do chọn Phương án B:**
  - **Đầy đủ 5 thành phần của Prompt:**
    1. **Vai trò:** Senior Java Developer.
    2. **Nhiệm vụ:** Viết class `PaymentValidator` kiểm tra tính hợp lệ của thẻ tín dụng.
    3. **Ngữ cảnh:** Hệ thống E-commerce, cần validate trước khi gửi API thanh toán.
    4. **Ràng buộc:** Dùng Java 17, thuật toán Luhn, ném ra `IllegalArgumentException`, v.v.
    5. **Định dạng:** Code block, không giải thích.
  - Việc cung cấp ràng buộc rõ ràng và ngữ cảnh chi tiết giúp AI hiểu chính xác yêu cầu, sinh ra mã nguồn chuẩn dự án mà không sinh ra văn bản giải thích dư thừa hay nhầm lẫn nghiệp vụ.

- **Phân tích lỗ hổng của các phương án còn lại:**
  - **Phương án A:** Quá sơ sài và thiếu ngữ cảnh, không xác định rõ ràng buộc và định dạng trả về. Có nguy cơ cao AI sinh ra code không xử lý ngoại lệ theo chuẩn (ném lỗi chung chung), hoặc tự bịa ra những phương thức không cần thiết (hallucination).
  - **Phương án C:** Vi phạm nguyên tắc Single Responsibility (yêu cầu vừa viết thuật toán vừa sinh database SQL, JDBC). Yêu cầu này làm nhiễu ngữ cảnh, khiến AI lạc đề, dẫn đến rủi ro sinh mã nguồn rác, phức tạp không cần thiết, làm mất trọng tâm bài toán validation.
