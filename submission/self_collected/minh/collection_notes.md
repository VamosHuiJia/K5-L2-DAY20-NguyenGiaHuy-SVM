# Ghi chú thu thập và chuẩn bị dữ liệu · Nhóm N15 · `minh`

- **Thành viên:** Đoàn Quang Minh (`doanquangminh14`) · **Bí danh XML:** `minh`
- **Vai trò:** Annotator C (thu thập `VN05`, `VN06` — 40 frame; gán độc lập overlap `VN02` + `VN07` ở cả 2 vòng; gán riêng `VN05`/`VN06`; tổng hợp ca khó; sau khi lưu v1 kiểm chéo clip riêng của Khánh)
- **Người kiểm chéo clip riêng của `minh`:** Nguyễn Quốc Việt (`viet`)
- **Ngày cập nhật:** 2026-12-05

---

## 1. Nguồn video và thông số kỹ thuật

| Mã clip | Mã metadata gốc | Link video nguồn | Mốc bắt đầu (`start`) | Frame toàn nhóm | Địa điểm / điều kiện / gợi ý metadata |
|---|---|---|---|---|---|
| **VN05** | `clip_011` | https://youtu.be/6JuxWcAf-wM?t=2113 | `00:35:13` | F081–F100 | Hà Nội; đường đô thị, `day`; gợi ý: `road_arrow / traffic_light`; ngày quay: `2025-08` theo mô tả, mâu thuẫn ngày đăng `2025-01-13`, cần xác minh |
| **VN06** | `clip_406` | https://youtu.be/Cm6lvWc9c8E?t=476 | `00:07:56` | F101–F120 | Đường Hoàng Hoa Thám, Hà Nội; đường đô thị, `day`; gợi ý: `road_curb`; ngày quay: *(để trống — chưa công bố)* |

### Thông số file clip cục bộ (`data/self_collected/clips/`, không commit)

*(Đo bằng `ffprobe`.)*

| Clip | Tệp clip | Dung lượng | Thời lượng | Độ phân giải | Codec / FPS | Tổng frame | Âm thanh |
|---|---|---:|---:|---|---|---:|---|
| **VN05** | `VN05.mp4` | `13,213,670` bytes | `10.000 s` | `1280×720` | `h264`, `60 fps` | `600` | không có stream audio |
| **VN06** | `VN06.mp4` | `15,338,034` bytes | `10.000 s` | `1280×720` | `h264`, `60 fps` | `600` | không có stream audio |

### Thông số bộ frame ảnh rời (`data/self_collected/frames/`, không commit)

| Clip | Tên tệp ảnh | Số ảnh | Độ phân giải | SHA-256 duy nhất |
|---|---|---:|---|---:|
| **VN05** | `VN05_f000.jpg` … `VN05_f019.jpg` | `20` | `1280×720` | `20 / 20` |
| **VN06** | `VN06_f000.jpg` … `VN06_f019.jpg` | `20` | `1280×720` | `20 / 20` |

---

## 2. Cách lấy mẫu 20 frame / clip

- **Phương pháp áp dụng:** cắt đoạn `[start, start + 10 s)` từ video nguồn, lấy 20 ảnh cách nhau `0,5 s` (frame gốc `0, 30, 60, …, 570` của clip 60 fps), tạo contact sheet (`VN05_contact_sheet.jpg`, `VN06_contact_sheet.jpg`, kích thước `2420×1096` px, lưới `5×4`), sau đó nạp đúng 20 ảnh/task lên CVAT.
- **Lệch kế hoạch (`TEAM.md` / `submission/sources.csv`):** kế hoạch là `[start, start + 4 s)` ở `5 fps` (`0,0; 0,2; …; 3,8 s`). Bộ ảnh `VN05`/`VN06` hiện trải dài 10 s (bước 0,5 s), không phải 4 s (bước 0,2 s). **Chờ lead quyết định** giữ nguyên hay cắt lại; nếu cắt lại thì phải gán lại 2 clip này.

---

## 3. Xử lý quyền riêng tư và giấy phép

- **Quyền riêng tư:** `minh` tự làm mờ trên ảnh gốc:
  - khuôn mặt: `deface` (CenterFace);
  - biển số: mô hình YOLOv11 phát hiện biển số; EasyOCR tìm số sơn trên thùng xe tải; hộp vẽ tay cho chỗ mô hình bỏ sót.
  - Khi xem lại, `minh` phát hiện 2 biển số còn sót và đã che bổ sung. *(Chưa có biên bản kiểm đếm số vùng làm mờ trên từng ảnh.)*
  - Ảnh gốc chưa che (`frames_raw/`), ảnh, clip và contact sheet chỉ lưu cục bộ trong `data/` (được `.gitignore` bỏ qua) và Drive lớp, không đưa lên GitHub public.
- **Làm sạch metadata XML:** 8 file export `submission/cvat_export/v0|v1/N15_VN0{2,5,6,7}_minh.xml` đã xóa thông tin tài khoản, người được giao, link task nội bộ (dùng `private_metadata` / `source_path_fields` của `svmlab.cvat_video`) và kiểm `parse` lại không đổi số track.
- **Giấy phép nguồn (đối chiếu `submission/sources.csv`, kiểm ngày `2026-12-04`):**
  - **VN05 (`clip_011`):** `CC BY 3.0` (metadata Coach); YouTube xác nhận `Creative Commons Attribution` (nguồn: Vietnam Silent Routes, ngày đăng YouTube `2025-01-13`).
  - **VN06 (`clip_406`):** `CC BY 3.0` (metadata Coach); YouTube xác nhận `Creative Commons Attribution` (nguồn: Vietnam Silent Routes, ngày đăng YouTube `2024-11-20`).

---

## 4. Số lượng thực có hiện tại

| Hạng mục | Mục tiêu | Thực có | Trạng thái |
|---|---:|---:|---|
| Clip nguồn cục bộ (`VN05.mp4`, `VN06.mp4`) | 2 | 2 | Đã đo bằng `ffprobe` |
| Frame ảnh rời | 40 | 40 (20 + 20) | `1280×720`, 40 SHA-256 duy nhất; lệch kế hoạch 4 s (mục 2) |
| Contact sheet cục bộ | 2 | 2 | `2420×1096` px, lưới `5×4` |
| Export XML vòng 1 (`submission/cvat_export/v0/`) | 4 | 4 | `VN05` (15 track, 111 tf), `VN06` (4 track, 47 tf), cùng `VN02`, `VN07`; đã scrub |
| Export XML vòng 2 (`submission/cvat_export/v1/`) | 4 | 4 | `VN05`, `VN06` giống hệt v0 (guideline v1 = v0, 4 CR đang `submitted`); `VN02`, `VN07` đã sửa; đã scrub |

---

## 5. Ca khó thực tế ghi nhận trên clip của `minh` (đối chiếu `submission/edge_cases.csv`)

| Mã EC | Clip | Frame | Mô tả tình huống | Rule ID | Mã CR / Trạng thái |
|---|---|---|---|---|---|
| `EC-03` | `VN05` | `f002-f013` | Xe buýt đỏ che khuất hoàn toàn vạch `L1` và dải phân cách `road_curb` bên trái trong 12 frame liên tiếp (> 3 frame) | `R-TRK-02` | *(chưa có CR)* / `open` |
| `EC-06` | `VN06` | `f000-f019` | Xe tải thùng và xe máy dày đặc chắn giữa lòng đường hẹp không vạch kẻ; bất đồng 1 polygon `direct` vs nhiều polygon `direct`/`alternative` | `R-TRK-02` | `CR-N15-02` (`submitted`) |
