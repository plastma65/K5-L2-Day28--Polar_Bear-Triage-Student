# Báo cáo cá nhân · Day 28

- MSSV: 2A202603227
- Họ và tên: Doãn Tùng Lâm
- Mã nhóm và vai trò: POLAR-BEAR · P5 Điều phối

## Việc đã thực hiện

- **Điều phối:** nhắc mốc phút 90, 110, 135 và kiểm tiến độ hồ sơ trên repo nhóm (`TEAM.md`, `ket-qua/`, `report/team/`, tag `fixes-d28`, `nop-d28`). Giữ quy tắc bảo mật: `student_pack/` nằm ngoài Git (`.gitignore`), slide và báo cáo chỉ dùng số tổng hợp. (TODO: ghi giờ thực tế tag lên GitHub)
- **T4, episode 25–32 của mẫu POLAR-BEAR:** đã gán mã nguyên nhân kèm bằng chứng có số cho cả 8 episode (LBL 2, MDL 3, SNS 2, PRC 1; xem bảng dưới). Đã đối chiếu từng episode trong `error_triage.html` và chốt mã; phần của tôi nằm trong `ket-qua/triage.json` sau khi Thịnh hợp nhất. (TODO: xác nhận khi `triage.json` lên repo)
- **T4, phản biện chéo:** (TODO: số episode của Trần Tuấn Anh, 33–40, đã xem và số ý kiến khác nhau; chưa làm)
- **T6:** slide 6 (điểm cộng, `cvat_features.md`) đã dựng; `ket-qua/present.pdf` 5 slide. (TODO: cập nhật khi xuất file cuối)

| Episode | Mã | Số chính |
| --- | --- | --- |
| 05-fp-P20034-7 | LBL | 2952 điểm trong hộp dự đoán ở 7 m, không có nhãn; v1 cũng báo |
| 02-miss-L1189-9 | MDL | 57 điểm ở 23 m, v1 không bỏ sót |
| 01-miss-L1237-21 | MDL | 65,5 điểm ở 20,3 m, v1 không bỏ sót |
| 02-miss-L1103-2 | SNS | 17 điểm ở 55,4 m |
| 04-fp-P20284-53 | MDL | hộp dự đoán 0 điểm, score 0,43 |
| 01-miss-L1434-53 | SNS | 7 điểm ở 37,5 m, v1 cũng bỏ sót |
| 04-miss-L1227-13 | LBL | hộp nhãn 0 điểm ở 14,2 m trong 11 frame |
| 03-miss-L1194-18 | PRC | sát khoảng đứt frame 21; 15,2 so với 8,2 episode/frame |

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** chạy `python -m evalkit --metrics all --v1` và `--metrics all` cho ra recall 83,4% (5683/6816) → 79,8% (5438/6816) và IDSW 49 → 94, khớp thẻ báo cáo của đội mô hình.
- **Điều đã học:** một episode miss chỉ coi là lỗi mới của v2 khi v1 không miss cùng track và cùng frame. Trong 8 episode của tôi, 2 episode miss (01-miss-L1434-53, 04-miss-L1227-13) và 1 episode fp (05-fp-P20034-7) cũng xuất hiện ở v1, nên nguyên nhân nằm ở nhãn hoặc dữ liệu chứ không phải thoái lui của v2. Episode 02-miss-L1103-2 (17 điểm ở 55,4 m) chọn SNS, nhưng v1 không miss nên MDL còn khả năng; phép đo cần làm thêm là so điểm và score v1 ở frame 2–4.
