# Báo cáo team-gold và QC — N15

## Phạm vi và cách phân xử

Em đối chiếu 20/20 frame của từng overlap với ảnh chuẩn và 3 bản v1. Bản team-gold được tổng hợp trực tiếp từ XML và điều chỉnh theo ảnh. Các bản gán độc lập được giữ nguyên để tính điểm. Team-gold là tham chiếu nội bộ của nhóm, không phải gold do Coach cung cấp.

| Clip | Phần được giữ | Điều chỉnh và căn cứ |
|---|---|---|
| VN02 | Drivable từ Minh; 8 biển, 2 vạch, 3 đoạn curb và 2 đèn luồng chính từ Khánh. | Bỏ đèn ngang Khánh #18/#19 theo R-LIGHT-01; không lấy các vạch kéo qua giao lộ khi không thấy sơn. |
| VN07 | Drivable và 2 vạch biên từ Việt; 6 biển và 4 đoạn curb từ Khánh. | Sửa vạch trái thành L1; không giữ vạch giữa không quan sát rõ; curb phải f013/f014 có occluded=1 do người che. |

VN02 có 16 track, VN07 có 13 track. Việc chọn lại ID trong team-gold không sửa ID trong 6 bản độc lập. Các bất đồng quy tắc chưa được duyệt vẫn ghi trong edge_cases.csv và cr_form.csv.


## Kết quả so với team-gold

| Clip | Annotator | F1 micro | Điểm F1 /13 | ID switch | ID switch/100 track-frame |
|---|---|---:|---:|---:|---:|
| VN02 | khanh | 0,901 | 13,00 | 0 | 0,000 |
| VN02 | minh | 0,659 | 5,92 | 1 | 0,654 |
| VN02 | viet | 0,631 | 4,85 | 1 | 0,781 |
| VN07 | khanh | 0,731 | 8,59 | 0 | 0,000 |
| VN07 | minh | 0,770 | 10,04 | 2 | 1,681 |
| VN07 | viet | 0,768 | 9,96 | 0 | 0,000 |

Điểm tham khảo trung bình 6 bản: **8,73/13**, theo thang của đề HTML; không phải điểm Coach đã chấm.

### F1 theo lớp

| Clip | Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---:|---:|---:|---:|
| VN02 | khanh | drivable | 17 | 29 | 3 | 0,515 |
| VN02 | khanh | lane | 4 | 0 | 0 | 1,000 |
| VN02 | khanh | road_curb | 20 | 0 | 0 | 1,000 |
| VN02 | khanh | traffic_light | 40 | 12 | 0 | 0,870 |
| VN02 | khanh | traffic_sign | 119 | 0 | 0 | 1,000 |
| VN02 | minh | drivable | 20 | 0 | 0 | 1,000 |
| VN02 | minh | lane | 4 | 20 | 0 | 0,286 |
| VN02 | minh | road_curb | 19 | 8 | 1 | 0,809 |
| VN02 | minh | traffic_light | 0 | 80 | 40 | 0,000 |
| VN02 | minh | traffic_sign | 110 | 0 | 9 | 0,961 |
| VN02 | viet | drivable | 20 | 0 | 0 | 1,000 |
| VN02 | viet | lane | 4 | 0 | 0 | 1,000 |
| VN02 | viet | road_curb | 16 | 9 | 4 | 0,711 |
| VN02 | viet | traffic_light | 0 | 54 | 40 | 0,000 |
| VN02 | viet | traffic_sign | 88 | 12 | 31 | 0,804 |
| VN07 | khanh | drivable | 0 | 29 | 20 | 0,000 |
| VN07 | khanh | lane | 0 | 9 | 28 | 0,000 |
| VN07 | khanh | road_curb | 43 | 0 | 0 | 1,000 |
| VN07 | khanh | traffic_sign | 74 | 0 | 0 | 1,000 |
| VN07 | minh | drivable | 17 | 8 | 3 | 0,756 |
| VN07 | minh | lane | 19 | 6 | 9 | 0,717 |
| VN07 | minh | road_curb | 24 | 8 | 19 | 0,640 |
| VN07 | minh | traffic_sign | 59 | 3 | 15 | 0,868 |
| VN07 | viet | drivable | 20 | 0 | 0 | 1,000 |
| VN07 | viet | lane | 28 | 7 | 0 | 0,889 |
| VN07 | viet | road_curb | 24 | 6 | 19 | 0,658 |
| VN07 | viet | traffic_sign | 44 | 8 | 30 | 0,698 |

### Kappa thuộc tính

| Clip | Annotator | Thuộc tính | Số cặp khớp | Kappa |
|---|---|---|---:|---:|
| VN02 | khanh | traffic_light.color | 40 | — |
| VN02 | khanh | lane.style | 4 | — |
| VN02 | khanh | lane.color | 4 | — |
| VN02 | khanh | traffic_sign.group | 119 | 1,000 |
| VN02 | minh | traffic_light.color | 0 | — |
| VN02 | minh | lane.style | 4 | 0,000 |
| VN02 | minh | lane.color | 4 | — |
| VN02 | minh | traffic_sign.group | 110 | 1,000 |
| VN02 | viet | traffic_light.color | 0 | — |
| VN02 | viet | lane.style | 4 | 0,000 |
| VN02 | viet | lane.color | 4 | — |
| VN02 | viet | traffic_sign.group | 88 | 0,623 |
| VN07 | khanh | traffic_light.color | 0 | — |
| VN07 | khanh | lane.style | 0 | — |
| VN07 | khanh | lane.color | 0 | — |
| VN07 | khanh | traffic_sign.group | 74 | 1,000 |
| VN07 | minh | traffic_light.color | 0 | — |
| VN07 | minh | lane.style | 19 | — |
| VN07 | minh | lane.color | 19 | — |
| VN07 | minh | traffic_sign.group | 59 | 1,000 |
| VN07 | viet | traffic_light.color | 0 | — |
| VN07 | viet | lane.style | 28 | — |
| VN07 | viet | lane.color | 28 | — |
| VN07 | viet | traffic_sign.group | 44 | 0,405 |

Dấu — là không xác định do thiếu cặp hoặc chỉ có một giá trị.

## Kết quả QC 2

Mẫu 64 nhãn khác nhau trên 8 clip riêng, 8 nhãn/clip. Sau hợp nhất XML mới, em kiểm lại mẫu VN03/VN04 tại f000/f006/f012/f019, dùng đúng ID/lớp của bản mới; kết quả cũ được giữ trong lịch sử Git. Mẫu chọn có chủ đích, không suy rộng tỷ lệ cho toàn bộ 200 ảnh.

| Clip | Nhãn kiểm | Nặng | Chính | Nhẹ |
|---|---:|---:|---:|---:|
| VN01 | 8 | 0 | 0 | 0 |
| VN03 | 8 | 0 | 8 | 0 |
| VN04 | 8 | 0 | 1 | 0 |
| VN05 | 8 | 0 | 0 | 0 |
| VN06 | 8 | 0 | 0 | 0 |
| VN08 | 8 | 0 | 0 | 0 |
| VN09 | 8 | 0 | 0 | 0 |
| VN10 | 8 | 0 | 0 | 0 |
| Tổng | 64 | 0 | 9 | 0 |

Lỗi chính **9/64=14,06%**. VN03 còn style vạch và vùng drivable cần sửa; VN04 còn drivable f012 cắt qua mặt đường rõ. Mã QC1-06 và QC1-07 mức chính theo Day 11. Không lấy lỗi của bản XML cũ áp cho bản mới.

## Kiểm dữ liệu QCD-25…27

| Mã | Phạm vi | Kết quả và giới hạn |
|---|---|---|
| QCD-25 | 10 nguồn | 10 dòng có URL/giấy phép. VN05 còn mâu thuẫn ngày quay đã ghi note. |
| QCD-26 | Hồ sơ công khai | Slide không dùng ảnh hoặc GPS. Ảnh giữ Drive nhóm; chưa kiểm riêng tư chi tiết toàn bộ 200 ảnh. |
| QCD-27 | 200 ảnh | Đúng tên, kích thước và số lượng. VN05/VN06 theo ghi chú Minh và VN07/VN08 theo ghi chú Khải vẫn dùng 10 s / 2 fps, khác 4 s / 5 fps. Có 4 lỗi dữ liệu nhẹ, đếm riêng khỏi mẫu 64 nhãn. |

Phiếu giữ 10 cột mẫu: 64 dòng nhãn và 21 dòng QCD.

## Quyết định

**↻ Rework** — lỗi chính 9/64 = 14,1% > 5%. Cần sửa nhãn và nhịp dữ liệu rồi lấy mẫu kiểm lại trước khi Release.

## Dấu vết đầu vào

- `N15_VN01_khanh.xml` · `f839ba81ff59ec9fa860264159e9bfe0637ccef65c01b34d054c384f0b15ccd8`
- `N15_VN02_khanh.xml` · `f48d6de6ee2598d2969bcc0e42310e025ec2fcbcf2f028bc4a572c3f0a25ba0f`
- `N15_VN02_minh.xml` · `cc2f4857ff14974a4f8c031c625c8f54d565fe9b4a27444c027d789dcd7263b9`
- `N15_VN02_team-gold.xml` · `2a3d0648ef515fc91ce6b4c244e30cb267cb2eef026b88c2dede444cfbbe53fa`
- `N15_VN02_viet.xml` · `64f88b5a0b08b8d1354f981d4d5c50e2a503099631b22885fc8b58767b736ac0`
- `N15_VN03_viet.xml` · `b9bef27c46becc4f07c94cd5d3b65692585a81948c537d9a203e8f7b42482977`
- `N15_VN04_viet.xml` · `b214d919f3ceef8e8318483a8510935dbbecbbc1918856a9b1cd6563e5b39a7a`
- `N15_VN05_minh.xml` · `49d9798fe53567a837e1cada374a7b304c0a85175030757ec1f5af1dad74a566`
- `N15_VN06_minh.xml` · `7ca0e6eb3232a414e55bd646bc135be7db65f09c661e7ea46ae614ce38bafc6c`
- `N15_VN07_khanh.xml` · `ef04e8e4b75f66365995f2ffc1b2ecbcb135ba55c9f5f8892b98fb66e724466e`
- `N15_VN07_minh.xml` · `dffbb1ffc6698ca691a5a8f0d5f3210adfc9cf902f716ac0bdc612bb8cd8a1ef`
- `N15_VN07_team-gold.xml` · `b962a42930ad7018be113380689ceb83fb4e39198f157b6bfdfe59a71b3b99e1`
- `N15_VN07_viet.xml` · `24fea7ad351f0bbc0a2a51a98db629ed096396dd4163f52fbe319b9caf469ef3`
- `N15_VN08_khai.xml` · `bce8edebf22ab6ccc21f8f414a587206d425f7ca4ea8fff85b8b39a58f030bfc`
- `N15_VN09_huy.xml` · `9d0ab429d2160e24b75d20a1a1933ad9eceb79969157ea2f49399b19230a5126`
- `N15_VN10_huy.xml` · `99dd5fed0b66520b33444bd6efa38e76c29b8c4844e46d0eba123700c78061e2`
- `qc2_sheet.csv` · `25f25627b5d0f4fd99505cba641ccbf5f5325a24489f8984cbfcba711ee1a923`
- `sources.csv` · `9677d398522361d6134c126b72d3949c078e44e60af545f161b96ea4f8ce54a2`

## Tái lập số liệu

```powershell
python -X utf8 -m svmlab.gold_compare --gold submission/cvat_export/v1/N15_VN02_team-gold.xml submission/cvat_export/v1/N15_VN02_khanh.xml submission/cvat_export/v1/N15_VN02_minh.xml submission/cvat_export/v1/N15_VN02_viet.xml --out out/VN02_gold.md
python -X utf8 -m svmlab.gold_compare --gold submission/cvat_export/v1/N15_VN07_team-gold.xml submission/cvat_export/v1/N15_VN07_khanh.xml submission/cvat_export/v1/N15_VN07_minh.xml submission/cvat_export/v1/N15_VN07_viet.xml --out out/VN07_gold.md
```
