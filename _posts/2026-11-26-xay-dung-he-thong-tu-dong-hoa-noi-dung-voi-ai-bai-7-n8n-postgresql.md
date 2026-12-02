---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 7/10: Lấy bài, tạo nội dung và duyệt bài với n8n và PostgreSQL"
seo_title: "n8n và PostgreSQL: ingest, generate, approval"
description: "Tạo data model PostgreSQL và workflow n8n CTS-11, CTS-20, CTS-40, CTS-90 để lấy bài, chống trùng, tạo nội dung AI, duyệt và ghi lỗi an toàn."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 11
topic: dx
thumb_label: "N8N WORKFLOWS"
image: /images/photo/53.jpg
tags:
- n8n
- PostgreSQL
- Workflow
- Idempotency
- Approval
card_tags:
- n8n
- PostgreSQL
summary: "Xây lõi dữ liệu và bốn workflow đầu: ingest sitemap, tạo nội dung, approval gắn với hash và error handler có trace ID."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html
---
Nếu n8n chỉ nối Sitemap → AI → Facebook, lần chạy kế tiếp sẽ không biết bài nào đã xử lý, nội dung nào được duyệt hay nền tảng nào đã đăng. Execution history hữu ích khi debug, nhưng không thay thế được nơi lưu trạng thái nghiệp vụ. Trong bài này, mình sẽ đưa state vào PostgreSQL rồi xây bốn workflow development dựa trên đó.

**Tóm tắt nhanh:** `content_items` lưu bài nguồn; `generations` lưu nội dung AI; `approvals` gắn quyết định duyệt với generation và hash cụ thể; `publications` theo dõi từng nền tảng; `workflow_errors` lưu lỗi đã loại bỏ thông tin nhạy cảm. CTS-11 ingest bài, CTS-20 tạo nội dung, CTS-40 xử lý duyệt và CTS-90 tiếp nhận lỗi.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. **[Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)** — đang đọc
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Thiết kế trạng thái và data model

Một bài đi qua các trạng thái:

```text
discovered -> drafting -> drafted -> pending_approval
             |             |             |
             v             v             v
           failed        failed     approved | rejected | expired
                                        |
                                        v
                         publishing -> published | partial | failed
```

Đừng gom mọi thứ vào một cột `done=true`: Facebook có thể đăng thành công trong khi LinkedIn thất bại. `content_items.status` thể hiện giai đoạn chung của bài; bảng `publications` mới cho biết kết quả riêng trên từng nền tảng.

Tạo `infrastructure/postgres/init/001-content-schema.sql`:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE SCHEMA IF NOT EXISTS content;

CREATE TABLE IF NOT EXISTS content.content_items (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  canonical_url text NOT NULL UNIQUE,
  canonical_url_hash text NOT NULL UNIQUE,
  source_content_hash text NOT NULL,
  title text NOT NULL,
  source_text text NOT NULL,
  published_at timestamptz,
  status text NOT NULL DEFAULT 'discovered'
    CHECK (status IN (
      'discovered','drafting','drafted','pending_approval',
      'approved','rejected','publishing','published','partial','failed'
    )),
  discovered_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS content.generations (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  content_item_id uuid NOT NULL REFERENCES content.content_items(id),
  provider text NOT NULL,
  model text NOT NULL,
  prompt_version text NOT NULL,
  facebook_content text NOT NULL,
  linkedin_content text NOT NULL,
  hashtags jsonb NOT NULL DEFAULT '[]'::jsonb,
  asset_hash text NOT NULL,
  is_valid boolean NOT NULL DEFAULT true,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (content_item_id, prompt_version, asset_hash)
);

CREATE TABLE IF NOT EXISTS content.approvals (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  generation_id uuid NOT NULL REFERENCES content.generations(id),
  asset_hash text NOT NULL,
  status text NOT NULL CHECK (status IN ('pending','approved','rejected','expired')),
  decision_token_hash text,
  approved_by text,
  approved_at timestamptz,
  expires_at timestamptz NOT NULL,
  comment text,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (generation_id)
);

CREATE TABLE IF NOT EXISTS content.publications (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  generation_id uuid NOT NULL REFERENCES content.generations(id),
  platform text NOT NULL CHECK (platform IN ('facebook','linkedin')),
  revision integer NOT NULL DEFAULT 1,
  idempotency_key text NOT NULL UNIQUE,
  status text NOT NULL CHECK (status IN ('reserved','publishing','published','failed','manual')),
  external_id text,
  external_url text,
  retry_count integer NOT NULL DEFAULT 0,
  last_error_code text,
  reserved_at timestamptz NOT NULL DEFAULT now(),
  published_at timestamptz,
  updated_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (generation_id, platform, revision)
);

CREATE TABLE IF NOT EXISTS content.workflow_errors (
  id bigserial PRIMARY KEY,
  trace_id text NOT NULL,
  workflow_name text NOT NULL,
  execution_id text,
  node_name text,
  error_code text,
  message_redacted text NOT NULL,
  retryable boolean NOT NULL DEFAULT false,
  context_safe jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_content_items_status
  ON content.content_items(status, discovered_at);
CREATE INDEX IF NOT EXISTS idx_publications_status
  ON content.publications(platform, status, updated_at);
CREATE INDEX IF NOT EXISTS idx_workflow_errors_trace
  ON content.workflow_errors(trace_id, created_at);
```

### Áp dụng migration an toàn

Các file trong `/docker-entrypoint-initdb.d` chỉ được chạy khi PostgreSQL khởi tạo volume lần đầu. Nếu database đã có sẵn, hãy áp dụng migration bằng lệnh có kiểm soát:

```powershell
Get-Content .\infrastructure\postgres\init\001-content-schema.sql -Raw | `
  docker compose -f infrastructure/compose.yaml exec -T postgres `
  psql -U n8n -d n8n -v ON_ERROR_STOP=1
```

Thay user/database nếu `.env` của bạn khác. Không in password.

Kiểm tra read-only:

```powershell
docker compose -f infrastructure/compose.yaml exec postgres `
  psql -U n8n -d n8n -c "\dt content.*"
```

**Checkpoint 1:** thấy đủ năm bảng. Không xóa volume để buộc init script chạy lại.

### Tạo PostgreSQL credential trong n8n

Trong n8n → **Credentials → PostgreSQL**:

- Host: `postgres`;
- Port: `5432`;
- Database/User/Password: lấy từ `.env`, nhập trực tiếp vào credential UI;
- SSL: theo network của bạn; Docker internal network thường không cần SSL, nhưng không dùng cấu hình này cho kết nối qua Internet.

Đặt tên ví dụ `postgres-content-dev`. Workflow chỉ lưu reference tới credential, không lưu password.

Test credential trong UI. Nếu lỗi `ECONNREFUSED`, dùng `postgres`, không dùng `localhost`: trong container n8n, `localhost` là chính container n8n.

## Xây CTS-11-Ingest-Sitemap

Tạo workflow development, giữ **inactive**. Node theo thứ tự:

1. **Manual Trigger** để test.
2. **Schedule Trigger** nhưng chưa activate; timezone `Asia/Ho_Chi_Minh`.
3. **HTTP Request — Get Sitemap**: `https://<YOUR_DOMAIN>/sitemap.xml`, timeout 30 giây, follow redirect.
4. **XML — Parse Sitemap**.
5. **Code — Extract Post URLs**: lấy `urlset.url[*].loc`, chỉ giữ path bắt đầu `/posts/`.
6. **Remove Duplicates** theo URL trong cùng execution.
7. **Loop Over Items** tuần tự để tránh tải website quá nhanh.
8. **HTTP Request — Fetch Article**, follow redirect, trả text.
9. **HTML Extract** lấy title, published date và vùng nội dung thực tế của theme.
10. **Code — Normalize**: bỏ fragment/query, ép HTTPS, map hostname cũ về `<YOUR_DOMAIN>`.
11. **Postgres — Upsert Content Item**.
12. **Set — Result**: trả `content_item_id`, `trace_id`, `is_new`.

Đây là ví dụ cho bước extract. Cấu trúc XML có thể khác giữa các sitemap, nên hãy xem dữ liệu đầu vào thực tế trước khi dùng:

```javascript
const root = $json.urlset?.url ?? [];
const rows = Array.isArray(root) ? root : [root];
return rows
  .map(x => ({ json: { loc: x.loc?.[0] ?? x.loc } }))
  .filter(x => typeof x.json.loc === 'string')
  .filter(x => {
    try {
      const p = new URL(x.json.loc);
      return p.pathname.startsWith('/posts/');
    } catch {
      return false;
    }
  });
```

Nếu Code node báo `URL is not defined`, không thêm package ngẫu nhiên. Dùng fallback đơn giản và để HTTP Request follow redirect:

```javascript
const raw = String($json.loc || '').trim();
if (!raw.startsWith('https://') && !raw.startsWith('http://')) return [];
const clean = raw.split('#')[0].split('?')[0]
  .replace('://<YOUR_GITHUB_USER>.github.io', '://<YOUR_DOMAIN>');
return clean.includes('/posts/') ? [{ json: { canonical_url: clean } }] : [];
```

SQL upsert nên tính hash trong PostgreSQL:

```sql
WITH normalized AS (
  SELECT
    $1::text AS canonical_url,
    encode(digest($1::text, 'sha256'), 'hex') AS canonical_url_hash,
    encode(digest($3::text, 'sha256'), 'hex') AS source_content_hash
), inserted AS (
  INSERT INTO content.content_items (
    canonical_url, canonical_url_hash, source_content_hash,
    title, source_text, published_at, status
  )
  SELECT
    n.canonical_url, n.canonical_url_hash, n.source_content_hash,
    $2::text, $3::text, NULLIF($4::text, '')::timestamptz, 'discovered'
  FROM normalized n
  ON CONFLICT (canonical_url) DO NOTHING
  RETURNING id
)
SELECT id, true AS is_new FROM inserted;
```

Dùng Query Parameters của Postgres node cho `$1..$4`; không nối string từ HTML vào SQL.

**Quan trọng:** nếu `ON CONFLICT DO NOTHING` không trả về row, đừng bật **Always Output Data** rồi nhầm item rỗng với bài mới. Thêm IF node để kiểm tra `id`. Hãy chạy cùng một sitemap hai lần; lần thứ hai phải tạo `0` item mới.

## Xây CTS-20-Generate-Content

Workflow này nhận `content_item_id` và `trace_id` từ Execute Workflow Trigger hoặc CTS-60.

Node:

1. Load candidate bằng Postgres và khóa logic status.
2. Update `status='drafting'` chỉ khi status hiện tại là `discovered` hoặc generation cũ không hợp lệ.
3. HTTP Request tới `http://ai-gateway:8080/v1/generate`, task `facebook_post`.
4. HTTP Request lần hai, task `linkedin_post`.
5. Validate các field bắt buộc và từ chối `provider=mock` nếu `DRY_RUN=false`.
6. Tính `asset_hash` trên provider/model/prompt version/nội dung hai nền tảng.
7. Insert `generations`.
8. Update item `drafted`, sau đó `pending_approval`.
9. Tạo approval pending với expiry.

Query chọn candidate, không hard-code ID:

```sql
SELECT id, canonical_url, title, source_text, source_content_hash
FROM content.content_items
WHERE status = 'discovered'
ORDER BY COALESCE(published_at, discovered_at) ASC
LIMIT 1;
```

Có thể chọn mới nhất bằng `DESC`, nhưng phải ghi rõ policy. Series dùng bài cũ trước để tái khai thác kho nội dung.

Tạo generation và hash:

```sql
INSERT INTO content.generations (
  content_item_id, provider, model, prompt_version,
  facebook_content, linkedin_content, hashtags, asset_hash
)
VALUES (
  $1::uuid, $2, $3, $4, $5, $6, $7::jsonb,
  encode(digest(concat_ws('|', $1::text, $2, $3, $4, $5, $6), 'sha256'), 'hex')
)
RETURNING id, asset_hash;
```

Retry HTTP chỉ cho timeout, 429 hoặc 5xx và giới hạn số lần. JSON/schema/401 là lỗi cấu hình hoặc dữ liệu; retry giống hệt nhiều lần không giúp.

## Xây CTS-40-Approval và CTS-90-Error-Handler

### CTS-40-Approval

Ở giai đoạn đầu, dùng n8n Form hoặc Webhook có one-time token. Workflow:

1. Nhận `generation_id`, decision và token.
2. Hash token và so với `decision_token_hash`.
3. Load generation + approval.
4. Từ chối nếu status không phải pending, đã hết hạn hoặc asset hash không khớp.
5. Ghi approved/rejected, người duyệt, thời gian và comment.
6. Nếu approved, update content item `approved`.
7. Trả thông báo không chứa nội dung/secret thừa.

Approval luôn gắn với `generation_id + asset_hash`. Nếu bạn sửa nội dung, hãy tạo generation hoặc revision mới rồi xin duyệt lại. Không chỉnh text sau khi duyệt rồi tiếp tục dùng approval cũ.

Query approve có điều kiện:

```sql
UPDATE content.approvals a
SET status = 'approved',
    approved_by = $2,
    approved_at = now(),
    comment = $3
FROM content.generations g
WHERE a.generation_id = $1::uuid
  AND g.id = a.generation_id
  AND a.status = 'pending'
  AND a.expires_at > now()
  AND a.asset_hash = g.asset_hash
RETURNING a.id, a.generation_id, a.asset_hash;
```

Nếu không có row, không được tiếp tục publisher.

### CTS-90-Error-Handler

Tạo Error Trigger workflow:

1. Error Trigger.
2. Set/Code tạo `trace_id`, workflow, execution ID, node, mã lỗi.
3. Redact pattern token/password khỏi message.
4. Phân loại retryable.
5. Insert `workflow_errors`.
6. Gửi notification tối thiểu nếu cần; không gửi payload đầy đủ.

Không ghi Authorization header, credential data, full HTML hoặc full prompt. `context_safe` chỉ nên có ID, trạng thái và mã lỗi.

### Prompt copy-ready để Copilot tạo workflow qua MCP

```text
Use n8n-dev MCP tools on development workflows only.
Read docs/workflow-contracts.md and infrastructure/postgres/init/001-content-schema.sql first.
Search exact names CTS-11-Ingest-Sitemap, CTS-20-Generate-Content,
CTS-40-Approval and CTS-90-Error-Handler before creating anything.

Create or update one workflow at a time. Keep every workflow inactive/unpublished.
Never access credentials, execute workflows, write production data, call social APIs,
or hard-code content IDs, tokens or domains.

For each workflow:
- include description, input/output contract and trace_id;
- use parameterized PostgreSQL queries;
- add bounded retry only for transient errors;
- route failures to CTS-90;
- validate the workflow;
- read it back and report nodes/connections;
- export a sanitized JSON snapshot to workflows/development.

Stop if runtime schema, target project or an existing duplicate is unclear.
```

Copilot không được tự chạy workflow. Bạn test thủ công bằng fixture synthetic sau khi review.

### Lưu ý bảo mật

- PostgreSQL không publish host port và credential chỉ được cấu hình trong n8n credential store.
- Mọi SQL nhận dữ liệu website phải dùng query parameters; không nối chuỗi HTML vào câu lệnh.
- Error payload phải redact Authorization header, token, password và dữ liệu nguồn không cần thiết.
- Workflow export phải được kiểm tra secret trước khi commit.

## Checkpoint, lỗi thường gặp và rollback

### Query read-only để kiểm tra

```sql
SELECT status, count(*) FROM content.content_items GROUP BY status ORDER BY status;
SELECT provider, model, count(*) FROM content.generations GROUP BY provider, model;
SELECT status, count(*) FROM content.approvals GROUP BY status;
SELECT platform, status, count(*) FROM content.publications GROUP BY platform, status;
SELECT trace_id, workflow_name, error_code, created_at
FROM content.workflow_errors
ORDER BY created_at DESC LIMIT 20;
```

### Lỗi thường gặp

- **Sitemap có homepage/topic/search:** chỉ giữ path `/posts/` và verify hostname.
- **301 khi fetch:** bật follow redirect, sau đó lưu URL cuối làm canonical nếu cùng domain cho phép.
- **HTML Extract rỗng:** selector không khớp theme. Lưu một fixture HTML đã sanitize và test selector.
- **Item rỗng vì Always Output Data:** kiểm tra `id`, không coi output node là insert thành công.
- **AI timeout:** giữ item ở trạng thái có thể retry, không tạo generation nửa vời.
- **Approval expired/hash mismatch:** tạo approval mới cho đúng generation; không update hash bằng tay.
- **Workflow runtime có nhưng repo không có:** export JSON sau khi accept.
- **Secret trong workflow JSON:** xóa credential field sai, rotate secret và kiểm tra Git history trước khi commit.

### Rollback

- Export workflow trước mỗi update.
- Nếu MCP sửa sai, import snapshot cũ thành workflow development mới, validate và chỉ thay thế sau review.
- Migration trong bài chủ yếu `CREATE IF NOT EXISTS`; nếu cần thay schema, viết migration mới có `up/down` rõ ràng. Không drop table đang có dữ liệu.
- Với record test, dùng ID của fixture và `BEGIN; ... ROLLBACK;` trước khi chạy `DELETE` thật.

## Tiêu chí hoàn thành

- Chạy sitemap hai lần không tạo content item trùng.
- Candidate được chọn bằng query, không hard-code `CONTENT_ID`.
- CTS-20 gọi AI Gateway, không gọi Ollama trực tiếp.
- Output AI có provider/model/prompt version/hash.
- Approval gắn generation + asset hash và có expiry.
- CTS-90 ghi trace ID nhưng không ghi secret.
- Tất cả workflow development inactive/unpublished.
- JSON snapshot đã export và review.
- Chưa gọi Facebook/LinkedIn.

## Kết luận và bước tiếp theo

Đến đây, hệ thống đã biết bài nào mới, generation nào hợp lệ, ai đã duyệt và lỗi phát sinh ở đâu. Trước khi sang phần đăng mạng xã hội, chạy ingest lần hai rồi xem có tạo thêm row không. Sau đó kiểm tra approval và asset hash có trỏ đúng generation hay không.

Ở [Bài 8/10](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html), chúng ta tạo Meta app, lưu Page token trong n8n credential và xây CTS-51 có publication reservation để tự động đăng Facebook mà không trùng.

**Tài liệu chính thức nên đối chiếu:** [n8n workflow error handling](https://docs.n8n.io/flow-logic/error-handling/), [n8n Postgres node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/), [PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html), [PostgreSQL pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html).
