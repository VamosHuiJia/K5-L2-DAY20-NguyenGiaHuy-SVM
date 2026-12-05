# Thông tin phiên và phân công clip — Nhóm N15

- Nhóm: **N15** (mã nhóm 15).
- Mã phiên Coach cung cấp: **D20-AI20k**.
- Session tag: `b89154a4` — tính bằng hàm `svmlab.session.session_tag` từ đúng mã phiên trên.
- Người tổng hợp: Nguyễn Gia Huy (`huy`).
- Ngày tổng hợp hồ sơ: **05/12/2026**.
- Đề áp dụng: **Lab_Day_20.html**, mục 3 và mục 7; **10 video khác nguồn, 2 overlap + 8 clip riêng, 20 frame/clip**.
- Quy cách yêu cầu: **4 giây × 5 fps, rộng 1280 px**, tổng **200 frame**.

## Phân công clip

| Vai trò clip | Clip | Người gán / bí danh XML | Phạm vi |
|---|---|---|---|
| Overlap 1 | VN02 | Nguyễn Quốc Khánh (`khanh`), Đoàn Quang Minh (`minh`), Nguyễn Quốc Việt (`viet`) | Mỗi người một bản độc lập, f000–f019 ở v0 và v1 |
| Overlap 2 | VN07 | Nguyễn Quốc Khánh (`khanh`), Đoàn Quang Minh (`minh`), Nguyễn Quốc Việt (`viet`) | Mỗi người một bản độc lập, f000–f019 ở v0 và v1 |
| Riêng 1 | VN01 | Nguyễn Quốc Khánh (`khanh`) | f000–f019 |
| Riêng 2 | VN03 | Nguyễn Quốc Việt (`viet`) | f000–f019 |
| Riêng 3 | VN04 | Nguyễn Quốc Việt (`viet`) | f000–f019 |
| Riêng 4 | VN05 | Đoàn Quang Minh (`minh`) | f000–f019 |
| Riêng 5 | VN06 | Đoàn Quang Minh (`minh`) | f000–f019 |
| Riêng 6 | VN08 | Mai Quang Khải (`khai`) | f000–f019 |
| Riêng 7 | VN09 | Nguyễn Gia Huy (`huy`) | f000–f019 |
| Riêng 8 | VN10 | Nguyễn Gia Huy (`huy`) | f000–f019 |

Em lưu 6 bản overlap độc lập ở mỗi vòng để đo IAA. Bộ v1 có **8 XML clip riêng + 6 XML overlap + 2 XML team-gold = 16 XML**. Hai team-gold là VN02 và VN07; không dùng chúng thay bản độc lập.

## Nguồn và metadata

- `sources.csv`: 10 nguồn, giấy phép, mốc cắt, điều kiện và ghi chú dữ liệu theo đề HTML.
- `clip_metadata.csv`: 10 dòng được chuyển từ `sources.csv`, giữ đúng 10 cột của `templates/clip_metadata.csv` để tiện đối chiếu với danh mục SUBMISSION.md.
- Ảnh và contact sheet giữ trong Drive lớp; không đưa video hoặc ảnh dữ liệu lên GitHub public.
- [Bộ dữ liệu của nhóm](https://drive.google.com/drive/folders/12JEG8W6LhlOzCPd5HqT3-8jDNjYbrDD8).

## Cách lập hồ sơ phiên

Tệp này được tổng hợp từ mã phiên Coach cung cấp, phân công trong TEAM.md và nguồn thực tế của nhóm. **Đây không phải kết quả do `session assign` sinh từ pool.** Đề HTML dùng dữ liệu nhóm thu thập, trong khi lệnh phân phiên của repo áp dụng bài cũ với 1 overlap, 6 clip riêng và 50 frame/clip. Em giữ nguyên 10 mã VN01–VN10 đang sử dụng; không phân lại dữ liệu hoặc tự tạo pool fingerprint/seed của một lần bốc clip chưa diễn ra.

Session tag chỉ nhận diện mã phiên, không chứng minh phân công trên là kết quả bốc từ pool. Bổ sung 2 tên file giúp đối chiếu danh mục hồ sơ; không làm bộ kiểm phiên cũ tương thích với đề 10×20.

## Kết quả kiểm và quyết định

- Có **200 ảnh 1280×720**, 20 ảnh/clip; 200 hash file khác nhau.
- VN07/VN08 còn dùng bộ ảnh được hồ sơ thu thập ghi **10 giây / 2 fps**, khác yêu cầu 4 giây / 5 fps; đã ghi **4 lỗi QCD-27 mức nhẹ**.
- Mẫu QC gồm **64 nhãn**: **0 lỗi nặng, 9 lỗi chính (14,06%), 0 lỗi nhẹ**; lỗi dữ liệu đếm riêng.
- Quyết định: **↻ Rework**, khớp `qc2_sheet.csv`, `gold_report.md` và memo `decision.md`.
- Còn **4 CR chờ phản hồi**; guideline v1 giữ 5 quy tắc v0. Việc thêm hồ sơ phiên và metadata không được tính là đã sửa các lỗi này.

### Cập nhật sau hợp nhất main ngày 05/12/2026

Đã nhận 4 XML v1 mới của Việt và ghi chú thu thập của Minh. IAA tính lại đủ 3 người: F1 trung bình 0,507 → 0,600; ID switch/100 track-frame 3,465 → 0,886. Mẫu QC VN03/VN04 đã kiểm lại theo ID mới; tổng 64 nhãn hiện có 0 lỗi nặng, 9 lỗi chính (14,06%), 0 lỗi nhẹ. Quyết định vẫn ↻ Rework vì tỷ lệ lỗi chính >5%. Điểm F1 tham khảo so team-gold là 8,73/13.

Ghi chú của Minh xác nhận VN05/VN06 cũng dùng 10 s / 2 fps; cùng VN07/VN08 có 4 lỗi QCD-27 nhẹ, đếm riêng khỏi mẫu nhãn. Kết quả trước khi nhận XML mới được giữ trong lịch sử Git; khi có khác biệt, dùng bảng QC và báo cáo mới nhất.
