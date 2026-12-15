# Báo cáo cá nhân · Day 28

- MSSV: 2A202603230
- Họ và tên: Trần Tuấn Anh
- Mã nhóm và vai trò: POLAR-BEAR · P4 Trưởng nhóm + Trưởng báo cáo

## Việc đã thực hiện

- **T1 (0–10′):** chia vai và phần mẫu 40 episode ngẫu nhiên bằng `random.Random("polar_bear-d28")` để ai chạy lại cũng ra cùng kết quả; viết `TEAM.md`, `plan.md` (lịch theo phút, quy tắc T4/T5, lệnh nộp).
- **T2–T3 (hỗ trợ P1):** kiểm số tái lập của nhóm khớp số công bố (recall v1 83,4% = 5683/6816, v2 79,8% = 5438/6816; IDSW 49 → 94).
- **T4 (45–90′):** phân loại episode 33–40 của mẫu (2 `fp` và 1 `miss` ở sequence_03, 5 `miss` ở các sequence khác); phản biện chéo ≥ 5 episode của P1.
- **T6 (110–135′):** viết `report/team/group_report.md` và `ket-qua/decision.md` (v2: Rework, v1: giữ dùng, bộ nhãn: Hold); tạo và push tag `fixes-d28`, `nop-d28`.
- Viết script nội bộ chỉ in số tổng hợp (recall có trọng số, so cùng hộp nhãn giữa v1 và v2, đếm nguyên nhân từ `triage.json`) để lấy số cho báo cáo.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** phần suy giảm recall dồn vào class 5. So cùng hộp nhãn giữa hai bản: v2 mất 245 hộp v1 đã khớp và không khớp thêm hộp nào; 210/245 hộp mất là class 5 (recall class 5: 84,5% → 44,3%, 441 → 231/522), 243/245 có ≥ 8 điểm LiDAR.

**Cách kiểm:**
1. Đối chiếu tổng: mất − được = 245 − 0 = 245 = TP v1 − TP v2 (5683 − 5438), nên phép so cùng hộp không bỏ sót hay đếm trùng.
2. Đối chiếu độc lập: P1 tính bằng script riêng và ra cùng số (class 5: 441/522 → 231/522; bỏ class 5 thì recall chỉ giảm 0,6 điểm, 5242 → 5207/6294).
3. Đổi một yếu tố: ở IoU 0,5 chênh lệch vẫn 3,51 điểm, nên kết luận không phụ thuộc ngưỡng.

**Điều đã học:** một chỉ số gộp che mất nơi lỗi thật sự nằm. Recall gộp chỉ giảm 3,6 điểm, nhưng cắt theo class thì một class mất 40 điểm trong khi bốn class còn lại gần như đứng yên. Vì nhãn giống hệt giữa hai bản, lỗi nhãn không thể gây ra chênh lệch v1 → v2. Kết luận “do nhãn” của đội mô hình vì vậy không đứng được nếu không so cùng hộp. Recall có trọng số (class 4–5 = 2) giảm 5,42 điểm thay vì 3,59 điểm, cho thấy nếu class 5 quan trọng thì bản v2 còn tệ hơn con số công bố.

Công cụ AI: chỉ dùng trên số tổng hợp, không đưa ảnh hay số liệu từng hộp; mọi số được kiểm lại bằng `evalkit` và bằng phép đối chiếu tổng ở trên.
