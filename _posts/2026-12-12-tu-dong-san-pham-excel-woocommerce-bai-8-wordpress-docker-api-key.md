---
layout: post
title: "Tự động tạo và đăng sản phẩm từ Excel lên WordPress WooCommerce - Bài 8/11 - Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401"
seo_title: "WordPress WooCommerce trên Docker và lỗi 401 API"
description: "Dựng WordPress, WooCommerce bằng Docker, tạo API key, Application Password và xử lý lỗi 401 khi gọi WooCommerce REST API."
date: 2026-12-12
author: "Tam Nguyen"
reading_time: 10
topic: dx
thumb_label: "AUTOMATION"
image: /images/photo/63.jpg
tags:
  - WordPress
  - WooCommerce
  - Docker
  - REST API
card_tags:
  - n8n
  - WooCommerce
summary: "Key đúng mà vẫn 401? Nguyên nhân nằm trong mã nguồn WooCommerce."
redirect_from:
  - /posts/tu-dong-san-pham-excel-woocommerce-bai-8-wordpress-docker-api-key.html
---

Muốn thử tự động hóa với WooCommerce, điều đầu tiên mình làm **không phải** là kết nối thẳng vào website đang bán hàng. Một workflow chạy sai có thể tạo ra hàng chục sản phẩm rác hoặc ghi đè giá thật. Vì vậy mình dựng một bản WordPress + WooCommerce riêng trên Docker, gọi là **LAB**, để thoải mái thử, xóa và chạy lại.

Bài này cũng là bài mình mất nhiều thời gian nhất: tạo API key xong, Key và Secret đều đúng, nhưng mọi request vẫn trả về `401`. Mình sẽ kể nguyên nhân và cách xử lý gọn nhất mà mình tìm ra.

**Tóm tắt nhanh:** Dựng WordPress, MariaDB bằng Docker Compose, nối chung network với n8n, cài WooCommerce, tạo tài khoản `n8n-bot`, API key và Application Password. WooCommerce chỉ chấp nhận API key qua **HTTPS**, nên ta thêm Caddy với 4 dòng cấu hình để có HTTPS nội bộ. Phần phức tạp về chứng chỉ được xử lý ngay trong n8n flow ở Bài 9.

## Bước 1: Tìm Docker network của n8n

n8n cần gọi được WordPress bằng tên container, nên WordPress phải nằm cùng network với n8n. Mở PowerShell và chạy:

{% raw %}
```powershell
docker ps --format "table {{.Names}}\t{{.Status}}"
docker inspect infrastructure-n8n-1 --format '{{json .NetworkSettings.Networks}}'
```
{% endraw %}

Lệnh đầu cho biết tên container n8n (của mình là `infrastructure-n8n-1`). Lệnh thứ hai cho biết tên network, chính là các key đầu tiên trong kết quả, ví dụ `infrastructure_backend`. Nếu n8n có nhiều network, hãy chọn network nội bộ.

> **Lưu ý:** Trong PowerShell, luôn dùng **dấu nháy đơn** cho tham số `--format`. Nếu dùng nháy kép, bạn sẽ gặp lỗi `template parsing error`.

## Bước 2: Dựng WordPress, MariaDB và Caddy bằng Docker Compose

Tạo thư mục dự án, file `Caddyfile` và file `compose.yaml`. Nhớ sửa dòng `name: infrastructure_backend` nếu network của bạn khác, và đổi các mật khẩu mẫu.

```powershell
$root = "D:\GitHub\hoangphuc-wp-lab"
New-Item -ItemType Directory -Force "$root\data\images" | Out-Null
cd $root

@'
https://hpc-wp.local {
    tls internal
    reverse_proxy hpc-wp:80
}
'@ | Set-Content -Encoding ascii .\Caddyfile

@'
services:
  hpc-db:
    image: mariadb:11
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wp
      MARIADB_PASSWORD: doi_mat_khau_lab
      MARIADB_ROOT_PASSWORD: doi_mat_khau_root_lab
    volumes:
      - db_data:/var/lib/mysql

  hpc-wp:
    image: wordpress:latest
    restart: unless-stopped
    depends_on:
      - hpc-db
    ports:
      - "127.0.0.1:8088:80"
    environment:
      WORDPRESS_DB_HOST: hpc-db
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: doi_mat_khau_lab
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_CONFIG_EXTRA: |
        define('WP_ENVIRONMENT_TYPE', 'local');
        if (($$_SERVER['HTTP_X_FORWARDED_PROTO'] ?? '') === 'https') {
            $$_SERVER['HTTPS'] = 'on';
            $$_SERVER['HTTP_HOST'] = 'hpc-wp.local:8443';
        }
    volumes:
      - wp_data:/var/www/html
    networks:
      - default
      - n8n_net

  hpc-caddy:
    image: caddy:2
    restart: unless-stopped
    depends_on:
      - hpc-wp
    ports:
      - "127.0.0.1:8443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    networks:
      default:
      n8n_net:
        aliases:
          - hpc-wp.local

volumes:
  db_data:
  wp_data:
  caddy_data:

networks:
  n8n_net:
    external: true
    name: infrastructure_backend
'@ | Set-Content -Encoding utf8 .\compose.yaml

docker compose config --quiet
docker compose up -d
docker compose ps
```

Giải thích nhanh vài dòng quan trọng:

- `127.0.0.1:8088:80`: bạn quản trị WordPress qua `http://localhost:8088`, cổng chỉ mở trên máy của bạn.
- `WP_ENVIRONMENT_TYPE local`: cần thiết để WordPress cho phép tạo **Application Password** dùng cho upload ảnh.
- Đoạn `X_FORWARDED_PROTO`: Caddy nhận HTTPS rồi chuyển vào WordPress bằng HTTP. Đoạn này giúp WordPress hiểu request gốc là HTTPS.
- `$$` thay vì `$`: Docker Compose coi `$` là biến môi trường, viết `$$` để giữ nguyên ký tự `$` cho PHP.
- `aliases: hpc-wp.local`: n8n gọi `https://hpc-wp.local` qua Docker DNS, không cần sửa file hosts.
- `HTTP_HOST` và cổng `8443`: tránh việc WordPress tự chuyển hướng sai cổng khi đi qua Caddy. Đây là cấu hình mình đã chạy thực tế.

Ba container `hpc-db`, `hpc-wp`, `hpc-caddy` phải ở trạng thái **Up**.

## Bước 3: Cài WordPress và WooCommerce

Mở `http://localhost:8088`, chọn **Tiếng Việt**, đặt tên site, tạo tài khoản quản trị. Sau đó đăng nhập `http://localhost:8088/wp-admin` và làm lần lượt:

1. **Cài đặt → Đường dẫn tĩnh**, chọn **Tên bài viết**, nhấn **Lưu thay đổi**. Nếu bỏ qua bước này, REST API sẽ không hoạt động đúng.
2. **Plugin → Cài mới**, tìm `WooCommerce`, nhấn **Cài đặt** rồi **Kích hoạt**.
3. **WooCommerce → Cài đặt → Chung**: quốc gia Việt Nam, tiền tệ **Đồng Việt Nam (₫)**, số chữ số thập phân **0**.
4. **Sản phẩm → Danh mục**: tạo `Laptop` và vài thương hiệu như `ASUS`, `Lenovo`. Sau này workflow sẽ tự tạo danh mục còn thiếu.

## Bước 4: Tạo tài khoản n8n-bot và hai loại "chìa khóa"

Đừng dùng tài khoản quản trị để chạy workflow. Vào **Thành viên → Thêm mới**, tạo user `n8n-bot` với vai trò **Quản lý cửa hàng (Shop Manager)**.

Dự án cần hai loại thông tin xác thực khác nhau:

<table>
<tr><th>API</th><th>Dùng để</th><th>Xác thực bằng</th></tr>
<tr><td>/wp-json/wc/v3/products</td><td>Tạo, đọc sản phẩm và danh mục</td><td>WooCommerce Consumer Key + Secret</td></tr>
<tr><td>/wp-json/wp/v2/media</td><td>Upload ảnh sản phẩm</td><td>Application Password của n8n-bot</td></tr>
</table>

**Tạo WooCommerce API key:** vào **WooCommerce → Cài đặt → Nâng cao → REST API → Thêm mã**. Mô tả `HPC-n8n-LAB`, thành viên `n8n-bot`, quyền **Đọc/Viết**, nhấn **Tạo khóa API**. Lưu ngay `Consumer Key` (`ck_...`) và `Consumer Secret` (`cs_...`).

**Tạo Application Password:** mở cửa sổ ẩn danh, đăng nhập bằng `n8n-bot`, vào **Thành viên → Hồ sơ**, kéo xuống **Mật khẩu ứng dụng**, đặt tên `HPC-Media-LAB` và lưu mật khẩu vừa hiện ra.

> **Cảnh báo:** Cả Secret và Application Password **chỉ hiển thị một lần**. Nếu rời trang mà chưa lưu, bạn phải xóa và tạo lại. Tuyệt đối không dán chúng vào chat, ảnh chụp màn hình hay commit lên GitHub.

## Bước 5: Vì sao gọi qua HTTP luôn bị lỗi 401

Nếu thử gọi API qua `http://localhost:8088` hoặc `http://hpc-wp`, bạn sẽ nhận:

```json
{"code":"woocommerce_rest_cannot_view","data":{"status":401}}
```

Mình đã kiểm tra lần lượt: key có trong database, quyền `read_write`, user có quyền `manage_woocommerce`, Secret khớp, Apache nhận đủ header `Authorization`. Tất cả đều đúng. Bật tùy chọn gửi key qua query string cũng không được. Cuối cùng mình đọc mã nguồn WooCommerce:

```powershell
docker exec hoangphuc-wp-lab-hpc-wp-1 sed -n '233,250p' /var/www/html/wp-content/plugins/woocommerce/includes/class-wc-rest-authentication.php
```

Và thấy đoạn này:

```php
if ( is_ssl() ) {
    $user_id = $this->perform_basic_authentication();
}
```

Nghĩa là WooCommerce **chỉ chấp nhận Consumer Key/Secret khi request là HTTPS**. Trên HTTP, nó chuyển sang cơ chế OAuth 1.0a, phức tạp hơn nhiều. Vì vậy, sửa credential trong n8n bao nhiêu lần cũng không hết lỗi. Đó là lý do LAB cần Caddy.

> **Về cách làm đơn giản hơn:** Lần đầu, mình còn cài chứng chỉ của Caddy vào container n8n và restart n8n. Bước đó phức tạp và ảnh hưởng hệ thống đang chạy, nên mình đã bỏ. Thay vào đó, chỉ cần bật **Ignore SSL Issues** trong node HTTP Request của n8n flow (Bài 9). Caddy thì vẫn cần, vì WooCommerce đòi request phải là HTTPS, nhưng chỉ với 4 dòng `Caddyfile` như ở Bước 2.

## Bước 6: Kiểm tra API key qua HTTPS

Chạy đoạn sau ngay trong container n8n. Script hỏi Key và Secret rồi gửi qua HTTPS, không lưu vào lịch sử lệnh:

```powershell
$k = Read-Host "Consumer Key"
$s = Read-Host "Consumer Secret"
docker exec -e K=$k -e S=$s infrastructure-n8n-1 node -e "process.env.NODE_TLS_REJECT_UNAUTHORIZED='0';fetch('https://hpc-wp.local/wp-json/wc/v3/products?per_page=1',{headers:{Authorization:'Basic '+Buffer.from(process.env.K+':'+process.env.S).toString('base64')}}).then(r=>console.log('HTTP:',r.status)).catch(e=>console.log(e.cause?.code||e.message))"
Remove-Variable k, s
```

Thấy `HTTP: 200` là lỗi 401 đã được xử lý. Dòng `NODE_TLS_REJECT_UNAUTHORIZED='0'` chỉ dùng cho lần kiểm tra này trên LAB, vì Caddy dùng chứng chỉ nội bộ.

## Những lỗi mình đã gặp

- **`401 woocommerce_rest_cannot_view` dù Key đúng:** do gọi qua HTTP. Phải gọi `https://hpc-wp.local` qua Caddy.
- **`The "_SERVER" variable is not set`:** quên dùng `$$` trong `compose.yaml`.
- **`EAI_AGAIN` khi n8n gọi `hpc-wp.local`:** thiếu phần `aliases` của Caddy, hoặc Caddy không nằm cùng network với n8n.
- **`ERR_SSL_TLSV1_ALERT_INTERNAL_ERROR`:** gọi Caddy bằng tên container `hpc-caddy`, trong khi chứng chỉ cấp cho `hpc-wp.local`. Luôn gọi đúng tên miền.
- **Không thấy mục Mật khẩu ứng dụng:** thiếu dòng `WP_ENVIRONMENT_TYPE local`.

> **Mẹo:** Muốn làm lại từ đầu, chạy `docker compose down -v` trong thư mục LAB. Lệnh này **xóa toàn bộ dữ liệu WordPress LAB**, chỉ dùng khi bạn chắc chắn.

## Kết luận

Bạn đã có một website WooCommerce thử nghiệm, tách biệt khỏi website thật, cùng hai bộ thông tin xác thực đã kiểm tra trả về `200`. Phần khó nhất của dự án coi như đã qua. Bài tiếp theo sẽ đưa các key này vào n8n và chuẩn bị file Excel sản phẩm.

Bạn đã bao giờ gặp một lỗi mà mọi cấu hình đều "đúng" nhưng hệ thống vẫn từ chối chưa? Chia sẻ để mọi người cùng học nhé.

⬅️ Bài trước: [Bài 7/11 — Tổng quan dự án tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-7-tong-quan.html)  
➡️ Bài tiếp theo: [Bài 9/11 — Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-9-n8n-credential-excel.html)

### Toàn bộ series 11 bài

- [Bài 1/11 — Tổng quan kiến trúc hệ thống](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc/)
- [Bài 2/11 — Chuẩn bị máy Windows](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows/)
- [Bài 3/11 — Domain, GitHub Pages và Cloudflare](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare/)
- [Bài 4/11 — n8n bằng Docker và Cloudflare Tunnel](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel/)
- [Bài 5/11 — GitHub Copilot và n8n MCP](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp/)
- [Bài 6/11 — n8n và PostgreSQL](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql/)
- [Bài 7/11 — Tổng quan dự án tự động nhập sản phẩm từ Excel lên WooCommerce bằng n8n](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-7-tong-quan.html)
- **Bài 8/11 — Cài WordPress, WooCommerce trên Docker, lấy API key và xử lý lỗi 401** — đang đọc
- [Bài 9/11 — Thêm key vào n8n, chuẩn bị file Excel và ảnh sản phẩm](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-9-n8n-credential-excel.html)
- [Bài 10/11 — Bật n8n MCP trong VS Code và prompt GitHub Copilot tạo n8n flow](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-10-mcp-prompt-copilot.html)
- [Bài 11/11 — Chạy thử, vận hành hằng ngày và xử lý lỗi](https://congtamsoul.com/posts/tu-dong-san-pham-excel-woocommerce-bai-11-chay-thu-van-hanh.html)

### Bạn muốn triển khai cho cửa hàng hoặc doanh nghiệp của mình?

Mình là **Nguyễn Công Tâm**, làm System Administrator và đang xây dựng các hệ thống tự động hóa bằng n8n, Docker, PostgreSQL và GitHub Copilot. Toàn bộ series này là dự án thật mình đã làm, kể cả những lỗi mất cả buổi tối mới tìm ra.

Nếu bạn đang nhập sản phẩm thủ công, đăng bài lặp đi lặp lại, hoặc muốn kết nối Excel, website và hệ thống nội bộ với nhau, hãy để lại bình luận hoặc liên hệ qua [congtamsoul.com](https://congtamsoul.com/). Mình sẵn sàng trao đổi để cùng tìm phương án phù hợp, bắt đầu từ một bản thử nghiệm nhỏ.
