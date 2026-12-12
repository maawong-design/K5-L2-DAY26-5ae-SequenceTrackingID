# Hoàng Quang Trường — 2A202603347

TV2, nhóm 5ae, lớp L2 · 352847425+truonghoangg25@users.noreply.github.com

## Phần việc

Phụ trách frame 3–7, giữ guideline, ghi các trường hợp còn tranh luận và kiểm chéo khúc 7–11 của TV3. Bản ghi này có AI hỗ trợ tổng hợp, lọc khối, chuẩn hóa kích thước và chuẩn bị ID tạm.

## Gán tay và kiểm tra

Task CVAT 9 có 18 Track gán tay. Các keyframe bắt đầu từ frame 3 và chưa đặt Outside ở cuối đoạn. Bản gốc trong `nop_bai/p1/goc/2.json` giữ nguyên bản xuất, kể cả các Track sau xe. Khi ghép chỉ dùng bản Shape đã lọc ở `nop_bai/p1/2.json`.

| Frame | Car | Van | Truck | Pedestrian | Cyclist | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 3 | 2 | 1 | 0 | 8 | 1 | 12 |
| 4 | 2 | 1 | 0 | 7 | 1 | 11 |
| 5 | 2 | 1 | 0 | 7 | 1 | 11 |
| 6 | 2 | 1 | 0 | 7 | 1 | 11 |
| 7 | 2 | 1 | 0 | 6 | 1 | 10 |

Trong 90 lượt khối, 30 nằm sau xe, 4 tạm loại ở mép ảnh và 1 dưới ngưỡng điểm. Còn 55 Shape để trống gid. Đếm điểm cao hơn đáy 17 cm giúp giảm ảnh hưởng của nền nhưng có thể lẫn điểm vật bên cạnh.

## Phối hợp và tracking

- Hiệu chỉnh 0/12 chưa có trong task tay. Các đề xuất ghi ở `QUYET_DINH.md`, dòng 1–8.
- So khớp bằng công cụ nhóm cho 17 cảnh báo tại frame 3 và 10 tại frame 7. Một vật có thể sinh nhiều cảnh báo. Xem `KIEM_CHEO.md` cho các điểm cần hai bên thống nhất.
- Hai tệp P2 đang lưu cục bộ là bản thử trên đoạn cá nhân, gồm 12 Track và một lần nội suy ở frame 4. Outside tại frame 8 giới hạn đoạn TV2. Chờ P1 ghép và sổ ID từ TV3 trước khi chốt.

## Tự rà

Cần bổ sung các vật còn thiếu bên trái và người trong tốp phải. Điểm LiDAR vẫn có thể xuất hiện khi người đã ra ngoài ảnh. Khi rà mép ảnh cần đối chiếu cả camera và frame liền kề trước khi đặt Outside.

## Đối chiếu bổ sung có AI hỗ trợ

Bản tham khảo tách riêng trên task 14 có 16 khối ở frame 0, 12 khối ở frame 12 và 78 khối ở frame 3–7. So với bản lọc từ gán tay, có thêm 23 khối thuộc 5 vật. Hai người cạnh xe đỗ và xe xa nhất hiện trong cả năm frame. Người ở mép phải và xe tại 31 m mỗi vật có bốn frame. Task 15 có 17 Track tạm. Khi so với TV1 và TV3, số cảnh báo lần lượt là 20 và 13. Các khối bổ sung chưa được xác nhận thủ công và được lưu ngoài bộ gốc cá nhân.

### Các vị trí cần kiểm tra trước khi nhóm chốt P1

| Vật trong bản tham khảo | Frame | Tâm (x, y) đầu đoạn, m | Số điểm sau lọc nền theo thứ tự frame |
|---|---|---|---|
| Người sát hàng cây trái | 3–7 | (21,63, 8,57) | 33, 39, 46, 52, 69 |
| Người đi bên cạnh | 3–7 | (21,64, 8,02) | 38, 55, 65, 71, 88 |
| Người trong tốp bên phải | 3–6 | (12,84, −7,44) | 166, 176, 181, 185 |
| Xe đỗ gần 31 m | 3–6 | (31,13, 6,19) | 15, 11, 18, 11 |
| Xe đỗ gần 38 m | 3–7 | (37,96, 6,09) | 12, 28, 37, 41 |

Các số đếm lấy từ khối tham khảo. Khi ghép P1, dùng file Shape của TV2 ở frame 4–7. Frame 3 thuộc TV1 nên cần xử lý chênh lệch ở đó trước khi nối ID.
