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
| T5 | Viết `ket-qua/fixes.csv`: 12 dòng (9 `delete_label`, 2 `split`, 1 `set_size`), mỗi dòng có căn cứ LiDAR | `ket-qua/fixes.csv` |
| T5 | Kiểm `fixes.csv` bằng cách mô phỏng đúng logic `checkFixRows` của `error_triage.html`: 12/12 dòng hợp lệ, dòng 9 tạo track mới 30009 gồm frame 23–25, dòng 11 tạo track mới 30011 gồm frame 56–59 | — |
| T4 | Cập nhật `triage_hanh.json` theo phản biện của Thịnh: #14 `01-id-P20221-38` đổi MDL → **LBL**, #9 `03-id-L1334-48` đổi LBL → **SNS** (thống nhất với #19/#31 của Thịnh và quy tắc chung), sửa câu PRC ở #12, bổ sung số cho #11 và #13 | `triage_hanh.json` |
| T5 | Bỏ `delete_label` sequence_03 L1334 khỏi `fixes.csv`: đo lại theo quy tắc chung thì 20 m quanh hộp không có điểm nào ở 13 frame (vùng mất điểm → SNS), không phải nhãn đặt vào chỗ trống | `ket-qua/fixes.csv` |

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
| 11 | `split` sequence_01 L1434 tại f56 | Một ID dùng cho hai vật: f53–55 hộp 4,50 × 1,80 × 1,61 đứng yên ở 37,5 m, f56 nhảy 4,2 m sang vật khác cao 2,24 m | 7 điểm ở f53–55 (điểm gần nhất 2,0–4,3 m, không có điểm nào trong 2 m), so với 158 điểm ở f56; chiều cao 1,60 → 2,24 m |
| 12 | `delete_label` sequence_05 L1206 f20 | Nhãn f20 chép y nguyên f19 (x, y, l, w, yaw giống hệt) ngay sau khoảng đứt f20, rồi vật nhảy 12,7 m ở f21 | 3 điểm ở f20 so với 10 ở f19; trên 5 sequence, 5/5 nhãn ngay sau khoảng đứt bị chép so với 11/5046 ở frame thường |

Mức tin cậy: dòng 6, 7, 9, 10, 11 có thêm bằng chứng chéo (track hàng xóm giữ điểm, hoặc bước nhảy kích thước) nên chắc nhất. Dòng 1–5 và 8 dựa trên lập luận xác suất 0 điểm; nếu coach yêu cầu chắc chắn hơn thì nên kiểm trực tiếp trong `error_triage.html` trước khi nộp, vì `fixes.csv` chỉ được nộp một lần.

### Ứng viên đã kiểm BEV nhưng **không** đưa vào `fixes.csv`

Thịnh đề xuất thêm vài chỗ; tôi đo lại trên point cloud từng hộp trước khi ghi, và chỉ giữ lại những chỗ điểm LiDAR xác nhận:

| Ứng viên | Đề xuất ban đầu | Kết quả kiểm BEV | Kết luận |
| --- | --- | --- | --- |
| sequence_03 L1334 | `delete_label` (gợi ý lúc chiều) | 20 m quanh hộp không có điểm nào ở cả 13 frame f38–50, nhưng từ f51 có 25–31 điểm ở đúng vị trí đó (hộp đứng yên 29,2 m) | **Không xóa**: vùng mất điểm (SNS), vật có thật. Đã bỏ khỏi `fixes.csv` |
| sequence_01 L1416 | `set_size` 2,30 m (dài nhãn lật 2,29 ↔ 0,91 m) | Đám điểm trong 4 m có trục chính không ổn định (166,8°, 46,0°, 91,0°, 1,6° ở các frame liền kề) và chỉ 1–7 điểm nằm trong hộp | **Không sửa**: quá ít điểm để chốt cỡ; giữ làm khuyến nghị |
| sequence_05 L1350 | `set_size` 12,0 × 2,9 × 3,3 | `support.csv` ghi 83 và 111 điểm nhưng 0 điểm trong 10 m quanh tâm hộp → điểm được tính cho hộp nằm ở vị trí khác | **Không sửa**: không đo được chiều dài thật |
| sequence_05 L1368 | `set_size` | Đám điểm trải u ∈ [−2,8; 18,0] m ở f26, tức dài hơn hộp nhãn 10,86 m và lệch về một phía | **Không sửa**: nhãn cắt một phần đám điểm, cần xem lại cả track chứ không chỉ cỡ |
| sequence_01 L1121 | `set_yaw` +90° | Nhãn 270,4° trong khi xe chạy +y; nhưng trên toàn dữ liệu, xe class 1 chạy +y có yaw trung vị 92° (49% ở 80–100°, 33% ở 260–280°) còn xe chạy −y có trung vị 270° (97%) | **Không sửa**: quy ước yaw là theo chiều chạy, nên 270° là hợp lệ cho xe chạy −y; cần hỏi coach trước |

Điểm này quan trọng: hai ứng viên `delete_label` mà tôi tự đề xuất cho sequence_03 L1334 hoá ra là mất điểm theo vùng, đúng như Tuấn Anh cảnh báo. Quy tắc phân biệt tôi dùng: nếu **vùng quanh hộp** cũng không có điểm và vật có điểm lại ở **đúng vị trí đó** ở frame lân cận thì là SNS; nếu vùng quanh hộp có điểm mà riêng hộp 0 điểm thì là LBL.

## Phản biện chéo 8 episode của Thịnh (vị trí 17–24 của mẫu)

| Episode | Tôi đồng ý / nghi vấn | Căn cứ đã kiểm |
| --- | --- | --- |
| `05-cls-L1181-6` | Đổi sang **MDL** (trước tôi nghiêng LBL) | Nhãn class 1 ổn định 11 frame, cỡ 4,0–4,4 × 1,7–2,1 m khớp class 1; v1 cùng hộp cùng ID 20073 đoán class 1, v2 đoán class 2 ở 10/10 frame; toàn dữ liệu nhầm 1→2 tăng 12 → 52 hộp. Lỗi ở v2, không ở nhãn |
| `02-id-L1221-24` | Đồng ý **MDL** | v2 đổi ID sang 20145 tại f24 (score 0,62) trong khi v1 giữ 20119 ổn định qua f23–25; 24 điểm ở 36,9 m là ít nhưng track dài 12 frame |
| `03-id-L1259-51` | Đổi sang **SNS** (trước tôi ghi MDL) | Áp quy tắc chung của nhóm: seq03 f48–50 có 26/32 hộp < 30 m là 0 điểm (53/524 ở frame khác), cả v1 và v2 cùng sót nên đây là mất điểm theo vùng chứ không phải lỗi riêng của v2 |
| `05-id-L1206-21` | Đồng ý **PRC** (trước tôi nghi SNS) | Nhãn f20 chép y nguyên f19 ngay sau khoảng đứt f20, rồi vật nhảy 12,7 m ở f21; trên 5 sequence 5/5 nhãn sau khoảng đứt bị chép so với 11/5046 ở frame thường — đây là PRC của quy trình gán nhãn, không phải mất điểm |
| `05-id-P20265-27` | Đồng ý **MDL** | 582 điểm ở 28,9 m, score 0,99, v2 đổi 1368 → 1370 tại f27 trong khi v1 giữ 1387 |
| `05-size-L1350-24` | Đồng ý **LBL** | Nhãn 10,36 m so với dự đoán 6,4 m; bước nhảy tích l×w 8,93 m²; cách khoảng đứt f26 đúng 0 frame nên cần loại trừ PRC |
| `02-size-L1112-0` | Đồng ý **LBL** | Nhãn 12,5 m suốt 12 frame, dự đoán 7,2 m; trung vị class 3 của sequence_02 là 12,10 m nên nhãn khớp chuẩn và **mô hình** mới là bên lệch — nên xem lại mã |
| `01-cls-L1434-58` | Đồng ý **LBL** | Nhãn class 1, dự đoán class 2, hộp gần trùng (3,89×2,15×2,16 so với 4,07×2,04×2,19), 156 điểm ở 34 m |

## Kiểm chứng và điều đã học

Tôi kiểm rằng `bev_points.js` chỉ là bản hiển thị giảm mẫu: đúng 3000 điểm mỗi frame ở cả 5 sequence, và đếm điểm trong 1498 hộp nhãn của sequence_05 thì 1384 hộp lệch với `support.csv`. Vì vậy mọi bằng chứng số điểm trong báo cáo và trong `triage_hanh.json` đều lấy từ `support.csv`, còn point cloud chỉ dùng để đo phân bố không gian và khoảng cách tới điểm gần nhất.

Tôi cũng kiểm giả thuyết lệch frame nhãn/dữ liệu (PRC) bằng cách dịch frame −3…+3 và đếm tỉ lệ hộp 0 điểm: với cửa sổ f38–59 của sequence_03, shift 0 cho 0,447 và shift +1 cho 0,583, nên không có lệch frame. Nhưng phép đo đó chỉ loại được PRC, không tách được LBL khỏi SNS: sau phản biện của Thịnh tôi đo thêm vùng 20 m quanh hộp và thấy cả vùng trống ở 13 frame, rồi vật có điểm lại ở đúng vị trí đó từ f51, nên `03-id-L1334-48` phải là **SNS** chứ không phải LBL.

Điều đã học: một track có 0 điểm trong hộp chưa đủ kết luận là nhãn sai, vì cùng hiện tượng đó có thể do che khuất, do nhãn trùng với track bên cạnh, hoặc do vùng dữ liệu thưa. Phải so với chuẩn cùng class và cùng khoảng cách, rồi xét track hàng xóm có giữ điểm hay không mới phân biệt được ba nguyên nhân này. Và khi Thịnh nêu lập luận ngược lại, phép đo đúng là bán kính rộng quanh hộp chứ không chỉ số điểm trong hộp.
