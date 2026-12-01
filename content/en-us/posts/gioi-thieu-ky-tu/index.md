---
title: "Ký Tự: soạn thảo và xử lý văn bản tiếng Việt trên trình duyệt"
date: 2026-12-01T00:00:00+07:00
draft: false
slug: "gioi-thieu-ky-tu"
summary: "Chỉnh sửa nhiều vị trí cùng lúc, xem trước khi thay thế, làm sạch nội dung và chuyển đổi bảng mã tiếng Việt với trình soạn thảo Ký Tự."
featured_image: "workspace.jpg"
categories:
  - Công cụ
tags:
  - Ký Tự
  - Soạn thảo văn bản
  - Markdown
  - Công cụ web
toc: true
---

Một danh sách sao chép từ Excel có dòng trùng, một đoạn văn lấy từ web chứa ký tự ẩn, hay tài liệu cũ dùng font .VnTime: những việc xử lý văn bản nhỏ này thường mất nhiều thao tác lặp lại. Khi cần sửa cùng một nội dung ở hàng chục vị trí, chỉ gõ và xóa từng chỗ sẽ khá mất thời gian.

**Ký Tự** là trình soạn thảo văn bản và Markdown trên nền web, lấy cảm hứng từ cách thao tác của VS Code. Công cụ kết hợp vùng soạn thảo gọn gàng với đa con trỏ, tìm kiếm và thay thế có xem trước, cùng các tiện ích xử lý tiếng Việt. Bạn có thể dùng để viết ghi chú, chuẩn bị nội dung bài đăng hoặc làm sạch danh sách trước khi đưa sang ứng dụng khác.

![Không gian soạn thảo của Ký Tự với thanh công cụ và thông tin văn bản](workspace.jpg)

## Sửa nhiều vị trí trong một lần gõ

Đa con trỏ là một tính năng đáng thử của Ký Tự. Thay vì chỉnh từng dòng, bạn đặt con trỏ ở nhiều vị trí rồi nhập nội dung đồng thời. Giữ `Alt` và nhấp chuột để thêm con trỏ; dùng `Ctrl + D` để chọn lần xuất hiện tiếp theo của từ đang chọn, hoặc `Ctrl + Shift + L` để chọn mọi vị trí trùng khớp.

Ví dụ, với danh sách tên tệp, bạn có thể thêm cùng một tiền tố vào đầu nhiều dòng. Với một đoạn nội dung có tên sản phẩm lặp lại, bạn có thể chọn các vị trí cần đổi và sửa chúng cùng lúc. Chế độ chọn theo cột và lệnh đặt con trỏ ở cuối các dòng đang chọn cũng hữu ích khi xử lý dữ liệu có cấu trúc đơn giản.

Ký Tự còn hỗ trợ chèn dãy số tại các con trỏ. Bạn được chọn số bắt đầu, bước nhảy, tiền tố, hậu tố và cách biểu diễn bằng số thường, số La Mã hoặc chữ cái. Đây là cách nhanh để đánh số danh sách theo định dạng riêng.

## Xem trước kết quả tìm và thay thế

Thay thế hàng loạt tiện lợi nhưng dễ sửa quá phạm vi mong muốn. Ký Tự có bảng đối chiếu **Trước / Sau**, cho phép xem thay đổi trước khi áp dụng, di chuyển tới dòng liên quan và thay từng vị trí hoặc toàn bộ kết quả.

Bộ tìm kiếm hỗ trợ phân biệt chữ hoa và chữ thường, khớp toàn bộ từ và biểu thức chính quy (Regex). Với Regex, bạn có thể nhận diện mẫu nội dung rồi sắp xếp lại bằng nhóm bắt, chẳng hạn đổi một danh sách theo mẫu “họ tên — mã” thành “mã — họ tên”. Lỗi biểu thức được hiển thị để bạn điều chỉnh ngay.

Lịch sử tìm kiếm và thay thế giúp gọi lại các mẫu thường dùng. Khi cần chỉnh trực tiếp các kết quả, bạn có thể đặt đa con trỏ lên chúng từ khung tìm kiếm.

![Bảng tìm kiếm và thay thế với hai cột đối chiếu trước và sau](find-replace.jpg)

## Làm sạch nội dung và xử lý tiếng Việt

Bộ công cụ biến đổi văn bản của Ký Tự tập trung vào những thao tác thường gặp khi thu thập, biên tập và chuẩn hóa nội dung:

- **Làm sạch:** xóa khoảng trắng thừa, xóa dòng trống, bỏ thẻ HTML, gỡ cú pháp Markdown và loại bỏ một số tham số theo dõi trong URL.
- **Xử lý danh sách:** xóa dòng trùng, sắp xếp theo tiếng Việt, đảo thứ tự hoặc gộp nhiều dòng thành một dòng.
- **Đổi kiểu chữ:** viết hoa, viết thường, viết hoa đầu từ, đầu câu hoặc chuyển sang các kiểu tên như `camelCase`, `snake_case` và `kebab-case`.
- **Chuyển đổi bảng mã:** hỗ trợ TCVN3, VNI Windows, CP1258, VISCII và VIQR sang Unicode, cùng công cụ sửa lỗi UTF-8 và chuẩn hóa Unicode NFC.

Với nội dung lấy từ tài liệu cũ, bạn có thể chọn công cụ chuyển bảng mã phù hợp rồi kiểm tra lại đoạn văn. Với danh sách sao chép từ nhiều nguồn, các lệnh xóa dòng trùng, chuẩn hóa khoảng trắng và sắp xếp giúp chuẩn bị dữ liệu gọn hơn trước khi sử dụng.

Tùy chọn hiển thị ký tự ẩn cũng hữu ích khi một đoạn chữ trông bình thường nhưng tìm kiếm không ra hoặc xuống dòng khác dự kiến. Các ký tự như khoảng trắng không ngắt, khoảng trắng độ rộng bằng không và BOM được đánh dấu để dễ phát hiện.

![Menu các công cụ biến đổi và chuẩn hóa văn bản trong Ký Tự](transforms.jpg)

## Viết Markdown và gọi lệnh nhanh

Ký Tự hỗ trợ thao tác với cú pháp Markdown như in đậm, in nghiêng, mã nội tuyến, danh sách và khối trích dẫn. Bạn có thể chuẩn bị ghi chú hoặc nội dung bài viết rồi xuất thành tệp `.md` để tiếp tục sử dụng ở nơi khác.

Khi chưa nhớ vị trí một công cụ, mở bảng lệnh bằng `Ctrl + K` hoặc `Ctrl + Shift + P`, sau đó nhập tên chức năng. Tìm kiếm không dấu giúp gọi nhanh các lệnh tiếng Việt. Thư viện ký tự đặc biệt cung cấp thêm dấu câu, mũi tên, ký hiệu toán học và tiền tệ để chèn vào nội dung.

Với nhu cầu lặp lại mang tính riêng, ứng dụng còn cho phép tạo, chạy thử và lưu hàm JavaScript xử lý văn bản. Chẳng hạn, bạn có thể lưu một phép biến đổi định dạng danh sách thường dùng để gọi lại thay vì thực hiện nhiều thao tác thủ công.

## Tự động lưu và quay lại phiên bản trước

Ký Tự hỗ trợ lưu nội dung trong trình duyệt theo khoảng trễ, khi chuyển tab hoặc theo thao tác thủ công. Lịch sử lưu tối đa 50 mốc phiên bản, có đối chiếu các dòng thêm và bớt để bạn xem lại trước khi khôi phục.

Trên trình duyệt hỗ trợ truy cập tệp, bạn có thể mở và lưu trực tiếp vào tệp trên máy. Nội dung lưu trong trình duyệt thuận tiện để tiếp tục công việc; với bản cần giữ lâu dài, hãy lưu thêm thành tệp riêng.

## Gợi ý AI khi cần tiếp tục câu viết

Tính năng AI Autocomplete hiển thị phần gợi ý dạng chữ mờ ngay tại con trỏ. Bạn có thể nhận toàn bộ bằng `Tab`, nhận từng từ bằng `Ctrl + →` hoặc bỏ qua bằng `Esc`.

Tính năng này cần cấu hình nhà cung cấp AI, hỗ trợ Gemini hoặc endpoint tương thích OpenAI Chat Completions. Khi được kích hoạt, nội dung ngữ cảnh được gửi tới dịch vụ AI đã cấu hình để tạo gợi ý. Các công cụ soạn thảo và biến đổi văn bản vẫn dùng được khi không bật AI.

## Chọn giao diện phù hợp, làm việc trên nhiều thiết bị

Ký Tự có sáu bảng màu sáng và tối, gồm Obsidian, Nord, Tokyo Night, Espresso, Paper và Sepia Book. Cỡ chữ và chế độ xuống dòng có thể điều chỉnh để phù hợp với đoạn ghi chú ngắn hoặc văn bản dài.

Trên điện thoại, thanh công cụ có thể cuộn ngang; các menu được bố trí để hạn chế bị bàn phím ảo che. Ứng dụng hỗ trợ cài đặt dạng PWA và dùng các chức năng đã được lưu đệm khi ngoại tuyến. Những tính năng cần kết nối dịch vụ, như gợi ý AI, vẫn cần mạng.

## Một quy trình xử lý văn bản đơn giản

1. Dán nội dung hoặc mở tệp cần chỉnh sửa.
2. Làm sạch khoảng trắng, dòng trống và dòng trùng nếu cần.
3. Dùng đa con trỏ hoặc tìm và thay thế để sửa hàng loạt; đối chiếu kết quả trước khi áp dụng.
4. Định dạng nội dung, sau đó sao chép hoặc lưu thành tệp.

Ký Tự phù hợp khi bạn thường xuyên xử lý danh sách, biên tập nội dung tiếng Việt hoặc viết Markdown. Những thao tác nhỏ như đổi kiểu chữ, sửa bảng mã và thêm số thứ tự được đặt cạnh vùng soạn thảo, giúp xử lý xong nội dung ngay trong một công cụ.

Trải nghiệm Ký Tự ngay tại [**text.kha.us.ci/**](https://text.kha.us.ci/).
