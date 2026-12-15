# Báo cáo cá nhân · Day 28

- MSSV: 2A202603344
- Họ và tên: Nguyễn Đức Hạnh
- Mã nhóm và vai trò: `POLAR-BEAR` · P3 · Trưởng sửa nhãn (dẫn T5), T4 phụ trách episode 9–16 của mẫu 40

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả trong repo |
| --- | --- | --- |
| Chuẩn bị | Giải nén `student_pack/`, chạy `check_setup.py` (in “Sẵn sàng.”) và `python -m evalkit --metrics sequence_01` (v2: recall 81,2%, precision 98,0%, IDSW 25, TP 1350/1662) | — |
| T4 | Lấy mẫu 40 episode bằng `python -m evalkit --sample POLAR-BEAR` (40/1009 episode; 15 `id`, 3 `cls`, 2 `yaw`, 4 `size`, 12 `miss`, 4 `fp`), gán nguyên nhân gốc cho 8 episode vị trí 9–16 của mẫu | `triage_hanh.json` |
| T4 | Phản biện chéo 8 episode phần của Thịnh (vị trí 17–24) | mục “Phản biện chéo” dưới đây |
| T5 | Viết `ket-qua/fixes.csv`: 10 dòng (8 `delete_label`, 1 `split`, 1 `set_size`), mỗi dòng có căn cứ LiDAR | `ket-qua/fixes.csv` |
| T5 | Kiểm `fixes.csv` bằng cách mô phỏng đúng logic `checkFixRows` của `error_triage.html`: 10/10 dòng hợp lệ, dòng 9 tạo track mới 30009 gồm frame 23–25 | — |

## Căn cứ sửa nhãn (gửi Tuấn Anh ghi vào `group_report.md`)

Mỗi dòng dưới đây tương ứng số thứ tự trong `ket-qua/fixes.csv`. Ngưỡng so sánh: `support.csv` ghi số điểm LiDAR trong hộp; chuẩn class 1 ở 20–30 m của 5 sequence có trung vị 160 điểm và chỉ 12,3% hộp có 0 điểm.

| # | Thao tác | Lý do | Phép đo LiDAR |
| --- | --- | --- | --- |
| 1 | `delete_label` sequence_01 L1174 f7–11 | Track 5 frame liền nhau không có điểm nào dù ở 27 m, không có track nhãn nào khác trong 8 m | 0 điểm ở 5/5 frame; trung vị class 1 cùng khoảng cách là 160 điểm; P(5 frame đều 0) ≈ 3e-5 |
| 2 | `delete_label` sequence_01 L1414 f50–54 | Như trên, ở 21 m | 0 điểm ở 5/5 frame; chuẩn 160 điểm; P ≈ 3e-5 |
| 3 | `delete_label` sequence_04 L1201 f8–12 | Như trên, ở 20 m | 0 điểm ở 5/5 frame; chuẩn 160 điểm; P ≈ 3e-5 |
| 4 | `delete_label` sequence_04 L1347 f28–32 | Như trên, ở 17 m — khoảng cách mà hộp xe thật thường có rất nhiều điểm | 0 điểm ở 5/5 frame; chuẩn ở 10–20 m là 568 điểm; P ≈ 1e-5 |
| 5 | `delete_label` sequence_04 L1365 f34–38 | Như trên, ở 30 m | 0 điểm ở 5/5 frame; chuẩn 160 điểm; P ≈ 3e-5 |
| 6 | `delete_label` sequence_05 L1215 f9–13 | 0 điểm, trong khi track L1233 cách 1,6 m có 182 điểm → nhãn trùng/đặt lệch | 0 điểm ở 5/5 frame; hàng xóm 1,6 m giữ toàn bộ điểm |
| 7 | `delete_label` sequence_05 L1223 f10–14 | 0 điểm, trong khi L1251 cách 4,1 m có 210 điểm | 0 điểm ở 5/5 frame; hàng xóm 4,1 m giữ điểm |
| 8 | `delete_label` sequence_05 L1582 f52–56 | Như trên, ở 26 m | 0 điểm ở 5/5 frame; chuẩn 160 điểm; P ≈ 3e-5 |
| 9 | `split` sequence_05 L1305 tại f23 | Kích thước nhãn nhảy 4,59 → 6,07 m tại f23 và giữ 5,94–6,16 m tới f25, trong khi f20–22 là 4,43–4,59 m | Bước nhảy lớn nhất của tích l×w trong cửa sổ là 6,94 m²; tách để phần phình ra không làm hỏng 3 frame đầu |
| 10 | `set_size` sequence_05 L30009 (23–25) = 4,45 × 1,81 × 1,58 | Đưa phần đã tách về cỡ chuẩn của class 1, **không** lấy theo dự đoán v2 | Trung vị 273 track class 1 của sequence_05 là 4,45 × 1,81 × 1,58 m; nhãn cũ 5,94–6,16 m dài hơn 1,3 lần |

Mức tin cậy: dòng 6, 7, 9, 10 có thêm bằng chứng chéo (track hàng xóm giữ điểm, hoặc bước nhảy kích thước) nên chắc nhất. Dòng 1–5 và 8 dựa trên lập luận xác suất 0 điểm; nếu coach yêu cầu chắc chắn hơn thì nên kiểm trực tiếp trong `error_triage.html` trước khi nộp, vì `fixes.csv` chỉ được nộp một lần.

## Phản biện chéo 8 episode của Thịnh (vị trí 17–24 của mẫu)

| Episode | Tôi đồng ý / nghi vấn | Căn cứ đã kiểm |
| --- | --- | --- |
| `05-cls-L1181-6` | Nghiêng **LBL** | Nhãn class 1 nhưng dự đoán class 2; hộp hai bên gần như trùng (4,33×1,79×1,52 so với 4,33×1,78×1,52) và chỉ 15 điểm ở f6 tăng dần tới 593 ở f12. Cần nêu rõ đây là lỗi class của nhãn hay của mô hình, vì v1 và v2 cùng khớp ID 20073 |
| `02-id-L1221-24` | Đồng ý **MDL** | v2 đổi ID sang 20145 tại f24 (score 0,62) trong khi v1 giữ 20119 ổn định qua f23–25; 24 điểm ở 36,9 m là ít nhưng track dài 12 frame |
| `03-id-L1259-51` | Đồng ý **MDL** | Track nhãn dài 39 frame, 148 điểm ở 28 m; v1 và v2 đổi ID cùng frame (20246 → 20243) nên nên ghi rõ đây là bất ổn định tracker lặp lại ở cả hai bản |
| `05-id-L1206-21` | Nghi vấn, có thể **SNS** | Chỉ 9 điểm ở 27 m và cách khoảng đứt f20 đúng 1 frame; nên so mật độ episode quanh khoảng đứt trước khi chốt MDL |
| `05-id-P20265-27` | Đồng ý **MDL** | 582 điểm ở 28,9 m, score 0,99, v2 đổi 1368 → 1370 tại f27 trong khi v1 giữ 1387 |
| `05-size-L1350-24` | Đồng ý **LBL** | Nhãn 10,36 m so với dự đoán 6,4 m; bước nhảy tích l×w 8,93 m²; cách khoảng đứt f26 đúng 0 frame nên cần loại trừ PRC |
| `02-size-L1112-0` | Đồng ý **LBL** | Nhãn 12,5 m suốt 12 frame, dự đoán 7,2 m; trung vị class 3 của sequence_02 là 12,10 m nên nhãn khớp chuẩn và **mô hình** mới là bên lệch — nên xem lại mã |
| `01-cls-L1434-58` | Đồng ý **LBL** | Nhãn class 1, dự đoán class 2, hộp gần trùng (3,89×2,15×2,16 so với 4,07×2,04×2,19), 156 điểm ở 34 m |

## Kiểm chứng và điều đã học

Tôi kiểm rằng `bev_points.js` chỉ là bản hiển thị giảm mẫu: đúng 3000 điểm mỗi frame ở cả 5 sequence, và đếm điểm trong 1498 hộp nhãn của sequence_05 thì 1384 hộp lệch với `support.csv`. Vì vậy mọi bằng chứng số điểm trong báo cáo và trong `triage_hanh.json` đều lấy từ `support.csv`, còn point cloud chỉ dùng để đo phân bố không gian và khoảng cách tới điểm gần nhất.

Tôi cũng kiểm giả thuyết lệch frame nhãn/dữ liệu (PRC) bằng cách dịch frame −3…+3 và đếm tỉ lệ hộp 0 điểm: với cửa sổ f38–59 của sequence_03, shift 0 cho 0,447 và shift +1 cho 0,583, nên không có lệch frame. Đó là phép đo phân biệt tôi dùng để loại PRC khỏi `03-id-L1334-48`.

Điều đã học: một track có 0 điểm trong hộp chưa đủ kết luận là nhãn sai, vì cùng hiện tượng đó có thể do che khuất, do nhãn trùng với track bên cạnh, hoặc do vùng dữ liệu thưa. Phải so với chuẩn cùng class và cùng khoảng cách, rồi xét track hàng xóm có giữ điểm hay không mới phân biệt được ba nguyên nhân này.
