# Nhóm N15 — Thu thập 10 clip, gán nhãn 200 frame

- **Lớp:** K5-L2 · **nhóm:** N15 · **lead:** Nguyễn Gia Huy.
- **Yêu cầu đang thực hiện theo lead:** tự thu thập 10 video giao thông Việt Nam, chọn 1 đoạn từ mỗi video; mỗi clip lấy 20 frame. Tổng **10 video nguồn khác nhau → 10 clip → 200 frame**.
- **Chia đều:** 5 người × 2 clip/người × 20 frame/clip = **40 frame/người**.
- **Quy ước thu thập của nhóm:** mỗi clip dài 10 giây; lấy 2 frame/giây, cách nhau 0,5 giây. Đây là cách nhóm triển khai yêu cầu 20 frame, không phải thời lượng được trích từ đề mới.
- **Nguồn chọn:** 10 dòng từ CSV metadata 30 clip do Coach gửi. Mã `VN01`–`VN10` là mã nội bộ mới; luôn lưu cả mã gốc để truy nguồn.
- **Trạng thái:** mới lập kế hoạch; chưa tải, cắt video, trích ảnh, kiểm quyền riêng tư hoặc gán nhãn. Các mô tả cảnh/nhãn bên dưới lấy từ metadata, chưa được nhóm xác nhận bằng hình ảnh thực tế.

Kế hoạch này thay phân công chờ pool/session trong TEAM.md theo yêu cầu mới của lead. Không cần tạo `pool.txt` hay chạy `session assign` cho công việc thu thập này. README/SUBMISSION và script hiện có vẫn mô tả bài 7 clip × 50 frame; chưa được sửa để chấm bộ 10 × 20. Không dùng `session verify --submission` hiện tại để khẳng định bộ 200 frame đạt yêu cầu. Các hồ sơ chấm/nộp cuối cùng cần đối chiếu hướng dẫn Coach áp dụng cho yêu cầu mới.

## 1. Thành viên và trách nhiệm

| **Thành viên** | **Tài khoản GitHub** | **Bí danh XML** | **Vai vòng 1 → vòng 2** | **Phần việc chịu trách nhiệm** |
| -------------- | -------------------- | --------------- | ----------------------- | ------------------------------ |
| Nguyễn Quốc Khánh | `kanzh24` | `khanh` | Annotator A → Annotator A, sau đó kiểm chéo | Thu thập và gán 2 clip (40 frame) theo bảng riêng bên dưới; kiểm chéo 2 clip của Huy; kiểm tên ảnh, số lượng và mốc thời gian toàn bộ 200 frame. |
| Nguyễn Quốc Việt | `nguyenquocviet1002` | `viet` | Annotator B → Annotator B, sau đó kiểm chéo | Thu thập và gán 2 clip (40 frame); kiểm chéo 2 clip của Khánh; tổng hợp nguồn video, giấy phép do nguồn công bố và ghi chú thu thập. |
| Đoàn Quang Minh | `doanquangminh14` | `minh` | Annotator C → Annotator C, sau đó kiểm chéo | Thu thập và gán 2 clip (40 frame); kiểm chéo 2 clip của Việt; tổng hợp ca khó thực tế do cả 5 người ghi lại, kèm clip/frame. |
| Mai Quang Khải | `twilightzone2914` | `khai` | Annotator, Reviewer / QA → Annotator, Reviewer / QA | Thu thập và gán 2 clip (40 frame); kiểm chéo 2 clip của Minh; tổng hợp QA, kiểm export và dữ liệu sau khi mọi người đã bàn giao. |
| Nguyễn Gia Huy | `VamosHuiJia` | `huy` | Lead, Guideline owner, Annotator → Lead, Annotator, kiểm chéo | Thu thập và gán 2 clip (40 frame); kiểm chéo 2 clip của Khải; chốt phạm vi nhãn cùng nhóm, quản lý tiến độ, tổng hợp hồ sơ và slide. |

Tất cả 5 người đều tự thu thập, chuẩn bị và gán đủ 40 frame của mình; việc kiêm nhiệm không thay thế phần gán nhãn. Kiểm chéo diễn ra sau khi người gán đã lưu bản đầu tiên. Không chia 20 frame của cùng 1 clip cho 2 người trong kế hoạch này.

## 2. Phân công clip, link nguồn và đoạn cần lấy

Mở link đúng hàng, xem đoạn đã chọn và xác nhận cảnh sử dụng được trước khi thu thập. Khoảng thời gian là `[bắt đầu, kết thúc)`: không lấy thêm ảnh tại thời điểm kết thúc. Mỗi hàng lấy 20 frame tại start + 0,0; 0,5; …; 9,5 giây.

| Người làm | Clip mới / mã metadata | Link video nguồn | Đoạn 10 giây trên video gốc | Frame toàn nhóm | Cảnh / phần tử được metadata gợi ý |
|---|---|---|---|---|---|
| Nguyễn Quốc Khánh | **VN01** / `clip_023` | [Mở video](https://youtu.be/mLbwXWPyGmc?t=1276) | 00:21:16 → 00:21:26 | F001–F020 | day; `traffic_light` |
| Nguyễn Quốc Khánh | **VN02** / `clip_084` | [Mở video](https://youtu.be/Gb8T3j2H890?t=867) | 00:14:27 → 00:14:37 | F021–F040 | night; `traffic_light / traffic_sign` |
| Nguyễn Quốc Việt | **VN03** / `clip_126` | [Mở video](https://youtu.be/jQInS_5SpD8?t=332) | 00:05:32 → 00:05:42 | F041–F060 | dusk; `road_curb` |
| Nguyễn Quốc Việt | **VN04** / `clip_226` | [Mở video](https://youtu.be/5blZbTi2DfM?t=812) | 00:13:32 → 00:13:42 | F061–F080 | day; `road_curb` |
| Đoàn Quang Minh | **VN05** / `clip_011` | [Mở video](https://youtu.be/6JuxWcAf-wM?t=2113) | 00:35:13 → 00:35:23 | F081–F100 | day; `road_arrow / traffic_light` |
| Đoàn Quang Minh | **VN06** / `clip_406` | [Mở video](https://youtu.be/Cm6lvWc9c8E?t=476) | 00:07:56 → 00:08:06 | F101–F120 | day; `road_curb` |
| Mai Quang Khải | **VN07** / `clip_083` | [Mở video](https://youtu.be/qJgXIqXMUhc?t=2410) | 00:40:10 → 00:40:20 | F121–F140 | day; `traffic_sign` |
| Mai Quang Khải | **VN08** / `clip_086` | [Mở video](https://youtu.be/ESAeLT-WZdY?t=2264) | 00:37:44 → 00:37:54 | F141–F160 | night; `lane` |
| Nguyễn Gia Huy | **VN09** / `clip_024` | [Mở video](https://youtu.be/_z6S_QwVaqw?t=679) | 00:11:19 → 00:11:29 | F161–F180 | day; `road_curb` |
| Nguyễn Gia Huy | **VN10** / `clip_233` | [Mở video](https://youtu.be/4CFpQ8JSOAk?t=332) | 00:05:32 → 00:05:42 | F181–F200 | day; `crosswalk` |

Theo metadata, lựa chọn này gồm 7 đoạn ban ngày, 1 đoạn chạng vạng và 2 đoạn ban đêm, từ 10 ID video YouTube khác nhau. Chưa xác nhận được khả năng mở/tải của toàn bộ link. Nếu link hỏng, cảnh không phù hợp hoặc quyền sử dụng chưa rõ, báo Huy trước khi đổi; cập nhật nguồn và mốc thời gian trong cả TEAM.md lẫn kế hoạch frame.

## 3. Làm video, clip hay ảnh?

1. **Video nguồn:** video dài trên YouTube theo link được giao; mỗi thành viên phụ trách 2 video khác nhau. Dùng bản tải mà nguồn/Coach cho phép hoặc bản được chia sẻ hợp lệ; không mặc định dán link YouTube sẽ nạp được video vào CVAT.
2. **Clip:** đoạn 10 giây cắt từ video nguồn theo bảng. Đặt tên `VN01.mp4` … `VN10.mp4`, giữ video nguồn riêng để đối chiếu. Nếu lưu clip, bỏ âm thanh và thống nhất bề rộng 1280 px, giữ tỷ lệ hình.
3. **Frame cần gán:** đúng 20 ảnh khác thời điểm trong mỗi clip; không phải 20 đối tượng và không phải mọi frame gốc của video. 20 ảnh tại 0,0; 0,5; …; 9,5 giây bao phủ đoạn 10 giây. Không thêm ảnh ở 10,0 giây vì sẽ thành 21 ảnh.
4. **Tên ảnh:** `VN01_f000.jpg` … `VN01_f019.jpg`; clip khác thay tiền tố. `f000` là ảnh mẫu đầu tiên của clip, không phải số thứ tự frame trong video YouTube gốc. `F001`–`F200` là mã kiểm đếm toàn nhóm, không dùng để sửa ID trong XML CVAT.
5. **Ví dụ VN01:** cắt 00:21:16 → 00:21:26; ảnh đầu ở 00:21:16.0, ảnh thứ hai ở 00:21:16.5, ảnh cuối ở 00:21:25.5. Mốc ảnh `fNNN` trên video gốc = thời điểm bắt đầu + `NNN × 0,5` giây, với `NNN` từ 000 đến 019.

## 4. Cách lấy đúng 20 frame và đưa vào CVAT

**Cách A — chuẩn bị 20 ảnh rời:** dùng công cụ biên tập/trích ảnh có hỗ trợ lấy mẫu theo thời gian; đặt đoạn dài 10 giây, tốc độ lấy ảnh 2 fps và kiểm đầu ra đúng 20 ảnh theo kế hoạch. Chọn ảnh gần nhất với từng mốc từ video gốc, không nhân bản ảnh để đủ số lượng. Đổi tên theo mục 3, kiểm nội dung và làm mờ khuôn mặt/biển số rõ trước khi chia sẻ. Sau đó tạo 1 task ảnh cho 1 clip, đưa đúng 20 ảnh đã xử lý vào task; không lọc bớt ảnh lần nữa.

**Cách B — gán video bằng CVAT:** cắt clip 10 giây, rồi dùng Start frame / Stop frame / Frame step để chọn 20 frame. Với clip có fps cố định chẵn, dùng bảng dưới. Luôn kiểm CVAT thực tế có đúng 20 frame được chọn; fps là fps của file clip, không phải chất lượng phát YouTube.

| FPS thật của clip | Start frame | Stop frame (bao gồm) | Frame step | Các frame nguồn dự kiến | Số frame mẫu |
|---:|---:|---:|---:|---|---:|
| 24 | 0 | 228 | 12 | 0, 12, …, 228 | 20 |
| 30 | 0 | 285 | 15 | 0, 15, …, 285 | 20 |
| 60 | 0 | 570 | 30 | 0, 30, …, 570 | 20 |
| 2 (đã lấy mẫu trước) | 0 | 19 | 1 | 0, 1, …, 19 | 20 |

Clip 25 fps, 29,97 fps hoặc fps biến thiên không áp nguyên bảng trên. Ưu tiên cách A theo timestamp, hoặc xuất lại clip 10 giây ở 2 fps cố định bằng công cụ biên tập rồi kiểm đủ 20 frame. Không làm tròn 29,97 thành 30 rồi khẳng định thời gian chính xác. Với video task, ID frame trong XML có thể theo frame nguồn; lưu liên hệ với các mốc mẫu, không tự đánh lại ID export.

Tạo tên task `N15_VN01_khanh` theo mã clip và bí danh. Dùng project có labels từ `cvat/labels.json`. Task ảnh dùng kiểu gán ảnh; task video cần giữ ID theo thời gian bằng Track mode. Export theo đúng kiểu task và định dạng Coach yêu cầu; ảnh rời và video không mặc định dùng chung các script đo video. Tham khảo [tài liệu CVAT về Start/Stop frame và Frame step](https://docs.cvat.ai/docs/workspace/tasks-page/).

## 5. Nhãn và ghi nhận thực tế

- Cả nhóm đọc Road v2.0 và thống nhất 4–5 lớp trước khi bắt đầu gán, do Huy tổng hợp. Chưa chọn lớp thay cho nhóm và chưa viết quyết định guideline dựa trên cảnh chưa xem.
- Chỉ gán phần tử đường theo taxonomy; không gán xe/người. Cột “phần tử gợi ý” trong bảng nguồn không giới hạn mỗi clip chỉ gán 1 lớp.
- Người phụ trách kiểm đủ 20 frame/clip và gán mọi đối tượng thuộc phạm vi lớp đã thống nhất, có thể nhìn thấy trong frame. Frame thật sự không có đối tượng thuộc phạm vi được ghi nhận là không có; không thêm nhãn giả.
- Cả 5 người ghi lại ca khó gặp thực tế với clip, tên ảnh/frame, mô tả và Rule ID đang dùng. Chưa có số liệu đồng thuận/QC thì không điền tỷ lệ hoặc kết luận chất lượng.
- Metadata về giấy phép, làm mờ và pre-label trong CSV là thông tin về nguồn/gói Coach mô tả; không chứng minh bản tự tải đã làm mờ hoặc đã có pre-label. Người thu thập kiểm lại bản của mình.

## 6. Tệp mỗi người phải bàn giao

Mỗi người chuẩn bị **2 clip, 40 frame mẫu, 2 bản export annotation** (mỗi clip 1 bản) và ghi chú nguồn/ca khó. Nếu dùng task video và chưa xuất ảnh rời, bàn giao clip cùng danh sách 20 frame thực tế đã chọn trên CVAT; số ảnh rời còn thiếu phải ghi rõ, chưa tính hoàn thành bộ 200 ảnh.

```text
data/self_collected/                  # Lưu tại máy / kho lớp, không commit
  sources/<alias>/                    # 2 video nguồn được phép sử dụng
  clips/VN01.mp4                      # Đoạn 10 giây
  frames/VN01/VN01_f000.jpg            # … đến VN01_f019.jpg

submission/self_collected/<alias>/   # Hồ sơ do thành viên thực sự tạo
  N15_VN01_<alias>.xml                # Hoặc định dạng export Coach yêu cầu
  N15_VN02_<alias>.xml                # Thay bằng 2 mã clip đúng người
  collection_notes.md                # Nguồn, thời gian, fps, cách lấy mẫu,
                                     # xử lý riêng tư, số thực có, ca khó
```

Không đưa video hoặc ảnh chứa mặt/biển số rõ lên repo public. Thư mục `data/` đã được gitignore; thống nhất kho chia sẻ dữ liệu riêng trong lớp. Bản XML nộp cần làm sạch metadata tài khoản/link nội bộ. Chỉ đưa tệp bàn giao thật vào Git, không tạo sẵn nhãn hay số liệu giả.

## 7. Checklist để bắt đầu và bàn giao

- [ ] Mỗi người pull nhánh main, kiểm tài khoản GitHub và mở được 2 link của mình.
- [ ] Huy cùng nhóm chốt phạm vi 4–5 lớp và cách gán; cả nhóm dùng cùng quy tắc.
- [ ] Mỗi người đối chiếu 2 mốc cắt, xác nhận nguồn và quyền sử dụng; xử lý khuôn mặt/biển số trước khi chia sẻ.
- [ ] Mỗi người chuẩn bị đủ 2 clip × 20 frame = 40 frame, đặt tên đúng và không lấy trùng timestamp.
- [ ] Tạo 2 task/người; kiểm mỗi task có đúng 20 frame mẫu; gán và lưu 2 bản export.
- [ ] Bàn giao cho người kiểm chéo trong bảng thành viên; sửa lỗi thực tế và xuất lại khi cần.
- [ ] Khánh đối chiếu tổng 10 clip, 10 video nguồn, 200 frame; Việt tổng hợp metadata; Minh tổng hợp ca khó; Khải tổng hợp QA; Huy đóng gói theo yêu cầu Coach áp dụng.
- [ ] Cả 5 người xác nhận hoàn thành phần của mình bằng số thực có; Huy tổng hợp trạng thái nộp.

Toàn bộ phân công, link nguồn, mốc cắt và quy tắc lấy 20 frame/clip nằm trong TEAM.md này. Đây là kế hoạch lấy mẫu, không phải bằng chứng đã thu thập/gán đủ 200 frame.
