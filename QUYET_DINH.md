# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | 0 và 3, tốp bên phải | Car hay nhiều người? | TV2 đề xuất tách từng Pedestrian, tính cả ba lô. Ở frame 3 ảnh có 5 người, bản tay TV2 có 4, TV1 đặt 1 Car. Cần bổ sung người ở y ≈ −7,4 m và thống nhất với TV1. | TV2 |
| 2 | 0 và 12, người sau xe | Có giữ cụm đủ điểm phía sau? | Chỉ lấy vật thấy trong ảnh, cách xe tối đa 40 m và có ít nhất 10 điểm. Áp dụng cho 6 Track sau xe ở 3–7. Chưa có bản hiệu chỉnh tay 0/12 của TV2. | TV2 |
| 3 | 3–7, xe có quảng cáo giữa đường | Có thuộc Van? | Đề xuất loại xe buýt lớn ngoài 5 lớp. Van xanh đi ngược chiều là vật riêng. Chờ TV1 xác nhận. | TV2 |
| 4 | 3–7, làn trái | Gán xe đạp thế nào? | Một Cyclist gồm người đang ngồi và xe. Lấy kích thước ở frame 7 vì khối frame 3 chỉ dài 0,91 m. Bỏ xe dựng không người. | TV2 |
| 5 | 4, người gần (20,7 m, −9,3 m) | Có nối qua frame 4? | Khối tay có 3 điểm sau lọc nền. Bỏ ở P1. P2 tạm giữ ID 8 với Occluded, khối nội suy có 5 điểm. Cần phân biệt điểm nền trước khi kết luận che hoàn toàn. | TV2 |
| 6 | 7, xe đỗ gần (24,3 m, 6,2 m) | Car hay Van? | TV2 tạm giữ Car theo dáng MPV, TV3 chọn Van. Đánh dấu uncertain, chờ xác nhận xe chở người hay xe hàng. | TV2 |
| 7 | 3–7 và 12, mép phải | Khi nào dừng Track? | Còn thấy một phần thì giữ kích thước và bật truncated. Người ở y ≈ −8,3 m tạm dừng từ frame 5. Đối chiếu lại với TV3 ở frame 7. | TV2 |
| 8 | 3–7, hàng xe trái | Còn thiếu gì? | Rà hai người tại x ≈ 21,6–22,7 m và hai xe xa ở 31 và 38 m. Chỉ thêm khi xác nhận được thân vật trong ảnh và đủ điểm của chính vật. | TV2 |

Các đề xuất TV2 chưa phải quyết định chung. Hiệu chỉnh 0/12 còn chờ đối chiếu độc lập.

## Đối chiếu hiệu chỉnh của TV2

Số lượng dưới đây tính từ các file P1 hiện có. Cột TV2 là bản AI hỗ trợ để đối chiếu riêng, chưa có kết quả gán tay độc lập tại hai frame này.

| Frame | TV1 | TV2 hỗ trợ | TV3 | TV4 | Cần thống nhất |
|---|---:|---:|---:|---:|---|
| 0 | 6 | 16 | 14 | — | Tách 5 người bên phải, phân biệt người ngồi trên xe đạp với xe dựng. Rà xe đỗ xa ở 31 và 38 m. |
| 12 | — | 12 | 19 | 18 | Loại người phía sau xe và người ra hẳn khỏi ảnh. Phân biệt xe thùng xanh với xe buýt giữa đường. |

Dấu gạch ngang chỉ frame không có trong file đang đối chiếu. TV5 chưa có file. Khi chốt cần xem cùng ảnh và từng cụm điểm, tránh chọn theo số đông.
