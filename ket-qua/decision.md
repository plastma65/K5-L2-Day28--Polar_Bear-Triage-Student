# Quyết định — Nhóm Polar Bear (POLAR-BEAR)

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall gộp 83,4% → 79,8% (5683 → 5438 / 6816); v2 mất 245 hộp v1 đã khớp, không được hộp nào; 210/245 là class 5 (recall class 5: 84,5% → 44,3%, 441 → 231 / 522), 243/245 có ≥ 8 điểm LiDAR; IDSW 49 → 94; chiều dài class 3 chỉ bằng 0,62 lần v1 ở 125/125 hộp; nhầm class 1 → 2 tăng 12 → 52 | Đội mô hình sửa nhánh class 5, đầu kích thước class 3 và bộ liên kết track. Release lại khi recall class 5 ≥ 84,5% (441/522), recall gộp ≥ 83,4%, IDSW ≤ 49, chiều dài class 3 lệch v1 ≤ 10%, trên cùng 5 sequence, IoU 0,3 |
| Mô hình v1 | **Release (giữ dùng)** | Recall 83,4%, precision 96,8%, IDSW 49 — mốc hiện tại tốt hơn v2 ở mọi chỉ số gộp | Dùng tiếp đến khi v2 đạt điều kiện trên |
| Bộ nhãn sequence_01–05 | **Hold** | Nhãn giống nhau giữa hai bản nên không giải thích được 245 hộp chênh lệch; mẫu 40 episode chỉ có 6/40 LBL (so với 20/40 MDL); đã sửa 12 lỗi nhãn có bằng chứng LiDAR (8 track ma 0 điểm, 1 track tách và sửa cỡ, 1 ID dùng cho hai vật, 1 nhãn chép qua khoảng đứt) | Áp `fixes.csv` (12/30 thao tác); chờ coach trả điểm khôi phục chất lượng nhãn; giữ Hold cho tới khi xử lý xong seq03 frame 22–30 và rà các frame mất điểm theo vùng |
| Bộ nhãn sequence_03 | **Rework** (frame 22–30) | Nhãn lệch 1 frame sau khoảng đứt 21: nhãn frame f khớp dự đoán frame f+1 (30, 20, 16 cặp ở frame 22, 23, 24), khớp cùng frame chỉ 0–2 cặp; đây là nguồn chính của dự đoán không khớp ở seq03 (144/235 của v2) | Đội dữ liệu ghép lại nhãn frame 22–30 theo timestamp; kiểm ghép nhãn sau mọi khoảng đứt; frame 38–50 mất điểm theo vùng → kiểm LiDAR trước khi dùng huấn luyện |
