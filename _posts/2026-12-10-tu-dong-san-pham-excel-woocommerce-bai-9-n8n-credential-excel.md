---
layout: post
title: "Tự động tạo và đăng sản phẩm từ Excel lên WordPress WooCommerce - Bài 9/11 - Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm"
seo_title: "Thêm WooCommerce key vào n8n và chuẩn bị Excel"
description: "Tạo credential trong n8n, chạy workflow kiểm tra, cho n8n đọc thư mục Excel và chuẩn bị file Excel 30 cột cùng ảnh sản phẩm."
date: 2026-12-10
author: "Tam Nguyen"
reading_time: 9
topic: dx
thumb_label: "AUTOMATION"
image: /images/photo/1.jpg
tags:
  - n8n
  - WooCommerce
  - Excel
  - Credential
card_tags:
  - n8n
  - WooCommerce
summary: "Đưa API key vào n8n và chuẩn bị dữ liệu sản phẩm đúng chuẩn."
redirect_from:
  - /posts/tu-dong-san-pham-excel-woocommerce-bai-9-n8n-credential-excel.html
---

Có API key rồi, nhưng n8n vẫn chưa "biết" gì về WordPress LAB, và cũng chưa đọc được file Excel nằm trên ổ D: của máy Windows. Bài này nối hai đầu lại: đưa key vào n8n một cách an toàn, chạy workflow kiểm tra đầu tiên, cho n8n đọc thư mục dữ liệu, rồi chuẩn bị file Excel đúng chuẩn.

**Tóm tắt nhanh:** Tạo hai credential **Basic Auth** trong n8n, tạo workflow `HPC-00-Test-WooCommerce` bằng node HTTP Request có bật **Ignore SSL Issues**, mount thư mục `data` vào n8n ở chế độ chỉ đọc, và chuẩn bị file Excel 30 cột cùng thư mục ảnh.

## Bước 1: Tạo hai credential trong n8n

Mình dùng node **HTTP Request** thay vì node WooCommerce có sẵn, vì cách này gọi được cả WooCommerce API lẫn WordPress Media API, dễ đọc lỗi hơn và bật được tùy chọn bỏ qua chứng chỉ nội bộ của LAB.

Mở n8n, vào **Credentials → Add Credential**, tìm **Basic Auth** và tạo lần lượt:

<table>
<tr><th>Tên credential</th><th>User</th><th>Password</th><th>Dùng cho</th></tr>
<tr><td>HPC-Woo-LAB-BasicAuth</td><td>Consumer Key (ck_...)</td><td>Consumer Secret (cs_...)</td><td>Sản phẩm, danh mục</td></tr>
<tr><td>HPC-WP-Media-BasicAuth</td><td>n8n-bot</td><td>Application Password</td><td>Upload ảnh</td></tr>
</table>

Hậu tố `LAB` giúp bạn không bao giờ chọn nhầm khi sau này tạo bộ credential cho website thật.

## Bước 2: Tạo workflow kiểm tra HPC-00

Tạo workflow mới tên `HPC-00-Test-WooCommerce` gồm hai node `Manual Trigger → HTTP Request`. Cấu hình node HTTP Request:

<table>
<tr><th>Thiết lập</th><th>Giá trị</th></tr>
<tr><td>Method</td><td>GET</td></tr>
<tr><td>URL</td><td>https://hpc-wp.local/wp-json/wc/v3/products</td></tr>
<tr><td>Authentication</td><td>Generic Credential Type → Basic Auth</td></tr>
<tr><td>Credential</td><td>HPC-Woo-LAB-BasicAuth</td></tr>
<tr><td>Query Parameter</td><td>per_page = 1</td></tr>
<tr><td>Options → Ignore SSL Issues</td><td>Bật</td></tr>
</table>

Nhấn **Execute Workflow**. Kết quả là `200 OK` với mảng rỗng `[]` hoặc danh sách sản phẩm. Mảng rỗng vẫn là thành công, vì LAB chưa có sản phẩm.

Đây chính là chỗ mình xử lý phần chứng chỉ **ngay trong flow**: bật Ignore SSL Issues thay vì cài chứng chỉ của Caddy vào n8n. Không cần sửa Compose, không cần restart n8n.

> **Cảnh báo:** Ignore SSL Issues vẫn mã hóa đường truyền nhưng không xác minh máy chủ. Chỉ dùng cho LAB. Khi chuyển sang website thật có chứng chỉ hợp lệ, phải tắt tùy chọn này.

## Bước 3: Cho n8n đọc thư mục dữ liệu

n8n chạy trong Docker nên không thấy ổ `D:`. Ta mount thư mục `D:\GitHub\hoangphuc-wp-lab\data` vào container ở chế độ chỉ đọc. Trước tiên, xác định đúng file Compose đang quản lý n8n để tránh sửa nhầm:

```powershell
$c = docker inspect infrastructure-n8n-1 | ConvertFrom-Json
$c.Config.Labels.'com.docker.compose.project.config_files'
$c.Config.Labels.'com.docker.compose.project.environment_file'
```

Sao lưu file Compose đó, rồi trong service `n8n` thêm một dòng vào `volumes`:

```yaml
      - "D:/GitHub/hoangphuc-wp-lab/data:/data/hoangphuc:ro"
```

Nếu Compose có biến `N8N_RESTRICT_FILE_ACCESS_TO`, hãy **giữ nguyên đường dẫn cũ** và nối thêm `/data/hoangphuc`, phân cách bằng dấu chấm phẩy. Không đặt giá trị này thành `/`.

Bước tiếp theo **khởi động lại n8n**, workflow đang chạy sẽ bị ngắt. Hãy chọn lúc không có lịch chạy:

```powershell
cd D:\GitHub\congtamsoul-content-factory\infrastructure
docker compose --env-file ..\.env config --quiet
docker compose --env-file ..\.env up -d --no-deps n8n
docker exec infrastructure-n8n-1 ls -la /data/hoangphuc
```

Đường dẫn trên là của mình, bạn thay bằng kết quả lệnh `docker inspect` ở trên. Tham số `--no-deps` đảm bảo chỉ tạo lại container n8n, không đụng PostgreSQL.

## Bước 4: Chuẩn bị file Excel 30 cột

Nguyên tắc mình áp dụng: **mọi con số chỉ nằm ở một chỗ**. Tên, mô tả ngắn và mô tả dài đều được ghép từ cùng các cột thông số, nên không có chuyện phần mô tả ghi 1.45 kg còn phần thông số ghi 1.40 kg.

Tạo file `D:\GitHub\hoangphuc-wp-lab\data\HoangPhuc_Products_LAB.xlsx`, sheet tên `Products`, dòng đầu là 30 tên cột sau (giữ nguyên chữ thường và dấu gạch dưới):

```text
sku, ready, product_name, brand, categories, regular_price, sale_price, stock_qty,
cpu, cpu_detail, ram, ram_upgrade, ssd, ssd_upgrade, display, gpu, wifi_bt,
security, camera, battery, weight, os, color, warranty,
overview, highlights, suitable_for, conclusion, short_description, images
```

Quy ước nhập liệu:

<table>
<tr><th>Cột</th><th>Cách nhập</th><th>Ví dụ</th></tr>
<tr><td>ready</td><td>Y hoặc N</td><td>N</td></tr>
<tr><td>categories</td><td>Phân cách bằng dấu |</td><td>Laptop|Lenovo</td></tr>
<tr><td>regular_price, sale_price</td><td>Số nguyên VND, giá khuyến mãi nhỏ hơn giá gốc</td><td>82600000 và 81165000</td></tr>
<tr><td>highlights</td><td>Mỗi ý một dòng (Alt+Enter), dạng Tiêu đề::Nội dung</td><td>Wi-Fi 7::Kết nối thế hệ mới...</td></tr>
<tr><td>suitable_for</td><td>Phân cách bằng dấu |</td><td>Doanh nhân|Lập trình viên</td></tr>
<tr><td>short_description</td><td>Mỗi thông số một dòng</td><td>CPU: Intel Core Ultra 7 356H</td></tr>
<tr><td>images</td><td>Tên file ảnh, nhiều ảnh phân cách bằng |, ảnh đầu là ảnh đại diện</td><td>lenovo-x1-gen14-01.png</td></tr>
</table>

Các cột `overview`, `conclusion` bạn dán nguyên đoạn văn đã viết sẵn. Workflow chỉ ghép HTML, không viết lại.

## Bước 5: Chuẩn bị ảnh sản phẩm

1. Lưu ảnh vào `D:\GitHub\hoangphuc-wp-lab\data\images`.
2. Đặt tên không dấu, không khoảng trắng, dùng gạch ngang.
3. Bật **File name extensions** trong File Explorer để thấy đuôi file thật.
4. Kiểm tra n8n nhìn thấy ảnh:

```powershell
docker exec infrastructure-n8n-1 ls -lh /data/hoangphuc/images
```

> **Lưu ý:** Đừng chèn ảnh vào ô Excel bằng **Chèn → Ảnh → Đặt trong ô**. n8n chỉ đọc giá trị của ô, không lấy được ảnh nhúng.

Trước khi đổi `ready = Y`, hãy tự kiểm tra: SKU không trùng, giá là số, tên ảnh khớp chính xác kể cả đuôi `.png` hay `.jpg`, và **đã lưu, đóng file Excel**.

## Những lỗi mình đã gặp

- **Node WooCommerce báo `Unauthorized`:** cùng nguyên nhân HTTP ở Bài 8. Dùng HTTP Request với URL HTTPS.
- **Sửa nhầm file Compose:** máy mình có hai file Compose cho n8n, một cái cũ không còn dùng. Luôn kiểm tra label `config_files` trước.
- **`environment.[8]: unexpected type map`:** trộn hai kiểu cú pháp. Nếu đang dùng `- KEY=VALUE` thì dòng mới cũng phải như vậy.
- **`No such file or directory` khi đọc ảnh:** Excel ghi `.jpg` nhưng ảnh thật là `.png`.

## Kết luận

n8n giờ đã gọi được WooCommerce qua HTTPS, có credential riêng cho upload ảnh và đọc được Excel cùng thư mục ảnh. Bài tiếp theo, chúng ta để GitHub Copilot tự xây toàn bộ workflow qua n8n MCP.

Cửa hàng của bạn đang lưu thông tin sản phẩm ở đâu: Excel, Google Sheets hay phần mềm bán hàng? Chia sẻ để mình gợi ý cách kết nối phù hợp.

⬅️ Bài trước: [Bài 8/11 — Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-8-wordpress-docker-api-key.html)  
➡️ Bài tiếp theo: [Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html)

### Toàn bộ series 11 bài

- [Bài 1/11 — Tổng quan kiến trúc hệ thống](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc/)
- [Bài 2/11 — Chuẩn bị máy Windows](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows/)
- [Bài 3/11 — Domain, GitHub Pages và Cloudflare](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare/)
- [Bài 4/11 — n8n bằng Docker và Cloudflare Tunnel](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel/)
- [Bài 5/11 — GitHub Copilot và n8n MCP](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp/)
- [Bài 6/11 — n8n và PostgreSQL](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql/)
- [Bài 7/11 — Tổng quan dự án tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-7-tong-quan.html)
- [Bài 8/11 — Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-8-wordpress-docker-api-key.html)
- **Bài 9/11 — Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm** — đang đọc
- [Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html)
- [Bài 11/11 — Chạy thử, vận hành hằng ngày và xử lý lỗi](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-11-chay-thu-van-hanh.html)

### Bạn muốn triển khai cho cửa hàng hoặc doanh nghiệp của mình?

Mình là **Nguyễn Công Tâm**, làm System Administrator và đang xây dựng các hệ thống tự động hóa bằng n8n, Docker, PostgreSQL và GitHub Copilot. Toàn bộ series này là dự án thật mình đã làm, kể cả những lỗi mất cả buổi tối mới tìm ra.

Nếu bạn đang nhập sản phẩm thủ công, đăng bài lặp đi lặp lại, hoặc muốn kết nối Excel, website và hệ thống nội bộ với nhau, hãy để lại bình luận hoặc liên hệ qua [congtamsoul.com](https://congtamsoul.com/). Mình sẵn sàng trao đổi để cùng tìm phương án phù hợp, bắt đầu từ một bản thử nghiệm nhỏ.
