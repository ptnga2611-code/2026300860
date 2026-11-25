# Tuần 12: Phân tích Tỷ lệ Sống sót Titanic bằng Pivot Table

## 1. Đường liên kết Google Trang tính
- [Xem bài làm Google Sheets tại đây](https://docs.google.com/spreadsheets/d/1AAEvTE58SNU5H5ohqH1GzN6BeBtW2AV9jqybnejrIlU/edit?usp=sharing)

## 2. 3 phát hiện mẫu quan trọng từ Pivot Table
- **Mẫu 1 (Theo giới tính):** Trong nhóm sống sót (`Survived = 1`), nữ giới chiếm khoảng **68,13%**, trong khi nam giới chỉ chiếm **31,87%**. Điều này cho thấy nữ giới có tỷ lệ sống sót cao hơn rõ rệt.
- **Mẫu 2 (Theo hạng vé trong nhóm tử vong):** Trong nhóm tử vong (`Survived = 0`), hành khách Hạng 3 chiếm tới **67,76%**, còn Hạng 1 chỉ chiếm **14,57%**. Hành khách hạng vé thấp chịu thiệt hại nặng nề nhất.
- **Mẫu 3 (Lợi thế của Hạng 1):** Dù Hạng 1 chỉ chiếm **24,24%** tổng số hành khách trên tàu, nhưng lại chiếm tới **39,77%** trong nhóm người sống sót, chứng tỏ hành khách Hạng 1 có lợi thế ưu tiên cao hơn.

## 3. Kiểm tra chứng minh chéo bằng COUNTIFS
- **Kết quả kiểm tra:** Đã kiểm chứng thành công (Trùng khớp hoàn toàn với Pivot Table).
- **Chi tiết đối chiếu (Ví dụ: Nữ, Hạng 1):**
  - Tổng số hành khách Nữ + Hạng 1 (`=COUNTIFS(E:E, "female", C:C, 1)`): **94 người**
  - Số hành khách Nữ + Hạng 1 + Sống sót (`=COUNTIFS(E:E, "female", C:C, 1, B:B, 1)`): **91 người**
  - Tỷ lệ sống sót tính bằng công thức (`91 / 94`): **96,81%** (khớp với bảng tổng hợp `생존율 요약`).
*Cập nhật kiểm tra lần 2.*
