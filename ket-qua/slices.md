# Cắt lát — Nhóm Polar Bear (POLAR-BEAR)

Recall ghi `tỉ lệ (hộp đã khớp / hộp nhãn)`. v1 và v2 dùng cùng bộ lọc trên hộp nhãn, BEV IoU ≥ 0,3. “Mất ròng” = số hộp khớp của v1 trừ v2. Bảng do `local/p1_t2_t3.py` ghi.

Toàn bộ: v1 83,4% (5683/6816), v2 79,8% (5438/6816), mất ròng 245 hộp.

## Khoảng cách

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | tâm hộp nhãn tới xe ego trên BEV | 92,3% (492/533) | 91,2% (486/533) | -1,1 điểm; mất ròng 6 hộp (2,4% của 245) |
| Khoảng cách 10–30 m | tâm hộp nhãn tới xe ego trên BEV | 86,9% (2121/2441) | 79,9% (1950/2441) | -7,0 điểm; mất ròng 171 hộp (69,8% của 245) |
| Khoảng cách 30–50 m | tâm hộp nhãn tới xe ego trên BEV | 83,2% (1985/2386) | 80,4% (1919/2386) | -2,8 điểm; mất ròng 66 hộp (26,9% của 245) |
| Khoảng cách ≥ 50 m | tâm hộp nhãn tới xe ego trên BEV | 74,5% (1085/1456) | 74,4% (1083/1456) | -0,1 điểm; mất ròng 2 hộp (0,8% của 245) |

## Class

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Class 1 | class của hộp nhãn | 82,8% (3808/4597) | 82,4% (3787/4597) | -0,5 điểm; mất ròng 21 hộp (8,6% của 245) |
| Class 2 | class của hộp nhãn | 91,0% (202/222) | 91,0% (202/222) | +0,0 điểm; mất ròng 0 hộp (0,0% của 245) |
| Class 3 | class của hộp nhãn | 80,6% (125/155) | 80,6% (125/155) | +0,0 điểm; mất ròng 0 hộp (0,0% của 245) |
| Class 4 | class của hộp nhãn | 83,9% (1107/1320) | 82,8% (1093/1320) | -1,1 điểm; mất ròng 14 hộp (5,7% của 245) |
| Class 5 | class của hộp nhãn | 84,5% (441/522) | 44,3% (231/522) | -40,2 điểm; mất ròng 210 hộp (85,7% của 245) |

## Số điểm LiDAR

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| 0 điểm trong hộp | số điểm từ `support.csv` (`src=label`) | 7,1% (46/649) | 6,9% (45/649) | -0,2 điểm; mất ròng 1 hộp (0,4% của 245) |
| 1–7 điểm | số điểm từ `support.csv` (`src=label`) | 11,3% (27/239) | 10,9% (26/239) | -0,4 điểm; mất ròng 1 hộp (0,4% của 245) |
| < 8 điểm LiDAR trong hộp | số điểm từ `support.csv` (`src=label`) | 8,2% (73/888) | 8,0% (71/888) | -0,2 điểm; mất ròng 2 hộp (0,8% của 245) |
| ≥ 8 điểm | số điểm từ `support.csv` (`src=label`) | 94,6% (5610/5928) | 90,5% (5367/5928) | -4,1 điểm; mất ròng 243 hộp (99,2% của 245) |

## Vị trí trong sequence

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Đầu sequence | chia số frame làm ba phần bằng nhau | 88,0% (2427/2758) | 83,8% (2310/2758) | -4,2 điểm; mất ròng 117 hộp (47,8% của 245) |
| Giữa sequence | chia số frame làm ba phần bằng nhau | 83,2% (1808/2174) | 79,2% (1722/2174) | -4,0 điểm; mất ròng 86 hộp (35,1% của 245) |
| Cuối sequence | chia số frame làm ba phần bằng nhau | 76,9% (1448/1884) | 74,6% (1406/1884) | -2,2 điểm; mất ròng 42 hộp (17,1% của 245) |

## Khoảng đứt dữ liệu

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Gần khoảng đứt | 2 frame trước và 2 frame sau mỗi khoảng đứt | 89,9% (968/1077) | 85,7% (923/1077) | -4,2 điểm; mất ròng 45 hộp (18,4% của 245) |
| Xa khoảng đứt | frame còn lại của các sequence có khoảng đứt | 80,5% (3284/4077) | 77,6% (3165/4077) | -2,9 điểm; mất ròng 119 hộp (48,6% của 245) |
| Gần khoảng đứt, bỏ class 5 | như trên, class khác 5 | 90,8% (884/974) | 90,8% (884/974) | +0,0 điểm; mất ròng 0 hộp (0,0% của 245) |
| Xa khoảng đứt, bỏ class 5 | như trên, class khác 5 | 80,3% (3059/3809) | 79,6% (3032/3809) | -0,7 điểm; mất ròng 27 hộp (11,0% của 245) |

## Sequence

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| sequence_01 | toàn bộ hộp nhãn của sequence | 86,1% (1431/1662) | 81,2% (1350/1662) | -4,9 điểm; mất ròng 81 hộp (33,1% của 245) |
| sequence_02 | toàn bộ hộp nhãn của sequence | 91,5% (987/1079) | 86,3% (931/1079) | -5,2 điểm; mất ròng 56 hộp (22,9% của 245) |
| sequence_03 | toàn bộ hộp nhãn của sequence | 75,2% (869/1155) | 71,4% (825/1155) | -3,8 điểm; mất ròng 44 hộp (18,0% của 245) |
| sequence_04 | toàn bộ hộp nhãn của sequence | 78,1% (1110/1422) | 75,3% (1071/1422) | -2,7 điểm; mất ròng 39 hộp (15,9% của 245) |
| sequence_05 | toàn bộ hộp nhãn của sequence | 85,8% (1286/1498) | 84,2% (1261/1498) | -1,7 điểm; mất ròng 25 hộp (10,2% của 245) |

## Lát nhóm tự chọn

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Class 5, ≥ 8 điểm, 10–50 m | đủ điểm và không quá xa, để loại trừ SNS | 95,5% (382/400) | 43,5% (174/400) | -52,0 điểm; mất ròng 208 hộp (84,9% của 245) |
| Mọi class trừ 5 | kiểm phần suy giảm còn lại khi bỏ class 5 | 83,3% (5242/6294) | 82,7% (5207/6294) | -0,6 điểm; mất ròng 35 hộp (14,3% của 245) |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Chỉ xét các lát có từ 30 hộp:

- Class 5, ≥ 8 điểm, 10–50 m: 95,5% (382/400) → 43,5% (174/400), -52,0 điểm
- Class 5: 84,5% (441/522) → 44,3% (231/522), -40,2 điểm
- Khoảng cách 10–30 m: 86,9% (2121/2441) → 79,9% (1950/2441), -7,0 điểm

Kiểm ngược: Mọi class trừ 5: 83,3% (5242/6294) → 82,7% (5207/6294), -0,6 điểm.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- 0 điểm trong hộp: 7,1% (46/649) → 6,9% (45/649), -0,2 điểm
- < 8 điểm LiDAR trong hộp: 8,2% (73/888) → 8,0% (71/888), -0,2 điểm
- 1–7 điểm: 11,3% (27/239) → 10,9% (26/239), -0,4 điểm

## Khoảng đứt có giải thích được phần suy giảm không?

Nếu PRC là nguyên nhân chính, tỉ lệ sót gần khoảng đứt phải cao hơn hẳn phần còn lại.

| Bản | Tỉ lệ sót gần khoảng đứt | Tỉ lệ sót xa khoảng đứt | Gần − xa (điểm) |
| --- | --- | --- | --- |
| v1 | 10,1% (109/1077) | 19,5% (793/4077) | -9,3 |
| v2 | 14,3% (154/1077) | 22,4% (912/4077) | -8,1 |

## IDSW tăng ở lát nào?

Mỗi ô là số lần đổi ID rơi vào lát trên tổng số lần đổi ID của bản đó.

| Lát (tại hộp nơi ID đổi) | v1 | v2 | v2 − v1 |
| --- | --- | --- | --- |
| Toàn bộ | 49 | 94 | +45 |
| ≥ 8 điểm LiDAR trong hộp | 40/49 | 85/94 | +45 |
| Gần khoảng đứt (2 frame trước và 2 frame sau) | 6/49 | 9/94 | +3 |
| Lần khớp trước và sau nằm hai bên khoảng đứt | 5/49 | 5/94 | +0 |
| Class 1 | 39/49 | 66/94 | +27 |
| Class 2 | 8/49 | 10/94 | +2 |
| Class 4 | 2/49 | 11/94 | +9 |
| Class 5 | 0/49 | 7/94 | +7 |

## Hộp nhãn 0 điểm và dự đoán không khớp theo sequence

| Sequence | Hộp nhãn 0 điểm / hộp nhãn | Hộp sót 0 điểm / tổng hộp sót, v1 | Hộp sót 0 điểm / tổng hộp sót, v2 | Dự đoán không khớp v1 | Dự đoán không khớp v2 |
| --- | --- | --- | --- | --- | --- |
| sequence_01 | 91/1662 | 86/231 | 87/312 | 19 | 28 |
| sequence_02 | 1/1079 | 1/92 | 1/148 | 0 | 10 |
| sequence_03 | 211/1155 | 202/286 | 202/330 | 137 | 144 |
| sequence_04 | 232/1422 | 209/312 | 209/351 | 15 | 28 |
| sequence_05 | 114/1498 | 105/212 | 105/237 | 15 | 25 |
| Gộp | 649/6816 | 603/1133 | 604/1378 | 186 | 235 |

## Kết luận

1. **Lát làm thay đổi kết luận là class 5.** Bỏ class 5 thì recall chỉ giảm 0,6 điểm thay vì 3,6 điểm. Class 5 đủ điểm (≥ 8) ở 10–50 m vẫn rơi từ 95,5% xuống 43,5%, nên thiếu điểm LiDAR không giải thích được. Giả thuyết chính: MDL.
2. **Khoảng đứt không giải thích được phần giảm recall.** Tỉ lệ sót gần khoảng đứt thấp hơn phần còn lại ở cả hai bản. Cả 45 hộp mất ròng gần khoảng đứt đều thuộc class 5; các class khác giữ nguyên 884/974.
3. **IDSW là vấn đề riêng.** Số lần đổi ID xuyên khoảng đứt không đổi (5 và 5), phần tăng nằm ở hộp có ≥ 8 điểm và trải trên nhiều class, chủ yếu class 1 (+27).
4. **Recall thấp chung ở sequence_03 và sequence_04 gắn với hộp nhãn 0 điểm.** Nhóm hộp này chiếm khoảng hai phần ba số hộp sót của v1 ở hai sequence đó, và cả hai bản đều sót gần như nhau. Lát này chưa phân biệt được LBL (hộp nhãn không có vật) với SNS (vật bị che hoặc ở xa). Phép đo phân biệt: xem số điểm của cùng track ở frame trước và sau; thưa dần nghiêng về SNS, 0 điểm suốt track hoặc mất đột ngột nghiêng về LBL.
5. **sequence_03 có dự đoán không khớp bất thường ở cả hai bản**: 137/186 của v1 và 144/235 của v2. Vì v1 cũng vậy, cần kiểm nhãn thiếu hoặc nhãn lệch vị trí trước khi quy cho mô hình.

Giới hạn: các lát chồng lên nhau, nên không cộng phần mất ròng giữa các bảng. Các lát chỉ ra nơi có lỗi, chưa xác nhận nguyên nhân của từng episode.
