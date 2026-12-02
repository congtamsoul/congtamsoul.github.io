---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 4/10: Cài n8n bằng Docker và public an toàn qua Cloudflare Tunnel"
seo_title: "Cài n8n Docker và Cloudflare Tunnel an toàn"
description: "Chạy n8n và PostgreSQL bằng Docker Compose trên Windows, giữ dữ liệu bằng volume, bind localhost và bảo vệ giao diện qua Cloudflare Tunnel, Access."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 9
topic: dx
thumb_label: "N8N SELF-HOSTED"
image: /images/photo/50.jpg
tags:
- n8n
- Docker Compose
- PostgreSQL
- Cloudflare Tunnel
- Cloudflare Access
card_tags:
- n8n
- Cloudflare
summary: "Dựng nền n8n self-hosted có PostgreSQL, healthcheck, volume, network tách biệt và đường truy cập Internet không mở port router."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html
---
Chạy `docker run n8n` có thể giúp bạn mở giao diện rất nhanh, nhưng chưa đủ để vận hành hệ thống đăng bài. Dữ liệu có thể mất nếu xóa container, PostgreSQL có thể bị mở ra mạng LAN, webhook có thể sinh sai URL và trang quản trị có thể thiếu lớp bảo vệ. Trong bài này, mình sẽ dựng Docker Compose có thể restart, kiểm tra và rollback an toàn.

**Tóm tắt nhanh:** PostgreSQL không publish port, còn n8n chỉ bind vào `127.0.0.1:5678`. Named volume giữ dữ liệu, healthcheck giúp kiểm tra service và Cloudflare Tunnel tạo kết nối outbound. Cloudflare Access sẽ xác thực người dùng trước khi họ tới trang đăng nhập n8n.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. **[Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)** — đang đọc
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Chuẩn bị và nguyên tắc triển khai

Trước tiên, hãy hoàn thành bài 2 và bài 3. Sau đó kiểm tra môi trường:

```powershell
Set-Location D:\GitHub\congtamsoul-content-factory
docker version
docker compose version
git status
```

Tạo branch riêng:

```powershell
git switch -c feat/docker-n8n
```

Giữ bốn nguyên tắc này trong suốt quá trình:

- pin version image, không dùng `latest` cho production;
- secret chỉ ở `.env` cục bộ hoặc secret store;
- không bind `5432`, `8080`, `11434` ra host;
- không chạy `docker compose down -v` vì `-v` xóa named volume.

Phiên bản n8n và cloudflared thay đổi nhanh. Giá trị n8n dưới đây là **ví dụ pin** từ thời điểm biên soạn, không phải cam kết tương thích với runtime của bạn. Thay `<PINNED_CLOUDFLARED_VERSION>` bằng tag cố định đang được Cloudflare công bố; trước khi chạy, xem release notes và official repositories. Không đổi sang `latest` chỉ để bỏ qua bước kiểm tra.

## Tạo `.env.example` và `.env`

Tạo `.env.example`:

```dotenv
# Image versions - review before production
N8N_VERSION=2.45.5
POSTGRES_VERSION=16-alpine
CLOUDFLARED_VERSION=<PINNED_CLOUDFLARED_VERSION>

# PostgreSQL
POSTGRES_DB=n8n
POSTGRES_USER=n8n
POSTGRES_PASSWORD=<YOUR_POSTGRES_PASSWORD>

# n8n
N8N_ENCRYPTION_KEY=<YOUR_32_BYTE_RANDOM_KEY>
N8N_HOST=n8n.<YOUR_DOMAIN>
N8N_PROTOCOL=https
N8N_EDITOR_BASE_URL=https://n8n.<YOUR_DOMAIN>
WEBHOOK_URL=https://hooks.<YOUR_DOMAIN>
GENERIC_TIMEZONE=Asia/Ho_Chi_Minh
TZ=Asia/Ho_Chi_Minh

# Cloudflare
CLOUDFLARE_TUNNEL_TOKEN=<YOUR_CLOUDFLARE_TUNNEL_TOKEN>

# Added in article 6
AI_GATEWAY_TOKEN=<YOUR_AI_GATEWAY_TOKEN>
OLLAMA_MODEL=qwen2.5:7b
```

Copy sang `.env`:

```powershell
Copy-Item .env.example .env
```

Sinh khóa ngẫu nhiên thay vì tự nghĩ password:

```powershell
[Convert]::ToBase64String((1..48 | ForEach-Object { Get-Random -Maximum 256 }))
```

Sinh riêng từng giá trị cho `POSTGRES_PASSWORD`, `N8N_ENCRYPTION_KEY` và `AI_GATEWAY_TOKEN`. Dán vào `.env` cục bộ. Lưu `N8N_ENCRYPTION_KEY` trong password manager; mất khóa này có thể khiến n8n không giải mã được credential đã lưu.

Kiểm tra Git không theo dõi `.env`:

```powershell
git check-ignore -v .env
git status --short
```

**Checkpoint 1:** command đầu phải chỉ ra rule `.gitignore`; `git status` không liệt kê `.env`.

## Viết Docker Compose

Tạo `infrastructure/compose.yaml`:

```yaml
name: congtamsoul-content-factory

services:
  postgres:
    image: postgres:${POSTGRES_VERSION}
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      TZ: ${TZ}
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./postgres/init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 10
    networks:
      - backend

  n8n:
    image: docker.n8n.io/n8nio/n8n:${N8N_VERSION}
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: postgres
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: ${POSTGRES_DB}
      DB_POSTGRESDB_USER: ${POSTGRES_USER}
      DB_POSTGRESDB_PASSWORD: ${POSTGRES_PASSWORD}
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}
      N8N_HOST: ${N8N_HOST}
      N8N_PROTOCOL: ${N8N_PROTOCOL}
      N8N_EDITOR_BASE_URL: ${N8N_EDITOR_BASE_URL}
      WEBHOOK_URL: ${WEBHOOK_URL}
      N8N_PROXY_HOPS: 1
      GENERIC_TIMEZONE: ${GENERIC_TIMEZONE}
      TZ: ${TZ}
      EXECUTIONS_DATA_PRUNE: "true"
      EXECUTIONS_DATA_MAX_AGE: 336
    ports:
      - "127.0.0.1:5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:5678/healthz >/dev/null 2>&1 || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 20
      start_period: 30s
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks:
      - backend
      - edge
      - egress

  cloudflared:
    image: cloudflare/cloudflared:${CLOUDFLARED_VERSION}
    profiles: ["edge"]
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN}
    depends_on:
      n8n:
        condition: service_healthy
    networks:
      - edge

volumes:
  pg_data:
  n8n_data:

networks:
  backend:
    internal: true
  edge:
  egress:
```

Network `backend` là internal nên n8n cần thêm `egress` để gọi website và API bên ngoài. PostgreSQL chỉ tham gia `backend`, còn `cloudflared` chỉ tham gia `edge` nên không thể truy cập PostgreSQL.

Validate trước khi chạy:

```powershell
docker compose -f infrastructure/compose.yaml --env-file .env config --quiet
```

Nếu command in toàn bộ cấu hình, đừng copy output ra nơi công cộng vì giá trị environment có thể đã được resolve.

Khởi động hai service đầu:

```powershell
docker compose -f infrastructure/compose.yaml --env-file .env up -d postgres n8n
docker compose -f infrastructure/compose.yaml ps
docker compose -f infrastructure/compose.yaml logs --tail 100 postgres n8n
```

Mở `http://localhost:5678` và tạo owner account. Dùng email cá nhân phù hợp; không dùng password mẫu trong bài.

### Kiểm tra port và persistence

```powershell
docker compose -f infrastructure/compose.yaml ps
docker compose -f infrastructure/compose.yaml port n8n 5678
docker compose -f infrastructure/compose.yaml port postgres 5432
curl.exe -I http://127.0.0.1:5678/healthz
```

Tên container thực tế có thể khác; lấy từ `docker compose ps` thay vì hard-code. PostgreSQL không được có host port.

Restart để kiểm tra dữ liệu:

```powershell
docker compose -f infrastructure/compose.yaml restart
docker compose -f infrastructure/compose.yaml ps
```

Đăng nhập lại n8n. Owner account và workflow thử phải còn. Restart không phải backup, nhưng chứng minh volume được mount đúng.

**Checkpoint 2:** PostgreSQL và n8n `healthy`, localhost truy cập được, port 5432 không được publish, dữ liệu tồn tại sau restart.

## Tạo Cloudflare Tunnel và Access

### Tạo tunnel

Trong Cloudflare Zero Trust:

1. **Networks → Tunnels → Create a tunnel**.
2. Chọn Cloudflared, đặt tên dễ nhận biết.
3. Copy token vào `.env`; không dán vào chat, issue hoặc screenshot.
4. Tạo public hostname `n8n.<YOUR_DOMAIN>` → service `http://n8n:5678`.
5. Nếu cần webhook public, ưu tiên hostname riêng `hooks.<YOUR_DOMAIN>` và chỉ route path webhook cần thiết.

Khởi động profile edge:

```powershell
docker compose -f infrastructure/compose.yaml --env-file .env --profile edge up -d cloudflared
docker compose -f infrastructure/compose.yaml --profile edge ps
docker compose -f infrastructure/compose.yaml logs --tail 100 cloudflared
```

Tunnel tạo kết nối đi ra từ máy của bạn nên không cần mở port hay cấu hình port-forward trên router.

### Bảo vệ giao diện bằng Cloudflare Access

Trong Cloudflare Zero Trust:

1. **Access → Applications → Add an application**.
2. Chọn **Self-hosted**.
3. Domain: `n8n.<YOUR_DOMAIN>`.
4. Tạo Allow policy chỉ cho `<YOUR_EMAIL>` hoặc identity group của bạn.
5. Bật MFA ở identity provider.
6. Đặt session duration phù hợp; không dùng Bypass cho toàn hostname UI.

Mở cửa sổ InPrivate và truy cập `https://n8n.<YOUR_DOMAIN>`. Bạn phải gặp Cloudflare Access trước trang n8n.

Webhook nhận sự kiện từ Meta hoặc LinkedIn không thể hoàn tất bước đăng nhập Access tương tác. Hãy dùng hostname hoặc path riêng, chỉ bypass Access **cho đúng path webhook đó**, rồi bảo vệ endpoint bằng secret header, one-time token, chữ ký và thời hạn hết hiệu lực. Đừng bypass Access cho toàn bộ `n8n.<YOUR_DOMAIN>`.

**Checkpoint 3:**

```powershell
curl.exe -I https://n8n.<YOUR_DOMAIN>
curl.exe -I http://127.0.0.1:5678/healthz
```

Public URL phải bị Access chặn/chuyển tới login khi chưa xác thực; local health vẫn trả thành công.

### Cấu hình đúng URL phía sau reverse proxy

Các biến quan trọng:

- `N8N_HOST=n8n.<YOUR_DOMAIN>`: hostname editor.
- `N8N_PROTOCOL=https`: URL public dùng HTTPS.
- `N8N_EDITOR_BASE_URL=https://n8n.<YOUR_DOMAIN>`: link editor/OAuth callback.
- `WEBHOOK_URL=https://hooks.<YOUR_DOMAIN>`: base URL webhook production nếu dùng hostname riêng.
- `N8N_PROXY_HOPS=1`: n8n tin một reverse proxy hop; phải điều chỉnh nếu kiến trúc thực tế khác.

Sau khi sửa `.env`, recreate **không xóa volume**:

```powershell
docker compose -f infrastructure/compose.yaml --env-file .env up -d --force-recreate n8n cloudflared
```

Không dùng `down -v`.

### Lưu ý bảo mật

- Chỉ public hostname n8n cần thiết; không tạo hostname cho PostgreSQL, Ollama hoặc AI Gateway.
- Bật MFA cho Cloudflare và n8n owner account; giới hạn Access policy theo đúng danh tính.
- Token tunnel và `N8N_ENCRYPTION_KEY` phải nằm ngoài Git, log và workflow JSON.
- Tách hostname/path webhook khỏi giao diện quản trị và xác thực từng webhook.

## Lỗi thường gặp và rollback

- **n8n unhealthy nhưng giao diện mở được:** healthcheck path/command có thể khác theo image. Test `curl` bên trong container, đối chiếu docs của version đã pin rồi sửa healthcheck; không đánh dấu healthy giả.
- **PostgreSQL authentication failed:** `.env` đổi password sau lần init không tự đổi password trong volume cũ. Dùng password ban đầu hoặc thực hiện quy trình đổi password trong database; không xóa volume để “sửa nhanh”.
- **502 Bad Gateway:** cloudflared không resolve `n8n`, không chung network `edge`, n8n chưa healthy hoặc service URL dùng `localhost` thay vì `n8n:5678`.
- **Redirect loop:** sai `N8N_PROTOCOL`, base URL hoặc SSL mode/rule Cloudflare.
- **Webhook sinh localhost:** `WEBHOOK_URL` chưa đúng hoặc container chưa recreate.
- **MCP OAuth bị đưa ra domain public:** bài 5 sẽ dùng URL local/API key cho development hoặc cấu hình callback đúng; không tắt Access toàn site.
- **Cloudflared token lộ:** rotate tunnel token trong Cloudflare, cập nhật `.env`, recreate cloudflared và kiểm tra audit log.
- **Mất `N8N_ENCRYPTION_KEY`:** restore khóa từ password manager/backup. Không tạo khóa mới trên database cũ rồi kỳ vọng credential giải mã được.

Rollback image:

1. Ghi lại version đang chạy: `docker compose ... images`.
2. Sửa `N8N_VERSION` về version trước.
3. Chạy `docker compose ... pull n8n` rồi `up -d n8n`.
4. Nếu database migration không backward-compatible, restore backup đã kiểm thử thay vì hạ version mù quáng.

Dừng tunnel mà không dừng n8n:

```powershell
docker compose -f infrastructure/compose.yaml --profile edge stop cloudflared
```

## Tiêu chí hoàn thành và lưu vào Git

Bài 4 hoàn thành khi:

- Compose config hợp lệ.
- n8n và PostgreSQL healthy.
- n8n chỉ bind `127.0.0.1:5678`.
- PostgreSQL không có host port.
- owner/workflow thử còn sau restart.
- public URL đi qua Cloudflare Access.
- `.env` không nằm trong Git.
- chưa có token thật trong workflow export.

Commit các file an toàn:

```powershell
git add .env.example infrastructure/compose.yaml
git diff --cached
git commit -m "feat: add n8n postgres and cloudflare compose"
git switch main
git merge --no-ff feat/docker-n8n
```

Không commit `.env`, backup database hoặc output `docker compose config` đã resolve secret.

## Kết luận và bước tiếp theo

Giờ bạn đã có nền n8n có thể khởi động lại và kiểm tra tình trạng. PostgreSQL giữ dữ liệu, healthcheck báo service còn hoạt động, còn các network Docker được tách theo vai trò. Cloudflare Tunnel cho phép truy cập từ xa mà không mở port router; Cloudflare Access kiểm tra người dùng trước khi họ vào n8n. PostgreSQL và Ollama vẫn ở trong mạng riêng.

Ở [Bài 5/10](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html), chúng ta dùng GitHub Copilot Agent theo từng phase, kết nối instance-level n8n MCP an toàn và làm việc từ xa qua VS Code Remote Tunnel.

**Tài liệu chính thức nên đối chiếu:** [n8n Docker + PostgreSQL](https://github.com/n8n-io/n8n-hosting/tree/main/docker-compose/withPostgres), [n8n reverse proxy](https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/), [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/), [Cloudflare Access self-hosted app](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/).
