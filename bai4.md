# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

## Đáp án

**C**

## Phân tích

Phương án **C** là đáp án đúng vì thể hiện đầy đủ quy trình **Iterative Prompting (Prompt lặp và tối ưu)**. Thay vì bỏ cuộc hoặc bắt đầu lại từ đầu, người dùng tiếp tục sử dụng chính cuộc hội thoại hiện tại để giúp AI cải thiện kết quả.

Quy trình được thực hiện như sau:

### 1. Đánh giá (Evaluate)

- Kiểm tra kết quả AI trả về.
- Nhận thấy hàm kiểm tra số nguyên tố đang sử dụng vòng lặp từ `2` đến `n - 1`, khiến chương trình chạy chậm khi giá trị `n` lớn.

### 2. Nhận diện lỗi (Identify)

- Xác định rõ nguyên nhân là thuật toán chưa được tối ưu.
- Thuật toán hiện tại có độ phức tạp **O(n)** vì phải kiểm tra gần như toàn bộ các số nhỏ hơn `n`.

### 3. Tinh chỉnh (Refine)

- Tiếp tục phản hồi ngay trong cùng phiên chat.
- Chỉ rõ điểm chưa tối ưu và yêu cầu AI sửa thuật toán.
- Hướng dẫn AI chỉ kiểm tra các ước từ `2` đến `Math.sqrt(n)` thay vì đến `n - 1`.
- Sau khi tối ưu, độ phức tạp giảm từ **O(n)** xuống **O(√n)**, giúp chương trình xử lý nhanh hơn đáng kể đối với các số lớn.

Đây chính là quy trình **Đánh giá → Nhận diện lỗi → Tinh chỉnh**, đúng với kỹ thuật **Iterative Prompting** đã học trong Lesson 4.

## Tại sao phương án A không đúng?

**Phương án A:** Bỏ cuộc và tự viết lại toàn bộ mã nguồn.

Lý do:

- Không thực hiện bước đánh giá và cải thiện phản hồi của AI.
- Không tận dụng khả năng chỉnh sửa theo phản hồi nhiều vòng của AI.
- Đi ngược lại mục tiêu của Iterative Prompting là từng bước nâng cao chất lượng kết quả thông qua phản hồi liên tục.

## Tại sao phương án B không đúng?

**Phương án B:** Mở một cuộc trò chuyện mới và nhập lại prompt ban đầu.

Lý do:

- AI sẽ mất toàn bộ ngữ cảnh của cuộc hội thoại trước.
- Chỉ thay đổi cách viết (chữ hoa/chữ thường) không cung cấp thêm thông tin mới.
- Không chỉ rõ vấn đề cần sửa nên AI có thể tiếp tục tạo ra cùng một thuật toán chưa tối ưu.

## Kết luận

**Đáp án đúng: C**

Phương án C thể hiện đầy đủ tư duy của **Iterative Prompting**:

1. Đánh giá kết quả AI trả về.
2. Nhận diện chính xác điểm chưa tối ưu.
3. Tinh chỉnh prompt bằng phản hồi cụ thể để AI cải thiện lời giải.

Đây là phương pháp hiệu quả nhất vì giúp AI hiểu rõ vấn đề, giữ nguyên ngữ cảnh cuộc trò chuyện và từng bước tạo ra kết quả chính xác, tối ưu hơn thay vì bỏ cuộc hoặc bắt đầu lại từ đầu.