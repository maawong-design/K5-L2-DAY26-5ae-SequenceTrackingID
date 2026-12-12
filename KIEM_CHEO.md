# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 3 → 4 | 11–16 | Xe thùng màu xanh, (31.5, 3.4) | Gán `Car`; ảnh camera là xe thùng kín → `Van` (GUIDELINE mục 1). Bên 3 gán `Van` ở frame gối 11. | Chưa |
| P1 | 3 → 4 | 11–16 | 4 Pedestrian phía sau xe ghi hình (x ≈ −10 và −20) | Nằm sau xe (x < 0), không thấy trong ảnh camera nhìn phía trước → không gán. Bên 3 cũng mắc lỗi này ở frame 7–11 và đã xóa. | Chưa |
| P1 | 3 → 4 | 11 | Xe đỗ bên trái, (24.5, 6.1) | Bên 3 đổi thành `Van` sau khi soi ảnh, bên 4 gán `Car`. Chiều dài lệch 24% (vượt ngưỡng 15%). Hai bên chốt chung một lớp và một kích thước. | Chưa |
| P1 | 3 → 4 | 11 | Pedestrian ở x ≈ 15 và x ≈ 32 | Chiều dài lệch 20–60% so với bên 3 (bên 4 khoảng 0,5–0,6 m, sát mẫu 0,6 m; bên 3 khoảng 0,8–1,0 m) → bên 3 thu theo bên 4. | Chưa |
| P1 | 3 → 4 | 11–16 | Xe buýt ở (32.4, 6.4) | Bên 4 gán `Car`, nhưng soi ảnh và point cloud thì đây là xe buýt, không thuộc 5 lớp của GUIDELINE → không gán (cần ghi vào `QUYET_DINH.md`). Bên 3 không gán vật này. | Chưa |
| P1 | 2 → 3 | 7 | Hai người bên phải ở y ≈ −7,4 và −8,3 m | TV3 có thêm hai khối. Ảnh chỉ còn thấy ba người trong tốp gần. Rà thời điểm ra khỏi ảnh. | Chờ TV3 |
| P1 | 2 → 3 | 7 | Xe ở (24,3 m, 6,2 m) | TV2 chọn Car, TV3 chọn Van. Dài 4,77 và 4,00 m. | Chờ thống nhất |
| P1 | 2 → 3 | 7 | Sáu người ở x ≈ 14 và 34 m | Mỗi khối lệch trên 15% ở ít nhất một chiều. Đối chiếu ba hình chiếu, chú ý người đeo ba lô. | Chờ hai bên |
| P1 | 2 → 3 | 7–11 | Che khuất | Cả 62 khối TV3 đều có occlusion=0. Rà người đi sát nhau và cột bên phải. | Chờ TV3 |
| P1 | TV2 tự rà | 3–7 | 6 Track sau xe và Cyclist | Lọc 30 lượt khối sau xe, dùng kích thước Cyclist ở frame 7 cho cả đoạn. | Đã sửa bản làm việc |
| P1 | TV2 đối chiếu TV1 | 3 | Tốp phải, người bên trái và xe đỗ | Tốp phải khác lớp, TV2 thiếu người phía trái, xe đỗ 24 m ngược hướng. Frame gối do TV1 đóng góp khi ghép. | Chờ TV1 và TV2 |
| P1 | TV2 đối chiếu TV3 | 7 | Hai người ở x ≈ 22,7 m và xe ở x ≈ 38 m | Bản tham khảo AI có thêm ba khối ở hàng xe trái. Đối chiếu với ảnh trước khi chấp nhận. | Chờ xác nhận |
