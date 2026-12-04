# Guideline v0 · Nhóm N15 · Road v2.0 · Ngày 2026-12-04

> **Phạm vi:** Tối đa 1 trang (`submission/guideline_v0.pdf`). Chỉ gán **5 lớp phần tử đường** dưới đây cho cả hai vòng (v0 & v1) trên trọn bộ **10 clip × 20 frame** (đã rà soát contact sheet **10/10 clip**: `VN01`–`VN10`). **Tuyệt đối không gán** xe cộ, người đi bộ, xe đạp (`car`, `motorbike`, `truck`, `bus`, `person`, `bicycle`, `rider`).

## 1. Năm lớp cốt lõi (Road v2.0) và lý do chọn theo dữ liệu thực tế (10/10 clip)

| Lớp | Kiểu CVAT | Thuộc tính bắt buộc | Tần suất & lý do chọn trên 10 contact sheet (`VN01`–`VN10`) |
|---|---|---|---|
| `drivable` | `polygon` | `area_type`: `direct`, `alternative` | **10/10 clip (100%)** — mọi clip (kể cả phố hẹp không vạch `VN03`, `VN06`) đều cần phân tách mặt đường xe chạy được. |
| `road_curb` | `polyline` | *(không có)* | **10/10 clip (100%)** — ranh giới đường duy nhất trên đường hẹp không vạch kẻ (`VN03`, `VN06`, `VN07`) và đoạn cua giao lộ (`VN04`). |
| `lane` | `polyline` | `position` (`L1/R1/L2/R2/other`), `style` (`solid/dashed`), `color` (`white/yellow/other`), `kind` (`single/double`) | **8/10 clip (80%)** (`VN01, 02, 04, 05, 07, 08, 09, 10`) — gồm cả vạch liền mép đường (`VN04`) và vạch đứt/vàng; cung cấp `lane.style` và `lane.color` cho Cohen's kappa / Krippendorff α. |
| `traffic_sign` | `rectangle` | `group` (`prohibitory`, `mandatory`, `warning`, `information`, `supplementary`, `other`) | **7/10 clip (70%)** (`VN02, 04, 05, 07, 08, 09, 10`) — đặc thù QCVN 41:2024/BGTVT (biển cấm + biển phụ `VN09_f006–f008`); đo kappa/α `traffic_sign.group`. |
| `traffic_light` | `rectangle` | **`color`** *(mutable)*: `red/yellow/green/off/unknown`; `type`: `vehicle/pedestrian/beacon` | **2/10 clip (20%)** nhưng xuất hiện dày đặc trên **20/20 frame** của `VN02` (ngã tư đêm, đề xuất overlap clip #1) + `VN09_f017–f019` — lớp duy nhất có thuộc tính biến thiên (`color`) để đo flicker `QCV-22` và kappa `traffic_light.color`. |

*Ngoài phạm vi v0 (không gán trong cả hai vòng):* `crosswalk` (3/10 clip: `VN02, VN05, VN07`), `stop_line` (1/10 clip: `VN02`), `road_arrow`, `road_text`. **Đề xuất 2 overlap clip:** `VN02` (đêm, ngã tư nhiều đèn/biển/xe cắt ngang) và `VN07` (ngày, phố cổ nhiều biển báo/vạch mờ/vật che).

## 2. Năm quy tắc cốt lõi cho gán nhãn video (Track mode · CVAT for video 1.1)

1. **`[R-TRK-01]` ID ổn định & mượt hình học (Track continuity):** Khi một phần tử đường còn nằm trong khung hình giữa các frame liên tiếp, thì **track** phải giữ nguyên cùng `track_id` bằng Track mode (vẽ tại keyframe + nội suy, sửa frame lệch), đạt **0 ID switch** (`QCV-21`) và độ giật hình giữa 2 frame liền nhau **≤ 10 px** (`QCV-23`).
   - *Dương:* `VN10_f000–f019` (giữ 1 `track_id` cho `lane` tim đường trắng đứt suốt 20 frame). *Âm:* `VN05_f003–f019` tách cùng 1 vạch `R1` thành 2 `track_id` khi xe chạy thẳng. *Nguồn:* Road v2.0 / QCV-21, QCV-23 · `v0`.
2. **`[R-TRK-02]` Xử lý che khuất (Xe máy, xe buýt, xe tải, lóa đèn):** Khi phần tử đường bị che một phần hoặc che khuất hoàn toàn **≤ 3 frame liên tiếp** và nhận diện chắc chắn cùng đối tượng, thì **track** phải giữ `track_id` cũ và bật cờ `occluded=1` (polyline nối qua đoạn che sai lệch **≤ 5 px**); nếu bị che **> 3 frame liên tiếp** không thấy điểm neo, thì phải đặt `outside=1` kết thúc track và mở track mới khi xuất hiện lại. Với `drivable`, áp dụng nhất quán kiểu **modal** (chỉ vẽ phần mặt đường nhìn thấy, khoét quanh thân xe chắn gần).
   - *Dương:* `VN02_f009–f011` (xe máy cắt ngang che vạch `lane` 2–3 frame → giữ ID + `occluded=1`); `VN05_f002–f013` (xe buýt đỏ che `L1`/dải phân cách 12 frame → kết thúc track, mở ID mới ở `f014`). *Âm:* kéo nối mù `road_curb` qua 12 frame bị xe buýt che kín. *Nguồn:* Road v2.0 / Day 11 (`QC1-05`) / COCO-ReM · `v0`.
3. **`[R-TRK-03]` Vòng đời track — bắt đầu & kết thúc (Lifecycle):** Khi một phần tử đường mới đi vào khung hình và đạt ngưỡng nhìn thấy (`traffic_light` / `traffic_sign` có chiều cao hộp **≥ 8 px**; `lane`/`road_curb`/`drivable` nhận rõ ranh giới), thì **track** phải bắt đầu ngay tại frame đó và đặt `outside=1` ngay tại frame đầu tiên phần tử ra khỏi khung hoặc rơi xuống **< 8 px**, đạt **0 frame thừa/thiếu vòng đời** (`QCV-24`).
   - *Dương:* `VN09_f004–f008` (biển cấm dừng đỗ bắt đầu khi cao ≥ 8 px tại `f004`, kết thúc `outside=1` tại `f009` khi trôi khỏi mép phải). *Âm:* để hộp `traffic_sign` đứng yên ở mép ảnh sau khi xe đã đi qua. *Nguồn:* Road v2.0 / Day 11 (`min_box_px = 8`) / QCV-24 · `v0`.
4. **`[R-LIGHT-01]` Thuộc tính biến thiên theo thời gian (`traffic_light.color`):** Khi gán `traffic_light`, thì mỗi cụm đèn hướng về luồng xe đi chính (bỏ qua đồng hồ đếm ngược rời và đèn không rõ do chói/nhòe) phải có hộp sát vỏ không gồm cột treo (**IoU ≥ 0,5**), chỉ thay đổi thuộc tính `color` tại đúng frame đèn đổi màu thật và giữ ổn định **≥ 3 frame/trạng thái** (nếu không xác định rõ màu → chọn `unknown`), đạt **0 lần flicker** (`QCV-22`) và **kappa ≥ 0,80**.
   - *Dương:* `VN02_f000–f019` (cụm đèn xanh luồng chính giữ `color=green` liên tục, không nhấp nháy `green→unknown→green` trong 1 frame). *Âm:* đổi màu đèn 1 frame rồi quay lại màu cũ do bóng mờ xe máy. *Nguồn:* Road v2.0 / QCV-22 / Da Nang Urban Traffic · `v0`.
5. **`[R-SIGN-01]` Biển báo QCVN 41:2024 & hình học vạch/vùng:** Khi gán `traffic_sign`, thì phải phân `group` theo **chức năng QCVN 41:2024/BGTVT** (biển phụ tách hộp riêng `supplementary`, không gán biển quảng cáo/tuyên truyền); khi gán `lane`/`road_curb`, phải vẽ từ **gần xe ra xa** dọc tâm vạch (vạch đứt vẽ 1 polyline liền), đạt độ lệch **≤ 5 px** (`QC1-04`, `QC1-07`) và `drivable` không tràn lên vỉa hè, lề, dải xe đỗ hay thân xe.
   - *Dương:* `VN09_f006–f008` (biển cấm dừng đỗ `prohibitory` + biển khung giờ `6:00–22:00` tách hộp `supplementary`); `VN07_f019` (biển cấm dừng đỗ `prohibitory`). *Âm:* gán bảng *"GIỮ PHỐ XANH SẠCH"* (`VN07_f009`) hoặc bảng hiệu `SammiShop` (`VN08_f019`) là `traffic_sign`; tách vạch đứt `VN10_f000` thành nhiều đoạn ngắn. *Nguồn:* QCVN 41:2024/BGTVT / Day 11 (`QC1-04..10`) · `v0`.

## 3. Vùng không gán (Non-annotation zones)

- **Thân xe & kính lái:** nắp capo, mặt táp-lô, mép cần gạt và phản chiếu kính lái ở cạnh dưới khung hình (`VN01_f000–f019`, `VN03`, `VN09`, `VN10`); dải cầu vồng phân cực trên kính lái (`VN03`).
- **Chữ/dấu chèn trên ảnh:** logo watermark (`Watermarkly` góc dưới phải `VN03`), thông tin ngày giờ, tốc độ, tọa độ GPS nếu xuất hiện trên ảnh.
- **Đối tượng cấm & nhiễu đô thị:** mọi xe cơ giới/thô sơ, người đi bộ, xe máy đỗ sát lề (`VN01, 06, 07`), biển quảng cáo/cửa hàng (`SammiShop`, `mialala`, `WinMart+`), biển in trên thùng xe và bóng phản chiếu trên mặt đường đêm (`VN02, VN08`).

## 4. Ca chưa rõ cần theo dõi (đã ghi vào `submission/edge_cases.csv`)

- **`EC-01` (`VN07_f008–f010`, `R-SIGN-01`):** Biển tròn xanh quay mặt lưng trên cột sọc đỏ-trắng bên trái — gán `other` hay bỏ qua do Road v2.0 không còn thuộc tính `facing`?
- **`EC-02` (`VN02_f000–f019`, `R-LIGHT-01`):** Đèn giao thông hướng cắt ngang / đèn người đi bộ ở góc phải ngã tư đêm — có gán hay chỉ gán đèn luồng chính?
- **`EC-03` (`VN05_f002–f013`, `R-TRK-02`):** Xe buýt đỏ che kín vạch `L1` và dải phân cách trái 12 frame liên tiếp — mở track mới ở `f014` có làm tăng ID switch giả không?
- **`EC-04` (`VN08_f007–f014`, `R-TRK-02`):** Lóa đèn pha ô tô ngược chiều làm mất hoàn toàn vạch vàng tim đường ban đêm — nối `occluded=1` hay ngắt track?
- **`EC-05` (`VN06_f000–f019`, `R-TRK-02`):** Xe tải thùng che ~40% trung tâm mặt đường hẹp — chốt `drivable` modal (chỉ vùng thấy) hay amodal (trùm dưới gầm xe)?
