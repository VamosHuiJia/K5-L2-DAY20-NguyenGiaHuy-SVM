# Memo quyết định (5 dòng)

Nhóm: N15 · Guideline: v1 (tạm giữ quy tắc v0 do 4 CR chờ duyệt) · Ngày: 2026-12-05 · Dữ liệu: 10 clip / 200 frame (10/10 Creative Commons Attribution, 1280×720)
Mẫu kiểm: 64 nhãn (≥ 60, đủ 8/8 clip riêng `v1/`: `VN01`, `VN03`, `VN04`, `VN05`, `VN06`, `VN08`, `VN09`, `VN10`, 8 nhãn/clip) · lỗi nặng: 1 (`VN03 f09 #2` `QC1-03`) · lỗi chính: 3 (4,7%) · lỗi nhẹ: 0 · ca mơ hồ chờ: 0
Đồng thuận (2 overlap clip, 3 annotator `khanh`/`minh`/`viet`): `VN02` F1 0,48–0,57 → 0,55–0,60, `traffic_sign.group` α 0,793 → 0,796 (CI [0,720; 0,872]), ID switch/100 tf 0,79–2,38 → 0,67–0,79, flicker `viet` 4 → 2; `VN07` F1 0,38–0,59 → 0,51–0,75, `lane.style` α = 1,000, ID switch/100 tf 0,00–11,22 → 0,00–2,15
Quyết định: ↻ Rework — lý do: phát hiện 1 lỗi nặng (`QC1-03` trên `VN03 f09 #2`: vẽ nhầm mép bó vỉa `road_curb` thành `lane`) dù tỷ lệ lỗi chính 4,7% ≤ 5% và đủ 64 nhãn kiểm hợp lệ
Rủi ro còn lại: chưa có 2 bản `team-gold` (`VN02`, `VN07`) để tính bảng điểm F1 /15 so gold; 4 CR (`CR-N15-01`–`04`) đang `chờ duyệt` (khiến `VN02` `traffic_light` F1 còn 0,00–0,03 và `lane.style` α = -0,222); cơ cấu ánh sáng lệch ban ngày (7/10 ngày, 2/10 đêm, 1/10 chạng vạng) và chỉ 1/10 clip (`VN02`) xác nhận rõ giao lộ có đèn.
