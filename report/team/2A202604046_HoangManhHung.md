# Báo cáo cá nhân · Day 28

- MSSV: 2A202604046
- Họ và tên: Hoàng Mạnh Hùng
- Mã nhóm và vai trò: POLAR-BEAR · P1 Trưởng đánh giá

## Việc đã thực hiện

- T2: tái lập số liệu v1 và v2, gộp và theo sequence, thử IoU 0,5 và cách đếm IDSW chỉ ở frame liền kề. Kết quả: `ket-qua/metrics_repro.md`.
- T3: cắt lát theo khoảng cách, class, số điểm LiDAR, vị trí trong sequence, khoảng đứt và sequence. Kết quả: `ket-qua/slices.md`.
- T4: gán nguyên nhân gốc cho episode 1–8 của mẫu. Mã nháp và câu bằng chứng nháp do bộ quy tắc tự động đưa ra (AI viết, chạy trên máy cá nhân). Đã xem lại đủ 8/8 episode trên BEV; giữ 8 mã nháp, đổi 0.

## Kiểm chứng và điều đã học

- Kết quả đã kiểm: recall gộp v1 83,4% (5683/6816) và v2 79,8% (5438/6816) khớp số công bố; precision, IDSW và Frag cũng khớp.
- Cách kiểm: đối chiếu bảng với đầu ra `python -m evalkit --metrics all [--v1]` và thẻ báo cáo của đội mô hình.
- Công cụ AI: dùng (coach cho phép) để viết script tổng hợp số và soạn nháp nhận xét, chỉ trên số tổng hợp. Script được chạy thử trên dữ liệu giả có đáp án biết trước, rồi đối chiếu với `evalkit` trên gói thật. Khi nhờ AI góp ý exit ticket, bản nháp có nhắc vài mã episode kèm số đo. Phần góp ý của AI được kiểm lại bằng số đếm tổng hợp từ `evalkit`.
- Điều đã học: một chỉ số gộp có thể che mất nơi lỗi thật sự nằm. Recall gộp giảm 3,6 điểm trông như v2 kém đi đều khắp, nhưng khi cắt theo class thì 210/245 hộp mất thuộc class 5; bỏ class 5, recall chỉ giảm 0,6 điểm. Cắt lát cũng giúp bác bỏ giả thuyết: tỉ lệ sót gần khoảng đứt thấp hơn phần còn lại ở cả hai bản, nên khoảng đứt không giải thích được phần suy giảm.
