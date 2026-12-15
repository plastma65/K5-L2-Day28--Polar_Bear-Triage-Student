# Báo cáo cá nhân · Day 28

- MSSV: 2A202603227
- Họ và tên: Doãn Tùng Lâm
- Mã nhóm và vai trò: POLAR-BEAR · P5 Điều phối

## Việc đã thực hiện

- **Điều phối:** nhắc mốc phút 90, 110, 135 và kiểm tiến độ hồ sơ trên repo nhóm (`TEAM.md`, `ket-qua/`, `report/team/`, tag `fixes-d28`, `nop-d28`). Giữ quy tắc bảo mật: `student_pack/` nằm ngoài Git (`.gitignore`), slide và báo cáo chỉ dùng số tổng hợp. Đã kiểm tag `fixes-d28` có trên GitHub (commit `25690a1`, 23:44 ngày 15/12); tag `nop-d28` chưa kiểm vì chưa có. (TODO: bổ sung khi `nop-d28` lên)
- **T4, episode 25–32 của mẫu POLAR-BEAR:** đã gán mã nguyên nhân kèm bằng chứng có số cho cả 8 episode (LBL 1, MDL 5, SNS 2, PRC 0; xem bảng dưới). Đã đối chiếu từng episode trong `error_triage.html` và chốt mã; phần của tôi đã được Thịnh hợp nhất vào `ket-qua/triage.json` (40/40).
- **T4, phản biện chéo:** xem 5 episode của Trần Tuấn Anh (33, 35, 36, 37, 40), đồng ý cả 5 mã. Góp ý: ep 33 và 35 kiểm lại được khối nhãn lệch 1 frame ở seq03 (frame 22: 2 cặp cùng frame so với 30 cặp f+1); ep 36 nên ghi khoảng cách 20,8 → 71,6 m thay vì 20,8 m; ep 37 nên thêm giả thuyết LBL vì yaw nhãn nhảy 173,2°. Cùng phép kiểm vùng trống cho thấy ep 31 của tôi nên là SNS chứ không phải LBL, nên tôi đã đổi.
- **T6:** `ket-qua/present.pdf` gồm 5 slide chính (giả thuyết và phương pháp, tái lập số liệu, lát, nguyên nhân gốc và sửa nhãn, quyết định) và slide 6 điểm cộng (`cvat_features.md`), chỉ dùng chữ và số tổng hợp, không ảnh BEV hay bản đồ nhiệt. Dựng bằng `local/build_present.py` (không nộp).

| Episode | Mã | Số chính |
| --- | --- | --- |
| 05-fp-P20034-7 | LBL | 2952 điểm trong hộp dự đoán ở 7 m, không có nhãn; v1 cũng báo |
| 02-miss-L1189-9 | MDL | 57 điểm ở 23 m, v1 không bỏ sót |
| 01-miss-L1237-21 | MDL | 65,5 điểm ở 20,3 m, v1 không bỏ sót |
| 02-miss-L1103-2 | MDL | v1 khớp cả 3 frame (IoU 0,56 / 0,94 / 0,79) với 12–23 điểm ở 62,8 → 47,7 m, v2 bỏ sót |
| 04-fp-P20284-53 | MDL | hộp dự đoán 0 điểm, score 0,43 |
| 01-miss-L1434-53 | SNS | 7 điểm ở 37,5 m, v1 cũng bỏ sót |
| 04-miss-L1227-13 | SNS | hộp nhãn 0 điểm 11 frame ở 14,2 m rồi 231 điểm ở frame 25; 6–11 nhãn gần cũng 0 điểm ở frame 17–23; v1 cũng bỏ sót |
| 03-miss-L1194-18 | MDL | 59 / 17 / 92 điểm ở 17–22 m; v1 khớp 3/3 frame (IoU 0,74 / 0,92 / 0,81), v2 bỏ sót; nhãn khớp cùng frame nên không phải lệch frame |

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** chạy `python -m evalkit --metrics all --v1` và `--metrics all` cho ra recall 83,4% (5683/6816) → 79,8% (5438/6816) và IDSW 49 → 94, khớp thẻ báo cáo của đội mô hình.
- **Điều đã học:** một episode miss chỉ coi là lỗi mới của v2 khi v1 không miss cùng track và cùng frame, và phải so từng frame chứ không chỉ nhìn gần khoảng đứt. Ba episode của tôi (25, 30, 31) cũng xuất hiện ở v1 nên nguyên nhân nằm ở nhãn hoặc dữ liệu. Ngược lại, ep 28 và 32 ban đầu tôi gán SNS và PRC, nhưng v1 khớp đủ 3/3 frame trên cùng dữ liệu nên đổi sang MDL; ep 31 nhìn lại phép kiểm vùng trống thì là SNS, không phải LBL. Thịnh phản biện đã giúp phát hiện hai chỗ này.

- **Công cụ AI:** dùng Claude (coach cho phép), chỉ trên số tổng hợp từ `evalkit` và `student_pack/`, không đưa ảnh hay số liệu từng hộp ra ngoài. AI hỗ trợ tính số đo cho episode 25–32 và 33–40, soạn nháp mã kèm câu bằng chứng, dựng `present.pdf`. Cách kiểm lại: tôi xem từng episode trong `error_triage.html` trước khi chốt mã; các số đo AI đưa ra được đối chiếu với `evalkit` và `slices.md`; hai mã bị Thịnh phản biện (ep 28, 32) được kiểm lại từng frame v1 so với v2 rồi mới đổi. Mã cuối cùng và lập luận do tôi chốt.
