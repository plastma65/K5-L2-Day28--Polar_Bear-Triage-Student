# Báo cáo gửi đội mô hình — Nhóm Polar Bear (POLAR-BEAR)

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Suy giảm recall v1 → v2 **không do nhãn là chính**: trên cùng một bộ nhãn, v2 mất 245 hộp mà v1 đã khớp và không khớp thêm hộp nào; 210/245 hộp mất (85,7%) thuộc class 5, nơi recall rơi từ 84,5% xuống 44,3%, còn class 1–4 gần như không đổi. 243/245 hộp mất có ≥ 8 điểm LiDAR, nên dấu hiệu chính là **hồi quy của mô hình trên class 5 (MDL)**, không phải cảm biến; IDSW tăng 49 → 94 và việc v2 thu ngắn xe class 3 (dài bằng 0,62 lần v1 ở 125/125 hộp) là hai lỗi mô hình riêng; phần lỗi dữ liệu có thật (nhãn seq03 lệch 1 frame, mất điểm theo vùng) ảnh hưởng như nhau tới cả hai bản.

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
| MDL | 20 (10 `id`, 4 `miss`, 3 `size`, 1 `cls`, 1 `yaw`, 1 `fp`) | 40 |
| SNS | 11 (8 `miss`, 3 `id`) | 40 |
| LBL | 6 (2 `cls`, 1 `id`, 1 `size`, 1 `yaw`, 1 `fp`) | 40 |
| PRC | 3 (2 `fp` seq03 frame 22–23, 1 `id` sau khoảng đứt) | 40 |

Không loại lỗi nào bị gán đồng loạt một mã: 15 `id` chia MDL 10 / SNS 3 / LBL 1 / PRC 1; 12 `miss` chia SNS 8 / MDL 4. Trong 245 hộp mất của v2, 15 hộp nằm trong các episode `miss` của mẫu và cả 15 thuộc episode gán MDL; các episode `miss` gán SNS đều là nơi v1 cũng sót. Mẫu được phản biện chéo (mỗi người ≥ 5 episode của người khác); ít nhất 10 mã đổi sau phản biện, mỗi lần đổi đều kèm phép đo phân biệt trong `evidence`.

Giới hạn: mẫu 40 episode (trên tổng 1009 episode v2) được lấy ưu tiên loại `id/cls/yaw/size` (15 `id`, 3 `cls`, 2 `yaw`, 4 `size`, 12 `miss`, 4 `fp`), nên tỉ lệ nguyên nhân trong mẫu **không** ngoại suy được cho cả 245 hộp mất. Phần quy cho class 5 (210/245 hộp, ≈ 3,08 điểm trên 3,59 điểm) dựa trên so cùng hộp, không dựa trên mẫu. Nhãn giống hệt giữa hai bản, nên lỗi nhãn (nếu có) làm giảm recall của **cả** v1 và v2 và không giải thích được phần chênh lệch; nó chỉ giải thích phần recall thấp chung (ví dụ sequence_03: 75,2% / 71,4%, gắn với 211 hộp nhãn 0 điểm và khối nhãn lệch 1 frame ở frame 22–30). Các lát chồng lên nhau nên không cộng phần mất ròng giữa các lát.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

12/30 thao tác. Mọi giá trị sửa lấy từ điểm LiDAR hoặc trung vị cùng class, **không** lấy theo dự đoán v2. Chuẩn so sánh: hộp class 1 ở 20–30 m có trung vị 160 điểm, chỉ 12,3% hộp có 0 điểm.

| # dòng `fixes.csv` | Thao tác | Lý do | Phép đo LiDAR |
| --- | --- | --- | --- |
| 1–5, 8 | `delete_label` 6 track ngắn (seq01 ×2, seq04 ×3, seq05 ×1), mỗi track xóa trọn 5 frame | Track ma: cả track chỉ có 5 frame và 0 điểm ở cả 5 frame dù ở 17–30 m | 0 điểm ở 5/5 frame so với chuẩn 160 điểm (568 điểm ở 10–20 m) |
| 6, 7 | `delete_label` 2 track seq05 | Nhãn trùng/đặt lệch: track hàng xóm cách 1,6 m và 4,1 m giữ toàn bộ điểm | 0 điểm ở 5/5 frame; hàng xóm 182 và 210 điểm |
| 9, 10 | `split` seq05 tại frame 23 rồi `set_size` phần mới = 4,45 × 1,81 × 1,58 | Kích thước nhãn nhảy 4,59 → 6,07 m tại frame 23 rồi giữ 5,94–6,16 m | Cỡ mới là trung vị 273 track class 1 của seq05, không phải cỡ dự đoán |
| 11 | `split` seq01 tại frame 56 | Một ID dùng cho hai vật: nhảy 4,2 m, cao 1,60 → 2,24 m | 7 điểm ở frame 53–55 so với 158 điểm ở frame 56 |
| 12 | `delete_label` seq05, 1 frame ngay sau khoảng đứt | Nhãn chép y nguyên frame trước qua khoảng đứt, vật nhảy 12,7 m ở frame kế | 3 điểm so với 10 ở frame trước; 5/5 nhãn sau khoảng đứt bị chép, so với 11/5046 ở frame thường |

Đã kiểm và **không** sửa: 1 track seq03 0 điểm ở 13 frame (vùng 20 m quanh hộp cũng trống, từ frame 51 vật có 25–31 điểm ở đúng chỗ → SNS); 3 ứng viên `set_size` có quá ít điểm hoặc đám điểm không đo được chiều dài; 1 ứng viên `set_yaw` vì quy ước hướng theo chiều chạy cần coach xác nhận. Lỗi không sửa được bằng 6 thao tác, đưa vào khuyến nghị: nhãn seq03 frame 22–30 lệch 1 frame (#5), nhãn thiếu ở nơi mô hình thấy vật rõ (1 episode `fp` trong mẫu).

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL — v2 hồi quy trên class 5 | Recall class 5: 84,5% → 44,3% (441 → 231 / 522); 210/245 hộp mất là class 5; 243/245 hộp mất có ≥ 8 điểm LiDAR; class 1–4 thay đổi ≤ 1,1 điểm | Kiểm dữ liệu huấn luyện / ánh xạ class 5 và ngưỡng score theo class của v2; huấn luyện lại hoặc giữ đầu ra class 5 của v1 | Cao |
| 2 | MDL — ID không ổn định (vấn đề riêng, không phải class 5) | IDSW 49 → 94 (+45), Frag 207 → 225 (+18); chỉ tính frame liền kề vẫn 27 → 51; +45 lần tăng đều ở hộp ≥ 8 điểm LiDAR (40/49 → 85/94), chủ yếu class 1 (+27), class 5 chỉ +7; đổi ID xuyên khoảng đứt không đổi (5 → 5) | Rà bộ liên kết track của v2 (ngưỡng ghép, giữ track khi bị che), ưu tiên class 1 | Cao |
| 3 | PRC không giải thích phần suy giảm recall chung | Tỉ lệ sót gần khoảng đứt (±2 frame) thấp hơn phần còn lại ở cả hai bản: v1 10,1% (109/1077) so với 19,5% (793/4077), v2 14,3% (154/1077) so với 22,4% (912/4077); bỏ class 5 thì recall gần khoảng đứt giữ nguyên 90,8% (884/974) ở cả hai bản | Không cần sửa xử lý khoảng đứt của mô hình v2; xem #5, #6 cho lỗi quy trình gán nhãn quanh khoảng đứt | Thấp |
| 4 | SNS — mất điểm LiDAR theo vùng và thời gian (phần lớn hộp nhãn 0 điểm) | 649/6816 hộp nhãn có 0 điểm (seq03 211/1155, seq04 232/1422); chiếm 603/1133 hộp sót của v1 và 604/1378 của v2, recall nhóm này 7,1% / 6,9% → ảnh hưởng như nhau ở hai bản, không gây chênh lệch v1 → v2. Hộp 0 điểm dồn vào các frame có ≥ 50% hộp nhãn < 30 m là 0 điểm: seq03 frame 38–50, seq04 frame 10, 13–14, seq05 frame 43; seq01, seq02 không có frame nào như vậy | Quy tắc gán: vùng quanh hộp cũng trống và vật có điểm lại ở đúng chỗ ở frame khác → SNS, giữ nhãn; vùng quanh có điểm mà riêng hộp 0 điểm → LBL. Đề nghị đội dữ liệu kiểm LiDAR ở các frame trên; báo recall kèm và không kèm hộp 0 điểm | Trung bình |
| 5 | PRC — nhãn seq03 lệch 1 frame sau khoảng đứt 21 | Ở frame 22–30, nhãn frame f khớp dự đoán frame f+1 (frame 22: 30 cặp, frame 23: 20, frame 24: 16) trong khi khớp cùng frame chỉ 0–2 cặp; trước frame 21 và từ frame 31 khớp lại cùng frame (frame 31: 11/11). Đây là nguồn chính của dự đoán không khớp ở seq03 (137/186 của v1, 144/235 của v2; precision 86,4% / 85,1%), v1 và v2 cùng lỗi → không phải mô hình, cũng không phải nhãn thiếu | Đội dữ liệu ghép lại nhãn seq03 frame 22–30 theo timestamp (dời 1 frame); kiểm bước ghép nhãn–dữ liệu sau mọi khoảng đứt. 6 thao tác sửa nhãn không sửa được lỗi này | Cao |
| 6 | PRC — nhãn bị chép qua khoảng đứt | Nhãn ở frame ngay sau khoảng đứt giống hệt frame trước (vị trí, kích thước, hướng) ở 5/5 trường hợp, so với 11/5046 ở frame thường | Quy trình gán nhãn không được nội suy/chép hộp qua khoảng đứt dữ liệu; gán lại các frame đó từ điểm LiDAR | Trung bình |
| 7 | MDL — v2 thu ngắn mọi xe class 3 | Trên các hộp class 3 cả hai bản cùng khớp, chiều dài v2/v1 trung vị 0,620 và lệch > 10% ở 125/125 hộp; class 1, 2, 4, 5 không có hiện tượng này. Recall class 3 không đổi (125/155) vì IoU vẫn ≥ 0,3, nên lỗi bị che khi chỉ nhìn recall | Kiểm đầu hồi quy kích thước / anchor của class 3 trong v2; thêm kiểm tra kích thước theo class vào thẻ đánh giá | Cao |
| 8 | MDL — v2 nhầm class 1 → 2 nhiều hơn | Trên các cặp đã khớp, nhãn class 1 bị đoán class 2: 52 hộp ở v2 so với 12 hộp ở v1; chiều 2 → 1 không đổi (29 và 29) | Kiểm ranh giới class 1/2 trong dữ liệu huấn luyện v2 | Trung bình |
| 9 | Mẫu 40 episode: MDL chiếm đa số nhưng không phải toàn bộ | 20/40 MDL, 11/40 SNS, 6/40 LBL, 3/40 PRC; 10/15 episode `id` là MDL (v1 giữ ID ở cùng frame); 8/12 episode `miss` là SNS (vùng mất điểm, v1 cũng sót) | Đội mô hình ưu tiên #1, #2, #7; đội dữ liệu xử lý #4, #5, #6. Tỉ lệ trong mẫu ưu tiên loại `id/cls/yaw/size` nên không ngoại suy ra toàn bộ 1009 episode | Trung bình |

## Recall có trọng số theo class

Trọng số: class 4 và 5 = 2, class 1–3 = 1. Lý do: class 4–5 là nhóm ít hộp hơn (1320 và 522 hộp so với 4597 hộp class 1) và bỏ sót chúng tốn kém hơn khi dùng cho downstream; bộ trọng số chọn trước khi xem kết quả theo class và dùng chung cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

So với recall thường (giảm 3,59 điểm), recall có trọng số giảm **5,42 điểm** vì phần mất dồn vào class 5. IDSW báo riêng: v1 49, v2 94 lần đổi ID.

## Quyết định: Rework (mô hình v2) — điều kiện: recall class 5 của v2 về ≥ mức v1 (84,5%, 441/522) và IDSW ≤ 49 trên cùng 5 sequence, cùng giao thức

Chi tiết trong `ket-qua/decision.md`.
