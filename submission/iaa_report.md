# Báo cáo đồng thuận IAA — N15

## Phạm vi và phương pháp

Em đo trên 2 overlap VN02/VN07 với 3 bí danh khanh, minh, viet; 3 cặp/clip/vòng, cùng 20 frame đang gán. Sau khi hợp nhất main, hồ sơ dùng đúng 4 XML mới của Việt. VN02 chỉ thay xuống dòng cuối file; VN07 có sửa hộp biển. VN03/VN04 thay bản mới và ID track, không dùng phiếu QC cũ để kết luận bản mới.

Ghép box/polygon IoU ≥0,5, polyline lệch trung bình ≤20 px; tốt khi ≤5 px. Alpha nominal dùng CI bootstrap 95%, seed 20. Script đo shape outside=0 được lưu trong XML, không tự nội suy frame thiếu. Kappa/alpha không xác định ghi —. Flicker dùng min-run=3, chưa có bảng thay đổi màu thật. IAA không phải độ chính xác so gold.

VN05–VN08 có ghi chú thu thập xác nhận bộ 10 s / 2 fps; 4 lỗi QCD-27 được ghi riêng. Báo cáo phản ánh đúng bộ ảnh hiện có, chưa chứng minh đạt nhịp 4 s / 5 fps.

## Đồng thuận v0 → v1

F1 trung bình 6 cặp 0,507 → 0,600; ID switch/100 track-frame 3,465 → 0,886; flicker 4 → 4.

| Clip | Cặp annotator | F1 micro v0 | F1 micro v1 | ID switch v0 → v1 | ID switch/100 track-frame v0 → v1 |
|---|---|---:|---:|---:|---:|
| VN02 | khanh ↔ minh | 0,497 | 0,598 | 2 → 1 | 1,429 → 0,667 |
| VN02 | khanh ↔ viet | 0,568 | 0,568 | 1 → 1 | 0,794 → 0,794 |
| VN02 | minh ↔ viet | 0,480 | 0,547 | 3 → 1 | 2,381 → 0,787 |
| VN07 | khanh ↔ minh | 0,528 | 0,622 | 5 → 2 | 5,556 → 2,151 |
| VN07 | khanh ↔ viet | 0,385 | 0,514 | 0 → 0 | 0,000 → 0,000 |
| VN07 | minh ↔ viet | 0,585 | 0,754 | 11 → 1 | 11,224 → 0,943 |

## Phân tích bất đồng

1. VN02 / EC-02 / R-LIGHT-01: Khánh–Minh vẫn có F1 traffic_light=0,000 ở v1; các hộp đèn chưa thống nhất phạm vi và hình học.
2. VN02 / EC-10 / R-SIGN-01: kappa lane.style của Khánh–Minh vẫn bằng 0,000. F1 gộp tăng chưa chứng minh thuộc tính đã đạt.
3. VN07 / EC-06 / R-TRK-02: F1 drivable của Khánh–Minh=0,185 ở v1; số polygon và vùng bị che khác nhau.
4. VN07 / EC-01 / R-SIGN-01: Việt có sửa hộp biển trong bản mới. Bảng kappa/alpha bên dưới được tính lại; 4 CR vẫn chờ phản hồi, guideline chưa đổi.
5. Các bản độc lập được giữ riêng, không thay bằng team-gold để tính IAA.

## IAA v0

### VN02

#### Báo cáo đồng thuận (IAA)

- File: N15_VN02_khanh.xml, N15_VN02_minh.xml, N15_VN02_viet.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

##### khanh ↔ minh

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

##### khanh ↔ viet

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

##### minh ↔ viet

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

##### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 10 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.style | 4 | 3 | 33,3% | -0,222 | [-0,375; -0,222] | không dùng (< 0,667) |
| lane.color | 4 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 110 | 3 | 85,0% | 0,793 | [0,717; 0,862] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

##### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 241 | — |
| minh | 0 | 322 | — |
| viet | 4 | 203 | #11 traffic_light.color=2; #12 traffic_light.color=2 |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### VN07

#### Báo cáo đồng thuận (IAA)

- File: N15_VN07_khanh.xml, N15_VN07_minh.xml, N15_VN07_viet.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

##### khanh ↔ minh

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

##### khanh ↔ viet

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

##### minh ↔ viet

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

##### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 24 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 24 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 62 | 3 | 77,5% | 0,711 | [0,610; 0,807] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

##### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 146 | — |
| minh | 0 | 195 | — |
| viet | 0 | 140 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## IAA v1

### VN02

#### Báo cáo đồng thuận (IAA)

- File: N15_VN02_khanh.xml, N15_VN02_minh.xml, N15_VN02_viet.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

##### khanh ↔ minh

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

##### khanh ↔ viet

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

##### minh ↔ viet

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

##### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 3 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.style | 4 | 3 | 33,3% | -0,222 | [-0,375; -0,222] | không dùng (< 0,667) |
| lane.color | 4 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 111 | 3 | 86,0% | 0,801 | [0,728; 0,874] | tin dùng (≥ 0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

##### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 241 | — |
| minh | 0 | 261 | — |
| viet | 4 | 203 | #11 traffic_light.color=2; #12 traffic_light.color=2 |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### VN07

#### Báo cáo đồng thuận (IAA)

- File: N15_VN07_khanh.xml, N15_VN07_minh.xml, N15_VN07_viet.xml
- Frame dùng: tất cả 20
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

##### khanh ↔ minh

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

##### khanh ↔ viet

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

##### minh ↔ viet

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

##### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 26 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 26 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 63 | 3 | 81,4% | 0,722 | [0,623; 0,820] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

##### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 155 | — |
| minh | 0 | 144 | — |
| viet | 0 | 137 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## Tái lập số liệu

```powershell
python -X utf8 -m svmlab.iaa_video submission/cvat_export/v0/N15_VN02_khanh.xml submission/cvat_export/v0/N15_VN02_minh.xml submission/cvat_export/v0/N15_VN02_viet.xml --v1 submission/cvat_export/v1/N15_VN02_khanh.xml submission/cvat_export/v1/N15_VN02_minh.xml submission/cvat_export/v1/N15_VN02_viet.xml --out out/VN02_iaa.md
python -X utf8 -m svmlab.iaa_video submission/cvat_export/v0/N15_VN07_khanh.xml submission/cvat_export/v0/N15_VN07_minh.xml submission/cvat_export/v0/N15_VN07_viet.xml --v1 submission/cvat_export/v1/N15_VN07_khanh.xml submission/cvat_export/v1/N15_VN07_minh.xml submission/cvat_export/v1/N15_VN07_viet.xml --out out/VN07_iaa.md
```
