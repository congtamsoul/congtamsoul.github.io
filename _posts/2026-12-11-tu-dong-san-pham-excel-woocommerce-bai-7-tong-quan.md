---
layout: post
title: "Tự động tạo và đăng sản phẩm từ Excel lên WordPress WooCommerce - Bài 7/11 - Tổng quan dự án tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n"
seo_title: "Tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n"
description: "Tổng quan dự án dùng n8n, Docker và GitHub Copilot để tự động tạo sản phẩm WooCommerce từ file Excel chỉ bằng một cú bấm."
date: 2026-12-11
author: "Tam Nguyen"
reading_time: 7
topic: dx
thumb_label: "AUTOMATION"
image: /images/photo/62.jpg
tags:
  - n8n
  - WooCommerce
  - Automation
  - Docker
card_tags:
  - n8n
  - WooCommerce
summary: "Bấm một lần, sản phẩm từ Excel lên WooCommerce dưới dạng bản nháp."
redirect_from:
  - /posts/tu-dong-san-pham-excel-woocommerce-bai-7-tong-quan.html
---

Một cửa hàng máy tính mỗi tuần nhập về vài chục mẫu laptop mới. Với mỗi mẫu, nhân viên phải mở WordPress, gõ tên, dán giá, dán thông số, chọn danh mục, upload ảnh, rồi soạn phần mô tả dài gồm tổng quan, ưu điểm, đối tượng phù hợp và kết luận. Một sản phẩm mất 15 đến 20 phút, và chỉ cần sơ ý là giá hoặc mã SKU bị gõ sai. Trong khi đó, toàn bộ thông tin này **đã nằm sẵn trong một file Excel**.

Từ bài này, mình bắt đầu phần thứ hai của series: dùng lại toàn bộ môi trường đã dựng ở Bài 1 đến Bài 6 để làm một hệ thống mới. Hệ thống đọc file Excel, tự ghép nội dung, upload ảnh và tạo sản phẩm WooCommerce ở trạng thái **Bản nháp**, chỉ với một cú bấm trong n8n.

**Tóm tắt nhanh:** Bài 7 đến Bài 11 hướng dẫn dựng WordPress + WooCommerce thử nghiệm trên Docker, kết nối với n8n và dùng GitHub Copilot qua n8n MCP để tự tạo các workflow. Kết quả cuối cùng: bạn điền sản phẩm vào Excel, bấm **Execute Workflow**, sản phẩm xuất hiện trên website dưới dạng bản nháp chờ duyệt.

## Bối cảnh: vì sao mình làm dự án này

Ở các bài trước, mình đã có n8n chạy bằng Docker, truy cập từ xa qua Cloudflare Tunnel, lưu dữ liệu bằng PostgreSQL, và GitHub Copilot điều khiển được n8n qua MCP. Khi hạ tầng đó chạy ổn, mình nhận ra nó dùng được cho rất nhiều bài toán khác ngoài việc đăng bài.

Bài toán nhập sản phẩm là ví dụ điển hình:

- Dữ liệu đầu vào có cấu trúc rõ ràng, nằm trong Excel.
- Công việc lặp lại, tốn thời gian và dễ sai.
- Kết quả cần kiểm soát: sản phẩm phải được người duyệt trước khi hiển thị.

Một điểm quan trọng: vì Excel **đã có đủ nội dung mô tả**, dự án này **không cần AI để viết bài**. Ban đầu mình định dùng AI để viết mô tả, sau đó bỏ ý tưởng này vì nó chỉ làm hệ thống chậm hơn và có nguy cơ bịa số liệu. AI chỉ xuất hiện ở khâu giúp mình *xây dựng* workflow, thông qua GitHub Copilot.

## Kiến trúc tổng thể

Hệ thống gồm 4 workflow con và 1 workflow tổng:

```text
HPC-60 Product Orchestrator (bấm 1 lần)
   │
   └── HPC-10 Ingest Excel      → đọc Excel, kiểm tra 30 cột, chuẩn hóa dữ liệu
         │
         └── HPC-30 Build HTML  → ghép HTML mô tả từ nội dung Excel
               │
               └── HPC-50 WooCommerce Draft
                     ├── kiểm tra SKU đã tồn tại chưa
                     ├── tìm hoặc tạo danh mục
                     ├── upload ảnh lên WordPress Media
                     ├── tạo sản phẩm trạng thái draft
                     └── đọc lại sản phẩm để xác minh
```

Ngoài ra còn workflow **HPC-00** dùng để kiểm tra kết nối WooCommerce ở bước đầu.

<table>
<tr><th>Thành phần</th><th>Vai trò</th><th>Chạy ở đâu</th></tr>
<tr><td>n8n</td><td>Chạy các workflow</td><td>Docker, đã cài ở Bài 4</td></tr>
<tr><td>WordPress + WooCommerce</td><td>Website bán hàng thử nghiệm (LAB)</td><td>Docker, cổng 8088</td></tr>
<tr><td>MariaDB</td><td>Database của WordPress</td><td>Docker</td></tr>
<tr><td>Caddy</td><td>Bật HTTPS nội bộ cho WordPress, bắt buộc để WooCommerce chấp nhận API key</td><td>Docker, cổng 8443</td></tr>
<tr><td>Excel + thư mục ảnh</td><td>Nguồn dữ liệu sản phẩm</td><td>Ổ D: của máy Windows</td></tr>
<tr><td>VS Code + GitHub Copilot</td><td>Tạo và sửa workflow qua n8n MCP</td><td>Máy Windows, đã cấu hình ở Bài 5</td></tr>
</table>

## Bạn cần chuẩn bị gì trước

Phần này **không cài lại** những gì đã có ở các bài trước. Bạn cần hoàn thành:

- [Bài 1 — Tổng quan kiến trúc hệ thống](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc/): hiểu cách các thành phần ghép với nhau.
- [Bài 2 — Chuẩn bị máy Windows](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows/): Docker Desktop, Git, VS Code, PowerShell.
- [Bài 3 — Domain, GitHub Pages và Cloudflare](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare/): domain để truy cập n8n từ xa.
- [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel/): đây là n8n mà dự án này sẽ dùng.
- [Bài 5 — GitHub Copilot và n8n MCP](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp/): để Copilot tạo workflow trực tiếp trên n8n.
- [n8n và PostgreSQL](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql/): giúp n8n lưu dữ liệu ổn định.

> **Lưu ý:** Nếu bạn cài n8n theo cách khác, vẫn làm theo được. Bạn chỉ cần biết tên container n8n và tên Docker network của nó. Bài 8 có hướng dẫn cách kiểm tra.

## Lộ trình 5 bài tiếp theo

<table>
<tr><th>Bài</th><th>Nội dung</th><th>Kết quả sau bài</th></tr>
<tr><td>7</td><td>Tổng quan dự án</td><td>Hiểu kiến trúc và chuẩn bị</td></tr>
<tr><td>8</td><td>WordPress, WooCommerce trên Docker, API key, xử lý lỗi 401</td><td>Gọi được WooCommerce API, trả về 200</td></tr>
<tr><td>9</td><td>Thêm key vào n8n, chuẩn bị Excel và ảnh</td><td>n8n có credential và đọc được file Excel</td></tr>
<tr><td>10</td><td>Bật n8n MCP, bộ prompt GitHub Copilot</td><td>Có đủ workflow HPC-00 đến HPC-60</td></tr>
<tr><td>11</td><td>Chạy thử, vận hành, xử lý lỗi</td><td>Bấm 1 lần, sản phẩm lên website</td></tr>
</table>

## Nguyên tắc an toàn của dự án

Đây là phần mình muốn bạn đọc kỹ, vì nó quyết định hệ thống có dùng được lâu dài hay không:

1. **Thử trên LAB trước.** Mọi thứ chạy trên WordPress dựng trong Docker, không đụng vào website thật cho đến khi kiểm thử xong.
2. **Chỉ tạo bản nháp.** Workflow không bao giờ tự bấm Đăng. Người duyệt kiểm tra rồi mới xuất bản.
3. **SKU là khóa chống trùng.** Trước khi tạo, luôn kiểm tra SKU. Nếu đã có thì bỏ qua.
4. **Cột `ready` là công tắc.** Chỉ dòng nào có `ready = Y` mới được xử lý.
5. **Không bịa dữ liệu.** Thiếu giá, thiếu ảnh thì dừng và báo lỗi, không tự điền.

## Những lỗi mình đã gặp

- **Mất cả buổi với lỗi 401 Unauthorized.** Key và Secret đều đúng nhưng WooCommerce vẫn từ chối. Nguyên nhân nằm ngay trong mã nguồn WooCommerce, mình kể chi tiết ở Bài 8.
- **Định hướng sai từ đầu.** Mình định dùng AI viết mô tả, rồi nhận ra Excel đã có sẵn nội dung, thêm AI là thừa.
- **Một sản phẩm bị gán nhầm SKU.** Khi chạy nhiều sản phẩm, một bản nháp mang SKU của sản phẩm khác. Bài 11 có cách phòng tránh.

## Kết luận

Nếu bạn đã có n8n chạy bằng Docker từ các bài trước, bạn chỉ còn cách hệ thống tự động nhập sản phẩm vài buổi tối. Hãy kiểm tra lại 6 bài chuẩn bị môi trường ở trên, rồi chuyển sang Bài 8 để dựng WordPress LAB.

Còn bạn, cửa hàng hoặc công ty của bạn đang mất bao nhiêu thời gian mỗi tuần cho việc nhập liệu lặp lại? Chia sẻ ở phần bình luận nhé.

⬅️ Bài trước: [Bài 6/11 — n8n và PostgreSQL](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql/)  
➡️ Bài tiếp theo: [Bài 8/11 — Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-8-wordpress-docker-api-key.html)

### Toàn bộ series 11 bài

- [Bài 1/11 — Tổng quan kiến trúc hệ thống](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc/)
- [Bài 2/11 — Chuẩn bị máy Windows](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows/)
- [Bài 3/11 — Domain, GitHub Pages và Cloudflare](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare/)
- [Bài 4/11 — n8n bằng Docker và Cloudflare Tunnel](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel/)
- [Bài 5/11 — GitHub Copilot và n8n MCP](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp/)
- [Bài 6/11 — n8n và PostgreSQL](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql/)
- **Bài 7/11 — Tổng quan dự án tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n** — đang đọc
- [Bài 8/11 — Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-8-wordpress-docker-api-key.html)
- [Bài 9/11 — Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-9-n8n-credential-excel.html)
- [Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html)
- [Bài 11/11 — Chạy thử, vận hành hằng ngày và xử lý lỗi](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-11-chay-thu-van-hanh.html)

### Bạn muốn triển khai cho cửa hàng hoặc doanh nghiệp của mình?

Mình là **Nguyễn Công Tâm**, làm System Administrator và đang xây dựng các hệ thống tự động hóa bằng n8n, Docker, PostgreSQL và GitHub Copilot. Toàn bộ series này là dự án thật mình đã làm, kể cả những lỗi mất cả buổi tối mới tìm ra.

Nếu bạn đang nhập sản phẩm thủ công, đăng bài lặp đi lặp lại, hoặc muốn kết nối Excel, website và hệ thống nội bộ với nhau, hãy để lại bình luận hoặc liên hệ qua [congtamsoul.com](https://congtamsoul.com/). Mình sẵn sàng trao đổi để cùng tìm phương án phù hợp, bắt đầu từ một bản thử nghiệm nhỏ.
