# Kế hoạch nhóm Polar Bear · Day 28 Phân loại lỗi mô hình 3D theo nguyên nhân gốc

- Lớp: L2 · Repo: https://github.com/plastma65/K5-L2-Day28--Polar_Bear-Triage-Student · Mã nhóm: `POLAR-BEAR` (giữ nguyên đến lúc nộp)
- Lead: Trần Tuấn Anh (`plastma65`) · Nhóm **5 người** (cùng nhóm Day 27).
- Câu hỏi của bài: recall v2 giảm 83,4% → 79,8%, IDSW 49 → 94. Đội mô hình đổ cho **nhãn**. Nhóm là đội đánh giá độc lập: tái lập số, cắt lát, gán `MDL / LBL / SNS / PRC` cho mẫu 40 episode, sửa ≤ 30 thao tác nhãn, rồi quyết định Release / Hold / Rework.
- **Bảo mật (RULES):** `student_pack/` không commit, không gửi qua chat, không chụp màn hình BEV/bản đồ nhiệt vào slide, báo cáo hay Zalo. Báo cáo chỉ ghi số tổng hợp. AI chỉ dùng khi coach cho phép và chỉ trên số tổng hợp; ghi cách nhóm kiểm lại gợi ý.

## 1. Chia việc ngẫu nhiên

Ai chạy lại cũng ra đúng kết quả:

```python
import random
mem = ['Tran Tuan Anh', 'Doan Tung Lam', 'Nguyen Duc Hanh', 'Hoang Manh Hung', 'Nguyen Tien Thinh']
r = random.Random('polar_bear-d28')
roles = mem[:]; r.shuffle(roles)   # P1..P5
part  = mem[:]; r.shuffle(part)    # phần mẫu 40: ep 1–8, 9–16, 17–24, 25–32, 33–40
```

Kết quả: `roles = [Hùng, Thịnh, Hạnh, Tuấn Anh, Lâm]`, `part = [Hùng, Hạnh, Thịnh, Lâm, Tuấn Anh]`.

| Bí danh | Thành viên | GitHub | Vai | Episode T4 (thứ tự trong `sample40.json`) | File làm chủ (chỉ người này sửa) |
| --- | --- | --- | --- | --- | --- |
| P1 | Hoàng Mạnh Hùng | `hung096849` | **Trưởng đánh giá** (dẫn T2–T3) | 1–8 | `ket-qua/metrics_repro.md`, `ket-qua/slices.md` |
| P2 | Nguyễn Tiến Thịnh | `thinhnguyen83205` | **Trưởng phân loại** (dẫn T4) | 17–24 | `ket-qua/triage.json`, `ket-qua/sample40.json` |
| P3 | Nguyễn Đức Hạnh | `duchanhdev` | **Trưởng sửa nhãn** (dẫn T5) | 9–16 | `ket-qua/fixes.csv` |
| P4 | Trần Tuấn Anh | `plastma65` | **Trưởng nhóm + Trưởng báo cáo** (dẫn T6) | 33–40 | `TEAM.md`, `plan.md`, `report/team/group_report.md`, `ket-qua/decision.md`, tag `fixes-d28`, `nop-d28` |
| P5 | Doãn Tùng Lâm | `doantunglam` | **Điều phối** (cả buổi) | 25–32 | `ket-qua/present.pdf` (5 slide); kiểm mốc, tên tệp, bảo mật |

Mỗi người luôn làm thêm: `report/team/<MSSV>_<HoTen>.md` (chép từ `templates/individual_report.md`) và exit ticket 3 câu (`templates/exit_ticket.md`, gửi kênh coach ở phút 175–180).

**Phản biện chéo T4 (≥ 5 episode/người, theo vòng):** Hùng xem phần Hạnh → Hạnh xem phần Thịnh → Thịnh xem phần Lâm → Lâm xem phần Tuấn Anh → Tuấn Anh xem phần Hùng.

## 2. Chuẩn bị (mỗi người, trước giờ lab)

1. Nhận lời mời collaborator trên GitHub, rồi clone và cài:
   ```powershell
   git clone https://github.com/plastma65/K5-L2-Day28--Polar_Bear-Triage-Student.git
   cd K5-L2-Day28--Polar_Bear-Triage-Student
   python -m pip install -r requirements.txt
   ```
2. Đầu buổi coach phát `student_pack` → giải nén để `student_pack/` nằm **ngay trong gốc repo**, cạnh `error_triage.html` (đã nằm trong `.gitignore`). Kiểm:
   ```powershell
   python check_setup.py
   python -m evalkit --metrics sequence_01
   ```
   Phải in “Sẵn sàng.” Nếu báo tệp lạ ngoài danh sách phát → **dừng, báo lead + coach**.
   Nếu terminal báo lỗi `UnicodeEncodeError` khi in tiếng Việt, chạy trước: `$env:PYTHONIOENCODING = "utf-8"`.
3. Mở `error_triage.html` bằng trình duyệt, nhập mã `POLAR-BEAR`, bấm **Lấy mẫu 40 episode**. Ghi chú lưu trong localStorage của trình duyệt → **xuất `triage.json` thường xuyên**, đừng xóa dữ liệu trình duyệt.

## 3. Lịch theo phút (buổi 180′)

Hai mốc cứng: **phút 110** (commit `ket-qua/fixes.csv` → tag `fixes-d28`, nộp **một lần**) và **phút 135** (tag `nop-d28`).

| Phút | Chặng | P1 Hùng | P2 Thịnh | P3 Hạnh | P4 Tuấn Anh (Lead) | P5 Lâm |
| --- | --- | --- | --- | --- | --- | --- |
| **0–10** | **T1** Nhóm, vai, mã | `check_setup.py` | Lấy mẫu trong `error_triage.html`, so với `evalkit --sample` | `check_setup.py`, xem thẻ 4 (bảng sửa nhãn) | Push `TEAM.md` + `plan.md` | Bật đồng hồ, nhắc mốc |
| **10–30** | **T2** Tái lập số liệu | Chạy `--metrics all --v1` và `--metrics all`, điền `metrics_repro.md` (v1, v2, gộp + theo seq, tử/mẫu); thử `--iou 0.5`, `--consecutive-idsw` để giải thích chênh lệch | Xem bản đồ nhiệt (thẻ 2) seq01–05, ghi giả thuyết hình dạng | Xem episode `size/yaw/cls` dài cả track (ứng viên LBL) | Soát số Hùng: mỗi tỉ lệ có a/b chưa? Chạy recall có trọng số (mục 6) | Nháp slide 1 (giả thuyết, phương pháp) + slide 2 |
| **30–45** | **T3** Cắt lát, thời gian | `slices.md` ≥ 4 lát: khoảng cách, class, < 8 điểm, gần khoảng đứt (+1 lát tự chọn), mỗi ô a/b cho v1 và v2 | Đếm episode quanh khoảng đứt (2 frame) so với phần còn lại | Như trên | Nháp `decision.md` | Slide 3 (các lát) |
| **45–90** | **T4** Phân loại 40 episode | Gán ep 1–8; phản biện ≥ 5 ep của Hạnh | **Gán ep 17–24; nhập 5 tệp, xử lý trùng/xung đột, kiểm “Đã gán 40/40”, “có số 40/40”**; xuất `triage.json` + `sample40.json` | Gán ep 9–16; phản biện ≥ 5 ep của Thịnh; đẩy track LBL sang thẻ 4 | Gán ep 33–40; phản biện ≥ 5 ep của Hùng | Gán ep 25–32; phản biện ≥ 5 ep của Tuấn Anh |
| **≈ 88–90** | **Mốc** | | Gửi `triage.json`, `sample40.json` qua kênh nội bộ coach thông báo; push vào `ket-qua/` | | | Nhắc mốc |
| **90–110** | **T5** Sửa nhãn | Đọc lại lát để kiểm căn cứ sửa | Hỗ trợ Hạnh: danh sách track LBL kèm số | **`fixes.csv` ≤ 30 thao tác**, kiểm bảng từ trên xuống, mỗi dòng có bằng chứng LiDAR (số điểm, khoảng cách), **không sửa cho khớp v2** | Ghi “Căn cứ sửa nhãn” vào `group_report.md`; **phút 110: commit `fixes.csv` → tag `fixes-d28` → push** | Kiểm tag trên GitHub |
| **110–135** | **T6** Báo cáo, quyết định | Báo cáo cá nhân | Báo cáo cá nhân; số episode theo nguyên nhân cho báo cáo | Báo cáo cá nhân | **`group_report.md`** (1 trang) + **`decision.md`**; **phút 135: commit → tag `nop-d28` → push** | **`present.pdf` 5 slide**; báo cáo cá nhân |
| **135–175** | Trình bày 6′ + chất vấn 2′ | Trả lời số tái lập, lát | Trả lời phân loại | Trả lời sửa nhãn | Trả lời quyết định | Trình bày |
| **175–180** | Exit ticket | Mỗi người tự làm và gửi | | | | |

## 4. Quy tắc T4 (phần nặng điểm nhất: 30/100)

- **Bằng chứng trước, mã sau.** Mỗi `evidence` có **ít nhất một con số** (số điểm LiDAR trung vị/nhỏ nhất, khoảng cách, tốc độ, gần khoảng đứt, score, số episode khác cùng frame). Nút “Chèn số liệu” chỉ là bản nháp → sửa thành câu có lập luận.
- **Không gán hàng loạt theo loại lỗi** (ví dụ mọi `id` = MDL) → bị trừ điểm.
- Gợi ý hình dạng (không phải đáp án):
  - `MDL`: vật gần, đủ điểm, nhãn ổn định mà v2 vẫn sót / đổi ID; **v1 không lỗi ở cùng frame** (`python -m evalkit --episodes sequence_0N --v1`).
  - `LBL`: kích thước/hướng/class của nhãn nhảy hoặc sai suốt track; hộp nhãn 0 điểm; `fp` dài ổn định trên vật có thật (nhãn thiếu).
  - `SNS`: rất ít điểm (< ~8), xa, bị che, điểm thưa dần.
  - `PRC`: nhiều track lỗi cùng lúc ngay quanh khoảng đứt; lệch frame nhãn/dữ liệu; v1 cũng lỗi đúng các frame đó.
- Hai giả thuyết cùng khớp → chọn **mã tạm**, ghi cả hai và **phép đo phân biệt** trong `evidence`.
- Mỗi người xuất phần mình thành `triage_<ten>.json` (không commit, `*.json` ngoài `ket-qua/triage.json` đã bị ignore) và gửi **Thịnh** qua kênh nội bộ lớp duyệt. Chỉ Thịnh nhập vào bản nhóm và xuất bản cuối.

## 5. Quy tắc T5 (sửa nhãn)

- Chỉ sửa lỗi nhãn mà **điểm LiDAR** cho thấy rõ; thao tác: `delete_label`, `set_size`, `set_yaw`, `set_class`, `merge`, `split`.
- Tối đa **30 dòng**; nộp **một lần**. Sau `split` kiểm lại ID ở các dòng sau. Sửa mọi dòng báo lỗi trước khi xuất.
- Mỗi thao tác có 1 dòng căn cứ (số thứ tự dòng, lý do, phép đo LiDAR) → Hạnh gửi Tuấn Anh để ghi vào `group_report.md`.
- Lỗi nhãn không sửa được bằng 6 thao tác → ghi thành khuyến nghị trong báo cáo.

## 6. Lệnh chính (PowerShell, từ gốc repo)

```powershell
# T2 (P1)
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --consecutive-idsw

# T4 (P2) — mẫu phải trùng với error_triage.html
python -m evalkit --sample POLAR-BEAR
python -m evalkit --episodes sequence_01          # liệt kê episode v2
python -m evalkit --episodes sequence_01 --v1     # so v1 cùng frame

# T6 (P4) — recall có trọng số + quy phần chênh lệch (chỉ in số tổng hợp)
python local/p4_report_numbers.py
```

## 7. Nộp bài (chỉ stage đúng đường dẫn)

```powershell
git status --short
git add TEAM.md plan.md ket-qua/metrics_repro.md ket-qua/slices.md ket-qua/triage.json ket-qua/sample40.json ket-qua/fixes.csv ket-qua/decision.md ket-qua/present.pdf report/team/
git diff --cached --name-only
```

Phút 110: `git tag fixes-d28` → `git push origin fixes-d28`. Phút 135: `git tag nop-d28` → `git push origin nop-d28` → `git push origin HEAD`. Sau đó **mỗi người tự nộp URL repo lên LMS**.

## 8. Điểm cộng (nếu dư giờ)

`ket-qua/cvat_features.md` (+4): ≥ 5 tính năng CVAT, mỗi tính năng gắn với seq/track/episode kèm số. Phần B (+6) chỉ làm nếu T1–T6 đã xong.
