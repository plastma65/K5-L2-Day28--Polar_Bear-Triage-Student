# Báo cáo gửi đội mô hình — Nhóm Polar Bear (POLAR-BEAR)

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Suy giảm recall v1 → v2 **không do nhãn là chính**: trên cùng một bộ nhãn, v2 mất 245 hộp mà v1 đã khớp và không khớp thêm hộp nào; 210/245 hộp mất (85,7%) thuộc class 5, nơi recall rơi từ 84,5% xuống 44,3%, còn class 1–4 gần như không đổi. 243/245 hộp mất có ≥ 8 điểm LiDAR, nên dấu hiệu chính là **hồi quy của mô hình trên class 5 (MDL)**, không phải cảm biến; IDSW tăng 49 → 94 cần xử lý riêng.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816 hộp nhãn), v2 = 79,8% (5438 / 6816 hộp nhãn). Chênh lệch = 3,59 điểm phần trăm (245 hộp). Số tái lập khớp đúng số đội mô hình công bố (xem `ket-qua/metrics_repro.md`); ở IoU 0,5 chênh lệch vẫn là 3,51 điểm, nên kết luận không nhạy với ngưỡng. Cắt lát (`ket-qua/slices.md`): bỏ class 5 thì recall chỉ giảm 0,6 điểm (5242 → 5207 / 6294); class 5 đủ điểm (≥ 8) ở 10–50 m rơi 95,5% → 43,5% (382 → 174 / 400).

So cùng hộp và frame giữa hai bản (cùng `labels.csv`, cùng cách khớp):

| Nhóm hộp | Số hộp |
| --- | --- |
| v1 khớp, v2 sót (mất) | 245 |
| v1 sót, v2 khớp (được) | 0 |
| Ròng = TP v1 − TP v2 | 245 |
| Trong 245 hộp mất: class 5 | 210 (85,7%) |
| Trong 245 hộp mất: ≥ 8 điểm LiDAR | 243 (99,2%) |
| Trong 245 hộp mất: gần khoảng đứt dữ liệu (±1 frame) | 45 (18,4%) |
| Trong 245 hộp mất: cách xe 10–50 m | 237 (96,7%) |

Recall theo class (v1 → v2): class 1 82,8% → 82,4% (3808 → 3787 / 4597); class 2 91,0% → 91,0% (202 / 222); class 3 80,6% → 80,6% (125 / 155); class 4 83,9% → 82,8% (1107 → 1093 / 1320); **class 5 84,5% → 44,3% (441 → 231 / 522)**.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | … | 40 |
| LBL | … | 40 |
| SNS | … | 40 |
| PRC | … | 40 |

Giới hạn: mẫu 40 episode (trên tổng 1009 episode v2) được lấy ưu tiên loại `id/cls/yaw/size` (15 `id`, 3 `cls`, 2 `yaw`, 4 `size`, 12 `miss`, 4 `fp`), nên tỉ lệ nguyên nhân trong mẫu **không** ngoại suy được cho cả 245 hộp mất. Phần quy cho class 5 (210/245 hộp, ≈ 3,08 điểm trên 3,59 điểm) dựa trên so cùng hộp, không dựa trên mẫu. Nhãn giống hệt giữa hai bản, nên lỗi nhãn (nếu có) làm giảm recall của **cả** v1 và v2 và không giải thích được phần chênh lệch; nó chỉ giải thích phần recall thấp chung (ví dụ sequence_03: 75,2% / 71,4%, gắn với 211 hộp nhãn 0 điểm). Các lát chồng lên nhau nên không cộng phần mất ròng giữa các lát.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

| # dòng `fixes.csv` | Thao tác | Lý do | Phép đo LiDAR |
| --- | --- | --- | --- |
| … | | | |

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL — v2 hồi quy trên class 5 | Recall class 5: 84,5% → 44,3% (441 → 231 / 522); 210/245 hộp mất là class 5; 243/245 hộp mất có ≥ 8 điểm LiDAR; class 1–4 thay đổi ≤ 1,1 điểm | Kiểm dữ liệu huấn luyện / ánh xạ class 5 và ngưỡng score theo class của v2; huấn luyện lại hoặc giữ đầu ra class 5 của v1 | Cao |
| 2 | MDL — ID không ổn định (vấn đề riêng, không phải class 5) | IDSW 49 → 94 (+45), Frag 207 → 225 (+18); chỉ tính frame liền kề vẫn 27 → 51; +45 lần tăng đều ở hộp ≥ 8 điểm LiDAR (40/49 → 85/94), chủ yếu class 1 (+27), class 5 chỉ +7; đổi ID xuyên khoảng đứt không đổi (5 → 5) | Rà bộ liên kết track của v2 (ngưỡng ghép, giữ track khi bị che), ưu tiên class 1 | Cao |
| 3 | PRC bị bác bỏ là nguyên nhân chính | Tỉ lệ sót gần khoảng đứt (±2 frame) thấp hơn phần còn lại ở cả hai bản: v1 10,1% (109/1077) so với 19,5% (793/4077), v2 14,3% (154/1077) so với 22,4% (912/4077); bỏ class 5 thì recall gần khoảng đứt giữ nguyên 90,8% (884/974) ở cả hai bản | Không cần sửa quy trình xử lý khoảng đứt cho bản v2; vẫn ghi lại khoảng đứt của seq02–05 trong thẻ dữ liệu | Thấp |
| 4 | LBL hoặc SNS (chưa phân biệt) — hộp nhãn 0 điểm LiDAR | 649/6816 hộp nhãn có 0 điểm (seq03 211/1155, seq04 232/1422); chiếm 603/1133 hộp sót của v1 và 604/1378 của v2, recall nhóm này 7,1% / 6,9%; ảnh hưởng như nhau ở hai bản nên không gây ra chênh lệch v1 → v2 | Rà nhóm hộp 0 điểm: 0 điểm suốt track hoặc mất đột ngột → xóa/sửa nhãn (LBL); điểm thưa dần theo khoảng cách hoặc bị che → giữ nhãn, ghi SNS; báo cáo recall kèm và không kèm hộp 0 điểm | Trung bình |
| 5 | Cần kiểm nhãn thiếu ở sequence_03 | Dự đoán không khớp ở seq03 chiếm 137/186 (v1) và 144/235 (v2); precision seq03 chỉ 86,4% / 85,1% so với ≥ 97,5% ở các sequence khác | Kiểm các `fp` dài, ổn định ở seq03 (nhãn thiếu hoặc lệch vị trí) trước khi quy cho mô hình | Trung bình |
| 6 | … (từ mẫu 40 episode sau khi gộp `triage.json`) | … | … | … |

## Recall có trọng số theo class

Trọng số: class 4 và 5 = 2, class 1–3 = 1. Lý do: class 4–5 là nhóm ít hộp hơn (1320 và 522 hộp so với 4597 hộp class 1) và bỏ sót chúng tốn kém hơn khi dùng cho downstream; bộ trọng số chọn trước khi xem kết quả theo class và dùng chung cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

So với recall thường (giảm 3,59 điểm), recall có trọng số giảm **5,42 điểm** vì phần mất dồn vào class 5. IDSW báo riêng: v1 49, v2 94 lần đổi ID.

## Quyết định: Rework (mô hình v2) — điều kiện: recall class 5 của v2 về ≥ mức v1 (84,5%, 441/522) và IDSW ≤ 49 trên cùng 5 sequence, cùng giao thức

Chi tiết trong `ket-qua/decision.md`.
