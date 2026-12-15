# Tái lập số liệu — Nhóm Polar Bear (POLAR-BEAR)

Lệnh đã chạy:

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --iou 0.5 [--v1]
python -m evalkit --metrics all --consecutive-idsw [--v1]
```

Bảng do `local/p1_t2_t3.py` ghi, dùng chính các hàm của `evalkit`.

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | +0,0 điểm | 5683 / 6816 | Khớp, cùng giao thức |
| Recall | v2 | 79,8% | 79,8% | +0,0 điểm | 5438 / 6816 | Khớp, cùng giao thức |
| Precision | v1 | 96,8% | 96,8% | +0,0 điểm | 5683 / 5869 | Khớp, cùng giao thức |
| Precision | v2 | 95,9% | 95,9% | +0,0 điểm | 5438 / 5673 | Khớp, cùng giao thức |
| IDSW | v1 | 49 | 49 | +0 | 49 sự kiện (đổi pred ID so với lần khớp gần nhất) | Khớp, cùng giao thức |
| IDSW | v2 | 94 | 94 | +0 | 94 sự kiện (đổi pred ID so với lần khớp gần nhất) | Khớp, cùng giao thức |
| Frag | v1 | 207 | 207 | +0 | 207 sự kiện (số đoạn khớp − 1, cộng theo track) | Khớp, cùng giao thức |
| Frag | v2 | 225 | 225 | +0 | 225 sự kiện (số đoạn khớp − 1, cộng theo track) | Khớp, cùng giao thức |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% (1431/1662) | 98,7% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% (987/1079) | 100,0% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% (869/1155) | 86,4% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% (1110/1422) | 98,7% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% (1286/1498) | 98,8% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% (1350/1662) | 98,0% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% (931/1079) | 98,9% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% (825/1155) | 85,1% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% (1071/1422) | 97,5% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% (1261/1498) | 98,1% (1261/1286) | 16 | 43 |

## Độ nhạy với giao thức

| Cách đo | Recall v1 | Recall v2 | v2 − v1 (điểm) | IDSW v1 | IDSW v2 |
| --- | --- | --- | --- | --- | --- |
| IoU 0,3 (công bố) | 83,4% (5683/6816) | 79,8% (5438/6816) | -3,59 | 49 | 94 |
| IoU 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | -3,51 | 48 | 92 |
| IoU 0,3, IDSW chỉ tính frame liền kề | 83,4% (5683/6816) | 79,8% (5438/6816) | -3,59 | 27 | 51 |

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3.
- Cách khớp: tham lam theo từng frame, cặp IoU cao nhất nhận trước.
- Có xét class không: không.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia.
- Số không khớp công bố: không có.
