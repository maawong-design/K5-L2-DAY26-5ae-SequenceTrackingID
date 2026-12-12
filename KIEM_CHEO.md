# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | 3 → 4 | 11–16 | Xe thùng màu xanh, (31.5, 3.4) | Gán `Car`; ảnh camera là xe thùng kín → `Van` (GUIDELINE mục 1). Bên 3 gán `Van` ở frame gối 11. | Chưa |
| P1 | 3 → 4 | 11–16 | 4 Pedestrian phía sau xe ghi hình (x ≈ −10 và −20) | Nằm sau xe (x < 0), không thấy trong ảnh camera nhìn phía trước → không gán. Bên 3 cũng mắc lỗi này ở frame 7–11 và đã xóa. | Chưa |
| P1 | 3 → 4 | 11 | Xe đỗ bên trái, (24.5, 6.1) | Bên 3 đổi thành `Van` sau khi soi ảnh, bên 4 gán `Car`. Chiều dài lệch 24% (vượt ngưỡng 15%). Hai bên chốt chung một lớp và một kích thước. | Chưa |
| P1 | 3 → 4 | 11 | Pedestrian ở x ≈ 15 và x ≈ 32 | Chiều dài lệch 20–60% so với bên 3 (bên 4 khoảng 0,5–0,6 m, sát mẫu 0,6 m; bên 3 khoảng 0,8–1,0 m) → bên 3 thu theo bên 4. | Chưa |
| P1 | 3 → 4 | 11–16 | Xe buýt ở (32.4, 6.4) | Bên 4 gán `Car`, nhưng soi ảnh và point cloud thì đây là xe buýt, không thuộc 5 lớp của GUIDELINE → không gán (cần ghi vào `QUYET_DINH.md`). Bên 3 không gán vật này. | Chưa |
