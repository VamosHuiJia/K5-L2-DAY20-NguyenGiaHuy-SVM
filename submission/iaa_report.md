# Báo cáo đồng thuận (IAA) · v0 → v1 · Nhóm N15

> **Phạm vi đo hiện tại:** 2 annotator (`khanh`, `minh`) trên cả 2 overlap clip (`VN02` ngã tư đêm và `VN07` phố cổ ngày), đo trực tiếp bằng `svmlab.iaa_video` trên các bản xuất độc lập `v0/` và `v1/`. *(Ghi chú: bản `v1` của `viet` chưa nộp nên tạm đo 2 annotator có đủ `v0` và `v1`; sẽ chạy lại đủ 3 annotator ngay khi `viet` hoàn thành `v1/`.)*

---

# Phần 1 · Overlap Clip VN02 (ngã tư đêm, 20 frame)

# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N15_VN02_khanh.xml, N15_VN02_minh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### khanh ↔ minh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 29 | 29 | 0,37 | 0,37 | 0,37 | — | — |
| lane | polyline | 4 | 22 | 0 | 0,15 | 1,00 | 0,27 | 2,2 | 1,00 |
| road_curb | polyline | 19 | 18 | 1 | 0,51 | 0,95 | 0,67 | 4,4 | 0,68 |
| traffic_light | rectangle | 1 | 102 | 51 | 0,01 | 0,02 | 0,01 | — | — |
| traffic_sign | rectangle | 99 | 11 | 20 | 0,90 | 0,83 | 0,86 | — | — |

F1 gộp (micro): **0,50**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 1 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 4 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 4 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 99 | 1,00 | tốt (≥ 0,8) |

ID switch: **2** trên 140 track-frame đã khớp → **1,43 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 1 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 4 | 2 | 50,0% | -0,167 | [-0,750; 0,000] | không dùng (< 0,667) |
| lane.color | 4 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 99 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 241 | — |
| minh | 0 | 322 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN02_khanh.xml` · `008286f4e2204be398a23acdb4ffe2e644a557297821b7a1b87164884997c494`
- `N15_VN02_minh.xml` · `92e09bb3a379dd9f056a4fe8e7d0ec7a5e4cd57aa8985a459f730337df548592`

## IAA v1

- File: N15_VN02_khanh.xml, N15_VN02_minh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### khanh ↔ minh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 3 | 29 | 0,85 | 0,37 | 0,52 | — | — |
| lane | polyline | 4 | 20 | 0 | 0,17 | 1,00 | 0,29 | 2,2 | 1,00 |
| road_curb | polyline | 19 | 8 | 1 | 0,70 | 0,95 | 0,81 | 2,4 | 0,89 |
| traffic_light | rectangle | 0 | 80 | 52 | 0,00 | 0,00 | 0,00 | — | — |
| traffic_sign | rectangle | 110 | 0 | 9 | 1,00 | 0,92 | 0,96 | — | — |

F1 gộp (micro): **0,60**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 4 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 4 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 110 | 1,00 | tốt (≥ 0,8) |

ID switch: **1** trên 150 track-frame đã khớp → **0,67 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 4 | 2 | 50,0% | -0,167 | [-0,750; 0,000] | không dùng (< 0,667) |
| lane.color | 4 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 110 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 241 | — |
| minh | 0 | 261 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN02_khanh.xml` · `1b2d667bb9baada9c3006b3204efdbf0233b2463c138406e2309a669de14a777`
- `N15_VN02_minh.xml` · `cc2f4857ff14974a4f8c031c625c8f54d565fe9b4a27444c027d789dcd7263b9`

---

# Phần 2 · Overlap Clip VN07 (phố cổ ban ngày, 20 frame)

# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N15_VN07_khanh.xml, N15_VN07_minh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### khanh ↔ minh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 5 | 45 | 24 | 0,10 | 0,17 | 0,13 | — | — |
| lane | polyline | 0 | 25 | 0 | 0,00 | 0,00 | 0,00 | — | — |
| road_curb | polyline | 26 | 32 | 17 | 0,45 | 0,60 | 0,51 | 6,0 | 0,50 |
| traffic_sign | rectangle | 59 | 3 | 15 | 0,95 | 0,80 | 0,87 | — | — |

F1 gộp (micro): **0,53**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 59 | 1,00 | tốt (≥ 0,8) |

ID switch: **5** trên 90 track-frame đã khớp → **5,56 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 59 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 146 | — |
| minh | 0 | 195 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN07_khanh.xml` · `8fc842c5c5c798b392d549b36e1fecc3ea12e5da7ca1b244b600048a1fef2f35`
- `N15_VN07_minh.xml` · `97d059b723521a349da7acece0684acff8cc2c8f61a3a5ec9c49882b622b95dd`

## IAA v1

- File: N15_VN07_khanh.xml, N15_VN07_minh.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### khanh ↔ minh

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 5 | 20 | 24 | 0,20 | 0,17 | 0,19 | — | — |
| lane | polyline | 5 | 20 | 4 | 0,20 | 0,56 | 0,29 | 7,4 | 0,20 |
| road_curb | polyline | 24 | 8 | 19 | 0,75 | 0,56 | 0,64 | 6,0 | 0,50 |
| traffic_sign | rectangle | 59 | 3 | 15 | 0,95 | 0,80 | 0,87 | — | — |

F1 gộp (micro): **0,62**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 5 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 5 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 59 | 1,00 | tốt (≥ 0,8) |

ID switch: **2** trên 93 track-frame đã khớp → **2,15 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 5 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 5 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 59 | 2 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 155 | — |
| minh | 0 | 144 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN07_khanh.xml` · `8bee4c6775ec9d8df83d87cc36d714813772a279f13a2ea54feac30984b88e9d`
- `N15_VN07_minh.xml` · `dffbb1ffc6698ca691a5a8f0d5f3210adfc9cf902f716ac0bdc612bb8cd8a1ef`

---

## Phân tích bất đồng

1. **Bất đồng `traffic_light` trên `VN02` (`f000–f019`, `R-LIGHT-01` / `CR-N15-01`):**
   - **Số liệu:** `khanh ↔ minh` có `traffic_light` F1 = **`0,01`** ở `v0` (`1` TP / `102` FP / `51` FN) và **`0,00`** ở `v1` (`0` TP / `80` FP / `52` FN). Dù Minh đã giảm từ `103` xuống `80` track-frame, hai người vẫn đóng hộp khác nhau giữa cụm đèn đơn lẻ và cụm đèn ghép/hướng cắt ngang vì `CR-N15-01` đang ở trạng thái `chờ duyệt` (chưa áp dụng vào `guideline_v1.pdf`).
2. **Bất đồng `drivable` trên `VN07` và `VN02` (`f000–f019`, `R-TRK-02` / `CR-N15-02`):**
   - **Số liệu:** Trên `VN02`, `drivable` F1 tăng từ **`0,37` → `0,52`** (`FP` giảm từ `29` → `3`); trên `VN07`, `drivable` F1 tăng nhẹ từ **`0,13` → `0,19`** (`FP` giảm từ `45` → `20`). Sự cải thiện đến từ việc giảm tách nhiều polygon thừa, nhưng vẫn còn lệch giữa 1 polygon `direct` và tách `direct`/`alternative` do `CR-N15-02` đang chờ duyệt.
3. **Bất đồng vạch `lane` mờ & `road_curb` trên `VN07` và `VN02` (`f000–f019`, `R-SIGN-01` / `CR-N15-04`):**
   - **Số liệu:** Trên `VN07`, Khánh đã bổ sung vạch làn mờ ở `v1` giúp `lane` F1 tăng từ **`0,00` → `0,29`** (`5` TP), `road_curb` F1 tăng từ **`0,51` → `0,64`** và ID switch giảm từ **`5` → `2`** (`5,56 → 2,15 / 100 tf`). Trên `VN02`, `road_curb` F1 tăng mạnh **`0,67` → `0,81`** (lệch TB giảm **`4,4 → 2,4 px`**, `89%` ≤ 5 px), `traffic_sign` F1 tăng **`0,86` → `0,96`** (`110` TP, `0` FP, κ = `1,00`, α = `1,000`), kéo F1 gộp (micro) tăng **`0,50 → 0,60`** (`VN02`) và **`0,53 → 0,62`** (`VN07`).
