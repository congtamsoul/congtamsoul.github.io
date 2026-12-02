---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 8/10: Tự động đăng bài lên Facebook với n8n"
seo_title: "Tự động đăng Facebook Page bằng n8n"
description: "Tạo Meta app, lấy Page access token dài hạn an toàn và xây CTS-51 trong n8n để đăng bài Facebook Page có approval, dry run, chống trùng và retry có kiểm soát."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 10
topic: dx
thumb_label: "FACEBOOK + N8N"
image: /images/photo/54.jpg
tags:
  - Facebook Page
  - Meta Graph API
  - n8n
  - Access Token
  - Idempotency
card_tags:
  - Facebook
  - n8n
summary: "Xây publisher Facebook có reservation trước API call, lưu post ID/permalink và không bao giờ hard-code content ID hoặc token."
redirect_from:
  - /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html
---

Gửi một request là đủ để đăng post qua Facebook API, nhưng vận hành an toàn cần kiểm tra thêm nhiều thứ: đúng loại token, đúng quyền trên Page, approval còn hiệu lực, reservation chống đăng trùng và cách xử lý riêng cho lỗi tạm thời lẫn lỗi xác thực. Trong bài này, mình sẽ xây CTS-51 theo trình tự: reserve trước, publish rồi xác minh kết quả.

**Tóm tắt nhanh:** publisher này dùng **Facebook Page**, không đăng lên Profile cá nhân hay Group. Lưu Page access token **dài hạn** trong n8n credential; workflow JSON chỉ giữ tham chiếu credential. CTS-51 tự chọn generation đã duyệt, tạo publication reservation, hỗ trợ `DRY_RUN`, gọi `/{page-id}/feed`, lưu post ID rồi lấy `permalink_url` để kiểm tra.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. **[Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)** — đang đọc
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Chuẩn bị Meta app và Facebook Page

### Phân biệt Profile, Page và Group

- **Profile:** danh tính cá nhân; series không tự động đăng profile.
- **Page:** đối tượng dành cho thương hiệu/nội dung; Pages API hỗ trợ quản lý nội dung khi app và user có quyền phù hợp.
- **Group:** có API/quyền khác; không nằm trong CTS-51.

Tạo một **Page test** hoặc dùng Page chưa public cho lần thử đầu. Không test trực tiếp trên Page chính khi chưa chứng minh idempotency.

### Tạo app

Trong Meta for Developers:

1. Tạo app với use case phù hợp Pages API.
2. Ghi lại `App ID` trong password manager/project notes an toàn.
3. Không đưa `App Secret` vào Markdown, Git, n8n Config node hoặc ảnh chụp.
4. Thêm Facebook Login/Pages API theo wizard hiện hành.
5. Thêm account test/app role khi app còn Development mode.

Permission thường gặp khi quản lý/đăng Page gồm `pages_show_list`, `pages_read_engagement` và `pages_manage_posts`; một số luồng quản lý cần permission bổ sung. Tên permission, app review và task trên Page thay đổi theo Graph API version/use case. Chỉ xin quyền tối thiểu và đối chiếu Pages API docs.

## Lấy Page access token dài hạn

Trong quy trình này, bạn sẽ gặp ba loại Facebook token:

| Loại token | Thời hạn | Dùng để |
|---|---|---|
| User token ngắn hạn | Khoảng 1–2 giờ | Bước trung gian, lấy từ Graph API Explorer |
| User token dài hạn | Khoảng 60 ngày | Bước trung gian để lấy Page token |
| **Page token dài hạn** | Thường không hết hạn | **Token dùng trong n8n** |

Nếu lấy Page token trực tiếp từ user token ngắn hạn, Page token đó cũng có thể hết hạn sau vài giờ và workflow sẽ sớm gặp lỗi OAuth. Vì vậy, hãy đổi user token sang loại dài hạn **trước**, rồi mới dùng nó để lấy Page token.

Placeholder dùng trong tài liệu:

```text
<YOUR_META_APP_ID>
<YOUR_META_APP_SECRET>
<YOUR_PAGE_ID>
<YOUR_PAGE_ACCESS_TOKEN>
<GRAPH_API_VERSION>
```

### Bước 1: Lấy user token ngắn hạn

1. Mở **Graph API Explorer**, chọn đúng app.
2. Chọn **Get User Access Token**.
3. Tích các permission: `pages_show_list`, `pages_read_engagement`, `pages_manage_posts`.
4. Đăng nhập bằng account có quyền quản lý Page và chọn đúng Page khi Facebook hỏi.
5. Copy token vừa tạo. Đây là **user token ngắn hạn**, chỉ dùng ngay ở bước 2.

### Bước 2: Đổi sang user token dài hạn

Chạy trong PowerShell. Script hỏi App Secret và token bằng ô nhập ẩn, nên giá trị không nằm trong lệnh và không bị lưu vào shell history:

```powershell
$ver    = "<GRAPH_API_VERSION>"     # ví dụ: 21.0
$appId  = "<YOUR_META_APP_ID>"

$secret = [System.Net.NetworkCredential]::new("", (Read-Host "App Secret" -AsSecureString)).Password
$short  = [System.Net.NetworkCredential]::new("", (Read-Host "Short-lived user token" -AsSecureString)).Password

$resp = Invoke-RestMethod -Method Get -Uri "https://graph.facebook.com/v$ver/oauth/access_token" -Body @{
  grant_type        = "fb_exchange_token"
  client_id         = $appId
  client_secret     = $secret
  fb_exchange_token = $short
}

$longUser = $resp.access_token
"User token dài hạn hết hạn sau khoảng: {0} ngày" -f [math]::Round($resp.expires_in / 86400)

Remove-Variable secret, short
```

Kết quả mong đợi: số ngày khoảng **60**. Nếu không có `expires_in` hoặc báo lỗi, kiểm tra App ID, App Secret và token ngắn hạn còn hạn không.

### Bước 3: Lấy Page token từ user token dài hạn

```powershell
$pages = Invoke-RestMethod -Method Get -Uri "https://graph.facebook.com/v$ver/me/accounts" -Body @{
  fields       = "id,name,access_token,tasks"
  access_token = $longUser
}

$pages.data | Select-Object id, name, @{n="tasks";e={$_.tasks -join ","}} | Format-Table -AutoSize
```

Lệnh chỉ hiện `id`, `name`, `tasks`, không in token ra màn hình. Ghi lại **Page ID** đúng Page. Kiểm tra `tasks` có `CREATE_CONTENT` hoặc `MANAGE`.

Copy Page token vào clipboard để dán thẳng vào n8n credential:

```powershell
$pageId = "<YOUR_PAGE_ID>"
($pages.data | Where-Object id -eq $pageId).access_token | Set-Clipboard
Remove-Variable longUser, pages
```

Sau khi dán vào n8n, xóa clipboard:

```powershell
Set-Clipboard -Value " "
```

### Bước 4: Xác minh token bằng Access Token Debugger

Dán Page token vào **Access Token Debugger** và kiểm tra:

- **Type:** `Page`, không phải `User`;
- **Page ID:** đúng Page test/production;
- **Expires:** `Never`;
- **Scopes:** có các permission đã xin.

Nếu `Expires` vẫn hiện một mốc vài giờ, bạn đã lấy Page token từ user token ngắn hạn. Làm lại từ bước 2.

Page token hiển thị “không hết hạn” vẫn có thể bị vô hiệu nếu bạn đổi mật khẩu Facebook, mất quyền quản lý Page, gỡ app khỏi tài khoản hoặc Meta phát hiện hoạt động bất thường. Khi đó CTS-51 sẽ báo lỗi OAuth; bạn cần xử lý nguyên nhân rồi lấy token mới theo các bước trên.

Không paste token vào chat Copilot, không lưu token vào file `.ps1`, Markdown hoặc Git.

**Checkpoint 1:** Graph API Explorer (dùng Page token) đăng được một post lên Page test và trả về `id`. Sau đó xóa post test thủ công nếu cần. Đây là xác minh Meta setup, chưa phải xác minh CTS-51.

## Lưu token trong n8n credential

Trong n8n tạo credential dùng cho HTTP Request, ví dụ Header Auth:

- Name: `facebook-page-dev`;
- Header name: `Authorization`;
- Header value: `Bearer <YOUR_PAGE_ACCESS_TOKEN>`.

`<YOUR_PAGE_ID>` và `<GRAPH_API_VERSION>` có thể là environment/config value không nhạy cảm; token phải ở credential. Đừng lưu token trong Set/Code/Config node hoặc workflow static data.

Sau khi tạo credential:

- kiểm tra workflow export không chứa token;
- giới hạn user n8n có quyền dùng credential;
- ghi ngày tạo, app/Page, scope và lịch rotate trong password manager;
- không chụp ảnh màn hình phần value.

## Thiết kế CTS-51-Publish-Facebook

Workflow giữ inactive cho đến khi dry run và Page test hoàn tất.

### Input và guard query

Input: `trace_id` và có thể có `generation_id`. Nếu không truyền ID, workflow tự chọn ứng viên; không hard-code `CONTENT_ID`.

Query chọn candidate:

```sql
SELECT
  g.id AS generation_id,
  g.content_item_id,
  g.facebook_content,
  g.asset_hash,
  ci.canonical_url,
  ci.title,
  a.approved_at,
  a.expires_at
FROM content.generations g
JOIN content.content_items ci ON ci.id = g.content_item_id
JOIN content.approvals a ON a.generation_id = g.id
WHERE a.status = 'approved'
  AND a.expires_at > now()
  AND a.asset_hash = g.asset_hash
  AND g.is_valid = true
  AND ($1::uuid IS NULL OR g.id = $1::uuid)
  AND NOT EXISTS (
    SELECT 1 FROM content.publications p
    WHERE p.generation_id = g.id
      AND p.platform = 'facebook'
      AND p.status IN ('reserved','publishing','published','manual')
  )
ORDER BY a.approved_at ASC
LIMIT 1;
```

Trong n8n, truyền `NULL` nếu không chỉ định generation. Không nối ID trực tiếp vào SQL.

### Reserve trước khi gọi API

Tạo idempotency key từ generation/platform/revision:

```sql
INSERT INTO content.publications (
  generation_id, platform, revision, idempotency_key, status
)
VALUES (
  $1::uuid,
  'facebook',
  1,
  encode(digest(concat_ws('|', $1::text, 'facebook', '1'), 'sha256'), 'hex'),
  'reserved'
)
ON CONFLICT DO NOTHING
RETURNING id, idempotency_key;
```

Nếu không trả row, workflow kết thúc no-op. Không gọi API. Reservation giải quyết hai execution chạy gần nhau cùng chọn một generation.

Sau khi reserve, cập nhật trạng thái thành `publishing` rồi mới gọi Graph API. Nếu process dừng giữa chừng, reservation vẫn còn để bạn kiểm tra xem có cần verify hay retry. Đừng tự xóa dòng đó.

### Node flow đề xuất

1. **Execute Workflow Trigger** và **Manual Trigger**.
2. **Postgres — Select Candidate**.
3. **IF — Candidate Exists**; không có thì trả `NO_CANDIDATE`.
4. **Postgres — Reserve Facebook Publication**.
5. **IF — Reservation Created**; không có thì trả `ALREADY_RESERVED`.
6. **IF — DRY_RUN**.
7. **HTTP Request — Publish Page Post**.
8. **HTTP Request — Get Permalink**.
9. **Postgres — Mark Published**.
10. **Set — Safe Result**.
11. Error path: mark failed + gửi CTS-90.

### Dry run

Đặt `DRY_RUN=true` trong config/environment. Nhánh dry run không gọi Meta; nó chỉ trả payload đã redact:

```json
{
  "platform": "facebook",
  "generation_id": "<GENERATION_ID>",
  "page_id": "<YOUR_PAGE_ID>",
  "message_length": 1234,
  "link": "https://<YOUR_DOMAIN>/posts/example.html",
  "would_publish": true
}
```

Không trả token. Với dry run, bạn có thể giữ reservation trạng thái test riêng hoặc rollback transaction; đơn giản nhất là không insert vào bảng production khi `DRY_RUN=true`.

## Gọi Graph API và lưu kết quả

Trong HTTP Request node:

- Method: `POST`;
- URL: `https://graph.facebook.com/v<GRAPH_API_VERSION>/<YOUR_PAGE_ID>/feed`;
- Authentication: credential `facebook-page-dev`;
- Send Body: JSON;
- Body:

```json
{
  "message": "{{$json.facebook_content}}",
  "link": "{{$json.canonical_url}}",
  "published": true
}
```

Theo Pages API, `message` là nội dung post và `link` là URL bài muốn chia sẻ. Facebook tự tạo link preview khi metadata của trang hợp lệ; preview không phải lúc nào cũng có ảnh như mong muốn vì cache/Open Graph.

Thành công trả `id`. Sau đó gọi:

```text
GET https://graph.facebook.com/v<GRAPH_API_VERSION>/<POST_ID>?fields=permalink_url
```

Dùng cùng credential. Chỉ mark published khi có response publish thành công; `permalink_url` có thể lưu nếu endpoint trả về và đã xác minh.

Update database:

```sql
UPDATE content.publications
SET status = 'published',
    external_id = $2,
    external_url = NULLIF($3, ''),
    published_at = now(),
    updated_at = now(),
    last_error_code = NULL
WHERE id = $1::uuid
  AND status IN ('reserved','publishing')
RETURNING id, external_id, external_url;
```

Nếu request timeout sau khi Meta đã nhận nhưng trước khi n8n nhận được response, kết quả đang **chưa rõ**. Đừng gửi lại POST ngay. Trước tiên, tìm trong Page feed theo thời gian và nội dung, rồi kiểm tra external ID. Chỉ retry khi đã xác nhận bài chưa được đăng.

## Test có kiểm soát

Thứ tự bắt buộc:

1. `DRY_RUN=true`, dùng fixture synthetic.
2. Xác minh candidate/approval/reservation logic.
3. Page test, nội dung ghi rõ “bài kiểm tra”, một execution thủ công.
4. Kiểm tra post trên Page và `external_id` trong database.
5. Chạy lại cùng generation: phải no-op.
6. Mô phỏng token sai trên Page test: phải failed, không loop retry.
7. Chỉ sau đó mới đổi credential/Page production bằng thao tác thủ công.

Query kiểm tra:

```sql
SELECT generation_id, platform, status, external_id, external_url,
       retry_count, last_error_code, published_at
FROM content.publications
WHERE platform = 'facebook'
ORDER BY updated_at DESC
LIMIT 20;
```

## Lưu ý bảo mật

- Page access token và App Secret chỉ nằm trong Meta/n8n credential hoặc password manager.
- Xin permission tối thiểu, dùng Page test và revoke token/client cũ.
- Không log request header, không lưu token trong execution data hoặc workflow export.
- Khi nghi lộ token, rotate trước rồi mới xử lý ảnh chụp, log và Git history.

## Lỗi thường gặp, retry và rotate token

- **OAuth/invalid token:** không retry liên tục. Debug token, scope, expiry, app mode và Page task; rotate token rồi test GET read-only.
- **Token hết hạn sau vài giờ/vài ngày:** Page token được lấy từ user token ngắn hạn. Làm lại bước 2–4 ở mục lấy token dài hạn.
- **Permissions error:** account/app chưa có quyền hoặc app cần review. Không xin mọi scope để thử.
- **429/5xx:** retry có exponential backoff và giới hạn; tôn trọng retry header nếu có.
- **Post đăng thành công nhưng DB failed:** trạng thái ambiguous. Xác minh Page, sau đó cập nhật publication bằng external ID; không repost.
- **Link preview không có ảnh:** kiểm tra Open Graph metadata, HTTPS, robots và Sharing Debugger. Đây không nhất thiết là lỗi publish.
- **Approval hết hạn/hash lệch:** dừng trước API, tạo approval mới đúng generation.
- **Publisher chọn bài cũ:** tìm hard-coded ID, kiểm tra candidate order và `NOT EXISTS` publication.
- **Token xuất hiện trong log/workflow export:** revoke/rotate ngay, xóa khỏi credential/node, kiểm tra Git history và log retention.

Khi rotate:

1. Lấy Page token dài hạn mới theo bước 1–3.
2. Xác minh bằng Access Token Debugger: Type `Page`, Expires `Never`.
3. Test read-only trên Page test.
4. Update n8n credential value.
5. Chạy dry run và một test có kiểm soát.
6. Revoke token cũ.
7. Ghi ngày rotate và phạm vi.

## Đánh dấu bài đã đăng thủ công

Nếu bạn đã đăng một bài bằng tay, thêm publication marker để scheduler bỏ qua:

```sql
INSERT INTO content.publications (
  generation_id, platform, revision, idempotency_key,
  status, external_id, external_url, published_at
)
VALUES (
  $1::uuid,
  'facebook',
  1,
  encode(digest(concat_ws('|', $1::text, 'facebook', '1'), 'sha256'), 'hex'),
  'manual',
  NULLIF($2, ''),
  NULLIF($3, ''),
  now()
)
ON CONFLICT DO NOTHING;
```

Chỉ làm khi generation thực sự tương ứng nội dung đã đăng. Nếu không chắc, ghi chú operator thay vì đoán ID.

## Rollback và tiêu chí hoàn thành

Rollback workflow bằng JSON snapshot đã export trước khi sửa. Rollback một post thật không đồng nghĩa xóa row audit: nếu xóa post trên Facebook, cập nhật trạng thái/ghi chú theo runbook, giữ external ID và lịch sử.

Bài 8 hoàn thành khi:

- Page token dài hạn (Expires `Never`) nằm trong n8n credential, không trong JSON/Git;
- candidate được tự chọn, không hard-code;
- approval còn hiệu lực và hash khớp;
- reservation tạo trước API call;
- dry run không gọi Meta;
- Page test đăng thành công và lưu ID;
- chạy lại cùng generation không đăng trùng;
- auth error không retry vô hạn;
- ambiguous result được verify trước khi retry.

## Kết luận và bước tiếp theo

CTS-51 an toàn không chỉ vì request Graph API phức tạp, mà vì workflow biết khi nào **không được gửi** request. Approval guard, reservation và bước xác minh giúp bạn vận hành publisher và tra cứu lại nguyên nhân nếu có lỗi.

Ở Bài 9/10, chúng ta áp dụng cùng pattern cho LinkedIn Posts API, OAuth 2.0, `w_member_social`, version header và CTS-53.

**Tài liệu chính thức nên đối chiếu:** [Facebook Pages API getting started](https://developers.facebook.com/documentation/pages-api/getting-started/), [Pages API posts](https://developers.facebook.com/documentation/pages-api/posts/), [Access Tokens](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/), [Meta App Review](https://developers.facebook.com/docs/app-review/).
