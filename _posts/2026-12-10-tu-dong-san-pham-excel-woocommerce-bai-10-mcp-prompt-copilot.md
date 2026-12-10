---
layout: post
title: "Tự động tạo và đăng sản phẩm từ Excel lên WordPress WooCommerce - Bài 10/11 - Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow"
seo_title: "Prompt GitHub Copilot tạo n8n workflow qua MCP"
description: "Bật n8n MCP cho dự án mới trong VS Code và bộ 6 prompt để GitHub Copilot tạo toàn bộ workflow nhập sản phẩm WooCommerce."
date: 2026-12-10
author: "Tam Nguyen"
reading_time: 10
topic: dx
thumb_label: "AUTOMATION"
image: /images/photo/2.jpg
tags:
  - GitHub Copilot
  - n8n
  - MCP
  - Prompt
card_tags:
  - n8n
  - WooCommerce
summary: "Để GitHub Copilot tự xây toàn bộ workflow qua n8n MCP."
redirect_from:
  - /posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html
---

Lúc đầu mình định tự kéo thả từng node trong n8n. Nhưng workflow tạo sản phẩm có hơn 10 node, nhiều đoạn Code kiểm tra dữ liệu và rẽ nhánh, làm tay vừa lâu vừa dễ sai. Thay vào đó, mình viết prompt cho GitHub Copilot, để nó tạo, kiểm tra, chạy thử và tự sửa lỗi qua n8n MCP. Bài này gồm cách bật MCP cho dự án mới và bộ prompt mình đã dùng thật.

**Tóm tắt nhanh:** Copy cấu hình `.vscode/mcp.json` từ [Bài 5](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp/) sang dự án mới, kiểm tra kết nối bằng một prompt chỉ đọc, rồi chạy lần lượt 6 prompt để Copilot tạo HPC-00, HPC-10, HPC-30, HPC-50 và workflow tổng HPC-60.

## Bước 1: Bật n8n MCP cho dự án mới

Ở Bài 5, cấu hình MCP nằm trong thư mục dự án cũ. Mở thư mục mới trong VS Code thì Copilot không còn thấy công cụ n8n. Chỉ cần copy file cấu hình:

```powershell
$new = "D:\GitHub\hoangphuc-wp-lab"
New-Item -ItemType Directory -Force "$new\.vscode" | Out-Null
Copy-Item "D:\GitHub\congtamsoul-content-factory\.vscode\mcp.json" "$new\.vscode\mcp.json"
Add-Content "$new\.gitignore" ".vscode/mcp.json`ndata/`n*.backup"
```

Dòng cuối loại file cấu hình MCP và thư mục dữ liệu (chứa giá bán, ảnh) ra khỏi Git.

Sau đó trong VS Code:

1. Mở thư mục `D:\GitHub\hoangphuc-wp-lab`.
2. Nhấn `Ctrl + Shift + P`, chọn **MCP: List Servers**, chọn server n8n, nhấn **Start Server**.
3. Mở **GitHub Copilot Chat**, chuyển sang chế độ **Agent**.
4. Nhấn **Configure Tools**, tích chọn nhóm tool của n8n MCP.

Nếu không thấy server, chạy **Developer: Reload Window**.

## Bước 2: Kiểm tra bằng prompt chỉ đọc

```text
Use the configured n8n MCP Server. Read-only operations only:
1. Verify MCP connectivity and list my workflows with names and IDs.
2. List credentials (names and types only, never secret values).
3. Report whether HPC-Woo-LAB-BasicAuth and HPC-WP-Media-BasicAuth exist.
Do not create, modify, activate, delete or execute anything.
```

Nếu Copilot liệt kê được workflow và tìm thấy hai credential từ Bài 9, bạn đã sẵn sàng.

## Nguyên tắc viết prompt để Copilot làm đúng

1. **Ghi rõ "dùng MCP để tạo trực tiếp"**, nếu không Copilot chỉ trả về JSON.
2. **Ghi ID workflow** sau mỗi bước, để prompt sau sửa đúng chỗ.
3. **Liệt kê việc cấm làm**: không restart, không sửa workflow khác, không publish.
4. **Tách đọc và ghi**: chạy thử chỉ đọc trước, POST thật sau.
5. **Không cho bịa dữ liệu**: thiếu ảnh, thiếu giá thì dừng và báo cáo.

> **Lưu ý:** MCP không tạo được credential có chứa secret. Hãy tạo tay trong n8n trước. Nếu n8n không bật Team Projects, cho phép Copilot dùng **Personal Project**.

## Bộ prompt tạo workflow

### Prompt 1: HPC-00 kiểm tra kết nối

```text
Use the n8n MCP Server to create a workflow directly in my n8n Personal Project.
Do not only generate JSON.

Workflow: HPC-00-Test-WooCommerce
Nodes: Manual Trigger -> HTTP Request
- GET https://hpc-wp.local/wp-json/wc/v3/products, query per_page=1
- Generic Credential Type, Basic Auth, credential HPC-Woo-LAB-BasicAuth
  (find it by name and use its real ID)
- Ignore SSL Issues: true (LAB only)

If the credential does not exist, stop and ask me. Never substitute another type.
Keep the workflow inactive. Do not modify other workflows, Docker or n8n.
Run one manual read-only test and report workflow ID and HTTP status.
```

### Prompt 2: Tạo HPC-10, HPC-30, HPC-50

```text
Continue the product automation project using n8n MCP, Personal Project.
Create three inactive workflows:

HPC-10-Ingest-Excel
- Read /data/hoangphuc/HoangPhuc_Products_LAB.xlsx with Read/Write Files from Disk,
  Extract from File (XLSX, sheet Products). Process ALL rows.
- Validate the 30 expected columns. Normalize: categories split by "|",
  highlights lines "Title::Text", prices as numbers, ready = (value is "Y").
- Preserve Vietnamese text exactly. Report missing fields.
- Add an Execute Workflow Trigger in addition to the Manual Trigger.
- Call HPC-30 once per product, sequentially, waiting for completion.

HPC-30-Build-HTML
- Build description HTML from Excel content only: Overview, Specifications,
  Highlights, Suitable For, Conclusion. Build short description from lines.
- Escape HTML. No AI. Do not invent product claims.
- Call HPC-50 once per product, sequentially, waiting for completion.

HPC-50-WooCommerce-Draft
- HTTP Request nodes, credential HPC-Woo-LAB-BasicAuth, Ignore SSL Issues on.
- GET product by SKU; if it exists, skip and report.
- GET categories and resolve IDs.
- Block creation unless ready is true, data is valid, SKU is new,
  categories resolved and descriptions exist.
- Create product with status = draft only. Never publish.
- GET the product again to verify.
- Return per product: status, sku, productId, mediaId, blockReasons, errorMessage.

Do not execute any POST in this step. Validate all nodes, run read-only tests,
report workflow IDs.
```

### Prompt 3: Upload ảnh lên WordPress Media

```text
Update HPC-50-WooCommerce-Draft using n8n MCP.
For eligible products only, after all gates pass:
1. Read each file in the images column from /data/hoangphuc/images/<file> as binary.
   Reject names containing "/", "\" or "..".
2. POST https://hpc-wp.local/wp-json/wp/v2/media with credential
   HPC-WP-Media-BasicAuth, headers Content-Type by file type and
   Content-Disposition: attachment; filename="<file>", binary body.
3. Capture media IDs. First image = featured image, others = gallery.
4. Keep WooCommerce nodes on HPC-Woo-LAB-BasicAuth.
5. Disable automatic retry on all POST nodes. If upload succeeds but
   product creation fails, report the media ID and do not upload again.
Add a read-only GET /wp-json/wp/v2/users/me?context=edit with the media
credential before any upload. Keep inactive. Do not execute POST now.
```

### Prompt 4: Tự tạo danh mục và chặn sai SKU

```text
Update HPC-50-WooCommerce-Draft using n8n MCP.
For each category name: look up by slug and exact name, reuse the ID if found.
If missing and the product passed all other gates, create it with
POST /wp-json/wc/v3/products/categories and capture the ID.
Never create duplicates, never modify or delete categories.
Add a guard: the SKU in the product payload must equal the SKU of the
Excel row being processed; otherwise stop before POST.
Keep inactive. Validate and report.
```

### Prompt 5: Workflow tổng HPC-60

```text
Create HPC-60-Product-Orchestrator using n8n MCP in my Personal Project.
- Manual Trigger -> Execute Sub-workflow calling HPC-10 once, waiting for completion.
  HPC-10 already calls HPC-30 and HPC-30 calls HPC-50; do not call them twice.
- Per-product errors must not stop other products.
- Final Code node builds a summary: totalExcelRows, validProducts, draftsCreated,
  existingSkusSkipped, notReadyProducts, failedProducts, woocommerceProductIds,
  mediaIds, errorMessages, and per-product results including blockReasons.
No Schedule Trigger. Keep inactive. Run one manual test and report the summary.
```

### Prompt 6: Cho phép tạo sản phẩm thật trên LAB

Chỉ dùng khi đã có ít nhất một dòng `ready = Y` và các bước trước đều đạt:

```text
I explicitly authorize ONE real run of HPC-60 against the WordPress LAB.
Before running: check no execution is active, verify credentials, image files,
SKU uniqueness and categories with read-only requests.
Then execute HPC-60 once. Products must be created as draft only.
Do not retry any POST after an ambiguous failure.
After the run, GET each created product and confirm SKU, prices, categories,
featured image and description. Report execution IDs, product IDs and media IDs.
```

## Những lỗi mình đã gặp

- **Copilot chỉ thấy vài chục tool, không có n8n:** dự án mới chưa có `mcp.json`.
- **Copilot dừng vì không tìm thấy credential hoặc project:** đó là hành vi đúng. Tạo credential trước và cho phép dùng Personal Project.
- **Credential bị bỏ trống sau khi tạo workflow:** n8n bỏ qua việc tự gán credential cho HTTP Request. Yêu cầu Copilot kiểm tra lại workflow sau khi lưu.
- **Upload ảnh dùng nhầm credential WooCommerce:** Media API cần Application Password.
- **Copilot nhúng dữ liệu Excel vào Code node:** tiện để test nhưng không cập nhật khi sửa Excel. Luôn yêu cầu đọc file thật từ `/data/hoangphuc`.

## Kết luận

Với các prompt này, bạn có một hệ thống hoàn chỉnh mà gần như không phải kéo thả node nào. Điều quan trọng là vẫn phải **đọc báo cáo của Copilot** và kiểm tra lại trên n8n. Bài cuối sẽ chạy thử thật, duyệt sản phẩm trên WordPress và đưa ra quy trình vận hành hằng ngày.

Bạn đã từng để AI tự xây workflow chưa, kết quả có như mong đợi không? Chia sẻ trải nghiệm với mình nhé.

⬅️ Bài trước: [Bài 9/11 — Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-9-n8n-credential-excel.html)  
➡️ Bài tiếp theo: [Bài 11/11 — Chạy thử, vận hành hằng ngày và xử lý lỗi](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-11-chay-thu-van-hanh.html)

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
- **Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow** — đang đọc
- [Bài 11/11 — Chạy thử, vận hành hằng ngày và xử lý lỗi](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-11-chay-thu-van-hanh.html)

### Bạn muốn triển khai cho cửa hàng hoặc doanh nghiệp của mình?

Mình là **Nguyễn Công Tâm**, làm System Administrator và đang xây dựng các hệ thống tự động hóa bằng n8n, Docker, PostgreSQL và GitHub Copilot. Toàn bộ series này là dự án thật mình đã làm, kể cả những lỗi mất cả buổi tối mới tìm ra.

Nếu bạn đang nhập sản phẩm thủ công, đăng bài lặp đi lặp lại, hoặc muốn kết nối Excel, website và hệ thống nội bộ với nhau, hãy để lại bình luận hoặc liên hệ qua [congtamsoul.com](https://congtamsoul.com/). Mình sẵn sàng trao đổi để cùng tìm phương án phù hợp, bắt đầu từ một bản thử nghiệm nhỏ.
