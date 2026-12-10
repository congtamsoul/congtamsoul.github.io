---
layout: post
title: "Tự động tạo và đăng sản phẩm từ Excel lên WordPress WooCommerce - Bài 11/11 - Chạy thử, vận hành hằng ngày và xử lý lỗi"
seo_title: "Chạy thử và vận hành n8n nhập sản phẩm WooCommerce"
description: "Quy trình chạy thử 3 vòng, vận hành hằng ngày, chống trùng SKU và các lỗi thực tế khi tự động tạo sản phẩm WooCommerce."
date: 2026-12-15
author: "Tam Nguyen"
reading_time: 8
topic: dx
thumb_label: "AUTOMATION"
image: /images/photo/3.jpg
tags:
  - n8n
  - WooCommerce
  - Vận hành
  - Troubleshooting
card_tags:
  - n8n
  - WooCommerce
summary: "Chạy thử an toàn, chống trùng SKU và quy trình hằng ngày."
redirect_from:
  - /posts/tu-dong-san-pham-excel-woocommerce-bai-11-chay-thu-van-hanh.html
---

Lần đầu bấm **Execute Workflow** trên HPC-60, mình không dám chạy thẳng với `ready = Y`. Mình chạy chế độ chỉ đọc trước, xem từng bước kiểm tra, rồi mới cho phép tạo một sản phẩm duy nhất. Kết quả: sản phẩm ASUS xuất hiện trong WordPress dưới dạng **Bản nháp**, đủ giá, ảnh, danh mục và mô tả. Bài cuối này tổng hợp cách chạy thử an toàn, vận hành hằng ngày và những lỗi mình gặp khi chạy nhiều sản phẩm.

**Tóm tắt nhanh:** Chạy thử theo ba vòng: chỉ đọc, tạo một sản phẩm, chạy lại để kiểm tra chống trùng. Sau đó, việc hằng ngày chỉ còn: thêm dòng vào Excel, bỏ ảnh vào thư mục, bấm HPC-60 và duyệt bản nháp.

## Hệ thống sau khi hoàn thành

```text
HPC-60 (bấm 1 lần)
  → HPC-10 đọc Excel, kiểm tra 30 cột
    → HPC-30 ghép HTML cho từng sản phẩm
      → HPC-50 kiểm tra SKU, danh mục, upload ảnh, tạo draft, xác minh
  → Bảng tổng kết: tạo mới, bỏ qua, chưa sẵn sàng, lỗi
```

## Chạy thử an toàn theo ba vòng

### Bước 1: Chạy thử vòng 1 — chỉ đọc

Giữ `ready = N` cho tất cả các dòng, mở HPC-60 và bấm **Execute Workflow**. Kết quả mong đợi:

- Tất cả node có dấu tích xanh.
- `notReadyProducts` bằng số dòng trong Excel.
- `draftsCreated = 0`, không có node POST nào chạy.

Bấm vào node cuối **Build Final Execution Summary**, chọn **Output → JSON** để xem chi tiết từng sản phẩm. Đừng chỉ nhìn dấu tích xanh, vì sản phẩm bị giữ lại vẫn cho node màu xanh.

### Bước 2: Chạy thử vòng 2 — tạo một sản phẩm

1. Chỉ đổi **một dòng** sang `ready = Y`, lưu và đóng Excel.
2. Bấm **Execute Workflow** trên HPC-60.
3. Kiểm tra JSON tổng kết: `draftsCreated = 1`, có `productId` và `mediaId`.
4. Mở `http://localhost:8088/wp-admin`, vào **Sản phẩm → Tất cả sản phẩm**, lọc **Bản nháp**.

<table>
<tr><th>Hạng mục</th><th>Cần đạt</th></tr>
<tr><td>Tên, SKU</td><td>Khớp chính xác với Excel</td></tr>
<tr><td>Giá gốc, giá khuyến mãi</td><td>Đúng số, giá gốc bị gạch ngang</td></tr>
<tr><td>Danh mục</td><td>Đúng cột categories</td></tr>
<tr><td>Ảnh đại diện</td><td>Là ảnh đầu tiên trong cột images</td></tr>
<tr><td>Mô tả</td><td>Đủ 5 phần: Tổng quan, Thông số, Ưu điểm, Phù hợp, Kết luận</td></tr>
<tr><td>Trạng thái</td><td>Bản nháp, chưa xuất bản</td></tr>
</table>

### Bước 3: Chạy thử vòng 3 — kiểm tra chống trùng

Không sửa gì, bấm **Execute Workflow** lần nữa. Kết quả đúng là:

```json
{
  "draftsCreated": 0,
  "existingSkusSkipped": 1,
  "failedProducts": 0
}
```

Nếu số sản phẩm trong WordPress tăng lên, hãy dừng và kiểm tra bước GET SKU trong HPC-50 trước khi làm tiếp.

## Quy trình vận hành hằng ngày

1. Lưu ảnh mới vào `data\images`, đặt tên không dấu.
2. Thêm dòng vào sheet `Products`, để `ready = N`.
3. Rà lại giá, SKU, tên ảnh, rồi đổi `ready = Y`. Lưu và đóng Excel.
4. Mở HPC-60, bấm **Execute Workflow**.
5. Đọc bảng tổng kết. Sản phẩm nào bị giữ lại, xem `blockReasons`.
6. Vào WordPress duyệt bản nháp và bấm **Đăng** khi đã hài lòng.

Mỗi sản phẩm giảm từ 15–20 phút nhập tay xuống còn khoảng 2 phút rà soát.

## Đưa lên website thật

Chỉ chuyển khi LAB đã chạy ổn với nhiều sản phẩm. Website thật thường đã có HTTPS hợp lệ, nên **không cần Caddy**.

<table>
<tr><th>Hạng mục</th><th>LAB</th><th>Website thật</th></tr>
<tr><td>URL</td><td>https://hpc-wp.local</td><td>https://ten-mien-cua-ban</td></tr>
<tr><td>Credential</td><td>Bộ LAB</td><td>Tạo bộ PROD mới với user n8n-bot riêng</td></tr>
<tr><td>Ignore SSL Issues</td><td>Bật</td><td><b>Tắt</b></td></tr>
<tr><td>Trạng thái sản phẩm</td><td>draft</td><td>Vẫn là draft</td></tr>
<tr><td>Sao lưu</td><td>Không bắt buộc</td><td>Sao lưu website trước lần chạy đầu</td></tr>
</table>

Mình khuyên nhân bản các workflow thành bộ `PROD` riêng thay vì sửa trực tiếp bộ LAB, để luôn còn môi trường thử nghiệm.

## Những lỗi mình đã gặp

- **Sản phẩm bị giữ lại, báo `sourceValid: false`:** sản phẩm Lenovo cần danh mục `Lenovo` chưa tồn tại. Xử lý bằng Prompt 4 ở Bài 10 để workflow tự tạo danh mục.
- **Bản nháp Lenovo mang SKU của ASUS:** tên, giá, danh mục đều đúng nhưng SKU sai. Rất nguy hiểm vì lần chạy sau không nhận ra sản phẩm đã tồn tại. Mình sửa SKU trong WordPress và thêm kiểm tra **SKU trong payload phải bằng SKU của dòng Excel** trước khi POST.
- **Node trung gian hiện "2 items" nhưng tổng kết báo lỗi:** 2 items là 2 sản phẩm, một bị giữ lại. Luôn đọc JSON tổng kết.
- **Upload ảnh thành công nhưng tạo sản phẩm lỗi:** chạy lại sẽ sinh ảnh trùng trong Media Library. Mình tắt retry tự động và ghi lại media ID để xử lý tay.
- **Thông số không khớp giữa các nguồn:** trang mẫu ghi 1.45 kg ở mô tả nhưng 1.40 kg ở thông số. Workflow không tự phát hiện, nên người nhập phải chốt một con số trong Excel.

## Kết luận

Từ một file Excel và vài container Docker, bạn đã có hệ thống nhập sản phẩm tự động, an toàn với bản nháp và chống trùng bằng SKU. Cách làm này áp dụng được cho rất nhiều bài toán khác: nhập đơn hàng, đồng bộ tồn kho, tạo báo giá hay đăng bài lên nhiều kênh.

Bước tiếp theo bạn nên làm là thêm 3 đến 5 sản phẩm thật vào Excel và chạy HPC-60. Bạn muốn mình viết tiếp phần nào: chạy theo lịch, cập nhật giá hàng loạt hay đồng bộ tồn kho? Để lại bình luận nhé.

⬅️ Bài trước: [Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html)

### Toàn bộ series 11 bài

- [Bài 1/11 — Tổng quan kiến trúc hệ thống](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc/)
- [Bài 2/11 — Chuẩn bị máy Windows](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows/)
- [Bài 3/11 — Domain, GitHub Pages và Cloudflare](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare/)
- [Bài 4/11 — n8n bằng Docker và Cloudflare Tunnel](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel/)
- [Bài 5/11 — GitHub Copilot và n8n MCP](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp/)
- [Bài 6/11 — n8n và PostgreSQL](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql/)
- [Bài 7/11 — Tổng quan dự án tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-7-tong-quan.html)
- [Bài 8/11 — Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-8-wordpress-docker-api-key.html)
- [Bài 9/11 — Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-9-n8n-credential-excel.html)
- [Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html)
- **Bài 11/11 — Chạy thử, vận hành hằng ngày và xử lý lỗi** — đang đọc

### Bạn muốn triển khai cho cửa hàng hoặc doanh nghiệp của mình?

Mình là **Nguyễn Công Tâm**, làm System Administrator và đang xây dựng các hệ thống tự động hóa bằng n8n, Docker, PostgreSQL và GitHub Copilot. Toàn bộ series này là dự án thật mình đã làm, kể cả những lỗi mất cả buổi tối mới tìm ra.

Nếu bạn đang nhập sản phẩm thủ công, đăng bài lặp đi lặp lại, hoặc muốn kết nối Excel, website và hệ thống nội bộ với nhau, hãy để lại bình luận hoặc liên hệ qua [congtamsoul.com](https://congtamsoul.com/). Mình sẵn sàng trao đổi để cùng tìm phương án phù hợp, bắt đầu từ một bản thử nghiệm nhỏ.
