# Quyết định — Nhóm Polar Bear (POLAR-BEAR)

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall gộp 83,4% → 79,8% (5683 → 5438 / 6816); v2 mất 245 hộp v1 đã khớp, không được hộp nào; 210/245 là class 5 (recall class 5: 84,5% → 44,3%, 441 → 231 / 522), 243/245 có ≥ 8 điểm LiDAR; IDSW 49 → 94 | Đội mô hình sửa nhánh class 5 và bộ liên kết track. Release lại khi recall class 5 ≥ 84,5% (441/522), recall gộp ≥ 83,4%, IDSW ≤ 49 trên cùng 5 sequence, IoU 0,3 |
| Mô hình v1 | **Release (giữ dùng)** | Recall 83,4%, precision 96,8%, IDSW 49 — mốc hiện tại tốt hơn v2 ở mọi chỉ số gộp | Dùng tiếp đến khi v2 đạt điều kiện trên |
| Bộ nhãn sequence_01–05 | **Hold** | Nhãn giống nhau giữa hai bản nên không giải thích được 245 hộp chênh lệch; lỗi nhãn trong mẫu: … / 40 episode LBL | Áp `fixes.csv` (…/30 thao tác); chờ coach trả điểm khôi phục chất lượng nhãn |
| Bộ nhãn sequence_03 | **Hold** | Recall thấp ở cả hai bản (v1 75,2%, v2 71,4%) và precision thấp (86,4% / 85,1%) → khả năng có vấn đề nhãn hoặc dữ liệu chung, không phải v2 | Đo số hộp nhãn 0 điểm LiDAR và số `fp` dài ổn định ở seq03; rà lại track LBL trước khi dùng để huấn luyện |
