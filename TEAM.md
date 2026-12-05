# Nhóm N15 — 10 clip, 200 frame

- **Lớp:** K5-L2 · **nhóm:** N15 · **lead:** Nguyễn Gia Huy.
- **Kho dữ liệu chung:** [Drive của nhóm — clips, frames và contact sheet](https://drive.google.com/drive/folders/1CVltVVV4pBVxTrL8GH3D4MXzkRJ3Ei2o). Pull GitHub không tải ảnh hoặc task CVAT về máy thành viên.
- Theo đề `Lab_Day_20.html` Coach cung cấp: **10 video nguồn khác nhau → 10 clip × 4 giây × 5 fps = 200 frame**, rộng 1280 px, giữ tỷ lệ hình.
- Đã tải từ Drive và kiểm **200 ảnh, 20 ảnh/clip, 200 SHA-256 khác nhau**. Bản thu thập ban đầu của VN03 rộng 1920 px, VN04 rộng 3840 px; bộ chuẩn hóa tại `data/submission_upload/frames/` gồm **200 ảnh 1280×720** đã được tải lên [Drive — submission_upload](https://drive.google.com/drive/folders/12JEG8W6LhlOzCPd5HqT3-8jDNjYbrDD8) ngày **05/12/2026**. Bản tải gốc giữ tại `data/self_collected/frames/`.
- Lead xác nhận cả 5 thành viên đã che mặt và biển số. Đây là xác nhận của nhóm; chưa phải kết quả kiểm riêng tư chi tiết 200 ảnh. Đối chiếu hồ sơ thu thập và hash cho thấy VN07/VN08 còn dùng bộ 10 s / 2 fps; đã ghi 4 lỗi QCD-27. Chưa đối chiếu timestamp của 8 clip còn lại.
- `submission/sources.csv` ghi đủ 10 nguồn; **10/10 nguồn hiện có Creative Commons Attribution** theo metadata YouTube kiểm ngày 04/12/2026. Phiên bản CC BY 3.0 lấy từ CSV Coach. Tên 10 file clip đã đối chiếu trực tiếp trên Drive: VN01–VN08 là `VNxx.mp4`, VN09/VN10 là `VNxx_4s.mp4`. Chưa đo duration/timestamp video Drive; VN07/VN08 có bằng chứng sai nhịp lấy ảnh từ hồ sơ thu thập và 40/40 file trùng hash.
- **Ngày quay khác ngày đăng:** VN02/VN08 công bố tháng 12/2024; VN05 ghi tháng 8/2025 nhưng mâu thuẫn ngày đăng 13/01/2025, cần xác minh. 7 nguồn khác chưa công bố ngày quay trong mô tả đã đọc; để trống đúng mục 7 “Ngày quay (nếu biết)”. CSV giữ ngày đăng trong `note`, không dùng thay ngày quay. Không tự thêm ngày 01 khi chỉ biết tháng/năm.
- Dữ liệu ảnh/clip và contact sheet lưu trong **Drive lớp**, không đưa lên GitHub public theo mục 3 “An toàn và quyền riêng tư” của đề. Gói để upload: `data/submission_upload/` gồm `sources.csv`, `contact_sheet.jpg`, `frames/`; Git bỏ qua `data/`. GitHub giữ TEAM.md, sources.csv và các hồ sơ/XML đã làm sạch.
- **Đã đồng bộ bộ chuẩn ngày 05/12/2026:** dùng [thư mục submission_upload trên Drive chung](https://drive.google.com/drive/folders/12JEG8W6LhlOzCPd5HqT3-8jDNjYbrDD8), gồm `frames/VN01`–`frames/VN10` (**20 ảnh/thư mục, 200 ảnh 1280×720**), `sources.csv` và `contact_sheet.jpg`. Drive xác nhận **213/213 mục** tải xong (202 file và 11 thư mục con). Cả nhóm lấy ảnh từ bộ này khi tạo task; các thư mục thu thập cũ vẫn được giữ. Nếu đã gán VN03/VN04 trên ảnh kích thước cũ, không nhập XML sang ảnh mới mà chưa chuyển tọa độ đúng tỷ lệ và kiểm lại.

Đề mới dùng dữ liệu tự thu thập, không cần tạo `pool.txt` hoặc phân lại bằng mã phiên. README/SUBMISSION và script kiểm phiên vẫn có thông số bài cũ; không dùng kết quả đó để khẳng định bộ 10 × 20 đã đạt toàn bộ yêu cầu mới.

## 1. Thành viên và trách nhiệm

| **Thành viên** | **Tài khoản GitHub** | **Bí danh XML** | **Vai vòng 1 → vòng 2** | **Phần việc chịu trách nhiệm** |
| -------------- | -------------------- | --------------- | ----------------------- | ------------------------------ |
| Nguyễn Quốc Khánh | `kanzh24` | `khanh` | Annotator A → Annotator A, sau đó kiểm chéo | Thu thập VN01/VN02; gán độc lập VN02 + VN07 ở cả 2 vòng, gán riêng VN01; sau khi lưu v1 kiểm chéo clip riêng của Việt. |
| Nguyễn Quốc Việt | `nguyenquocviet1002` | `viet` | Annotator B → Annotator B, sau đó kiểm chéo | Thu thập VN03/VN04; gán độc lập VN02 + VN07 ở cả 2 vòng, gán riêng VN03/VN04; tổng hợp nguồn, sau khi lưu v1 kiểm chéo clip riêng của Minh. |
| Đoàn Quang Minh | `doanquangminh14` | `minh` | Annotator C → Annotator C, sau đó kiểm chéo | Thu thập VN05/VN06; gán độc lập VN02 + VN07 ở cả 2 vòng, gán riêng VN05/VN06; tổng hợp ca khó, sau khi lưu v1 kiểm chéo clip riêng của Khánh. |
| Mai Quang Khải | `twilightzone2914` | `khai` | Reviewer / QA, Annotator → Reviewer / QA, Annotator | Thu thập VN07/VN08; gán riêng VN08; sau khi có đủ v1 độc lập, phân xử 2 overlap thành team-gold, kiểm clip VN09 và tổng hợp QC ít nhất 60 nhãn clip riêng. |
| Nguyễn Gia Huy | `VamosHuiJia` | `huy` | Lead, Guideline owner, Annotator → Lead, kiểm chéo | Thu thập VN09/VN10; gán riêng VN09/VN10; quản lý guideline/CR, kiểm VN08, tổng hợp số liệu, gói nộp và 5 slide. Bản VN08 đã review là thử nghiệm pre-label; chưa coi là bản độc lập của Khải. |

**Thu thập vẫn là 2 video/người.** Phân công label cuối của nhóm: Khánh 1 clip riêng, Việt 2, Minh 2, Khải 1, Huy 2; tổng 8 clip riêng. Huy nhận thêm VN10 theo phân công cuối của lead. Ba annotator Khánh/Việt/Minh cùng làm 2 overlap. Không chia 20 frame của 1 clip cho nhiều người; trên overlap, mỗi annotator làm **đủ cả 20 frame** trong task riêng.

## 2. Phụ trách thu thập clip và nguồn

Giữ đúng 10 nguồn đã phân. Khoảng cắt là `[start, start + 4 s)`; 20 ảnh dự kiến tại 0,0; 0,2; …; 3,8 giây. Đây là kế hoạch thời gian, chưa phải phép kiểm từ video gốc.

| Người làm | Clip mới / mã metadata | Link video nguồn | Đoạn 4 giây trên video gốc | Frame toàn nhóm | Cảnh / phần tử được metadata gợi ý |
|---|---|---|---|---|---|
| Nguyễn Quốc Khánh | **VN01** / `clip_023` | [Mở video](https://youtu.be/mLbwXWPyGmc?t=1276) | 00:21:16 → 00:21:20 | F001–F020 | day; `traffic_light` |
| Nguyễn Quốc Khánh | **VN02** / `clip_084` | [Mở video](https://youtu.be/Gb8T3j2H890?t=867) | 00:14:27 → 00:14:31 | F021–F040 | night; `traffic_light / traffic_sign` |
| Nguyễn Quốc Việt | **VN03** / `clip_126` | [Mở video](https://youtu.be/jQInS_5SpD8?t=332) | 00:05:32 → 00:05:36 | F041–F060 | dusk; `road_curb` |
| Nguyễn Quốc Việt | **VN04** / `clip_226` | [Mở video](https://youtu.be/5blZbTi2DfM?t=812) | 00:13:32 → 00:13:36 | F061–F080 | day; `road_curb` |
| Đoàn Quang Minh | **VN05** / `clip_011` | [Mở video](https://youtu.be/6JuxWcAf-wM?t=2113) | 00:35:13 → 00:35:17 | F081–F100 | day; `road_arrow / traffic_light` |
| Đoàn Quang Minh | **VN06** / `clip_406` | [Mở video](https://youtu.be/Cm6lvWc9c8E?t=476) | 00:07:56 → 00:08:00 | F101–F120 | day; `road_curb` |
| Mai Quang Khải | **VN07** / `clip_083` | [Mở video](https://youtu.be/qJgXIqXMUhc?t=2410) | 00:40:10 → 00:40:14 | F121–F140 | day; `traffic_sign` |
| Mai Quang Khải | **VN08** / `clip_086` | [Mở video](https://youtu.be/ESAeLT-WZdY?t=2264) | 00:37:44 → 00:37:48 | F141–F160 | night; `lane` |
| Nguyễn Gia Huy | **VN09** / `clip_024` | [Mở video](https://youtu.be/_z6S_QwVaqw?t=679) | 00:11:19 → 00:11:23 | F161–F180 | day; `road_curb` |
| Nguyễn Gia Huy | **VN10** / `clip_233` | [Mở video](https://youtu.be/4CFpQ8JSOAk?t=332) | 00:05:32 → 00:05:36 | F181–F200 | day; `crosswalk` |

Metadata mô tả 7 clip ban ngày, 1 chạng vạng, 2 ban đêm. Không gán `road_arrow`/`crosswalk` chỉ vì metadata có gợi ý: phạm vi guideline v0 gồm **lane, road_curb, drivable, traffic_sign, traffic_light**.

## 3. Dẫn chứng phân công nằm ở đâu trong đề?

Đối chiếu **`Lab_Day_20.html` bản Coach gửi** (đề 10 clip × 20 frame). Các dòng dưới là vị trí trong bản HTML Huy đang có; nếu bản khác đổi dòng, tìm đúng tên mục hoặc câu trích. README/SUBMISSION và `lab/AGENTS.md` của repo còn thông số bài cũ 7 clip × 50 frame, không dùng số clip/frame cũ để chia bộ này.

| Nội dung phải làm | Vị trí trong đề Coach | Dẫn chứng / cách áp dụng cho N15 |
|---|---|---|
| 2 overlap + 8 clip riêng | **Mục 3 → Chia 10 clip trong nhóm**, dòng 423–428 | Bảng ghi overlap **2 clip / 40 frame**, clip riêng **8 clip / 160 frame**. N15 chọn VN02 và VN07 làm overlap; 8 clip còn lại là riêng. |
| Nhóm 5 người phân 8 clip riêng thế nào? | **Mục 3 → Chia 10 clip trong nhóm → Clip riêng**, dòng 428 | “mỗi người gán nhãn 2 clip, Reviewer 1, Guideline owner 1”. Đề đưa mẫu 2 + 2 + 2 + 1 + 1. Phân công cuối của N15 chuyển VN10 từ Khánh sang Huy: Khánh/Việt/Minh/Khải/Huy lần lượt 1 + 2 + 2 + 1 + 2 clip riêng, vẫn đủ 8; đây là điều chỉnh của nhóm so với mẫu ban đầu. |
| Không chia đôi frame của overlap | **Mục 6 → Task 0, ý 4**, dòng 523 | “mỗi người gán nhãn một task”. Mỗi annotator gán cả 20 frame của từng overlap trên task riêng; không phải Khánh làm 7 frame, Việt 7, Minh 6. |
| Overlap xong có phải làm riêng? | **Mục 6 → Task 3, ý 1**, dòng 572 | “Mỗi người gán nhãn làm 2 overlap clip trước ... xong mới làm clip riêng.” **Có:** sau overlap vẫn làm phần clip riêng được phân; theo phân công cuối, Khánh làm VN01, Việt làm VN03/VN04, Minh làm VN05/VN06. |
| Không trao đổi đáp án overlap trước Task 5 | **Mục 6 → Kickoff → Annotator**, dòng 490–500; **Task 3, ý 1** | Mỗi annotator tự kiểm và sửa trên bản của mình. Dùng cùng model gốc được, không chép bản human-review của nhau. |
| Gán track xuyên suốt 20 frame | **Mục 2 → Vì sao gán nhãn video**; **Task 3, ý 2–5** | Giữ ID, đổi thuộc tính đúng thời điểm, nội suy rồi kiểm các frame giữa. 20 frame là 1 chuỗi; không coi mỗi ảnh là 1 bộ ID mới. |
| Phải xuất định dạng nào? | **Mục 6 → Task 3, ý 6**, dòng 577; **Mục 7 → Gói nộp**, dòng 660 | “CVAT for video 1.1”, tên `nhom_clip_nguoigan.xml`; overlap mỗi annotator 1 XML/clip và thêm team-gold sau phân xử. |
| Clip riêng vẫn phải có nhãn để QC | **Mục 6 → Task 6, ý 4**, dòng 632 | “lấy ít nhất 60 nhãn từ các clip riêng”. QC 60 **nhãn**, không phải 60 ảnh hoặc 60 track tùy ý. |
| Ảnh/clip không đăng công khai | **Mục 3 → An toàn và quyền riêng tư**, dòng 445 | “Dữ liệu chỉ lưu trong thư mục Drive của lớp; không đăng công khai.” Contact sheet giữ trong gói Drive; không stage ảnh cùng hồ sơ GitHub public. |

Các **mã VNxx, tên người phụ trách cụ thể và cặp VN02/VN07** là phân công của N15 theo yêu cầu của lead, không phải Coach chỉ định đích danh. VN02 có giao lộ đêm/đèn; VN07 có đường hẹp/vạch mờ và nhiều che khuất. Nhóm chọn cặp này theo mục 3 (1 giao lộ có đèn + 1 đoạn vạch mờ/bị che); không khẳng định có phép xếp hạng độ khó định lượng cả 10 clip.

## 4. Chính xác từng người gán clip và frame nào?

**Mỗi clip trong bảng là toàn bộ thư mục `frames/VNxx/`, đủ `VNxx_f000.jpg` đến `VNxx_f019.jpg` (20 ảnh).** Các ảnh đã chia ban đầu là phân công **thu thập**, không tự động là phân công **label**. VN10 do Huy thu thập và gán trong phân công cuối; VN02 do Khánh thu thập nhưng cả 3 annotator có bản độc lập.

| Thành viên | Gán overlap trước — đủ 40 frame/người | Sau đó gán clip riêng | Tổng frame phải kiểm/gán vòng 1 | XML vòng 1 cần bàn giao |
|---|---|---|---:|---|
| **Khánh** (`khanh`) | VN02: `VN02_f000.jpg` → `VN02_f019.jpg`; VN07: `VN07_f000.jpg` → `VN07_f019.jpg` | VN01: `VN01_f000.jpg` → `VN01_f019.jpg` | **60** | `N15_VN02_khanh.xml`, `N15_VN07_khanh.xml`, `N15_VN01_khanh.xml`|
| **Việt** (`viet`) | VN02: `VN02_f000.jpg` → `VN02_f019.jpg`; VN07: `VN07_f000.jpg` → `VN07_f019.jpg` | VN03: `VN03_f000.jpg` → `VN03_f019.jpg`; VN04: `VN04_f000.jpg` → `VN04_f019.jpg` | **80** | `N15_VN02_viet.xml`, `N15_VN07_viet.xml`, `N15_VN03_viet.xml`, `N15_VN04_viet.xml` |
| **Minh** (`minh`) | VN02: `VN02_f000.jpg` → `VN02_f019.jpg`; VN07: `VN07_f000.jpg` → `VN07_f019.jpg` | VN05: `VN05_f000.jpg` → `VN05_f019.jpg`; VN06: `VN06_f000.jpg` → `VN06_f019.jpg` | **80** | `N15_VN02_minh.xml`, `N15_VN07_minh.xml`, `N15_VN05_minh.xml`, `N15_VN06_minh.xml` |
| **Khải** (`khai`) | Không nhận bản overlap độc lập vòng 1; chờ đủ bản để review/phân xử đúng bước | VN08: `VN08_f000.jpg` → `VN08_f019.jpg` | **20** | `N15_VN08_khai.xml` |
| **Huy** (`huy`) | Không nhận bản overlap độc lập vòng 1; giữ guideline và tổng hợp | VN09: `VN09_f000.jpg` → `VN09_f019.jpg`; VN10: `VN10_f000.jpg` → `VN10_f019.jpg` | **40** | `N15_VN09_huy.xml`, `N15_VN10_huy.xml` |

**Kiểm phép chia:** 2 overlap × 3 annotator × 20 = 120 lượt frame; 8 clip riêng × 20 = 160 lượt frame; tổng **280 lượt frame / 14 phần gán**, nhưng chỉ **200 ảnh nguồn khác nhau**. Overlap được 3 người gán lặp có chủ đích để đo IAA, không phải dữ liệu bị trùng sai. Khải gán 1 clip riêng, Huy gán 2 clip riêng theo phân công cuối. Hồ sơ hiện lưu 13 XML v0 (đủ 6 overlap), 14 bản v1 của thành viên và 2 team-gold; không dựng lại v0 VN01 từ kết quả v1.

Mỗi người gán **mọi đối tượng xuất hiện thuộc 5 lớp đã chốt**: `lane`, `road_curb`, `drivable`, `traffic_sign`, `traffic_light`; không chia lớp kiểu “Khánh chỉ gán lane”. Không ép một ảnh phải có đủ cả 5 lớp nếu không xuất hiện. Dùng thuộc tính và vùng không gán trong guideline v0; không gán xe/người. Phải kiểm **20/20 frame**, được vẽ keyframe rồi nội suy, không phải chỉ sửa 10 frame đầu. “10 track đầu” là phạm vi thử nghiệm ở Task 2, không giới hạn Task 3.

## 5. Round 1 — thao tác và bàn giao

1. Đọc `submission/guideline_v0.pdf`. Giữ nguyên 5 Rule ID hiện có; thay đổi quy tắc phải có CR được duyệt.
2. **Hai overlap: VN02 và VN07.** Ba annotator Khánh, Việt, Minh mỗi người nhận 2 task riêng, cùng bộ ảnh chuẩn và cùng guideline. Không xem/chép bản đã sửa của người khác; chưa trao đổi bất đồng trước Task 5.
3. Theo phương án trong `submission/prelabel_report.md`, có thể dùng cùng bản SAM 3 gốc làm khởi tạo rồi mỗi người tự sửa. Task trống mới tạo chưa có nghĩa đã chạy SAM 3. Không lấy bản human-review của người khác làm kết quả độc lập.
4. Trong CVAT dùng **Track**, gán toàn bộ 20 frame (f000–f019) cho cả 5 lớp trong phạm vi; giữ ID, `outside`/occlusion và thay đổi màu đèn đúng frame. Chỉ có 20 ảnh nhưng có thể có nhiều track/nhãn hơn 20.
5. Xuất **CVAT for video 1.1** vào `submission/cvat_export/v0/`: `N15_VN02_khanh.xml`, `N15_VN07_khanh.xml`; tương tự `viet`, `minh` (**6 XML độc lập**). Giữ nguyên bản v0 trước khi sửa vòng 2.
6. Sau khi lưu 2 XML overlap, 3 annotator làm 2 clip riêng/người theo bảng mục 4. Khải làm VN08 và Huy làm VN09 song song. Lưu bản vòng 1 ban đầu vào `submission/cvat_export/v0/` (**6 overlap + 8 riêng = 14 XML**); khi đo IAA chỉ chọn 3 XML **cùng một overlap**, không đem các clip khác nhau so với nhau. Ghi ca khó thực tế vào `submission/edge_cases.csv`.
7. Bản VN08 Huy đã review nằm trong `submission/prelabel/` là bằng chứng thử model Task 2. Khải có thể dùng bản model gốc để tự review, nhưng không đổi tên bản Huy đã sửa thành `N15_VN08_khai.xml` rồi coi là Khải tự làm. Chỉ bàn giao XML thực tế của đúng người gán.

Danh sách dưới là các task được tạo khi bắt đầu phân công; lúc khởi tạo có 20 ảnh/task và chưa có nhãn. Kết quả bàn giao hiện căn cứ 16 XML v1 trong repo. VN09/VN10 dùng task của Huy ở bảng dưới. Hai team-gold được tổng hợp trực tiếp từ XML và đối chiếu ảnh đủ 20 frame/clip; chưa nhập các bản tổng hợp mới này trở lại CVAT. Link dưới trỏ tới CVAT trên **máy Huy**; mở `localhost` trên máy khác sẽ trỏ tới CVAT của máy đó, không tự truy cập được máy Huy. Các task chưa gán tài khoản CVAT cho từng thành viên; bí danh trong tên chỉ phân công công việc.

| Annotator | VN02 — overlap ban đêm | VN07 — overlap ban ngày |
|---|---|---|
| Khánh (`khanh`) | [Task 63 / Job 139](http://localhost:8080/tasks/63/jobs/139) | [Task 64 / Job 138](http://localhost:8080/tasks/64/jobs/138) |
| Việt (`viet`) | [Task 65 / Job 140](http://localhost:8080/tasks/65/jobs/140) | [Task 66 / Job 141](http://localhost:8080/tasks/66/jobs/141) |
| Minh (`minh`) | [Task 67 / Job 142](http://localhost:8080/tasks/67/jobs/142) | [Task 68 / Job 143](http://localhost:8080/tasks/68/jobs/143) |

**8 task clip riêng — mỗi task đủ 20 frame:**

| Người làm | Clip riêng 1 | Clip riêng 2 |
|---|---|---|
| Khánh | [VN01 — Task 69 / Job 144](http://localhost:8080/tasks/69/jobs/144) | — |
| Việt | [VN03 — Task 71 / Job 147](http://localhost:8080/tasks/71/jobs/147) | [VN04 — Task 72 / Job 146](http://localhost:8080/tasks/72/jobs/146) |
| Minh | [VN05 — Task 73 / Job 148](http://localhost:8080/tasks/73/jobs/148) | [VN06 — Task 74 / Job 149](http://localhost:8080/tasks/74/jobs/149) |
| Khải | [VN08 — Task 75 / Job 150](http://localhost:8080/tasks/75/jobs/150) | — |
| Huy | [VN09 — Task 78 / Job 153](http://localhost:8080/tasks/78/jobs/153) | [VN10 — Task 79 / Job 154](http://localhost:8080/tasks/79/jobs/154) |

VN08 Task 62 / Job 137 cũ vẫn giữ **26 track** Huy đã review, không bị thay bằng task mới. Nếu thành viên dùng CVAT riêng, tải **đúng cùng 20 ảnh 1280 px/clip**, tạo task tên theo mẫu N15 và dùng 5 lớp/thuộc tính từ guideline + taxonomy; không nhập đường dẫn `D:` của máy Huy vào máy mình. Các bản cùng overlap phải có tên ảnh, thứ tự f000–f019 và kích thước trùng nhau. Pull GitHub chỉ nhận hồ sơ, không nhận task, tài khoản CVAT hay ảnh.

Tên ảnh chuẩn `VNxx_f000.jpg` … `VNxx_f019.jpg`. Mỗi task chứa đúng 20 ảnh theo thứ tự tên, không lấy mẫu lại hoặc nhân bản ảnh. XML frame là 0–19; mã F001–F200 trong bảng thu thập chỉ để kiểm đếm.

## 6. Sau khi có 6 XML overlap v0 và phần clip riêng

1. Chạy IAA từ các bản thật: F1, độ lệch polyline, kappa/alpha, ID switch/flicker; chọn 3 bất đồng để đối chiếu, ghi đúng số thực tìm thấy.
2. Triage ít nhất 5 ca A/B/C/D; chuẩn bị ít nhất 3 CR và lưu phản hồi Coach. Chỉ CR đã duyệt được đưa vào guideline v1/changelog; mục tiêu ít nhất 1 CR được duyệt.
3. Cùng 3 annotator sửa độc lập cả 2 overlap theo v1, xuất **6 XML v1**, đo lại trước khi kiểm chéo. Sau đó phân xử thành **2 XML team-gold** riêng; giữ các bản v1 độc lập. Bộ hiện tại tổng hợp team-gold trực tiếp từ XML, có bảng nguồn và lý do trong gold_report.md.
4. QC ít nhất **60 nhãn phân biệt** trên clip riêng; kiểm nguồn/giấy phép, riêng tư và định dạng dữ liệu, ghi lỗi thật. Tính số liệu rồi viết `✓ Release` / `⏸ Hold` / `↻ Rework` theo quy tắc.
5. Hoàn thiện `guideline_v1.pdf`, `changelog.md`, `iaa_report.md`, `gold_report.md`, `qc2_sheet.csv`, `decision.md`, `present.pdf` 5 slide và hồ sơ CR. Đóng gói cùng hồ sơ pre-label đã có và dữ liệu Drive.

Giữ cùng 3 bí danh trên 2 overlap đến khi xuất đủ bản v1 để so v0 → v1 công bằng, rồi đổi vai kiểm chéo/phân xử (hướng dẫn repo `lab/AGENTS.md`, phần “Task 4 và Task 6”, cùng mục “Vai” của đề Coach). Clip riêng sửa các nhãn bị ảnh hưởng bởi CR đã duyệt rồi lưu bản cuối vào `submission/cvat_export/v1/` đúng người gán. Bộ cuối v1 có **8 XML riêng + 6 XML overlap độc lập + 2 XML team-gold = 16 XML**. Không thay bản độc lập bằng team-gold để làm đẹp IAA.

## 7. Ngày quay và ngày đăng — bằng chứng nguồn

Đã đọc metadata và mô tả của **10/10 video YouTube** ngày 04/12/2026, không tải lại video dài. Cả 10 nguồn hiện trả về giấy phép Creative Commons Attribution; bản CSV Coach ghi CC BY 3.0. `recorded_date` giữ **đúng mức tháng/năm** được tác giả công bố, hoặc để trống nếu chưa biết theo **mục 7 → Các cột sources.csv** (dòng 676: “Ngày quay (nếu biết)”). Ngày dưới tiêu đề YouTube là ngày đăng; không tự dùng làm ngày quay.

| Clip / nguồn | Ngày đăng YouTube | Ngày quay công bố trong mô tả | Cách ghi trong CSV |
|---|---|---|---|
| [VN01](https://www.youtube.com/watch?v=mLbwXWPyGmc) | 2026-06-18 | Chưa thấy công bố | `recorded_date` trống; ngày đăng trong note |
| [VN02](https://www.youtube.com/watch?v=Gb8T3j2H890) | 2024-12-22 | December 2024 | `2024-12`; không tự thêm ngày |
| [VN03](https://www.youtube.com/watch?v=jQInS_5SpD8) | 2026-11-10 | Chưa thấy công bố | Trống; không suy từ “Chủ nhật” trong tiêu đề |
| [VN04](https://www.youtube.com/watch?v=5blZbTi2DfM) | 2024-10-27 | Chưa thấy công bố ngày/tháng/năm | Trống; không suy từ “autumn” |
| [VN05](https://www.youtube.com/watch?v=6JuxWcAf-wM) | 2025-01-13 | August 2025 | `2025-08` **theo lời nguồn, có mâu thuẫn**: tháng quay sau ngày đăng; note ghi rõ cần xác minh, không coi là ngày đã xác nhận |
| [VN06](https://www.youtube.com/watch?v=Cm6lvWc9c8E) | 2024-11-20 | Chưa thấy công bố ngày/tháng/năm | Trống; không suy từ “fall” |
| [VN07](https://www.youtube.com/watch?v=qJgXIqXMUhc) | 2024-12-11 | Chưa thấy công bố ngày/tháng/năm | Trống; không suy từ “late autumn” |
| [VN08](https://www.youtube.com/watch?v=ESAeLT-WZdY) | 2024-12-26 | December 2024 | `2024-12`; không tự thêm ngày |
| [VN09](https://www.youtube.com/watch?v=_z6S_QwVaqw) | 2026-11-18 | Chưa thấy công bố | Trống; không lấy ngày đăng thay ngày quay |
| [VN10](https://www.youtube.com/watch?v=4CFpQ8JSOAk) | 2026-08-11 | Chưa thấy công bố | Trống; ngày đăng trong note |

## 8. Phần nào đã có, phần nào chưa thể coi là xong?

| Hạng mục | Trạng thái thực tế |
|---|---|
| Nguồn | 10/10 nguồn có metadata CC; tên 10/10 clip đã kiểm trên Drive; ngày quay công bố ở mức tháng/năm cho 3 nguồn, trong đó VN05 có mâu thuẫn đã ghi note. 7 nguồn không biết ngày quay, không tự điền ngày đăng thay thế. |
| Ảnh và contact sheet | Đã kiểm 200/200 ảnh, đủ 20/clip; bản chuẩn hóa 200 ảnh 1280 × 720 tại `data/submission_upload/frames/`. Đã tải đủ bộ ảnh, contact sheet và sources.csv lên [Drive — submission_upload](https://drive.google.com/drive/folders/12JEG8W6LhlOzCPd5HqT3-8jDNjYbrDD8) ngày 05/12/2026, gồm cả VN03/VN04 chuẩn hóa; Drive báo hoàn tất 213/213 mục. |
| 4 loại cảnh bắt buộc | Đã xem ảnh đầu/cuối 10 clip (20 ảnh) và contact sheet. Có bằng chứng rõ cho vạch làn VN05 f019 / VN10 f019; không vạch/vạch mờ VN06 f000 / VN07 f000; nhiều biển giao thông VN02 f019 / VN05 f000. Giao lộ có đèn xác nhận rõ ở VN02; **chưa xác nhận được clip thứ 2** đạt tiêu chí này qua mẫu đã xem. Metadata gợi ý traffic_light ở VN01/VN05 không tự chứng minh có giao lộ có đèn. Cần rà đủ chuỗi/Coach xác nhận, không đánh dấu đủ 4 nhóm cảnh hoặc tự đổi clip sau mốc khóa dữ liệu. |
| Hình học/thời gian và riêng tư | Đã kiểm kích thước, số lượng và hash ảnh. VN07/VN08 có 40/40 ảnh trùng bộ thu thập 10 s / 2 fps, khác yêu cầu 4 s / 5 fps; đã ghi 4 lỗi QCD-27 mức nhẹ. Chưa đối chiếu timestamp 8 clip còn lại hoặc kiểm riêng tư chi tiết 200 ảnh; không coi 200 file khác hash là bằng chứng 200 thời điểm đúng 5 fps. |
| Task 1/2 | Đã có guideline v0 PDF, prelabel_report và 2 XML VN08. Edge log hiện có 10 dòng; chưa coi các ca gợi ý là 3 đối tượng missed đã được chứng minh. Báo cáo VN08 có mẫu 10 track đầu (5 giữ / 1 sửa / 4 xóa) và kết quả review cả 37 track. |
| Task 3 / export | Kiểm kê 05/12/2026: có 13 XML v0 (đủ 6 overlap) và đủ 16/16 XML v1, gồm 8 riêng + 6 overlap + 2 team-gold. Đã hợp nhất 4 XML mới của Việt từ main; VN03/VN04 có sửa nhãn, VN07 sửa hộp biển. Mẫu QC đã được kiểm lại theo đúng ID mới. |
| Task 4 / IAA | Đã đo đủ 3 người trên cả 2 overlap, 6 phép so cặp mỗi vòng. F1 trung bình 0,507 → 0,600; ID switch/100 track-frame 3,465 → 0,886. Bảng chi tiết F1 theo lớp, kappa, alpha/CI, ID switch và flicker nằm trong submission/iaa_report.md. |
| Task 5 / quy tắc | Có guideline v1, changelog, 10 edge case và 4 CR. Theo báo cáo tiến độ, Coach cho bỏ bước gửi form; nhóm lưu 4 CR trong CSV. Chưa có phản hồi duyệt trong hồ sơ, nên giữ nguyên 5 quy tắc v0 và ghi “Chưa áp dụng thay đổi”. |
| Task 6 / QA | Đã có qc2_sheet.csv, gold_report.md và decision.md. Mẫu trực quan 64 nhãn trên đủ 8 clip riêng: 6 nặng, 10 chính (14,06%), 0 nhẹ; thêm 21 dòng kiểm QCD-25…27, trong đó 4 lỗi dữ liệu mức nhẹ về nhịp VN07/VN08; tách khỏi mẫu số nhãn. Quyết định ↻ Rework do tỷ lệ lỗi chính 14,06% >5%. |
| Task 7 / trình bày | Đã có present.pdf đúng 5 slide, dùng IAA đủ 3 người và kết quả QC thực tế; đã có exit_ticket_retro.md giữ các câu hỏi mẫu và bổ sung 3 câu retro trong đề Coach. Phần trắc nghiệm cá nhân vẫn theo form lớp. |

Phân công label cuối nằm ở mục 4; VN10 chuyển từ Khánh sang Huy theo điều chỉnh của nhóm. Chưa tuyên bố **toàn bộ bài lab** đã đủ chỉ vì sources.csv/TEAM.md đã điền; các kết quả gán nhãn, đo đồng thuận, CR và QC vẫn phải thực hiện theo trình tự trên.

Không tự điền số đồng thuận/QC, ký duyệt CR hoặc coi bản model là bản gán độc lập. Lead kiểm diff và tệp thật trước khi tự commit/push/merge.

## 9. Phân công xử lý sau QC

| Thành viên | Phần việc chịu trách nhiệm | Bằng chứng và đầu ra |
|---|---|---|
| Nguyễn Quốc Việt | Sửa lane không tồn tại và drivable/curb lệch trên VN03/VN04. | 16 nhãn mẫu của 2 clip có 0 lỗi nặng và 9 lỗi chính; sửa trên đúng ảnh chuẩn rồi xuất lại 2 XML v1. |
| Nguyễn Quốc Khánh | Kiểm chéo VN03/VN04 sau sửa. | Đối chiếu các clip/frame/track_id đã ghi trong qc2_sheet.csv; ghi lại mẫu mới, không xóa dấu vết kết quả cũ. |
| Đoàn Quang Minh | Kiểm chéo VN01 và đối chiếu các vạch khó trên 2 overlap. | Bảng IAA theo lớp; lane.style VN02 Khánh–Minh có kappa 0,000. |
| Mai Quang Khải | Phối hợp Huy trích lại VN07/VN08 đúng 4 s / 5 fps, tổng hợp QC và quản lý 2 team-gold. | Tính lại Gold/QC; chỉ chuyển quyết định khi không còn lỗi nặng và tỷ lệ chính đạt ngưỡng. |
| Nguyễn Gia Huy | Quản lý guideline, nguồn, báo cáo và slide. | Cập nhật phản hồi 4 CR khi có bằng chứng; chạy code tạo lại số liệu, giữ bộ ảnh trên Drive và kiểm danh sách file trước commit. |

Quyết định hiện tại là **↻ Rework**, căn cứ 64 nhãn đã kiểm. Bộ hồ sơ đã có đủ các tệp tổng hợp; kết quả này chưa cho phép coi toàn bộ nhãn là đạt để Release.

### Kết quả kiểm gói nộp theo đề HTML

Đã kiểm 200 ảnh, 10 nguồn, 16 XML v1 và 64 nhãn QC; số liệu IAA/Gold được tính bằng các mô-đun svmlab có sẵn trong repo. Các lệnh tái lập ghi ở cuối báo cáo. PDF có 5 trang, memo có 5 dòng, các cột CSV và câu hỏi mẫu được giữ nguyên.

Lệnh `session verify --submission` của repo đã được chạy nhưng không đạt vì bộ kiểm vẫn áp dụng pool cũ, 1 overlap và 50 frame/clip; đề Coach hiện dùng 2 overlap và 20 frame/clip. Kết quả này không phải bằng chứng bộ 10×20 đã vượt bộ kiểm phiên cũ. Nhóm không đổi mã clip hoặc thêm session giả để ép vượt kiểm tra.

### Lỗi quy cách dữ liệu phát hiện khi đối chiếu hồ sơ

VN07/VN08 có **40/40 file trùng SHA-256** với bộ ban đầu trong `data/self_collected/frames/`. Ghi chú và CSV thu thập của Khải ghi **10 s / 2 fps**, lấy tại 0,0; 0,5; …; 9,5 s. Đây là 2 lỗi **QCD-27 mức nhẹ** so với yêu cầu 4 s / 5 fps; đã ghi vào phiếu và nguồn. Nhãn/IAA hiện phản ánh đúng bộ ảnh đang có, không được xem là bằng chứng hai clip đã đúng nhịp.

Gói Drive đã tải trước khi phát hiện lỗi này. `sources.csv` trong repo và gói upload cục bộ đã bổ sung ghi chú QCD-27; bản trên Drive chưa cập nhật ghi chú mới. Khi sửa nhịp ảnh, cần đồng bộ lại ảnh, nhãn, contact sheet và nguồn cùng phiên bản.

### Danh sách tệp đã đối chiếu trước khi nộp

| Yêu cầu trong đề Coach | Tệp hiện có | Kết quả kiểm |
|---|---|---|
| Nguồn và dữ liệu | sources.csv; frames/ và contact_sheet.jpg ở gói dữ liệu Drive | 10 nguồn, 200 ảnh, 20/clip; 2 lỗi nhịp thời gian VN07/VN08 đã ghi QCD-27. Ghi chú nguồn mới ở repo chưa đồng bộ lại Drive. |
| Guideline và nhật ký | guideline_v0.pdf, guideline_v1.pdf, changelog.md | Có đủ 3 tệp; giữ 5 quy tắc do 4 CR chưa có phản hồi duyệt. |
| Export CVAT | cvat_export/v0/, cvat_export/v1/ | Có 13 XML v0 và 16 XML v1; đủ 6 bản overlap mỗi vòng và 2 team-gold. |
| Đồng thuận | iaa_report.md | Có số đo v0/v1 của 3 thành viên trên 2 overlap; đủ F1 theo lớp, lệch polyline, kappa, alpha/CI, ID switch, flicker. |
| Pre-label | prelabel_report.md và 2 XML VN08 trong prelabel/ | Có kết quả 10 track đầu và toàn bộ 37 track; 3 frame minh họa bỏ đầu của cùng 1 biển được ghi rõ. |
| Edge case và CR | edge_cases.csv, cr_form.csv | Có 10 ca, 4 CR; chưa có bằng chứng CR được duyệt. |
| QC và quyết định | qc2_sheet.csv, gold_report.md, decision.md | 64 nhãn, 21 dòng kiểm dữ liệu; quyết định ↻ Rework; memo đủ 5 dòng. |
| Trình bày | present.pdf | Đúng 5 slide; đã điền IAA, flicker, F1 so gold và kết quả QC. |
| Code | code/sam3_prelabel.py; các mô-đun svmlab ở gốc repo | Hai script đã xóa không được đưa lại vào submission hoặc dùng làm đường dẫn tái lập. |
| Exit ticket và retro | exit_ticket_retro.md | Giữ các câu hỏi mẫu và 3 câu retro của Coach; trắc nghiệm cá nhân nộp qua form lớp. |

Đủ các loại tệp tổng hợp trong repo để nộp kết quả hiện có. Các lỗi nhãn, quy cách dữ liệu và CR chưa duyệt vẫn được ghi đúng trạng thái, nên chưa thể coi bộ nhãn đạt Release.

### Cập nhật sau hợp nhất main ngày 05/12/2026

Đã nhận 4 XML v1 mới của Việt và ghi chú thu thập của Minh. IAA tính lại đủ 3 người: F1 trung bình 0,507 → 0,600; ID switch/100 track-frame 3,465 → 0,886. Mẫu QC VN03/VN04 đã kiểm lại theo ID mới; tổng 64 nhãn hiện có 0 lỗi nặng, 9 lỗi chính (14,06%), 0 lỗi nhẹ. Quyết định vẫn ↻ Rework vì tỷ lệ lỗi chính >5%. Điểm F1 tham khảo so team-gold là 8,73/13.

Ghi chú của Minh xác nhận VN05/VN06 cũng dùng 10 s / 2 fps; cùng VN07/VN08 có 4 lỗi QCD-27 nhẹ, đếm riêng khỏi mẫu nhãn. Kết quả trước khi nhận XML mới được giữ trong lịch sử Git; khi có khác biệt, dùng bảng QC và báo cáo mới nhất.
