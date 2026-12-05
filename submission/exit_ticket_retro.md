# Exit ticket và retro · Day 20

## Tự chấm (7 điểm)

### Nguyễn Quốc Khánh — `kanzh24`

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.

   F1 giữa em và Minh trên VN07 tăng từ 0,528 lên 0,622. Số ID switch của cặp này giảm từ 5 xuống 2.

2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.

   R-TRK-02, ca EC-06 về vùng drivable trên VN07 f000–f019. F1 của lớp này giữa Khánh–Minh chỉ tăng từ 0,127 lên 0,185, nên vẫn cần xử lý cách chia vùng.

3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

   ↻ Rework. Mẫu 64 nhãn có 6 lỗi nặng và 10 lỗi chính, tương ứng 15,63% lỗi chính. Em phụ trách kiểm chéo phần sửa VN03/VN04.

### Nguyễn Quốc Việt — `nguyenquocviet1002`

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.

   F1 trung bình của 6 phép so cặp tăng từ 0,507 lên 0,569. Hai bản overlap v1 của em giữ nhãn v0, nên không thể coi mức tăng chung là kết quả sửa nhãn của cả 3 người.

2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.

   R-LIGHT-01 và CR-N15-01 trên VN02 f000–f019. Bản v0 có 4 lần flicker ở track #11/#12; phạm vi cụm đèn và cách xử lý lúc chói chưa thống nhất.

3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

   ↻ Rework vì 6/64 nhãn có lỗi nặng. Phần VN03/VN04 của em mới được chuẩn hóa tọa độ, vẫn cần sửa vạch không tồn tại và vùng drivable phủ lên xe.

### Đoàn Quang Minh — `doanquangminh14`

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.

   F1 giữa em và Khánh trên VN02 tăng từ 0,497 lên 0,598. Tuy nhiên, F1 traffic_light của cặp này giảm từ 0,013 xuống 0,000, nên chỉ nhìn F1 gộp sẽ bỏ qua lớp còn sai.

2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.

   R-TRK-02, EC-03 tại VN05 f002–f013. Xe buýt che vạch và mép đường trong 12 frame, vượt ngưỡng 3 frame của guideline; cần phân biệt che khuất với kết thúc track.

3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

   ↻ Rework. Cỡ mẫu đã đạt 64≥60, nhưng 10/64 lỗi chính bằng 15,63%, vượt ngưỡng 5%. Em phụ trách kiểm chéo VN01 sau khi nhóm sửa.

### Mai Quang Khải — `twilightzone2914`

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.

   Số ID switch trên 100 track-frame khớp của 6 phép so giảm từ 3,465 xuống 0,920. Đây là chỉ số giữa các bản gán, không phải số lỗi QC đã xác nhận.

2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.

   R-SIGN-01, EC-01 tại VN07 f008–f010. Biển quay lưng khiến nhóm chọn group khác nhau; α traffic_sign.group v1 là 0,711, CI 95% [0,610; 0,807]. CR-N15-03 vẫn chờ phản hồi.

3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

   ↻ Rework dựa trên 64 nhãn, gồm 6 lỗi nặng, 10 lỗi chính và 0 lỗi nhẹ. Em phụ trách tổng hợp phiếu QC, team-gold và kết quả kiểm lại sau sửa.

### Nguyễn Gia Huy — `VamosHuiJia`

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.

   F1 trung bình 6 phép so tăng từ 0,507 lên 0,569. Mức tăng chưa đủ để Release vì mẫu QC vẫn có 6 lỗi nặng.

2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.

   R-SIGN-01, EC-05 tại VN09 f004–f008: cần tách biển cấm và tấm biển phụ ghi giờ. Em giữ Rule ID thống nhất trong edge case, CR và hồ sơ QC; 4 CR hiện chưa có phản hồi duyệt trong hồ sơ.

3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

   ↻ Rework. Mẫu 64 nhãn có 6 lỗi nặng và tỷ lệ lỗi chính 15,63%. Em tổng hợp báo cáo, dữ liệu Drive và slide; chỉ chốt Release sau khi các lỗi được sửa và kiểm lại đạt ngưỡng.

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?

   Em muốn giữ cách lưu riêng v0, v1 và team-gold. Nhờ 6 bản overlap độc lập ở mỗi vòng, nhóm đo được thay đổi thực tế mà không ghi đè nhãn cũ để làm đẹp số liệu.

2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.

   Vùng drivable và phạm vi cụm đèn gây nhiều bất đồng. Trên VN02, Khánh–Minh có F1 đèn v1 bằng 0,000 dù F1 gộp tăng lên 0,598. VN03/VN04 dùng ảnh kích thước khác ban đầu cũng làm phát sinh bước chuyển tọa độ.

3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?

   Huy chuẩn hóa ảnh và tên file trước khi tạo task. Việt sửa VN03/VN04, Khánh kiểm chéo; Minh đối chiếu VN01; Khải tổng hợp mẫu QC và phân xử overlap. Cả nhóm thống nhất phạm vi đèn và drivable trên 3 frame thử trước khi gán đủ chuỗi.

## Retro theo đề Coach

### Chỉ số nào làm nhóm bất ngờ nhất, vì sao?

F1 đèn VN02 giữa Khánh–Minh giảm từ 0,013 xuống 0,000 trong khi F1 gộp tăng từ 0,497 lên 0,598. Kết quả cho thấy mức tăng chung có thể che mất lớp đang bất đồng.

### Quy tắc nào trong guideline thay đổi nhiều nhất từ v0 sang v1?

Chưa có quy tắc nào thay đổi: 4 CR vẫn chờ phản hồi, nên cả 5 Rule ID giữ nội dung v0. R-TRK-02 và R-LIGHT-01 là hai phần cần làm rõ nhất dựa trên drivable VN07 F1=0,185 và traffic_light VN02 F1=0,000 của cặp Khánh–Minh.

### Nếu thu thập lại dữ liệu, nhóm sẽ thay đổi gì (nguồn, loại cảnh, cách chọn overlap clip)?

Em sẽ giữ nguồn có giấy phép rõ, xác minh ngày quay mâu thuẫn của VN05 và kiểm đủ loại cảnh trước khi khóa danh sách. Hai overlap sẽ gồm 1 giao lộ có đèn nhìn rõ và 1 đoạn vạch mờ/che khuất. Bộ ảnh phải thống nhất 1280×720 ngay từ đầu. VN07/VN08 hiện dùng ảnh theo bộ 10 s / 2 fps, đã ghi 2 lỗi QCD-27; cần kiểm mốc 0,0; 0,2; …; 3,8 s thay vì chỉ đếm đủ 20 ảnh.

## Exit ticket qua form lớp

Phần trắc nghiệm cá nhân được thu qua form lớp, gồm tính F1, đếm flicker và chọn nguồn hợp lệ. Hồ sơ này lưu phần tự chấm và retro; kết quả nộp form do hệ thống của lớp ghi nhận.
