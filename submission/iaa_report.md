# Báo cáo đồng thuận (IAA) · v0 → v1 · Nhóm N15

> **Phạm vi đo:** Đủ **3 annotator độc lập** (`khanh`, `minh`, `viet`) trên cả **2 overlap clip** (`VN02` ngã tư đêm và `VN07` phố cổ ban ngày), đo trực tiếp bằng `svmlab.iaa_video` trên các bản xuất `CVAT for video 1.1` đã làm sạch metadata (`v0/` và `v1/`).

---

# Phần 1 · Overlap Clip VN02 (ngã tư đêm, 20 frame)

# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N15_VN02_khanh.xml, N15_VN02_minh.xml, N15_VN02_viet.xml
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

### khanh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 3 | 29 | 0,85 | 0,37 | 0,52 | — | — |
| lane | polyline | 4 | 0 | 0 | 1,00 | 1,00 | 1,00 | 4,6 | 0,75 |
| road_curb | polyline | 16 | 9 | 4 | 0,64 | 0,80 | 0,71 | 2,5 | 0,94 |
| traffic_light | rectangle | 1 | 53 | 51 | 0,02 | 0,02 | 0,02 | — | — |
| traffic_sign | rectangle | 88 | 12 | 31 | 0,88 | 0,74 | 0,80 | — | — |

F1 gộp (micro): **0,57**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 1 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 4 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 4 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 88 | 0,62 | tạm được (0,6–0,8) |

ID switch: **1** trên 126 track-frame đã khớp → **0,79 / 100 track-frame**

### minh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 20 | 0 | 26 | 1,00 | 0,43 | 0,61 | — | — |
| lane | polyline | 4 | 0 | 22 | 1,00 | 0,15 | 0,27 | 4,1 | 0,75 |
| road_curb | polyline | 15 | 10 | 22 | 0,60 | 0,41 | 0,48 | 4,6 | 0,60 |
| traffic_light | rectangle | 9 | 45 | 94 | 0,17 | 0,09 | 0,11 | — | — |
| traffic_sign | rectangle | 78 | 22 | 32 | 0,78 | 0,71 | 0,74 | — | — |

F1 gộp (micro): **0,48**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 9 | 1,00 | tốt (≥ 0,8) |
| lane.style | 4 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 4 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 78 | 0,56 | cần sửa quy tắc (< 0,6) |

ID switch: **3** trên 126 track-frame đã khớp → **2,38 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 10 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.style | 4 | 3 | 33,3% | -0,222 | [-0,375; -0,222] | không dùng (< 0,667) |
| lane.color | 4 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 110 | 3 | 85,0% | 0,793 | [0,717; 0,862] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 241 | — |
| minh | 0 | 322 | — |
| viet | 4 | 203 | #11 traffic_light.color=2; #12 traffic_light.color=2 |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN02_khanh.xml` · `008286f4e2204be398a23acdb4ffe2e644a557297821b7a1b87164884997c494`
- `N15_VN02_minh.xml` · `92e09bb3a379dd9f056a4fe8e7d0ec7a5e4cd57aa8985a459f730337df548592`
- `N15_VN02_viet.xml` · `a72e7e0d15a17d12af6f5fff104cb3ee169805d6c81fef2080d3a5012b5b0057`

## IAA v1

- File: N15_VN02_khanh.xml, N15_VN02_minh.xml, N15_VN02_viet.xml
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

### khanh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 3 | 29 | 0,85 | 0,37 | 0,52 | — | — |
| lane | polyline | 4 | 0 | 0 | 1,00 | 1,00 | 1,00 | 4,6 | 0,75 |
| road_curb | polyline | 16 | 9 | 4 | 0,64 | 0,80 | 0,71 | 2,5 | 0,94 |
| traffic_light | rectangle | 1 | 53 | 51 | 0,02 | 0,02 | 0,02 | — | — |
| traffic_sign | rectangle | 88 | 12 | 31 | 0,88 | 0,74 | 0,80 | — | — |

F1 gộp (micro): **0,57**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 1 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 4 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 4 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 88 | 0,62 | tạm được (0,6–0,8) |

ID switch: **1** trên 126 track-frame đã khớp → **0,79 / 100 track-frame**

### minh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 20 | 0 | 0 | 1,00 | 1,00 | 1,00 | — | — |
| lane | polyline | 4 | 0 | 20 | 1,00 | 0,17 | 0,29 | 4,1 | 0,75 |
| road_curb | polyline | 14 | 11 | 13 | 0,56 | 0,52 | 0,54 | 2,9 | 0,86 |
| traffic_light | rectangle | 2 | 52 | 78 | 0,04 | 0,03 | 0,03 | — | — |
| traffic_sign | rectangle | 87 | 13 | 23 | 0,87 | 0,79 | 0,83 | — | — |

F1 gộp (micro): **0,55**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 2 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 4 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 4 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 87 | 0,62 | tạm được (0,6–0,8) |

ID switch: **1** trên 127 track-frame đã khớp → **0,79 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 3 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.style | 4 | 3 | 33,3% | -0,222 | [-0,375; -0,222] | không dùng (< 0,667) |
| lane.color | 4 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 111 | 3 | 86,0% | 0,796 | [0,720; 0,872] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 241 | — |
| minh | 0 | 261 | — |
| viet | 2 | 203 | #11 traffic_light.color=1; #12 traffic_light.color=1 |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN02_khanh.xml` · `1b2d667bb9baada9c3006b3204efdbf0233b2463c138406e2309a669de14a777`
- `N15_VN02_minh.xml` · `cc2f4857ff14974a4f8c031c625c8f54d565fe9b4a27444c027d789dcd7263b9`
- `N15_VN02_viet.xml` · `821fac863351d71b3a9ff534c1b39e43a675a85ca91a741147916bc11a2c2453`

---

# Phần 2 · Overlap Clip VN07 (phố cổ ban ngày, 20 frame)

# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N15_VN07_khanh.xml, N15_VN07_minh.xml, N15_VN07_viet.xml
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

### khanh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 0 | 20 | 29 | 0,00 | 0,00 | 0,00 | — | — |
| lane | polyline | 0 | 35 | 0 | 0,00 | 0,00 | 0,00 | — | — |
| road_curb | polyline | 24 | 6 | 19 | 0,80 | 0,56 | 0,66 | 5,3 | 0,50 |
| traffic_sign | rectangle | 31 | 24 | 43 | 0,56 | 0,42 | 0,48 | — | — |

F1 gộp (micro): **0,38**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 31 | 0,35 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 55 track-frame đã khớp → **0,00 / 100 track-frame**

### minh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 3 | 33 | 0,85 | 0,34 | 0,49 | — | — |
| lane | polyline | 24 | 11 | 1 | 0,69 | 0,96 | 0,80 | 9,3 | 0,21 |
| road_curb | polyline | 28 | 2 | 30 | 0,93 | 0,48 | 0,64 | 9,3 | 0,07 |
| traffic_sign | rectangle | 29 | 26 | 33 | 0,53 | 0,47 | 0,50 | — | — |

F1 gộp (micro): **0,59**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 24 | 1,00 | tốt (≥ 0,8) |
| lane.color | 24 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 29 | 0,36 | cần sửa quy tắc (< 0,6) |

ID switch: **11** trên 98 track-frame đã khớp → **11,22 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 24 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 24 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 62 | 3 | 77,5% | 0,711 | [0,610; 0,807] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 146 | — |
| minh | 0 | 195 | — |
| viet | 0 | 140 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN07_khanh.xml` · `8fc842c5c5c798b392d549b36e1fecc3ea12e5da7ca1b244b600048a1fef2f35`
- `N15_VN07_minh.xml` · `97d059b723521a349da7acece0684acff8cc2c8f61a3a5ec9c49882b622b95dd`
- `N15_VN07_viet.xml` · `4e23ce5e024b64da1c305fbfc4db8b78447c22cef494e2fd12dfe40fa25e7465`

## IAA v1

- File: N15_VN07_khanh.xml, N15_VN07_minh.xml, N15_VN07_viet.xml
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

### khanh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 0 | 20 | 29 | 0,00 | 0,00 | 0,00 | — | — |
| lane | polyline | 7 | 28 | 2 | 0,20 | 0,78 | 0,32 | 8,7 | 0,14 |
| road_curb | polyline | 24 | 6 | 19 | 0,80 | 0,56 | 0,66 | 5,3 | 0,50 |
| traffic_sign | rectangle | 44 | 8 | 30 | 0,85 | 0,59 | 0,70 | — | — |

F1 gộp (micro): **0,51**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 7 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 7 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 44 | 0,41 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 75 track-frame đã khớp → **0,00 / 100 track-frame**

### minh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 3 | 8 | 0,85 | 0,68 | 0,76 | — | — |
| lane | polyline | 24 | 11 | 1 | 0,69 | 0,96 | 0,80 | 9,3 | 0,21 |
| road_curb | polyline | 24 | 6 | 8 | 0,80 | 0,75 | 0,77 | 8,8 | 0,08 |
| traffic_sign | rectangle | 41 | 11 | 21 | 0,79 | 0,66 | 0,72 | — | — |

F1 gộp (micro): **0,75**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 24 | 1,00 | tốt (≥ 0,8) |
| lane.color | 24 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 41 | 0,41 | cần sửa quy tắc (< 0,6) |

ID switch: **1** trên 106 track-frame đã khớp → **0,94 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 26 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 26 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 63 | 3 | 81,4% | 0,722 | [0,623; 0,820] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 155 | — |
| minh | 0 | 144 | — |
| viet | 0 | 137 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N15_VN07_khanh.xml` · `8bee4c6775ec9d8df83d87cc36d714813772a279f13a2ea54feac30984b88e9d`
- `N15_VN07_minh.xml` · `dffbb1ffc6698ca691a5a8f0d5f3210adfc9cf902f716ac0bdc612bb8cd8a1ef`
- `N15_VN07_viet.xml` · `c2d66ddd3385769ed4eeaf186e20ca8e9a701c34a5a49c48fedcd8827ada16c6`

---

## Phân tích bất đồng

1. **Bất đồng `traffic_light` trên `VN02` (`f000–f019`, `R-LIGHT-01` / `CR-N15-01`):**
   - **Số liệu:** `traffic_light` có F1 thấp nhất trên `VN02` (`v0`: `0,01` / `0,02` / `0,11`; `v1`: `0,00` / `0,02` / `0,03`) do 3 người khoanh phạm vi cụm đèn khác nhau (cụm đơn vs cả thanh treo/đèn hướng cắt ngang) trong khi `CR-N15-01` đang ở trạng thái `chờ duyệt`. Điểm tích cực ở `v1`: số lần flicker của `viet` giảm một nửa từ **`4` → `2`** (`#11`, `#12`) và ID switch `minh ↔ viet` giảm từ **`3` → `1`** (`2,38 → 0,79 / 100 tf`).
2. **Bất đồng `drivable` và `lane` mờ trên `VN07` (`f000–f019`, `R-TRK-02` / `CR-N15-02`, `CR-N15-04`):**
   - **Số liệu:** Từ `v0` sang `v1`, F1 gộp (micro) trên `VN07` tăng đều ở **cả 3 cặp**: `khanh ↔ minh` **`0,53 → 0,62`**, `khanh ↔ viet` **`0,38 → 0,51`**, `minh ↔ viet` **`0,59 → 0,75`**; ID switch `minh ↔ viet` giảm mạnh từ **`11` → `1`** (`11,22 → 0,94 / 100 tf`), `khanh ↔ minh` giảm **`5` → `2`** (`5,56 → 2,15 / 100 tf`). `lane.style` đạt Krippendorff **α = `1,000`** (`[1,000; 1,000]`, 26 đơn vị) sau khi Khánh bổ sung vạch làn mờ ở `v1`.
3. **Bất đồng `traffic_sign.group` và `lane.style` trên `VN02` & `VN07` (`R-SIGN-01` / `CR-N15-03`, `CR-N15-04`):**
   - **Số liệu:** `traffic_sign.group` đạt α = **`0,796`** (`[0,720; 0,872]`, 111 đơn vị) trên `VN02` và **`0,722`** (`[0,623; 0,820]`, 63 đơn vị) trên `VN07` (mức thăm dò `0,667–0,800`, tăng nhẹ so với `v0` là `0,793` và `0,711`; riêng `khanh ↔ minh` đạt κ = `1,00` trên cả 2 clip, còn `viet` lệch κ = `0,41–0,62` do nhóm `supplementary` vs `information` và biển quay lưng `VN07 f008–f010`). Trên `VN02`, `lane.style` giữ α = **`-0,222`** (4 đơn vị) do `CR-N15-04` chưa áp dụng; bù lại `VN02` F1 gộp tăng ở `khanh ↔ minh` (`0,50 → 0,60`) và `minh ↔ viet` (`0,48 → 0,55`).
