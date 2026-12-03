# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (YOLO26n, trọng số COCO).
- **Số ảnh test:** 30 ảnh.
- **Số box test:** car 76, truck 12, pedestrian 0.
- **Cách chọn 20 ảnh vòng 0:** sử dụng `python3 tools/al.py init --seed 42`. Script chọn ảnh trải đều qua các đoạn ghi, giúp tập khởi tạo có độ đa dạng thay vì chỉ tập trung vào một đoạn.
- **Quy ước gán nhãn:** áp dụng `docs/GUIDELINE.md`, không ghi nhận quy ước bổ sung riêng.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.689 | 0.714 | 0.795 | 0.753 | 0.856 | 0.521 | N/A |
| round0 | 20 | 0.643 | 0.727 | 0.818 | 0.770 | 0.879 | 0.407 | N/A |
| round1 | 35 | 0.686 | 0.737 | 0.795 | 0.765 | 0.867 | 0.505 | N/A |
| round2 | 50 | 0.698 | 0.706 | 0.818 | 0.758 | 0.873 | 0.523 | N/A |

**Cấu hình huấn luyện:** 50 epochs, imgsz=640, freeze=23, optimizer=AdamW. Các vòng sử dụng cùng weight khởi tạo `yolo26n.pt` và cùng bộ test (SHA256: `8072bf73be595165531406cae13e46ea84f7aa82ead911671351fc22389aa9de`).

AP50 đo chất lượng phát hiện ở ngưỡng IoU 0,50. mAP50 là trung bình AP50 của các lớp có ground truth trong bộ test. Pedestrian không có ground truth nên AP50 là N/A, không thể dùng chỉ số này để kết luận khả năng nhận diện pedestrian.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và uncertainty |
|---|---:|---|---|
| round1 | 15 / 15 | 35 / 14 / 3 / 13 / 16 | d19_086.jpg (0.973), d19_093.jpg (0.916), d19_129.jpg (0.904) |
| round2 | 15 / 15 | 31 / 8 / 5 / 5 / 3 | d19_121.jpg (0.868), d19_141.jpg (0.831), d19_088.jpg (0.754) |

Vòng 0 được gán nhãn từ đầu với 20 ảnh. Round 1 và Round 2 sử dụng dự đoán của model để gợi ý; người gán nhãn kiểm tra, chỉnh sửa, thêm hoặc xóa box trước khi import.

## 4. Phân tích

- **So sánh với Baseline COCO:** mAP50 tăng từ 0.689 lên 0.698 ở Round 2, chênh lệch +0.009. Đây là mức cải thiện tổng thể nhỏ, không phải cải thiện đồng đều ở mọi chỉ số.
- **Theo lớp:** AP50 car thay đổi từ 0.856 lên 0.873; AP50 truck từ 0.521 lên 0.523. Truck có AP50 thấp nhất trong các lớp đánh giá được. Pedestrian không có ground truth trong test nên không thể đánh giá AP50; model vẫn tạo dự đoán pedestrian sai.
- **Lỗi bỏ sót minh họa:** d19_024.jpg (truck). Đây là box ground truth không ghép được với dự đoán cùng lớp ở IoU >= 0.5 trong CSV.
- **Lỗi nhận nhầm minh họa:** d19_024.jpg (car, confidence 0.75). Đây là dự đoán không ghép được với ground truth cùng lớp ở IoU >= 0.5 trong CSV.
- **Khác biệt lựa chọn ảnh:** Round 0 dùng seed 42 để lấy ảnh trải đều qua các đoạn ghi. Round 1 và Round 2 do model chọn theo uncertainty, ưu tiên ảnh có dự đoán chưa chắc chắn. Ví dụ uncertainty được liệt kê ở bảng trên.

Các ví dụ lỗi được đối chiếu từ `test_predictions.csv`, chỉ gồm dự đoán có confidence từ 0.25. Đây là ví dụ minh họa, không thay thế toàn bộ phép tính AP50 trong `metrics.json`.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên chưa đại diện đầy đủ cho mọi bối cảnh, điều kiện ánh sáng, khoảng cách và mật độ giao thông. Các vòng dùng cùng bộ test nên có thể so sánh nhất quán, nhưng kết quả chưa đủ để khẳng định khả năng tổng quát hóa ngoài dữ liệu này.
- Test không có box pedestrian, vì vậy AP50 pedestrian không xác định. Việc model có dự đoán pedestrian không đồng nghĩa đã đánh giá được lớp này.
- Tôi dừng ở Round 2 theo quy trình bài lab, với tổng cộng 50 ảnh train. Nếu có thêm hai giờ, tôi sẽ kiểm tra các false positive, bổ sung dữ liệu đa dạng và cân nhắc Round 3; đồng thời xây dựng test set độc lập có đủ mẫu pedestrian và truck.
