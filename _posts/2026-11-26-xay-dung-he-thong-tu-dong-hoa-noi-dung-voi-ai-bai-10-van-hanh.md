---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 10/10: Chạy tự động hàng tuần và xử lý lỗi với n8n"
seo_title: "Vận hành n8n hàng tuần và xử lý lỗi pipeline"
description: "Ghép CTS-60 chạy hàng tuần, khóa execution trùng, healthcheck, dry run, backup/restore và runbook xử lý lỗi n8n, Ollama, PostgreSQL, API social."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 13
topic: dx
thumb_label: "N8N OPERATIONS"
image: /images/photo/56.jpg
tags:
- n8n
- Scheduler
- Troubleshooting
- Backup
- Production Operations
card_tags:
- n8n
- Operations
summary: "Đưa toàn pipeline vào production có kiểm soát: chạy tuần tự, không overlap, không đăng trùng, backup được và phục hồi sau reboot."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html
---
Workflow chạy thành công một lần chưa có nghĩa là đã sẵn sàng cho production. Windows có thể khởi động lại, Ollama lên chậm, token hết hạn, API trả 429 hoặc hai lịch chạy trùng nhau. Ở bài cuối, mình sẽ ghép CTS-60, ngăn các execution chồng lấn, chuẩn bị runbook backup/restore và lập checklist để bạn xác nhận hệ thống đã sẵn sàng.

**Tóm tắt nhanh:** CTS-60 chạy mỗi tuần một bài theo `Asia/Ho_Chi_Minh`, sau khi vượt qua manual dry run. Workflow lấy lock, kiểm tra health, ingest sitemap, chọn bài, tạo nội dung, chờ duyệt, gọi publisher LinkedIn và Facebook riêng, xác minh kết quả rồi nhả lock. Không tìm thấy bài phù hợp là kết quả bình thường, không phải lỗi.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. **[Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)** — đang đọc

## Chuẩn bị lớp vận hành trong PostgreSQL

Tạo migration `infrastructure/postgres/init/002-operations.sql`:

```sql
CREATE TABLE IF NOT EXISTS content.pipeline_locks (
  lock_name text PRIMARY KEY,
  owner_trace_id text NOT NULL,
  acquired_at timestamptz NOT NULL,
  expires_at timestamptz NOT NULL
);

CREATE TABLE IF NOT EXISTS content.pipeline_runs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  trace_id text NOT NULL UNIQUE,
  trigger_type text NOT NULL CHECK (trigger_type IN ('manual','schedule')),
  dry_run boolean NOT NULL,
  status text NOT NULL CHECK (status IN (
    'starting','running','waiting_approval','completed',
    'completed_no_candidate','partial','failed','blocked'
  )),
  content_item_id uuid REFERENCES content.content_items(id),
  generation_id uuid REFERENCES content.generations(id),
  started_at timestamptz NOT NULL DEFAULT now(),
  finished_at timestamptz,
  result_safe jsonb NOT NULL DEFAULT '{}'::jsonb
);

CREATE INDEX IF NOT EXISTS idx_pipeline_runs_started
  ON content.pipeline_runs(started_at DESC);
```

Apply có kiểm soát:

```powershell
Get-Content .\infrastructure\postgres\init\002-operations.sql -Raw | `
  docker compose -f infrastructure/compose.yaml exec -T postgres `
  psql -U n8n -d n8n -v ON_ERROR_STOP=1
```

### Acquire lock

CTS-60 tạo `trace_id`, rồi chạy:

```sql
INSERT INTO content.pipeline_locks (
  lock_name, owner_trace_id, acquired_at, expires_at
)
VALUES ('weekly-content-pipeline', $1, now(), now() + interval '2 hours')
ON CONFLICT (lock_name) DO UPDATE
SET owner_trace_id = EXCLUDED.owner_trace_id,
    acquired_at = EXCLUDED.acquired_at,
    expires_at = EXCLUDED.expires_at
WHERE content.pipeline_locks.expires_at < now()
RETURNING lock_name, owner_trace_id, expires_at;
```

Nếu câu lệnh không trả row, một execution khác đang giữ lock. Hãy ghi run ở trạng thái `blocked` rồi kết thúc execution hiện tại. TTL hai giờ chỉ là ví dụ; hãy đặt dài hơn thời gian chạy lâu nhất bạn đã đo, thay vì chọn theo ước lượng mong muốn.

Release chỉ khi đúng owner:

```sql
DELETE FROM content.pipeline_locks
WHERE lock_name = 'weekly-content-pipeline'
  AND owner_trace_id = $1;
```

CTS-90 cũng có thể release lock theo `trace_id` sau khi ghi lỗi. Không xóa lock của execution khác.

## Xây CTS-60-Full-Automation

### Trigger và timezone

Workflow có hai trigger:

- **Manual Trigger** cho test.
- **Schedule Trigger** một lần mỗi tuần, timezone `Asia/Ho_Chi_Minh`.

Ví dụ chọn tối thứ Năm khi bạn có thời gian theo dõi; đây là quyết định vận hành, không phải “giờ tốt nhất” chung cho mọi Page. Đảm bảo timezone ở workflow, `GENERIC_TIMEZONE` và container thống nhất.

Schedule giữ inactive cho đến khi hoàn tất toàn bộ acceptance checklist.

### Luồng node

```text
Manual/Schedule
  -> Build trace_id + run mode
  -> Insert pipeline_run(starting)
  -> Acquire lock
  -> Preflight health
  -> Execute CTS-11 Ingest Sitemap
  -> Select candidate
       -> none: completed_no_candidate -> release lock -> stop
  -> Execute CTS-20 Generate Content
  -> CTS-40 Approval
       -> manual: waiting_approval -> release lock -> stop
       -> approved: continue
  -> Execute CTS-53 Publish LinkedIn
  -> Execute CTS-51 Publish Facebook
  -> Verify publications
  -> Set content item published/partial
  -> Complete run
  -> Release lock
```

Khi cần **manual approval**, CTS-60 không nên giữ execution hoặc lock suốt 72 giờ. Hãy tạo approval, đặt trạng thái `waiting_approval`, nhả lock rồi kết thúc. Khi bạn duyệt, CTS-40 có thể gọi workflow `CTS-61-Resume-Approved` hoặc gọi hai publisher sau khi kiểm tra cùng các điều kiện. Nếu muốn giữ đúng 10 workflow chính, có thể đặt logic resume trong CTS-40; dù chọn cách nào, vẫn cần lấy lock ngắn trước khi publish.

Không bật auto approval ngay từ đầu. Chỉ cân nhắc khi prompt/output đã được quan sát đủ lâu, phạm vi nội dung thấp rủi ro và vẫn có kill switch. Auto approval không được bỏ asset hash/expiry.

### Preflight health

CTS-60 kiểm tra trước khi generate/publish:

1. PostgreSQL query `SELECT 1`.
2. `GET http://ai-gateway:8080/health`.
3. `GET http://ai-gateway:8080/readyz`.
4. `GET https://<YOUR_DOMAIN>/sitemap.xml` và xác minh HTTP 200/XML.
5. Kiểm tra credential reference tồn tại bằng cấu hình workflow; không in secret.
6. Với publisher, có thể dùng endpoint read-only phù hợp để xác minh auth nếu API/rate limit cho phép.

Nếu `/health` trả 200 nhưng `/readyz` trả 503, Gateway vẫn chạy nhưng Ollama chưa sẵn sàng. Hãy dừng trước bước gọi AI; không chuyển sang mock khi đang chạy production.

### Verify publication và tổng hợp trạng thái

```sql
SELECT platform, status, external_id, external_url
FROM content.publications
WHERE generation_id = $1::uuid
ORDER BY platform;
```

- Cả Facebook và LinkedIn `published/manual` → content item `published`.
- Một bên thành công, một bên failed/missing → `partial`.
- Cả hai failed → `failed` hoặc giữ approved để retry theo runbook.

Không cập nhật `published` chỉ vì workflow không throw error.

## Checkpoint: manual test, dry run và go-live

### Ma trận test bắt buộc

<table>
<tr><th>Test</th><th>Kết quả cần quan sát</th><th>Không được làm</th></tr>
<tr><td>Ingest cùng sitemap hai lần</td><td>Lần hai 0 bài mới</td><td>Tạo content item trùng</td></tr>
<tr><td>DRY_RUN toàn tuyến</td><td>Có payload dự kiến, không gọi social</td><td>Tạo post thật</td></tr>
<tr><td>Chưa approval</td><td>Publisher bị chặn</td><td>Bypass approval</td></tr>
<tr><td>Approval hết hạn/hash sai</td><td>Dừng trước API</td><td>Sửa hash bằng tay</td></tr>
<tr><td>Hai execution đồng thời</td><td>Một execution blocked</td><td>Cùng publish</td></tr>
<tr><td>Chạy lại generation đã đăng</td><td>No-op</td><td>Đăng trùng</td></tr>
<tr><td>LinkedIn thành công/Facebook lỗi</td><td>partial; chỉ retry Facebook</td><td>Repost LinkedIn</td></tr>
<tr><td>Ollama dừng</td><td>readyz 503; không generate</td><td>Fallback mock production</td></tr>
</table>

### Thứ tự go-live

1. Backup database, workflow và encryption key.
2. Validate compose, workflow và migration.
3. Chạy dry run synthetic.
4. Chạy một bài thật nhưng publish lên Page/profile test nếu có.
5. Kiểm tra external ID và URL thủ công.
6. Chạy lại cùng generation để chứng minh no duplicate.
7. Đổi sang credential production bằng tay.
8. Kích hoạt workflow con cần thiết.
9. Kích hoạt CTS-60 schedule cuối cùng.
10. Theo dõi ít nhất các lần chạy đầu; chưa bật auto approval.

Kill switch đơn giản nhất là deactivate CTS-60 và publisher. Không xóa workflow hoặc database khi incident.

## Backup, export và restore test

Tạo `scripts/backup.ps1`:

```powershell
$ErrorActionPreference = "Stop"
$ts = Get-Date -Format "yyyyMMdd-HHmmss"
$root = Join-Path $PSScriptRoot "..\backups\$ts"
New-Item -ItemType Directory -Force $root | Out-Null

# Database dump custom format. Tạo file trong container rồi copy ra host
# để tránh shell cũ làm hỏng binary stream khi dùng ký tự >.
$dump = Join-Path $root "n8n-content.dump"
docker compose -f infrastructure/compose.yaml exec -T postgres `
  sh -c "pg_dump -U n8n -d n8n -Fc -f /tmp/n8n-content.dump"
docker compose -f infrastructure/compose.yaml cp `
  postgres:/tmp/n8n-content.dump $dump
docker compose -f infrastructure/compose.yaml exec -T postgres `
  rm -f /tmp/n8n-content.dump

# Export workflow JSON; output path depends on n8n CLI/version.
docker compose -f infrastructure/compose.yaml exec -T n8n `
  n8n export:workflow --all --separate --output=/home/node/.n8n/export

docker compose -f infrastructure/compose.yaml cp `
  n8n:/home/node/.n8n/export (Join-Path $root "workflows")

Write-Host "Backup created: $root"
Write-Host "N8N_ENCRYPTION_KEY is NOT included. Verify it exists in your password manager."
```

Điều chỉnh user/database theo `.env`. Folder `backups/` phải nằm trong `.gitignore` và nên được copy sang storage mã hóa khác.

Backup chỉ có giá trị khi bạn đã thử khôi phục được. Hãy restore vào database hoặc container tạm, tuyệt đối không ghi đè database đang chạy. Tối thiểu, hãy kiểm tra:

- `pg_restore --list` đọc được dump;
- restore vào database tạm không lỗi;
- đếm bảng `content.*`;
- n8n encryption key vẫn được lưu riêng;
- workflow JSON parse được và không chứa secret.

Không commit dump hoặc encryption key.

### Phục hồi sau reboot Windows

Sau khi Windows khởi động lại, kiểm tra từng lớp từ hạ tầng lên:

```powershell
wsl --status
docker version
docker compose -f infrastructure/compose.yaml ps
ollama list
Invoke-RestMethod http://localhost:11434/api/tags
curl.exe -I http://127.0.0.1:5678/healthz
curl.exe -I https://n8n.<YOUR_DOMAIN>
```

- Docker Desktop: bật start at sign-in hoặc dùng cơ chế service phù hợp với policy máy.
- Container: `restart: unless-stopped` giúp khởi động lại sau engine restart.
- Ollama: xác minh process/API thực sự lên; không chỉ thấy shortcut startup.
- Cloudflared container: kiểm tra profile edge và logs.
- VS Code Remote Tunnel: `code tunnel status`; nếu dùng service, kiểm tra service.

Chỉ sau khi preflight pass mới chạy manual execution. Lịch chạy có thể trễ khi host offline. Đừng để hệ thống tự “catch up” bằng cách đăng dồn nhiều bài, trừ khi bạn đã chủ động chọn cách vận hành đó.

## Troubleshooting thực tế và lỗi thường gặp

<table>
<tr><th>Triệu chứng</th><th>Kiểm tra đầu tiên</th><th>Hướng xử lý an toàn</th></tr>
<tr><td>Container unhealthy</td><td>`docker compose ps` và `logs --tail 200`</td><td>Test health endpoint bên trong; không xóa volume</td></tr>
<tr><td>Ollama không chạy sau reboot</td><td>`/api/tags`, `ollama ps`</td><td>Mở/restart Ollama; xác minh firewall/bind</td></tr>
<tr><td>AI Gateway `/readyz` 503</td><td>Gateway log + Ollama từ container</td><td>Sửa reachability/model; không fallback mock production</td></tr>
<tr><td>n8n MCP Waiting for server</td><td>Local n8n health, Server URL, VS Code MCP status</td><td>Restart connection; nhập lại token qua secret input</td></tr>
<tr><td>MCP báo OAuth dù dùng token</td><td>Config/client cũ</td><td>Xóa connection cũ, chọn API key, rotate nếu cần</td></tr>
<tr><td>MCP thấy workflow, không thấy credential</td><td>Credential boundary</td><td>Tạo/gán credential thủ công trong n8n</td></tr>
<tr><td>Workflow có ở n8n, không có trong repo</td><td>Export status</td><td>Export sanitized JSON, review rồi commit</td></tr>
<tr><td>Sitemap còn `github.io`</td><td>`_config.yml`, deployed source</td><td>Sửa `url/baseurl`, rebuild, purge cache sau origin</td></tr>
<tr><td>Fetch bài trả 301</td><td>Location header</td><td>Follow redirect, lưu canonical final trong domain cho phép</td></tr>
<tr><td>Code node `URL is not defined`</td><td>Runtime sandbox/version</td><td>Dùng fallback normalization hoặc node khác; test fixture</td></tr>
<tr><td>Postgres node trả item rỗng</td><td>Always Output Data</td><td>Kiểm tra field `id`; item rỗng không phải insert thành công</td></tr>
<tr><td>Publisher chọn lại bài cũ</td><td>Hard-coded ID, candidate SQL</td><td>Bỏ ID tĩnh, thêm NOT EXISTS publication</td></tr>
<tr><td>Approval expired</td><td>`expires_at`</td><td>Tạo approval mới; không kéo dài ngầm</td></tr>
<tr><td>Asset hash/generation ID lệch</td><td>Join generation-approval</td><td>Dừng publish, tạo revision + approval đúng</td></tr>
<tr><td>LinkedIn đã đăng, Facebook chưa</td><td>Rows theo platform</td><td>Mark partial; retry Facebook only</td></tr>
<tr><td>Facebook/LinkedIn auth lỗi</td><td>Token scope/expiry/app mode</td><td>Pause publisher, rotate/reauthorize, test read-only</td></tr>
<tr><td>Scheduler chạy nhưng không có candidate</td><td>Candidate query/status</td><td>Nếu kho bài đã hết: completed_no_candidate, không coi lỗi</td></tr>
<tr><td>Copilot prompt quá lâu</td><td>File/runtime changes đã xảy ra</td><td>Stop, inspect diff/MCP, chia prompt nhỏ</td></tr>
<tr><td>Copilot sửa ngoài phạm vi</td><td>`git diff` và workflow snapshot</td><td>Restore file/import snapshot; thu hẹp scope</td></tr>
<tr><td>Secret bị dán/commit</td><td>Phạm vi nơi lộ</td><td>Revoke/rotate trước, rồi làm sạch history/log</td></tr>
</table>

### Command chẩn đoán không phá hủy

```powershell
docker compose -f infrastructure/compose.yaml ps
docker compose -f infrastructure/compose.yaml logs --tail 200 n8n postgres ai-gateway cloudflared
docker inspect <CONTAINER_NAME> --format '{{json .State.Health}}'
git status --short
git diff
git log --oneline -n 10
```

Prompt debug cho Copilot:

```text
Diagnose read-only first.
Expected: <EXPECTED>
Actual: <ACTUAL>
Last good stage: <STAGE>
trace_id: <TRACE_ID>
Workflow/service: <NAME>

Read relevant code, tests, sanitized logs and the n8n execution.
Do not read secrets, restart everything, delete data, activate workflows or re-publish.
Return evidence, root cause, alternatives, minimal fix, regression test and rollback.
Implement only after I review the diagnosis.
```

### Checklist vận hành hàng tuần và hàng tháng

### Hàng tuần

- Xem CTS-60 run gần nhất và trace ID.
- Xác minh publication trên cả hai nền tảng.
- Kiểm tra `partial`, `failed`, `reserved` quá lâu.
- Kiểm tra disk space, Docker health, Ollama ready.
- Review generation trước approval.
- Xác minh không có bài trùng.

Query:

```sql
SELECT trace_id, status, started_at, finished_at, result_safe
FROM content.pipeline_runs
ORDER BY started_at DESC LIMIT 10;

SELECT platform, status, count(*)
FROM content.publications
GROUP BY platform, status
ORDER BY platform, status;
```

### Hàng tháng

- Tạo backup và chạy restore test.
- Export workflow, diff với repository.
- Review image/API versions và release notes; không update tự động mù quáng.
- Rotate token theo expiry/policy.
- Review MCP connected clients và revoke client cũ.
- Review Cloudflare Access policy/audit.
- Kiểm tra Windows Update/reboot recovery.
- Kiểm tra secret scanner/Git history.
- Đo thời gian generate và điều chỉnh model/context nếu cần.

### Lưu ý bảo mật trong vận hành

- Review MCP connected clients, Cloudflare Access policy và quyền n8n theo định kỳ.
- Backup phải mã hóa và không chứa `.env`; encryption key được lưu riêng trong password manager.
- Notification chỉ gửi trace ID/mã lỗi, không gửi token, full payload hoặc credential metadata.
- Patch image có backup và restore test; không auto-update production mà thiếu rollback plan.

## Rollback và incident containment

Khi có post sai hoặc nghi lộ secret:

1. Deactivate CTS-60 và publisher.
2. Dừng cloudflared nếu cần cô lập UI public; local n8n vẫn còn.
3. Giữ database/log đã redact để điều tra.
4. Revoke/rotate token bị ảnh hưởng.
5. Xác định external ID của post sai; xử lý trên nền tảng theo quyền/chính sách.
6. Rollback workflow bằng export snapshot và code bằng Git.
7. Test fixture/dry run.
8. Chỉ re-enable từng workflow sau review.

Không chạy `docker compose down -v`, không drop database và không xóa audit rows trong lúc incident.

## Tiêu chí hoàn thành toàn series

Bạn đã hoàn thành project khi có bằng chứng cho tất cả điều kiện:

- custom domain, canonical, sitemap và feed nhất quán;
- Docker/WSL2/Ollama hoạt động sau restart;
- PostgreSQL/n8n có volume và backup restore test;
- n8n public qua Cloudflare Access, database/AI không public;
- Copilot/MCP chỉ làm development theo phạm vi;
- ingest chạy lại không trùng;
- AI output có schema, provider/model/hash;
- approval khóa đúng generation và còn hiệu lực;
- Facebook/LinkedIn reserve trước publish;
- external ID được lưu và verify;
- CTS-60 không overlap, không có candidate thì dừng an toàn;
- CTS-90 ghi lỗi với trace ID mà không lộ secret;
- dry run và test account hoàn tất trước production;
- có kill switch, rollback và checklist định kỳ.

## Kết luận

Một hệ thống hoàn chỉnh không cần gom mọi thứ vào một workflow khổng lồ. Mỗi thành phần có vai trò và contract riêng: website cung cấp nguồn canonical, PostgreSQL lưu state, n8n điều phối, AI Gateway quản lý model, approval khóa bản nội dung được duyệt, còn mỗi publisher theo dõi nền tảng của mình. Khi có lỗi, trace ID và trạng thái publication giúp bạn tiếp tục từ đúng chỗ thay vì chạy lại toàn bộ quy trình.

Sau bài này, đừng vội bật schedule. Hãy chạy lại **toàn bộ ma trận test**, lưu bằng chứng vào `docs/e2e-test-report.md`, tạo backup rồi thử restore. Chỉ kích hoạt CTS-60 khi bạn đã kiểm tra được tất cả điều kiện bắt buộc. Manual approval có thể tiếp tục là cách làm lâu dài; chỉ cân nhắc auto approval khi đã có đủ dữ liệu vận hành và vẫn giữ được cơ chế dừng.

**Tài liệu chính thức nên đối chiếu:** [n8n error handling](https://docs.n8n.io/flow-logic/error-handling/), [n8n execution data](https://docs.n8n.io/hosting/scaling/execution-data/), [PostgreSQL backup/restore](https://www.postgresql.org/docs/current/backup.html), [Docker restart policy](https://docs.docker.com/engine/containers/start-containers-automatically/), [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/).
