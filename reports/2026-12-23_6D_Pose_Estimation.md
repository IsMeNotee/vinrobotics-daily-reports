# Report tìm hiểu: 6D Pose Estimation cho Object

Hôm nay em tìm hiểu về bài toán **6D Pose Estimation cho vật thể** và tổng hợp lại những phần em đã hiểu như sau:

## 1. Hiểu chung về bài toán
* Em hiểu **6D Pose Estimation** là bài toán giúp AI nhìn qua camera rồi xác định chính xác **vị trí** và **hướng xoay** của một vật thể cứng trong không gian 3D.
* Khác với 2D Object Detection chỉ khoanh được khung chữ nhật trên ảnh (không biết vật ở xa hay gần, đang đứng hay nằm), 6D Pose cung cấp đủ thông tin để máy móc có thể tương tác vật lý với đồ vật (ví dụ: cánh tay robot biết hướng quai cốc để gắp trúng).
* **Lưu ý về hệ tọa độ:** 6 thông số đầu ra là tính **so với gốc tọa độ của camera**. Nếu muốn cánh tay robot vươn ra gắp đồ, hệ thống cần thêm bước quy đổi (calibration) từ hệ tọa độ camera sang hệ tọa độ cánh tay robot.

## 2. 6 thông số (6 bậc tự do)
Em chia 6 thông số thành 2 nhóm tách biệt: **3 số vị trí** (làm vật đổi chỗ đứng, đo bằng cm/m từ tâm ống kính camera) và **3 số góc xoay** (vật đứng im tại chỗ, tự xoay đổi hướng, đo bằng độ).

| Nhóm | Thông số | Em hiểu cơ bản |
| :--- | :--- | :--- |
| **Vị trí (Tịnh tiến)** | **Trái / Phải (X)** | Độ lệch ngang của vật so với đường ngắm thẳng từ tâm ống kính (chính giữa là 0). |
| | **Cao / Thấp (Y)** | Độ lệch cao/thấp của vật so với tâm ống kính. |
| | **Gần / Xa (Z)** | Khoảng cách từ ống kính đến vật. |
| **Góc xoay** | **Chúi / Ngửa (Pitch)** | Nghiêng vật về phía trước hoặc ngả ra sau (giống gật đầu). |
| | **Nghiêng / Lật (Roll)** | Nghiêng vật sang hai bên hông hoặc lật úp (giống nghiêng đầu sang vai). |
| | **Xoay ngang (Yaw)** | Giữ nguyên vị trí tâm vật, xoay tròn tại chỗ để đổi hướng mặt (giống lắc đầu). |

* **Điểm em đã phân biệt rõ:** *Trái/Phải (X)* là dịch chuyển cả vật sang vị trí khác (hướng mặt giữ nguyên), còn *Xoay ngang (Yaw)* là giữ vật đứng yên một chỗ rồi xoay hướng mặt.

## 3. Vấn đề sai lệch khoảng cách & Camera đo độ sâu (RGB-D)
* Nếu chỉ dùng ảnh màu 2D bình thường, AI dễ bị nhầm giữa kích thước và khoảng cách (ví dụ vật nhỏ đặt sát camera trông to bằng vật thật ở xa).
* Để khắc phục, thực tế thường dùng thêm **camera đo độ sâu (RGB-D)** để đo trực tiếp khoảng cách từ ống kính tới từng điểm trên vật. Em có tìm hiểu qua 3 cơ chế phổ biến:
  * **Stereo vision:** Dùng 2 ống kính lệch nhau (như 2 mắt người) để tính khoảng cách dựa trên độ lệch hình ảnh.
  * **Time of Flight (ToF):** Bắn tia hồng ngoại và đo thời gian tia dội ngược lại.
  * **Structured light:** Chiếu lưới tia hồng ngoại lên vật và đo độ biến dạng của lưới.
* **Hạn chế:** Các loại dùng hồng ngoại dễ bị nhiễu hoặc sai số khi gặp vật **trong suốt** (kính, chai nhựa) hoặc **bề mặt kim loại bóng/phản quang**.

## 4. Cách AI dự đoán 6D Pose từ ảnh
Em nắm được 3 hướng chính để AI đoán ra 6 thông số này:
1. **Train từ dữ liệu lớn (Supervised Learning):** Đưa vào nhiều ảnh chụp vật thể ở đủ mọi góc độ, khoảng cách, ánh sáng và tình huống bị che khuất (kèm nhãn 6 thông số chuẩn) để AI học và tự đoán trên ảnh mới. Vì gán nhãn tay tốn công nên thực tế thường kết hợp thêm ảnh giả lập (synthetic data) từ file 3D.
2. **Khớp mô hình 3D lên ảnh thật (Render-and-Compare):** Khi có sẵn file 3D của vật, AI giữ cố định ảnh 2D thật từ camera rồi tự xoay/dịch chuyển mô hình 3D ảo cho đến khi viền khớp khít lên vật trong ảnh. Cách này hay ở chỗ có thể đoán được cả vật thể mới chưa từng train.
3. **Chấm điểm mốc suy ngược:** AI xác định các điểm góc/mốc đặc trưng của vật trên ảnh 2D rồi từ hình dáng, độ co giãn của chúng suy ngược ra vị trí và góc xoay 3D.

---
*Trên đây là những nội dung chính em đã tìm hiểu và nắm được trong buổi hôm nay. Nếu có chỗ nào em hiểu chưa chính xác hoặc cần tìm hiểu sâu thêm (như các mô hình cụ thể hay thước đo đánh giá), chị góp ý giúp em với ạ.*