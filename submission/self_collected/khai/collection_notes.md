# Ghi chú thu thập và chuẩn bị dữ liệu · Nhóm N15 · `khai`

- **Thành viên:** Mai Quang Khải (`twilightzone2914`) · **Bí danh XML:** `khai`
- **Vai trò:** Thu thập VN07/VN08 (40 ảnh); gán riêng VN08; Reviewer / QA, phân xử 2 overlap và tổng hợp QC toàn nhóm
- **Người kiểm chéo clip của `khai`:** Nguyễn Gia Huy (`huy`)
- **Ngày cập nhật:** 2026-12-05

---

## 1. Nguồn video và thông số kỹ thuật (đo bằng `ffprobe`)

Bảng thông số và phương pháp dưới đây lưu lịch sử bản thu thập ban đầu 10 s / 2 fps. Em đối chiếu hash và thấy 40/40 ảnh VN07/VN08 hiện dùng vẫn là bộ này, nên ghi 2 lỗi QCD-27 mức nhẹ. Yêu cầu hiện tại là 4 s / 5 fps; chưa có bằng chứng đã trích lại đúng nhịp.

| Mã clip | Mã metadata gốc | Link video nguồn | Đoạn cắt trên video gốc `[start, end)` | Frame toàn nhóm | Điều kiện / gợi ý metadata |
|---|---|---|---|---|---|
| **VN07** | `clip_083` | https://youtu.be/qJgXIqXMUhc?t=2410 | `00:40:10 → 00:40:20` | F121–F140 | day; `traffic_sign` (nhóm đã chọn 5 lớp trong guideline) |
| **VN08** | `clip_086` | https://youtu.be/ESAeLT-WZdY?t=2264 | `00:37:44 → 00:37:54` | F141–F160 | night; `lane` (nhóm đã chọn 5 lớp trong guideline) |

### Thông số bản tải gốc (`data/self_collected/sources/khai/`, không commit)

| Clip | Tên tệp tải gốc | Thời lượng gốc | Độ phân giải | Codec / FPS | Âm thanh gốc |
|---|---|---|---|---|---|
| **VN07** | `Hanoi 4K Downtown Drive - Vietnam 🇻🇳.mp4` | `10.040 s` | `1280×720` | `h264`, `60 fps` cố định (`60/1`) | `aac` |
| **VN08** | `🇻🇳 Hanoi 4K - Night Drive - Vietnam Driving Tour.mp4` | `10.046 s` | `1280×720` | `h264`, `60 fps` cố định (`60/1`) | `aac` |

### Thông số clip đã xử lý (`data/self_collected/clips/`, không commit)

| Clip | Tệp clip | Thời lượng | Độ phân giải | Codec / FPS | Tổng frame video | Âm thanh |
|---|---|---|---|---|---|---|
| **VN07** | `data/self_collected/clips/VN07.mp4` | `10.000 s` | `1280×720` | `h264`, `60 fps` (`60/1`), `crf 20` | `600` | Đã bỏ (`-an`) |
| **VN08** | `data/self_collected/clips/VN08.mp4` | `10.000 s` | `1280×720` | `h264`, `60 fps` (`60/1`), `crf 20` | `600` | Đã bỏ (`-an`) |

---

## 2. Cách lấy mẫu 20 frame / clip

- **Phương pháp áp dụng:** **Cách A** (trích 20 ảnh rời theo mốc thời gian `start + NNN × 0,5 s`, `NNN = 000…019`, không lấy mốc `10,0 s`).
- **Lệnh trích từ clip `60 fps` cố định:**
  ```bash
  ffmpeg -y -i data/self_collected/clips/<CLIP>.mp4 \
    -vf "select='not(mod(n,30))'" -fps_mode passthrough -frames:v 20 -q:v 2 -start_number 0 \
    "data/self_collected/frames/<CLIP>/<CLIP>_f%03d.jpg"
  ```
- **Ánh xạ frame nguồn:** các chỉ số frame `0, 30, 60, …, 570` trên clip `60 fps` (tương ứng `0,0 s; 0,5 s; …; 9,5 s`).
  - `VN07_f000.jpg` = `00:40:10.0` … `VN07_f019.jpg` = `00:40:19.5`
  - `VN08_f000.jpg` = `00:37:44.0` … `VN08_f019.jpg` = `00:37:53.5`
- *(Dự phòng Cách B trên CVAT video task nếu nhóm chọn gán video: `Start frame = 0`, `Stop frame = 570`, `Frame step = 30` → 20 frame.)*

---

## 3. Xử lý quyền riêng tư và giấy phép

- **Âm thanh:** Đã loại bỏ hoàn toàn (`-an`) trên cả `VN07.mp4` và `VN08.mp4`.
- **Khuôn mặt và biển số xe:** Đã chạy làm mờ tự động bằng Gaussian blur trên toàn bộ 40 ảnh (`CenterFace`, ngưỡng `0,18` cho khuôn mặt + `yolo-v9-s-608-license-plate-end2end`, ngưỡng `0,18` cho biển số; mở rộng khung 18% mỗi cạnh), giữ bản gốc chưa làm mờ riêng tại `data/self_collected/frames_raw/` (không commit):
  - **VN07 (20 ảnh):** làm mờ `88` vùng khuôn mặt và `12` vùng biển số.
  - **VN08 (20 ảnh):** làm mờ `91` vùng khuôn mặt và `8` vùng biển số.
  - **Tổng (40 ảnh):** `179` vùng khuôn mặt và `20` vùng biển số; đã kiểm mẫu trực quan 5 ảnh (`VN07_f009`, `VN07_f019`, `VN08_f000`, `VN08_f009`, `VN08_f019`), không che mất biển báo hoặc vạch đường. *(Khuyến nghị kiểm nhanh thêm khi gán trên CVAT để xử lý nếu còn sót biển số/mặt mờ ở góc nghiêng hoặc số điện thoại in trên xe ba gác ở `VN08_f009`.)*
- **Giấy phép nguồn:** Cả 2 nguồn có CC BY 3.0 theo metadata Coach; snapshot YouTube xác nhận Creative Commons Attribution. Dòng nguồn đã đồng bộ với submission/sources.csv.

---

## 4. Số lượng thực có hiện tại

| Hạng mục | Mục tiêu | Thực có | Trạng thái |
|---|---:|---:|---|
| Video nguồn (`data/self_collected/sources/khai/`) | 2 | 2 | Đã tải |
| Clip 10 s bỏ âm thanh (`data/self_collected/clips/`) | 2 | 2 | Đã xuất & kiểm `ffprobe` |
| Frame ảnh rời đã làm mờ (`data/self_collected/frames/VN07`, `VN08`) | 40 | 40 (20 + 20) | Đã trích & làm mờ mặt/biển số |
| Task CVAT clip riêng VN08 | 1 | 1 | Có bản VN08 của Khải; VN07 là overlap của Khánh/Minh/Việt |
| Export XML đã làm sạch (`submission/cvat_export/v1/`) | 1 | 1 | N15_VN08_khai.xml; đã kiểm/làm sạch metadata |

---

## 5. Ca khó thực tế ghi nhận khi gán

Các ca dưới đây đối chiếu với edge_cases.csv của nhóm.

| Clip | Ảnh / Frame | Mô tả tình huống | Rule ID đang dùng | Ghi chú / đề xuất |
|---|---|---|---|---|
| VN07 | f008–f010 | Biển quay lưng, các bản gán chọn nhóm khác nhau. | R-SIGN-01 | EC-01, CR-N15-03 chờ phản hồi. |
| VN08 | f007–f014 | Lóa đèn pha khiến vạch vàng khó thấy. | R-TRK-02 | EC-04, chưa đổi quy tắc. |
| VN08 | f000–f002 | Biển tròn bên phải đã xuất hiện nhưng model track 16 bắt đầu f004. | R-TRK-03 | EC-07, 1 đối tượng thiếu đầu track tại 3 frame minh họa. |
