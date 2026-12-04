# Nhóm Day 20 — Phân công thực hiện

- **Level:** L2.
- **Hình thức:** nhóm 5 người.
- **Nhóm trưởng:** Nguyễn Gia Huy.
- **Số nhóm:** 15.
- **Mã nhóm thống nhất dùng cho script và tên XML:** `N15` — lead đã xác nhận có thể dùng định dạng `N15` hoặc `015`; nhóm chọn `N15` và dùng nhất quán. Không chạy lại bằng `015` vì sẽ cho kết quả phân clip khác.
- **Repo nộp bài:** `K5-L2-DAY20-NguyenGiaHuy-SVM`.
- **Hạn nộp:** trước 23:59 giờ Việt Nam cùng ngày lab, trừ khi Coach thông báo khác.
- **Tài khoản GitHub:** đã điền đủ 5 tài khoản trong bảng dưới đây; mỗi thành viên kiểm tra lại tài khoản của mình. MSSV gửi qua kênh riêng của lớp, không đưa lên fork public.

Đây là kế hoạch phân công, không phải số liệu hay xác nhận công việc đã hoàn thành. Tên clip thật chỉ được xác định bằng `submission/session.md` do lệnh `session assign` tạo từ mã nhóm, session code và pool của Coach. Không tự chọn clip thay thế.

**Trạng thái phân clip:** chưa tạo `submission/session.md`. Lead đã nhận mã phiên và CSV metadata gồm 30 clip, nhưng máy hiện chưa có `data/pool.txt` chuẩn và bộ video trong `data/clips/`. Link trong metadata trỏ tới video YouTube nguồn kèm mốc thời gian; chưa phải link tải clip 10 giây đã xử lý. Lead cần nhận pool và bộ clip của Coach trước khi chạy phân clip; không tự lấy các dòng đầu metadata làm clip được giao.

**Việc có thể làm ngay sau khi pull:** cả 5 người kiểm tra tài khoản GitHub trong bảng, chạy kiểm tra máy theo README và đọc các quy tắc bên dưới. Huy nhận pool/bộ clip và nguồn pre-label từ Coach; Khải chuẩn bị chạy các script bằng `--help`; Khánh, Việt và Minh xem taxonomy và thao tác Track mode. Bảng clip cụ thể sẽ được Huy cập nhật sau khi có session; các annotator chờ bảng này trước khi tạo task gán nhãn. Chỉ lead cần chạy phân clip, các thành viên dùng cùng `submission/session.md`.

## 1. Thành viên và trách nhiệm

| Thành viên | Tài khoản GitHub | Bí danh XML | Vai vòng 1 → vòng 2 | Phần việc chịu trách nhiệm |
|---|---|---|---|---|
| Nguyễn Quốc Khánh | kanzh24 | `khanh` | Annotator A → Annotator A, sau đó kiểm chéo | Gán overlap độc lập ở v0 và v1; phụ trách clip riêng 1–2; sau khi xuất v1 và đo IAA, kiểm 2 clip riêng của Việt. |
| Nguyễn Quốc Việt | nguyenquocviet1002 | `viet` | Annotator B, đầu mối pre-label → Annotator B, sau đó kiểm chéo | Gán overlap độc lập ở v0 và v1; phụ trách clip riêng 3–4; review pre-label trên 1 clip riêng được phân có nguồn Coach cấp; sau khi xuất v1 và đo IAA, kiểm 2 clip riêng của Minh. |
| Đoàn Quang Minh | doanquangminh14 | `minh` | Annotator C → Annotator C, sau đó kiểm chéo | Gán overlap độc lập ở v0 và v1; phụ trách clip riêng 5–6; sau khi xuất v1 và đo IAA, kiểm 2 clip riêng của Khánh. |
| Mai Quang Khải | twilightzone2914 | `khai` | Reviewer / QA → Reviewer / QA, chủ trì phân xử | Chạy báo cáo pre-label, kiểm track và IAA 2 vòng; tạo team-gold sau khi đủ v1 độc lập; tổng hợp và đối chiếu QC với XML; tạo báo cáo Gold. |
| Nguyễn Gia Huy | VamosHuiJia | `huy` | Lead, Data lead, Guideline owner → Lead, kiểm chéo và đóng gói | Nhận dữ liệu/mã nhóm; tạo session; quản lý guideline, edge cases, CR và changelog; kiểm mẫu overlap team-gold; tổng hợp memo, metadata, slide và gói nộp. |

Ba annotator giữ nguyên người và bí danh từ v0 sang v1. Chỉ chuyển sang kiểm chéo và phân xử sau khi đã lưu các bản v1 độc lập và đo IAA. Bí danh `team-gold` dành riêng cho bản phân xử, không đại diện cho một annotator.

## 2. Chia clip và mẫu QC

Huy điền cột mã clip từ `submission/session.md` trước khi giao việc. “Riêng 1–6” là thứ tự clip riêng trong session, không phải tên file `clip_01`–`clip_06`.

| Clip theo session | Mã clip thật | Người gán | Người kiểm sau vòng 2 | Mục tiêu mẫu QC |
|---|---|---|---|---:|
| Overlap | CHỜ SESSION | Khánh, Việt, Minh — 3 task độc lập | Huy kiểm bản team-gold do Khải chủ trì phân xử | 10 |
| Riêng 1 | CHỜ SESSION | Khánh | Minh | 10 |
| Riêng 2 | CHỜ SESSION | Khánh | Minh | 10 |
| Riêng 3 | CHỜ SESSION | Việt | Khánh | 10 |
| Riêng 4 | CHỜ SESSION | Việt | Khánh | 10 |
| Riêng 5 | CHỜ SESSION | Minh | Việt | 10 |
| Riêng 6 | CHỜ SESSION | Minh | Việt | 10 |

- **Kế hoạch QC: 70 nhãn phân biệt**, không phải số đã kiểm. Yêu cầu bài là ít nhất 60 nhãn hợp lệ, có mẫu ở mọi clip bắt buộc có nhãn.
- Lấy mẫu ở đầu, giữa và cuối clip. Nếu clip ít nhãn, lấy theo số thực có và bù từ clip bắt buộc khác. Clip có 0 nhãn phải được mở lại trong CVAT để xác nhận.
- Dùng XML cuối của clip riêng và XML team-gold của overlap. Mỗi nhãn xác định bởi `clip,frame,track_id` trong đúng XML nguồn.
- Một nhãn có nhiều lỗi có thể có nhiều dòng, nhưng vẫn chỉ tính 1 nhãn đã kiểm. Giữ cùng `label_id` cho các dòng của nhãn đó.
- Hai clip stretch là tùy chọn, không tính vào mẫu QC bắt buộc.

## 3. Thứ tự thực hiện và bàn giao

| Bước | Người chủ trì | Việc và điều kiện bàn giao |
|---|---|---|
| 0. Setup và session | Huy; cả nhóm kiểm máy | Nhận mã nhóm, session code, pool clip, `pool.txt`, nguồn pre-label và kênh CR từ Coach. Chạy setup/selftest; tạo `submission/session.md`; điền bảng clip. Không gán trước khi phiên bắt đầu. |
| 1. Guideline v0 — 20 phút | Huy; cả 5 người góp ý | Chọn 4–5 lớp có trong clip và dùng cùng phạm vi ở cả 2 vòng; viết 5 quy tắc có Rule ID; thử 3 frame; ghi ít nhất 3 ca khó ban đầu. Xuất guideline v0 tối đa 1 trang PDF. |
| 2. Pre-label — 20 phút | Việt review; Khải chạy báo cáo | Dùng 1 clip riêng được phân có nguồn Coach cấp. Review tối đa 10 track đầu theo ID; giữ XML gốc, xuất XML đã sửa và ghi ID đã review từ XML gốc. Đo accept/edit/delete và missed; giải thích tối đa 3 ví dụ missed thực tế. |
| 3. Vòng 1 — 35 phút | Khánh, Việt, Minh | Gán overlap độc lập theo v0, xuất 3 XML vào `cvat_export/v0/` trước khi trao đổi ở Task 5; tiếp tục clip riêng. Không chia sẻ bản overlap để người khác chép nhãn. |
| 4. IAA v0 — 20 phút | Khải | Chạy IAA trên 3 bản overlap v0. Dùng bảng số liệu để xác định ca cần xem; ghi bằng chứng clip/frame cho phần trao đổi ở Task 5, tối đa 3 bất đồng thực tế. |
| 5. Triage và guideline v1 — 20 phút | Huy; cả nhóm phân tích | Hoàn thiện ít nhất 5 ca khó; gửi ít nhất 3 CR theo kênh Coach. Theo dõi để có ít nhất 1 CR được duyệt theo rubric. Chỉ áp dụng CR đã duyệt; xuất guideline v1 và changelog. |
| 6a. Vòng 2 và IAA | Khánh, Việt, Minh; Khải đo | Cùng 3 annotator gán theo quy tắc đang có hiệu lực; xuất overlap v1 độc lập và đủ 6 clip riêng cuối. Khải tạo báo cáo IAA 2 vòng trước khi kiểm chéo/phân xử. |
| 6b. Team-gold, kiểm chéo và QA | Khải; Huy và 3 annotator kiểm theo bảng | Khải tạo task mới cho overlap đủ 50 frame, đối chiếu các bản v1 và phân xử. Xuất team-gold; lấy mẫu QC; xác nhận cảnh báo track trên CVAT; tạo Gold report. Task 6 có tổng thời lượng hướng dẫn 25 phút. |
| 7. Trình bày và đóng gói | Huy tổng hợp; cả nhóm cung cấp nội dung | Hoàn thiện 5 slide, memo và metadata; mỗi người trả lời 3 câu exit ticket, nhóm trả lời 3 câu retro hoặc điền form Coach. Kiểm toàn bộ hồ sơ trước khi push. |

Mỗi annotator ghi lại ca khó gặp thực tế trong lúc làm: clip, frame, XML/track ID, mô tả và Rule ID. Có thể chuẩn bị 2 ca ứng viên/người để nhóm chọn và hoàn thiện ít nhất 5 ca; không tạo ca giả để đủ số lượng.

## 4. Tệp phụ trách và tiêu chí hoàn thành

Các đường dẫn dưới đây nằm trong `submission/`, trừ `TEAM.md` ở thư mục gốc.

| Tệp / thư mục | Người phụ trách | Tiêu chí bàn giao |
|---|---|---|
| `TEAM.md`, `session.md` | Huy | Đủ 5 tài khoản GitHub và phân công; session đúng mã nhóm và pool, giữ nguyên nội dung script tạo. |
| `guideline_v0.pdf`, `guideline_v1.pdf` | Huy; cả nhóm góp ý | V0 tối đa 1 trang; 4–5 lớp và lý do chọn; 5 quy tắc có Rule ID. V1 chỉ áp dụng CR đã duyệt. |
| `changelog.md`, `edge_cases.csv`, `cr_ids.txt` hoặc `cr_form.csv` | Huy; cả nhóm cung cấp bằng chứng | Ít nhất 5 ca khó và 3 CR; lưu trạng thái, bằng chứng phản hồi và ít nhất 1 CR được duyệt theo rubric. Rule ID khớp giữa các tệp. |
| `cvat_export/v0/` | Khánh, Việt, Minh | 3 XML overlap độc lập, cùng 50 frame, lưu trước khi trao đổi/sửa theo kết quả nhóm. |
| `cvat_export/v1/` | Khánh, Việt, Minh; Khải phụ trách gold | 10 XML: 3 overlap độc lập + 6 clip riêng cuối + 1 overlap team-gold. Mỗi XML đủ 50 frame, đúng CVAT for video 1.1. |
| `prelabel/`, `prelabel_report.md` | Việt bàn giao XML và ghi chú; Khải chạy báo cáo | 2 XML gốc/đã sửa; nguồn model, ID đã review và số liệu đo thật. |
| `iaa_report.md` | Khải; annotator giải thích bất đồng | Đo 2 vòng với cùng overlap và 3 annotator; có F1, độ lệch polyline, kappa, α và CI 95%, ID switch, flicker; ghi lý do nếu chỉ số chưa đo được. Nhóm tự viết phần phân tích. |
| `qc2_sheet.csv` | Khải tổng hợp; từng người kiểm điền dòng của mình | Ít nhất 60 nhãn hợp lệ trên các clip bắt buộc có nhãn. Dòng lỗi có mã QC, mức độ và Rule ID; nhãn đạt để trống cả mã lỗi và mức độ. |
| `gold_report.md` | Khải | Chạy `gold_compare --gold` trên 3 overlap v1 độc lập, team-gold và QC cuối; dùng đúng session và thư mục export v1. |
| `decision.md` | Huy; Khải đối chiếu số liệu | Memo 5 dòng, đúng 1 quyết định khớp Gold report; có cỡ mẫu và số liệu QC thật. |
| `clip_metadata.csv` | Huy | Nguồn, giấy phép và cách xử lý dữ liệu nhạy cảm theo thông tin Coach cấp. |
| `present.pdf` | Huy tổng hợp | 5 slide: (1) Việt cung cấp clip/pre-label; (2) Huy cung cấp quy trình/phân vai; (3) Khải cung cấp IAA v0→v1; (4) Khánh và Minh cung cấp 2 edge case cùng CR/kết quả duyệt; (5) Huy và Khải cung cấp quyết định và 1 bài học. |
| `exit_ticket_retro.md` hoặc form Coach | Cả 5 người; Huy tổng hợp retro | Mỗi thành viên trả lời 3 câu tự chấm dưới tài khoản GitHub; nhóm trả lời 3 câu retro một lần, hoặc nộp form theo Coach. |

## 5. Quy tắc phối hợp

1. Huy là đầu mối tích hợp. Mỗi người bàn giao đúng tệp/phần việc; thống nhất với người phụ trách trước khi sửa tệp chung để tránh ghi đè.
2. Đặt XML theo `MA_NHOM_MA_CLIP_BI_DANH.xml`; cùng người dùng cùng bí danh ở v0/v1. Bản phân xử dùng `team-gold`. Dùng Track mode, export CVAT for video 1.1 và tắt Save images.
3. Phân loại ca khó: A = một người sai; B = quy tắc mơ hồ; C = frame quá khó, có thể chấp nhận không gán. Chỉ B/C dẫn đến đổi guideline. Coach hoặc người được Coach chỉ định duyệt CR; Huy không tự duyệt thay Coach.
4. CR chờ duyệt/từ chối không được áp dụng. Nếu chưa CR nào được duyệt, giữ nội dung v0 cho v1 và ghi `Chưa áp dụng thay đổi`. Nếu nhãn trong mẫu QC vẫn mơ hồ do quy tắc chờ duyệt, ghi `ambiguous_pending=yes`; nộp đúng hạn với trạng thái thật.
5. Giữ Rule ID nhất quán giữa guideline, edge cases, CR, changelog và QC. Mỗi kết luận trong báo cáo/slide/memo phải có số liệu hoặc bằng chứng cụ thể; không tự điền kết quả IAA, QC hay pre-label.
6. Cảnh báo `check_tracks` là ứng viên cần xem lại trên CVAT. QCV-21, QCV-22, QCV-24 có mức `chính`; QCV-23 có mức `nhẹ`.
7. Quyết định áp theo thứ tự: có ≥1 lỗi nặng hợp lệ → **↻ Rework**; phiếu sai → sửa và chạy lại; <60 nhãn hoặc thiếu mẫu clip bắt buộc có nhãn → kiểm thêm; lỗi chính >5% → **↻ Rework**; còn mơ hồ do CR chờ duyệt trong mẫu QC → **⏸ Hold**; còn lại → **✓ Release**.
8. Không commit video, ảnh có mặt/biển số rõ, `.env`, MSSV, email cá nhân hoặc link nội bộ. Không bỏ qua XML trong `.gitignore`. Giữ export gốc ở máy, làm sạch metadata trên bản sao nộp bài bằng `py -m svmlab.cvat_video scrub submission`, rồi tạo lại các báo cáo từ XML cuối.

## 6. Checklist lead trước khi nộp

- [x] Thống nhất mã nhóm dùng cho script là `N15`, điền đủ 5 tài khoản GitHub; từng thành viên kiểm tra lại tài khoản của mình.
- [ ] Nhận `pool.txt`, bộ clip và nguồn pre-label từ Coach; chạy session bằng `N15`, điền tên 7 clip được giao.
- [ ] Đủ tệp theo [SUBMISSION.md](SUBMISSION.md); đủ 3 XML v0, 10 XML v1 và 2 XML pre-label theo phương án phân công này.
- [ ] Kiểm Rule ID, CR và phản hồi duyệt; giữ nguyên các bản overlap độc lập.
- [ ] Chạy kiểm track cho từng XML v1 và xác nhận cảnh báo trên CVAT.
- [ ] Làm sạch bản sao XML; chạy báo cáo pre-label, IAA 2 vòng và Gold từ dữ liệu cuối; điền phân tích bất đồng và memo.
- [ ] QC có ít nhất 60 nhãn hợp lệ và đủ mẫu ở mọi clip bắt buộc có nhãn; quyết định khớp Gold report.
- [ ] Đủ 5 slide, metadata, 5 phần exit ticket và retro nhóm; nếu dùng form, làm theo thông báo Coach.
- [ ] Chạy `py -m svmlab.session verify --team MA_NHOM --code MA_PHIEN --pool data/pool.txt --submission submission` với mã thật. Nếu exit ticket/retro nộp form, thêm `--exit-ticket-in-form`. Sửa các mục báo lỗi và chạy lại.
- [ ] Xem danh sách tệp staging, loại dữ liệu riêng tư; push `TEAM.md` và `submission/` lên nhánh nộp của fork public, kiểm nhánh `main` theo hướng dẫn nộp.
- [ ] Mở fork bằng cửa sổ ẩn danh để xác nhận xem được bài. Cả 5 thành viên nộp cùng link fork trên LMS trước hạn.

Tham chiếu: [README](README.md), [nhiệm vụ lab](lab/AGENTS.md), [hồ sơ và lệnh kiểm trước khi nộp](SUBMISSION.md), [rubric 100 điểm](Rubric.md).
