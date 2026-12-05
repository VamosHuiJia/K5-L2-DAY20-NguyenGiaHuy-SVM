# Báo cáo đồng thuận IAA — N15

## Phạm vi và phương pháp

Em đo trên VN02 và VN07, mỗi clip 20 frame, với cùng 3 bí danh khanh, minh, viet ở cả 2 vòng. Mỗi clip có 3 phép so cặp; tổng cộng 6 phép so ở mỗi vòng. Các bản team-gold không tham gia tính IAA.

Bản v1 của Việt giữ nhãn từ v0; riêng VN03/VN04 chuyển toàn bộ tọa độ theo tỷ lệ 2/3 và 1/3 để khớp ảnh 1280×720. Việc chuyển kích thước không được tính là đã sửa lỗi hình học. Quy tắc v1 giữ nội dung v0 vì 4 CR còn chờ phản hồi.

Box/polygon ghép tại IoU ≥0,5; polyline ghép khi lệch trung bình ≤20 px và đạt hình học khi ≤5 px. α nominal dùng CI bootstrap 95%, seed 20. Kappa/α không xác định được ghi “—”, không thay bằng 1. Flicker dùng min-run=3; các cảnh báo thời gian cần đối chiếu ảnh để loại thay đổi thật.

Script chỉ đọc các shape outside=0 có trong XML, không tự nội suy frame thiếu. Vì vậy số track-frame trong bảng là số nhãn được lưu, không phải số hình CVAT có thể nội suy.

Về dữ liệu thời gian, VN07/VN08 hiện trùng 40/40 hash với bộ ghi 10 s / 2 fps trong hồ sơ thu thập. Em vẫn đo trên đúng 20 ảnh đang gán để phản ánh kết quả hiện có; hai clip chưa đạt yêu cầu 4 s / 5 fps và đã có 2 dòng QCD-27 mức nhẹ. Khi trích lại ảnh, phải cập nhật nhãn và tính lại các báo cáo liên quan.

## Đồng thuận v0 → v1

| Clip | Cặp annotator | F1 micro v0 | F1 micro v1 | ID switch v0 → v1 | ID switch/100 track-frame v0 → v1 |
|---|---|---:|---:|---:|---:|
| VN02 | khanh ↔ minh | 0,497 | 0,598 | 2 → 1 | 1,429 → 0,667 |
| VN02 | khanh ↔ viet | 0,568 | 0,568 | 1 → 1 | 0,794 → 0,794 |
| VN02 | minh ↔ viet | 0,480 | 0,547 | 3 → 1 | 2,381 → 0,787 |
| VN07 | khanh ↔ minh | 0,528 | 0,622 | 5 → 2 | 5,556 → 2,151 |
| VN07 | khanh ↔ viet | 0,385 | 0,420 | 0 → 0 | 0,000 → 0,000 |
| VN07 | minh ↔ viet | 0,585 | 0,662 | 11 → 1 | 11,224 → 1,064 |

## Phân tích bất đồng

1. **VN02, đèn giao thông — EC-02 / R-LIGHT-01 / CR-N15-01:** cặp Khánh–Minh có F1 0,013 → 0,000; v1 có 0 TP/80 FP/52 FN. Khung đèn và phạm vi đèn được gán chưa thống nhất. Bản phân xử giữ 2 cụm hướng về xe, bỏ 2 cụm đèn ngang ở mép phải theo quy tắc hiện hành.
2. **VN02, kiểu vạch — EC-10 / R-SIGN-01 / CR-N15-04:** Khánh–Minh có 4 cặp hình khớp nhưng kappa lane.style=0,000 ở cả 2 vòng. F1 hình vạch tăng 0,267 → 0,286 không giải quyết được bất đồng thuộc tính. Em giữ kết quả này trong bảng thay vì kết luận lớp lane đã đạt.
3. **VN07, vùng drivable — EC-06 / R-TRK-02 / CR-N15-02:** Khánh–Minh có F1 0,127 → 0,185. Một bản chia vùng theo làn, một bản giữ vùng nhìn thấy rộng hơn. Bản phân xử dùng 1 vùng direct, khoét theo xe/người nhìn thấy; không dùng polygon phủ lên thân xe.
4. **VN07, biển quay lưng — EC-01 / R-SIGN-01 / CR-N15-03:** bản phân xử giữ group=other cho biển không đọc được chức năng. Chưa áp dụng đề nghị bỏ toàn bộ biển quay lưng vì CR chưa được duyệt. Các biển cấm nhìn rõ vẫn giữ group=prohibitory.
5. **Giới hạn:** 4 CR chưa có phản hồi duyệt trong hồ sơ; 2 bản overlap v1 của Việt giữ nguyên v0. Do đó em không quy phần F1 tăng cho hiệu quả của guideline mới và không kết luận toàn bộ 3 người đều đã sửa nhãn.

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
| traffic_sign | rectangle | 31 | 24 | 43 | 0,56 | 0,42 | 0,48 | — | — |

F1 gộp (micro): **0,42**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 7 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 7 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 31 | 0,35 | cần sửa quy tắc (< 0,6) |

ID switch: **0** trên 62 track-frame đã khớp → **0,00 / 100 track-frame**

##### minh ↔ viet

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 17 | 3 | 8 | 0,85 | 0,68 | 0,76 | — | — |
| lane | polyline | 24 | 11 | 1 | 0,69 | 0,96 | 0,80 | 9,3 | 0,21 |
| road_curb | polyline | 24 | 6 | 8 | 0,80 | 0,75 | 0,77 | 8,8 | 0,08 |
| traffic_sign | rectangle | 29 | 26 | 33 | 0,53 | 0,47 | 0,50 | — | — |

F1 gộp (micro): **0,66**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 24 | 1,00 | tốt (≥ 0,8) |
| lane.color | 24 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 29 | 0,36 | cần sửa quy tắc (< 0,6) |

ID switch: **1** trên 94 track-frame đã khớp → **1,06 / 100 track-frame**

##### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 26 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 26 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 62 | 3 | 77,5% | 0,711 | [0,610; 0,807] | chỉ cho kết luận thăm dò (0,667–0,800) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

##### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| khanh | 0 | 155 | — |
| minh | 0 | 144 | — |
| viet | 0 | 140 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## Tái lập số liệu

```powershell
python -X utf8 -m svmlab.iaa_video submission/cvat_export/v0/N15_VN02_khanh.xml submission/cvat_export/v0/N15_VN02_minh.xml submission/cvat_export/v0/N15_VN02_viet.xml --v1 submission/cvat_export/v1/N15_VN02_khanh.xml submission/cvat_export/v1/N15_VN02_minh.xml submission/cvat_export/v1/N15_VN02_viet.xml --out out/VN02_iaa.md
python -X utf8 -m svmlab.iaa_video submission/cvat_export/v0/N15_VN07_khanh.xml submission/cvat_export/v0/N15_VN07_minh.xml submission/cvat_export/v0/N15_VN07_viet.xml --v1 submission/cvat_export/v1/N15_VN07_khanh.xml submission/cvat_export/v1/N15_VN07_minh.xml submission/cvat_export/v1/N15_VN07_viet.xml --out out/VN07_iaa.md
```
