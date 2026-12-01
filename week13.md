# Tuần 13: Trực quan hóa dữ liệu Titanic

## 1. Liên kết Google Trang tính
- [13주차 실습 - Dashboard Titanic](https://docs.google.com/spreadsheets/d/1AAEvTE58SNU5H5ohqH1GzN6BeBtW2AV9jqybnejrIlU/edit?usp=sharing)

## 2. Tóm tắt mẫu chính từ biểu đồ
Qua biểu đồ cột và bản đồ nhiệt, có thể thấy rõ tỷ lệ sống sót có sự chênh lệch lớn theo giới tính và hạng vé: hành khách nữ có tỷ lệ sống sót cao hơn hẳn nam giới ở mọi hạng vé (cao nhất là nữ hạng 1 đạt ~96.8%, thấp nhất là nam hạng 3 chỉ ~13.5%). Bên cạnh đó, biểu đồ tròn cho thấy tỷ lệ tử vong chung của toàn bộ hành khách chiếm đa số (khoảng 61.6% trên tổng số 891 người).

## 3. Bản nháp quy tắc dự đoán (v1)
- **Tên quy tắc:** Quy tắc dự đoán theo giới tính và hạng vé
- **Nội dung quy tắc:** Nếu hành khách là nữ thuộc hạng 1 hoặc hạng 2 thì dự đoán **Sống sót**; các trường hợp còn lại (nữ hạng 3 và toàn bộ nam giới) dự đoán **Tử vong**.
- **Độ chính xác ước lượng:** Khoảng 78% - 80%.
- **Bổ sung (v2):** Nếu kết hợp thêm yếu tố độ tuổi, hành khách là trẻ em (dưới 10 tuổi) ở hạng 1 và hạng 2 cũng có tỷ lệ sống sót cao và được dự đoán là **Sống sót**.
