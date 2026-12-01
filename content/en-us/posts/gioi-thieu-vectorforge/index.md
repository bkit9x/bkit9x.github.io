---
title: "VectorForge Studio: vẽ và chỉnh sửa SVG trên trình duyệt cùng AI"
date: 2026-12-01T00:00:00+07:00
draft: false
slug: "gioi-thieu-vectorforge"
summary: "Vẽ hình vector, chỉnh điểm Bezier, đồng bộ mã XML và tạo SVG bằng AI với VectorForge Studio; xuất SVG, PNG hoặc React JSX ngay trên trình duyệt."
featured_image: "workspace.jpg"
categories:
  - Công cụ
tags:
  - VectorForge
  - SVG
  - Thiết kế vector
  - AI
  - Công cụ web
toc: true
---

Một biểu tượng cần đổi màu, một đường cong cần chỉnh lại, hay một hình minh họa cần đưa vào website: với những việc như vậy, thao tác trực tiếp trên hình và kiểm tra mã SVG trong cùng một cửa sổ sẽ rất tiện.

**VectorForge Studio** là công cụ xem, tạo và chỉnh sửa SVG trên trình duyệt, kết hợp khung vẽ trực quan với trình soạn thảo XML. Bạn có thể bắt đầu từ các hình cơ bản, mở tệp có sẵn hoặc dùng AI để dựng bản nháp, sau đó tự tinh chỉnh trước khi xuất kết quả.

Trải nghiệm tại [**vector.kha.us.ci**](https://vector.kha.us.ci/).

![Không gian VectorForge Studio với cây cấu trúc SVG, khung vẽ, mã XML và bảng thuộc tính tài liệu](workspace.jpg)

## Chỉnh hình và mã SVG trong cùng một không gian

Studio có ba chế độ hiển thị: **Canvas**, **Chia đôi** và **Mã XML**. Chế độ chia đôi giúp vừa quan sát hình, vừa xem cấu trúc tạo nên nó. Thay đổi trên khung vẽ được đồng bộ với mã nguồn, thuận tiện khi bạn muốn chỉnh bằng chuột rồi kiểm tra lại tọa độ hoặc thuộc tính.

Cây cấu trúc SVG liệt kê các phần tử như hình chữ nhật, hình tròn, đa giác và đường dẫn. Từ đây, bạn có thể ẩn lớp, nhân bản, xóa hoặc đổi thứ tự phần tử để điều chỉnh cách chúng chồng lên nhau.

Bảng thuộc tính tài liệu cho phép chỉnh `viewBox`, theo dõi số phần tử và dung lượng mã. Các khung kích thước có sẵn như 24×24, 400×300 và 512×512 giúp bắt đầu nhanh với biểu tượng hoặc hình minh họa.

## Từ hình cơ bản đến đường cong Bezier

VectorForge cung cấp hình chữ nhật, hình tròn, elip, đoạn thẳng, tam giác, chữ và đường dẫn Path. Với đa giác, bạn có thể chọn hình đều từ 5 đến 8 cạnh hoặc chấm từng đỉnh để tạo hình theo ý muốn.

Khi cần kiểm soát đường nét kỹ hơn, bút Path và chế độ sửa điểm nút cho phép thao tác với đường cong Bezier. Bạn có thể chia nhỏ đoạn thẳng, thêm điểm và kéo tay nắm để điều chỉnh độ cong. Cách này hữu ích khi dựng nét trang trí, chỉnh đường viền biểu tượng hoặc sửa một hình SVG đã có.

Khung vẽ hỗ trợ nền caro sáng, caro tối, nền trắng, nền tối và lưới. Thu phóng giúp xem tổng thể hoặc tập trung vào chi tiết; lịch sử hoàn tác và làm lại hỗ trợ quay về những bước chỉnh sửa trước đó.

Một số phím tắt để thao tác nhanh:

- `V`: chọn và di chuyển phần tử.
- `R`, `O`, `L`: vẽ hình chữ nhật, hình tròn và đoạn thẳng.
- `P`: dùng bút Path và đường cong Bezier.
- `Ctrl + Z`: hoàn tác; `Ctrl + Shift + Z`: làm lại.
- `?`: mở danh sách phím tắt.

## Dùng AI để dựng bản nháp hoặc sửa hình đang mở

Thay vì bắt đầu từ khung trống, bạn có thể mô tả hình cần tạo bằng tiếng Việt. Chẳng hạn: “Tạo biểu tượng chiếc lá tối giản, nét xanh, nền trong suốt, kích thước 24×24”. Đây là một cách đưa ý tưởng ban đầu vào khung vẽ để tiếp tục chỉnh sửa.

AI cũng hỗ trợ yêu cầu thay đổi SVG đang mở, chẳng hạn đổi bảng màu hoặc điều chỉnh một chi tiết. Kết quả vẫn cần được xem lại trên canvas và trong mã nguồn trước khi sử dụng.

Ứng dụng có phần cấu hình AI dành cho quản trị viên, hỗ trợ Google Gemini và máy chủ tương thích OpenAI. Khả năng gọi AI phụ thuộc vào cấu hình backend và dịch vụ được kết nối; phần vẽ và chỉnh sửa trực tiếp là một luồng thao tác riêng trong Studio.

## Tối ưu mã và xuất theo mục đích sử dụng

Sau khi hoàn thiện hình, bạn có thể định dạng mã XML để dễ đọc hoặc dùng công cụ tối ưu để làm gọn SVG. VectorForge cung cấp các lựa chọn xuất phù hợp với nhiều công việc:

- **SVG:** giữ định dạng vector để dùng trên web hoặc tiếp tục chỉnh sửa.
- **PNG:** tạo ảnh với tùy chọn tỉ lệ từ 1x đến 4x để chèn vào bài viết, tài liệu hoặc chia sẻ.
- **React JSX:** lấy mã để đưa vào giao diện React.
- **Data URI:** lấy chuỗi dữ liệu để nhúng vào nơi hỗ trợ định dạng này.

Ví dụ, cùng một biểu tượng có thể được xuất SVG cho website, PNG cho tài liệu hướng dẫn và JSX cho ứng dụng React. Bạn chọn định dạng theo nơi sẽ dùng hình, sau đó kiểm tra kết quả trong môi trường đích.

## Bắt đầu với một tệp SVG đơn giản

1. Mở [VectorForge Studio](https://vector.kha.us.ci/), chọn **Studio SVG**.
2. Mở tệp SVG có sẵn, chọn mẫu trong thư viện hoặc thêm các hình cơ bản.
3. Dùng chế độ **Chia đôi** để vừa chỉnh hình, vừa theo dõi mã XML; tinh chỉnh điểm nút nếu cần.
4. Tối ưu mã, xuất SVG, PNG hoặc JSX theo nhu cầu.

VectorForge phù hợp khi bạn cần làm biểu tượng, hình minh họa hình học hoặc chỉnh sửa SVG cho giao diện web. Việc đặt khung vẽ, cây phần tử và mã nguồn cạnh nhau cũng giúp người đang học SVG dễ đối chiếu giữa hình nhìn thấy và cấu trúc phía sau.

Mở công cụ tại [**vector.kha.us.ci/**](https://vector.kha.us.ci/). Trang dự án: [**bkit9x/vectorforge**](https://github.com/bkit9x/vectorforge).
