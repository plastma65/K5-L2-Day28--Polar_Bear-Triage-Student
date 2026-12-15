# Báo cáo cá nhân · Day 28

- MSSV: 2A202603354
- Họ và tên: Nguyễn Tiến Thịnh
- Mã nhóm và vai trò: POLAR-BEAR · P2 Trưởng phân loại

## Việc đã thực hiện

- **T1:** lấy mẫu 40 episode bằng `python -m evalkit --sample POLAR-BEAR`, ghi `ket-qua/sample40.json`: 40 episode (15 `id`, 12 `miss`, 4 `fp`, 4 `size`, 3 `cls`, 2 `yaw`) trên tổng 1009 episode v2. Đối chiếu với mẫu trong `error_triage.html` (chạy chính hàm lấy mẫu của trang trên `triage_data.js`): trùng 40/40 episode, đúng cả thứ tự.
- **T3:** đếm episode v2 bắt đầu quanh khoảng đứt (2 frame trước và 2 frame sau) so với phần còn lại: 186/45 = 4,13 episode/frame ở gần khoảng đứt so với 823/255 = 3,23 ở phần còn lại. Mật độ cao hơn khoảng 28%, nhưng tỉ lệ sót gần khoảng đứt lại thấp hơn (`ket-qua/slices.md`). Vì vậy khoảng đứt chủ yếu gây đổi ID, không gây sót.
- **T4, dẫn chặng:**
  - Gán episode 17–24: 5 MDL, 1 LBL, 1 SNS, 1 PRC. Bốn episode `id` trong phần này có ba nguyên nhân khác nhau (MDL, SNS, PRC), không gán theo loại lỗi.
  - Phản biện chéo 8/8 episode của Lâm (25–32), đề nghị đổi 3 mã (#28 SNS → MDL, #29 SNS → MDL, #30 SNS → LBL). #30 và #24 cùng một track nhãn nên phải thống nhất mã.
  - Hợp nhất 5 phần thành `ket-qua/triage.json` bằng script kiểm tự động: đúng mẫu, đủ 40/40, mỗi `evidence` có số, không xung đột mã, rà dấu hiệu gán hàng loạt. Kết quả: 40/40 episode, có số 40/40, 0 xung đột mã giữa các phần. So với đánh giá độc lập của tôi, 34/40 trùng mã; 6 episode khác được gửi lại người gán kèm phép đo, người gán giữ quyền chốt.
- **T5:** gửi Hạnh 6 ứng viên sửa nhãn kèm số đo LiDAR (track dùng một ID cho hai vật, hộp 0 điểm không có vật chắn, nhãn chép qua khoảng đứt, kích thước nhảy).
- **Soát độc lập cả 40 episode** trước khi hợp nhất, để phát hiện chỗ lệch giữa các phần và thống nhất quy tắc gán cho hộp 0 điểm (vùng quanh hộp cũng trống → SNS; xung quanh có điểm mà riêng hộp trống → LBL).
- **T6:** đưa cho Tuấn Anh bảng số episode theo nguyên nhân và các phát hiện chung:
  - v2 thu ngắn class 3;
  - nhầm class 1 → 2 tăng từ 12 lên 52 hộp;
  - nhãn chép qua khoảng đứt;
  - nhãn seq03 lệch 1 frame ở frame 22–30 (nhãn frame f khớp dự đoán frame f+1, khiến số fp nhảy từ 0 lên 34);
  - các khối frame mất điểm theo vùng (seq03 frame 38–50).

## Kiểm chứng và điều đã học

**Kết quả đã kiểm:** v2 thu ngắn có hệ thống chiều dài mọi xe class 3. Trên các hộp nhãn mà cả hai bản cùng khớp, tỉ lệ dài v2/v1 có trung vị 0,620 và lệch quá 10% ở 125/125 hộp class 3; ở class 1, 2, 4, 5 không hộp nào lệch. Kết quả này trái với tuyên bố trong báo cáo của đội mô hình rằng v2 "ổn định hơn ở xe lớn".

**Cách kiểm:**
1. Đối chiếu với đám điểm LiDAR: ở episode `size` gần xe nhất, đám điểm trải dài 10,1–11,6 m. Nhãn (11,1–12,5 m) và v1 (11,5–12,3 m) khớp với đám điểm, còn v2 chỉ dài 7,1–7,6 m.
2. Đổi lát: tính cùng tỉ lệ đó cho cả 5 class. Chỉ class 3 lệch, nên đây không phải nhiễu chung của bộ khớp.
3. Mẫu trong giao diện và mẫu của `evalkit` được sinh độc lập bằng cùng hàm băm theo mã nhóm, nên hai mẫu trùng nhau thì không lệch mẫu.

**Điều đã học:** cùng một loại lỗi có thể có nguyên nhân khác nhau. Bốn episode `id` của tôi rơi vào ba nguyên nhân: v2 mất dấu người đi bộ mà v1 giữ được (MDL), cả cung LiDAR mất điểm trong 3 frame (SNS), và nhãn bị chép qua khoảng đứt 13,5 s (PRC). Phép đo phân biệt hữu ích nhất là xem v1 có lỗi ở cùng frame không: v1 cũng lỗi thì nguyên nhân nằm ở dữ liệu, nhãn hoặc quy trình, không ở v2.

Công cụ AI: dùng để viết script kiểm, đào sâu và hợp nhất chạy cục bộ. Mọi mã nguyên nhân được đối chiếu với số đo của chính episode, và mã gợi ý tự động bị sửa ở 5/16 episode đã xem.
