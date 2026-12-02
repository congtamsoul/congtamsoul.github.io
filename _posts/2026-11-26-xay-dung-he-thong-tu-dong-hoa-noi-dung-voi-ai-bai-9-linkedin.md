---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 9/10: Tự động đăng bài lên LinkedIn với n8n"
seo_title: "Tự động đăng LinkedIn bằng n8n và OAuth 2.0"
description: "Cấu hình LinkedIn Developer App, OAuth 2.0 và w_member_social, rồi xây CTS-53 đăng text/link post có approval, idempotency, lưu Post ID và retry an toàn."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 8
topic: dx
thumb_label: "LINKEDIN + N8N"
image: /images/photo/55.jpg
tags:
- LinkedIn API
- OAuth 2.0
- n8n
- w_member_social
- Idempotency
card_tags:
- LinkedIn
- n8n
summary: "Xây CTS-53 với LinkedIn Posts API: OAuth lưu trong credential, version header, reservation trước publish và verify Post ID."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html
---
LinkedIn yêu cầu OAuth 2.0, author URN và version header; thiếu một trong số đó là request có thể thất bại. Nhưng lỗi nghiệp vụ mới là điều cần phòng trước: chọn nhầm generation, đăng trùng sau timeout hoặc dùng approval đã cũ. CTS-53 áp dụng cách làm tương tự Facebook, đồng thời theo dõi trạng thái LinkedIn riêng.

**Tóm tắt nhanh:** tạo LinkedIn Developer App, cấu hình redirect URL của n8n, xin scope cần thiết rồi lưu Client ID và Secret trong OAuth2 credential. Workflow gọi `POST /rest/posts`, lấy Post ID từ response header và lưu publication riêng. Facebook đăng thành công không có nghĩa LinkedIn cũng đã đăng.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. **[Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)** — đang đọc
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Chuẩn bị LinkedIn Developer App

### Chọn nơi đăng

- **Profile cá nhân:** author dạng `urn:li:person:<ID>`; scope thường dùng cho member posting là `w_member_social`.
- **Organization Page:** author dạng `urn:li:organization:<ID>`; cần product/permission và role trên organization theo chính sách hiện hành.

Trong bài này, ta thực hành đăng lên profile cá nhân bằng `w_member_social`. Nếu muốn đăng lên organization, bạn không thể chỉ đổi URN; cần kiểm tra thêm permission, app review và vai trò của tài khoản trên organization.

### Tạo app và cấu hình OAuth

Trong LinkedIn Developers:

1. Tạo app.
2. Liên kết/xác minh LinkedIn Page nếu portal yêu cầu cho product bạn dùng.
3. Thêm product/API access cần thiết.
4. Ghi `Client ID`; lưu `Client Secret` trong password manager.
5. Thêm Authorized Redirect URL đúng với n8n OAuth2 credential.
6. Chọn scope tối thiểu, gồm `w_member_social` cho member post nếu app được cấp.

Redirect URL phải khớp chính xác, từ scheme đến hostname và path. Nếu n8n nằm sau Cloudflare Access, trình duyệt thực hiện OAuth callback cần đi qua phiên Access đã xác thực. Đừng bypass Access cho toàn bộ n8n chỉ để làm cho OAuth chạy được.

Placeholder:

```text
<YOUR_LINKEDIN_CLIENT_ID>
<YOUR_LINKEDIN_CLIENT_SECRET>
<YOUR_LINKEDIN_AUTHOR_URN>
<LINKEDIN_VERSION>
```

LinkedIn Posts API yêu cầu header `Linkedin-Version` theo định dạng `YYYYMM` cùng với `X-Restli-Protocol-Version: 2.0.0`. Hãy chọn version còn được hỗ trợ theo Microsoft Learn khi triển khai; đừng mặc định rằng version ghi trong bài này sẽ dùng được mãi.

### Tạo OAuth2 credential trong n8n

Trong n8n, tạo OAuth2 API credential dựa trên thông số từ LinkedIn developer portal/tài liệu hiện hành:

- Authorization URL và Access Token URL theo LinkedIn OAuth 2.0 docs;
- Client ID: nhập trong credential;
- Client Secret: nhập trong credential;
- Scope: `w_member_social` và scope danh tính thật sự cần;
- Redirect URL: copy từ n8n sang app, không tự gõ lại.

Đặt tên ví dụ `linkedin-member-dev`. Workflow export chỉ có credential reference.

Sau authorize:

- ghi lại account đã cấp quyền;
- kiểm tra scope được cấp thực tế, không chỉ scope đã yêu cầu;
- xác định author URN bằng endpoint/quy trình chính thức;
- không đoán Person ID từ URL profile hiển thị.

**Checkpoint 1:** credential kết nối thành công và một request read-only phù hợp xác minh đúng member/app. Nếu chưa xác định chắc author URN, dừng trước publish.

## Thiết kế CTS-53-Publish-LinkedIn

### Candidate query độc lập

```sql
SELECT
  g.id AS generation_id,
  g.content_item_id,
  g.linkedin_content,
  g.asset_hash,
  ci.canonical_url,
  ci.title,
  left(ci.source_text, 280) AS article_description,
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
      AND p.platform = 'linkedin'
      AND p.status IN ('reserved','publishing','published','manual')
  )
ORDER BY a.approved_at ASC
LIMIT 1;
```

LinkedIn query chỉ xét `platform='linkedin'`. Một generation đã đăng Facebook vẫn có thể là candidate LinkedIn.

### Reservation

```sql
INSERT INTO content.publications (
  generation_id, platform, revision, idempotency_key, status
)
VALUES (
  $1::uuid,
  'linkedin',
  1,
  encode(digest(concat_ws('|', $1::text, 'linkedin', '1'), 'sha256'), 'hex'),
  'reserved'
)
ON CONFLICT DO NOTHING
RETURNING id, idempotency_key;
```

Node flow:

1. Execute Workflow Trigger + Manual Trigger.
2. Select Candidate.
3. Candidate Exists?
4. Reserve LinkedIn Publication.
5. Reservation Created?
6. DRY_RUN?
7. HTTP Request — Create LinkedIn Post.
8. Capture HTTP status + response headers.
9. Update publication.
10. Verify/read post khi API/quyền cho phép.
11. Error path → failed + CTS-90.

## Gọi LinkedIn Posts API

HTTP Request node:

- Method: `POST`;
- URL: `https://api.linkedin.com/rest/posts`;
- Authentication: OAuth2 credential `linkedin-member-dev`;
- Response: bật tùy chọn trả full response/status/headers để đọc `x-restli-id`;
- Headers:

```text
X-Restli-Protocol-Version: 2.0.0
Linkedin-Version: <LINKEDIN_VERSION>
Content-Type: application/json
```

Payload link/article post:

```json
{
  "author": "<YOUR_LINKEDIN_AUTHOR_URN>",
  "commentary": "{{$json.linkedin_content}}",
  "visibility": "PUBLIC",
  "distribution": {
    "feedDistribution": "MAIN_FEED",
    "targetEntities": [],
    "thirdPartyDistributionChannels": []
  },
  "content": {
    "article": {
      "source": "{{$json.canonical_url}}",
      "title": "{{$json.title}}",
      "description": "{{$json.article_description}}"
    }
  },
  "lifecycleState": "PUBLISHED",
  "isReshareDisabledByAuthor": false
}
```

Với text-only post, bỏ `content.article` theo schema hiện hành. Không gửi field rỗng nếu API không chấp nhận.

Theo Posts API, tạo post thành công sẽ trả HTTP `201` và Post ID trong response header `x-restli-id`. Hãy cấu hình n8n lưu header này; response body rỗng không đồng nghĩa request bị lỗi.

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

Chỉ lưu `external_url` khi lấy được permalink đã xác minh. Không tự dựng URL từ URN nếu tài liệu/API không bảo đảm format.

### Dry run và kiểm thử từng nấc

Nhánh dry run trả:

```json
{
  "platform": "linkedin",
  "author_urn": "<REDACTED_AUTHOR_URN>",
  "generation_id": "<GENERATION_ID>",
  "commentary_length": 1500,
  "article_url": "https://<YOUR_DOMAIN>/posts/example.html",
  "would_publish": true
}
```

Không trả OAuth token, Client Secret hoặc full credential metadata.

Thứ tự test:

1. Fixture synthetic + `DRY_RUN=true`.
2. Candidate/approval/reservation query.
3. Request thật duy nhất với nội dung test có kiểm soát.
4. Xác minh post xuất hiện trên đúng profile.
5. Xác minh database có external ID.
6. Chạy lại generation: phải no-op.
7. Test token invalid/revoked: phải fail nhanh, không retry loop.
8. Test Facebook published/LinkedIn missing: CTS-53 vẫn chọn đúng candidate.

**Checkpoint 2:** một publication LinkedIn ở trạng thái `published`, một external ID thực tế và lần chạy lại không tạo post thứ hai.

## OAuth expiry, retry và tình huống ambiguous

Phân loại lỗi:

- **401/403 OAuth/scope:** không retry tự động nhiều lần. Reauthorize/rotate credential và kiểm tra permission.
- **400 validation:** payload, author URN hoặc version header sai; sửa cấu hình, không backoff.
- **429/5xx:** retry có giới hạn và backoff; đọc header hướng dẫn nếu có.
- **Network timeout sau POST:** có thể LinkedIn đã tạo post. Trước khi POST lại, kiểm tra response/execution, tìm post trên profile/API và external ID.

Token hết hạn là việc có thể xảy ra trong quá trình vận hành. Hãy chuẩn bị sẵn các bước xử lý:

1. cảnh báo auth error;
2. pause CTS-53 hoặc để scheduler skip publisher;
3. reauthorize n8n credential;
4. test read-only;
5. chạy dry run;
6. retry publication failed sau khi xác minh chưa có post;
7. ghi thời gian và người thực hiện.

Không gửi Client Secret qua Teams/email hoặc dán vào issue. Nếu secret lộ, rotate trong LinkedIn developer portal và update credential; xóa khỏi Git history/log theo quy trình incident.

### Lưu ý bảo mật

- Client Secret và OAuth token chỉ nằm trong LinkedIn/n8n credential hoặc password manager.
- Redirect URL phải dùng HTTPS public hợp lệ và không bypass Cloudflare Access cho toàn bộ n8n.
- Không log Authorization header; export workflow chỉ giữ credential reference.
- Khi account, scope hoặc secret thay đổi, revoke phiên cũ và kiểm tra audit/app access.

## Lỗi thường gặp và cách sửa

- **Redirect URI mismatch:** copy lại URL từ n8n credential và so từng ký tự với app.
- **Scope không có `w_member_social`:** product/app chưa được cấp hoặc authorize cũ chưa xin scope; kiểm tra access trong portal/tài liệu.
- **Author URN sai:** dừng publish, xác định lại qua API chính thức; không lấy số từ URL hiển thị.
- **Missing/unsupported `Linkedin-Version`:** chọn version `YYYYMM` còn hỗ trợ và đặt header đúng tên.
- **201 nhưng n8n không thấy ID:** bật full response và đọc header `x-restli-id`.
- **Article preview thiếu ảnh:** kiểm tra Open Graph metadata/canonical của bài 3; LinkedIn cache preview riêng.
- **Đăng dưới organization thất bại:** member scope không đủ; cần permission/role organization.
- **LinkedIn đã đăng, Facebook chưa:** không đổi content item thành “xong toàn bộ”. Để publications phản ánh từng nền tảng, bài 10 sẽ tổng hợp thành `partial`.
- **Hard-coded generation ID:** xóa khỏi Set node, dùng input optional + candidate query.

### Đánh dấu bài đăng thủ công và rollback

Nếu post đã được đăng bằng tay:

```sql
INSERT INTO content.publications (
  generation_id, platform, revision, idempotency_key,
  status, external_id, external_url, published_at
)
VALUES (
  $1::uuid,
  'linkedin',
  1,
  encode(digest(concat_ws('|', $1::text, 'linkedin', '1'), 'sha256'), 'hex'),
  'manual',
  NULLIF($2, ''),
  NULLIF($3, ''),
  now()
)
ON CONFLICT DO NOTHING;
```

Rollback workflow bằng snapshot export. Nếu xóa post trên LinkedIn, giữ publication audit và ghi trạng thái/ghi chú vận hành; không xóa bằng chứng để scheduler tưởng chưa từng đăng rồi repost.

## Tiêu chí hoàn thành

- OAuth secret nằm trong n8n credential.
- Redirect URL và scope được xác minh.
- Author URN đúng đối tượng.
- Header version/Rest.li có trong request.
- Approval/hash hợp lệ trước reservation.
- Reservation có unique idempotency key.
- HTTP 201 và `x-restli-id` được lưu.
- Chạy lại không đăng trùng.
- 401/403 không retry vô hạn.
- Facebook và LinkedIn có trạng thái độc lập.

## Kết luận và bước tiếp theo

CTS-53 dùng cùng cách làm với CTS-51: kiểm tra approval, tạo reservation rồi mới gọi API. LinkedIn có yêu cầu riêng về OAuth, author URN, version header và cách đọc response. Vì bảng `publications` tách theo nền tảng, lỗi ở một bên không khiến bạn đăng lại bài đã thành công ở bên kia.

Ở [Bài 10/10](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html), chúng ta ghép CTS-60 chạy hàng tuần, ngăn overlapping execution, thêm healthcheck, backup/restore và xử lý các lỗi thực tế của toàn pipeline.

**Tài liệu chính thức nên đối chiếu:** [LinkedIn Posts API](https://learn.microsoft.com/linkedin/marketing/community-management/shares/posts-api), [OAuth 2.0 authorization code flow](https://learn.microsoft.com/linkedin/shared/authentication/authorization-code-flow), [Share on LinkedIn](https://learn.microsoft.com/linkedin/consumer/integrations/self-serve/share-on-linkedin), [n8n OAuth2 credential](https://docs.n8n.io/integrations/builtin/credentials/oauth2/).
