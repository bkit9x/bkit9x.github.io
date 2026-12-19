---
title: "Duplicate File Cleaner: tìm file trùng, dọn ổ đĩa và rà file nhạy cảm trên Windows"
date: 2026-12-19T15:05:00+07:00
draft: false
slug: "gioi-thieu-duplicate-file-cleaner"
summary: "Phần mềm Windows mã nguồn mở MIT giúp tìm file trùng, dọn ổ đĩa, rà file chứa mật khẩu/token và mời cộng đồng đóng góp trên GitHub."
description: "Duplicate File Cleaner là phần mềm Windows mã nguồn mở MIT giúp tìm file trùng, dọn ổ đĩa và rà file chứa mật khẩu/token."
featured_image: "workspace.jpg"
categories:
  - Sản phẩm
tags:
  - Duplicate File Cleaner
  - Windows
  - Dọn dẹp ổ đĩa
  - Rust
  - Tauri
  - GitHub
  - Mã nguồn mở
---

# Duplicate File Cleaner

Ổ đĩa đầy dần không chỉ vì file mới. Ảnh chụp bị sao lưu ba nơi, video tải
về hai lần, thư mục dự án cũ chứa cả `node_modules`, và đâu đó một file
`.env` chứa token mà bạn không nhớ đã để ở đâu.

**Duplicate File Cleaner** là phần mềm Windows tôi xây dựng để xử lý đúng
những việc đó trong một chỗ: tìm file trùng thật sự giống hệt nhau, dọn
các file ngốn đĩa, và rà soát file chứa thông tin nhạy cảm trước khi chúng
bị gửi nhầm lên Git hay chia sẻ cho người khác. Đây là phần mềm **mã
nguồn mở theo giấy phép MIT** trên GitHub và dự án mời cộng đồng cùng
đóng góp.

[**Tải bản mới nhất v0.5.0**](https://github.com/hkit9xorg/duplicate-file-cleaner/releases/tag/v0.5.0) · [**Xem mã nguồn trên GitHub**](https://github.com/hkit9xorg/duplicate-file-cleaner)

![Giao diện Duplicate File Cleaner với các nhóm file trùng và dung lượng tiết kiệm được, dữ liệu mẫu](workspace.jpg)

*Ảnh giao diện với dữ liệu mẫu. Mỗi nhóm cho biết số file, dung lượng mỗi
file và tổng dung lượng có thể tiết kiệm.*

## Tải và cài đặt

Vào trang [Releases](https://github.com/hkit9xorg/duplicate-file-cleaner/releases)
và chọn bản mới nhất:

- **File `.exe` (NSIS)** là bản khuyến dùng, cài đè lên bản cũ được.
- **File `.msi` tiếng Việt hoặc tiếng Anh** dành cho ai quen cài đặt theo
  chuẩn MSI.
- Ghi chú phát hành kèm mã **SHA-256** của từng file cài đặt để bạn kiểm
  tra file tải về có đúng bản gốc hay không.

Phần mềm chạy trên Windows 10/11, hoạt động hoàn toàn offline và không
gửi dữ liệu của bạn đi đâu cả.

## Tìm file trùng mà không quét mò

Nhiều phần mềm so file theo tên, nên đổi tên là hết trùng. Duplicate File
Cleaner so theo **nội dung** bằng quy trình 5 tầng: duyệt thư mục, gom
theo dung lượng, băm một phần đầu/cuối file, băm toàn bộ bằng XXH3, rồi
mới kết luận trùng. Cách này bỏ qua nhanh các file chắc chắn khác nhau và
chỉ đọc kỹ những file thật sự đáng ngờ, nên quét thư mục lớn vẫn nhanh.
Phần mềm đã được thử thực tế với thư mục hơn 500.000 file.

Khi có kết quả, bạn có thể:

- Tự động chọn bản cần xóa theo quy tắc giữ file cũ nhất, mới nhất,
  đường dẫn ngắn nhất hoặc dài nhất.
- Thao tác như trong File Explorer: Ctrl/Shift để chọn nhiều file,
  Ctrl+C/Ctrl+X/Ctrl+V file thật, F2 đổi tên, Delete đưa vào Recycle Bin.
- Thay bản trùng bằng **hardlink** để giữ nguyên đường dẫn mà vẫn giải
  phóng dung lượng, sau khi phần mềm băm lại chứng minh hai file giống hệt.
- Tìm **ảnh gần giống nhau** bằng perceptual hash, hữu ích khi cùng một
  ảnh bị nén hoặc đổi kích thước nhiều lần.
- **So sánh hai thư mục A/B** theo nội dung để biết file nào ở A đã có ở
  B, file nào chỉ có ở một bên.

## Rà file nhạy cảm trước khi lộ

Đây là tính năng tôi tâm đắc nhất cho dân kỹ thuật. Một lượt quét riêng
sẽ tìm các file chứa **mật khẩu, email, số điện thoại Việt Nam, API
key/token, private key, chuỗi kết nối database và JWT**. Kết quả chỉ hiện
số lượng, số dòng và gợi ý đã che, không bao giờ hiện giá trị thật.

![Tab file nhạy cảm của Duplicate File Cleaner với các loại thông tin được rà soát, dữ liệu mẫu](file-nhay-cam.jpg)

*Tab File nhạy cảm: chọn loại thông tin cần rà và giới hạn dung lượng
file kiểm tra, mặc định 10 MB.*

Ba nguyên tắc an toàn được giữ chặt:

1. Quét nhạy cảm là lượt quét riêng do bạn bấm; quét file trùng không tự
   đọc nội dung file của bạn.
2. File nhạy cảm **không bao giờ bị tự động tick chọn xóa**. Phần mềm chỉ
   đánh dấu, bạn tự quyết định.
3. Sau khi quét, phần mềm kiểm tra trạng thái Git của từng file: đang bị
   Git theo dõi, đã được `.gitignore` che, hay chưa được che. Với file
   chưa được che, bạn có thể thêm vào `.gitignore` ngay trong phần mềm
   sau khi xác nhận.

## Dọn đĩa và thư viện ngốn dung lượng

Ngoài file trùng, tab **Dọn đĩa** tìm file lớn, file cũ lâu không sửa,
file 0 byte, thư mục rỗng và shortcut hỏng. Tab **Thư viện** thống kê các
thư mục như `node_modules`, `target`, `.venv`, `vendor` đang ngốn bao
nhiêu dung lượng trong từng dự án, việc mà máy của lập trình viên nào
cũng cần thỉnh thoảng.

Mặc định, phần mềm bỏ qua 40 loại thư mục thư viện/build khi quét để kết
quả không bị nhiễu bởi hàng trăm nghìn file phụ thuộc. Danh sách này sửa
được, và bạn tắt đi khi muốn quét toàn bộ.

![Tab dọn đĩa và các công cụ xuất báo cáo của Duplicate File Cleaner, dữ liệu mẫu](don-dia.jpg)

*Dọn đĩa, xuất báo cáo CSV/HTML và lưu lại phiên quét để so sánh lần sau.*

Kết quả mọi tab đều xuất được ra **CSV** (mở đúng tiếng Việt trong Excel)
hoặc **HTML**, và lưu thành **phiên quét** để lần sau mở lại xem tổng số
đã thay đổi thế nào.

## An toàn khi xóa là ưu tiên số một

Phần mềm dọn file mà xóa nhầm thì còn tệ hơn không dọn. Vì vậy:

- Không có thao tác xóa tự động. Mọi lần xóa đều qua hộp xác nhận liệt kê
  rõ danh sách file.
- Mặc định xóa vào **Recycle Bin**, khôi phục được. Xóa vĩnh viễn dùng
  hộp thoại cảnh báo riêng.
- Nếu bạn chọn xóa **toàn bộ** các bản của một nhóm trùng, phần mềm cảnh
  báo rõ nhóm đó và bắt xác nhận thêm, tránh mất luôn bản gốc.
- Ảnh gần giống không phải trùng hệt, phần mềm nhắc xem trước trước khi
  xóa.

![Giao diện Duplicate File Cleaner v0.5.0 với các tab chức năng, dữ liệu mẫu](giao-dien-0-5-0.jpg)

*Giao diện v0.5.0: mỗi tab chỉ hiện nút quét và bộ lọc riêng, cấu hình
chung thu gọn một chỗ.*

## Bên trong phần mềm

Duplicate File Cleaner viết bằng **Rust + Tauri v2**, giao diện
HTML/CSS/JavaScript thuần chạy offline, không CDN. Lõi quét là crate Rust
độc lập có bộ test riêng, băm song song bằng rayon, dùng SQLite cache để
lần quét sau nhanh hơn, và danh sách ảo giúp cuộn mượt với hàng chục nghìn
dòng kết quả. Đường dẫn dài hơn 260 ký tự, file ẩn, symlink và junction
đều được xử lý cẩn thận.

## Mời cộng đồng đóng góp

Mã nguồn mở theo **giấy phép MIT** tại
[github.com/hkit9xorg/duplicate-file-cleaner](https://github.com/hkit9xorg/duplicate-file-cleaner):
bạn được dùng, sửa đổi và phân phối lại, kể cả cho mục đích thương mại,
miễn là giữ thông báo bản quyền và nội dung giấy phép. Mọi người đều có
thể tham gia đóng góp:

- **Báo lỗi hoặc đề xuất tính năng** qua
  [Issues](https://github.com/hkit9xorg/duplicate-file-cleaner/issues/new/choose),
  đã có mẫu sẵn bằng tiếng Việt.
- **Gửi Pull Request** từ bản fork của bạn. Đọc
  [hướng dẫn đóng góp](https://github.com/hkit9xorg/duplicate-file-cleaner/blob/main/CONTRIBUTING.md)
  trước nhé: trong đó có cách chạy dự án, ba lệnh kiểm thử cần chạy
  (`cargo test -p dup-core`, `npm test`, `npm run check`) và các nguyên
  tắc an toàn dữ liệu bắt buộc.
- Cải thiện giao diện, tài liệu, bản dịch hay thêm test đều được hoan
  nghênh, không cần phải là thay đổi lớn.

Nếu bạn dùng thử và thấy chỗ nào chưa tiện, một Issue mô tả rõ ràng cũng
là đóng góp quý giá rồi.

## Câu hỏi thường gặp

**Phần mềm có gửi file của tôi lên mạng không?**
Không. Phần mềm chạy offline, không CDN, không thu thập dữ liệu. Việc rà
file nhạy cảm diễn ra ngay trên máy của bạn và không lưu giá trị thật.

**Xóa nhầm có khôi phục được không?**
Mặc định file vào Recycle Bin nên khôi phục được. Chỉ khi bạn chủ động
chọn xóa vĩnh viễn và xác nhận thêm thì file mới mất hẳn.

**Quét cả ổ đĩa có lâu không?**
Tùy số file và tốc độ ổ. Quy trình băm theo tầng cùng cache giúp các lần
quét sau nhanh hơn rõ rệt. Với máy lập trình, việc bỏ qua thư mục thư
viện mặc định cũng cắt được phần lớn file không cần xét.

**Ảnh gần giống có chắc là trùng không?**
Không chắc. Ảnh gần giống có thể khác độ phân giải, mức nén hoặc đã chỉnh
sửa nhẹ. Hãy xem ảnh xem trước trước khi quyết định xóa.

[**Tải Duplicate File Cleaner v0.5.0**](https://github.com/hkit9xorg/duplicate-file-cleaner/releases/tag/v0.5.0) · [**Đóng góp trên GitHub**](https://github.com/hkit9xorg/duplicate-file-cleaner) · [**Xem thêm công cụ khác của Kha**](/)
