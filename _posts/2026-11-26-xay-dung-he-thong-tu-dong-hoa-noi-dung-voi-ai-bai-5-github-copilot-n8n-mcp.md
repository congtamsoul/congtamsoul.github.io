---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 5/10: Vibe coding với GitHub Copilot và n8n MCP"
seo_title: "Vibe coding an toàn với Copilot và n8n MCP"
description: "Dùng GitHub Copilot Agent theo từng phase, kết nối n8n MCP từ VS Code mà không lưu token, review diff, export workflow và truy cập bằng Remote Tunnel."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 9
topic: dx
thumb_label: "COPILOT + MCP"
image: /images/photo/51.jpg
tags:
- GitHub Copilot
- n8n MCP
- VS Code
- Remote Tunnel
- Git
card_tags:
- Copilot
- MCP
summary: "Biến Copilot thành development agent có giới hạn: đọc trước, sửa đúng phạm vi, dùng n8n MCP và luôn có đường rollback."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html
---
“Vibe coding” cho phép bạn mô tả việc cần làm bằng ngôn ngữ tự nhiên thay vì tự viết mọi dòng code. Nhưng nếu Agent sửa quá nhiều file hoặc thay đổi workflow đang chạy, bạn có thể chưa kịp hiểu chuyện gì đã xảy ra. Với n8n MCP, thay đổi còn có thể nằm ngoài Git. Thay vì đưa một mega prompt, bài này hướng dẫn cách chia việc thành từng bước nhỏ, có checkpoint và có đường rollback.

**Tóm tắt nhanh:** mỗi phase có prompt, phạm vi file và checklist nghiệm thu riêng. n8n MCP chỉ kết nối với môi trường development; bạn nhập token qua secret input, giữ workflow mới ở trạng thái inactive và export về repository sau khi đã review.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. **[Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)** — đang đọc
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Hiểu đúng Copilot, MCP và ba lớp xác thực

- **GitHub Copilot Agent** đọc workspace, sửa file và đề xuất terminal command.
- **MCP (Model Context Protocol)** là chuẩn để Agent gọi tool của hệ thống khác.
- **Instance-level n8n MCP** cho phép client tìm, đọc, tạo hoặc sửa workflow tùy tool và quyền/version.
- **VS Code Remote Tunnel** cho phép bạn mở máy Windows ở nhà từ VS Code/vscode.dev mà không mở SSH port.

Ba phiên xác thực độc lập:

<table>
<tr><th>Lớp</th><th>Dùng để làm gì</th><th>Khi lỗi cần kiểm tra</th></tr>
<tr><td>Git/GitHub</td><td>clone, pull, push</td><td>Git credential và quyền repository</td></tr>
<tr><td>GitHub Copilot</td><td>Chat/Agent/model</td><td>tài khoản có Copilot plan và extension</td></tr>
<tr><td>n8n MCP</td><td>Agent gọi tool n8n</td><td>Server URL, OAuth/API key, workflow MCP access</td></tr>
<tr><td>Remote Tunnel</td><td>truy cập máy từ xa</td><td>cùng GitHub/Microsoft account ở hai đầu</td></tr>
</table>

Nếu chỉ MCP gặp lỗi, đừng logout khỏi mọi dịch vụ cùng lúc. Giữ nguyên các phiên còn hoạt động sẽ giúp bạn khoanh vùng nguyên nhân.

## Chuẩn hóa cách viết prompt cho Copilot

Một prompt dễ kiểm soát nên nêu rõ chín phần:

```text
ROLE: Bạn đang đóng vai gì?
GOAL: Kết quả duy nhất của phase là gì?
READ FIRST: Copilot phải đọc file nào trước?
CURRENT STATE: Điều gì đã có và điều gì chưa xác minh?
SCOPE: Chỉ được sửa file/workflow nào?
DO NOT: Không được đọc/chạy/thay đổi điều gì?
DELIVERABLES: Cần tạo output nào?
ACCEPTANCE CRITERIA: Command/checkpoint nào chứng minh xong?
PROCESS: inspect -> assumptions -> plan -> implement -> test -> diff -> report.
```

Prompt copy-ready dùng cho mọi phase:

```text
ROLE
You are the implementation agent for CongTamSoul Content Factory.

GOAL
Implement only <ONE_RESULT>.

READ FIRST
- .github/copilot-instructions.md
- docs/architecture.md
- <RELEVANT_FILES>

CURRENT STATE
Treat repository files as evidence. Treat runtime as unverified until an actual read-only check is performed.

SCOPE
You may edit only:
- <ALLOWED_PATH_1>
- <ALLOWED_PATH_2>

DO NOT
- Do not read or print .env or credentials.
- Do not activate, execute, publish or delete production workflows.
- Do not call Facebook or LinkedIn APIs.
- Do not commit or push.
- Do not run docker compose down -v, drop a database, or delete a volume.

DELIVERABLES
- <FILES_OR_WORKFLOW>
- tests/checkpoints
- rollback instructions

ACCEPTANCE CRITERIA
- Show exact commands and observed results.
- Separate evidence, assumptions and unverified items.
- List changed files/workflows and remaining risks.

PROCESS
Inspect first. Return a plan of at most 10 bullets. Stop if target environment or credential boundary is unclear.
```

Lưu mỗi prompt ở `docs/copilot-prompts/NN-ten-phase.md`. Mở **New Chat** cho phase mới để giảm context cũ. Trước khi cho phép terminal command, đọc command và hiểu tác động.

### Review diff và rollback file

```powershell
git status --short
git diff
git diff --staged
```

Rollback một file:

```powershell
git restore path\to\file
```

Rollback tất cả thay đổi chưa commit:

```powershell
git restore .
```

Lệnh cuối sẽ mất thay đổi chưa commit. Dùng `git stash push -u -m "checkpoint before copilot"` nếu muốn giữ một checkpoint tạm.

## Bật instance-level n8n MCP

### Kiểm tra version và tài liệu

```powershell
docker compose -f infrastructure/compose.yaml exec n8n n8n --version
```

Theo tài liệu n8n, tool build/edit workflow có từ n8n 2.13.0; giao diện connection theo từng client xuất hiện ở các version mới hơn. Không nâng version trực tiếp trên production. Backup database và export workflow trước, đọc release notes rồi nâng theo bài 10.

Trong n8n:

1. **Settings → Instance-level MCP**.
2. Chọn **Enable MCP access** bằng owner/admin.
3. Mở **Connect a client**.
4. OAuth là lựa chọn khuyến nghị khi client và callback hoạt động ổn định.
5. Với development cùng máy và Cloudflare Access đang chặn domain public, có thể dùng Server URL local kết thúc bằng `/mcp-server/http` và API key.
6. Chỉ enable MCP cho workflow/project development cần thiết.
7. Không bật auto-expose cho production.

MCP client có thể tìm thấy preview của những workflow mà user được phép xem. Để đọc đầy đủ, chạy hoặc sửa workflow, bạn cần bật MCP access theo chính sách của n8n. Các client dùng cùng user có thể thấy nhóm workflow đã được expose, vì vậy đừng mặc định rằng quyền MCP chỉ áp dụng cho một client duy nhất.

### Cấu hình VS Code không lưu token

Tạo `.vscode/mcp.json`:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "n8n-token",
      "description": "n8n MCP API key",
      "password": true
    }
  ],
  "servers": {
    "n8n-dev": {
      "type": "http",
      "url": "http://localhost:5678/mcp-server/http",
      "headers": {
        "Authorization": "Bearer ${input:n8n-token}"
      }
    }
  }
}
```

Trong VS Code, có thể dùng **MCP: Add Server** → HTTP → Workspace để tạo khung đúng với version VS Code hiện hành. File chỉ chứa biến input; token thật được hỏi khi start server.

Thêm rule Git để tránh file local có secret:

```gitignore
.vscode/*.local.json
```

### Xác minh read-only

Trong Copilot Chat Agent:

```text
Use the connected n8n-dev MCP server for READ-ONLY verification only.
1. Confirm the server is reachable.
2. Search for workflows whose names start with CTS-.
3. Return names, descriptions, active/published state and MCP visibility when available.
4. Do not read credentials or full execution payloads.
5. Do not create, edit, activate, execute, publish or delete anything.
6. State exactly which MCP tools were actually called.
An answer based only on repository files is not runtime verification.
```

**Checkpoint 1:** Agent phải thực sự gọi MCP tool và trả về workflow runtime. Nếu chỉ mô tả “có thể làm”, chưa đạt.

### Tạo/sửa workflow an toàn

Trước mỗi mutation:

1. Export workflow hiện tại về `workflows/development/`.
2. Commit snapshot.
3. Yêu cầu Agent chỉ sửa một workflow ID/tên cụ thể.
4. Workflow giữ inactive/unpublished.
5. Validate.
6. Read lại workflow sau update.
7. So sánh node/connections với plan.
8. Export lại và review JSON đã sanitize.

Prompt mẫu:

```text
Use n8n-dev MCP tools on development only.
Target workflow: <EXACT_WORKFLOW_NAME_OR_ID>.
Read it first and report current nodes/connections.
Apply only: <ONE_CHANGE>.
Keep it inactive and unpublished. Do not execute it.
Do not access credentials or production workflows.
Validate after update, then read it again and summarize the exact diff.
Stop if more than one workflow matches the target.
```

Checkpoint hoặc Undo trong VS Code chỉ khôi phục file trong workspace, **không đảo ngược thay đổi đã gửi tới n8n**. Muốn rollback workflow, bạn cần snapshot export.

## Làm việc từ xa bằng VS Code Remote Tunnel

Trên máy Windows host:

```powershell
code tunnel --help
code tunnel
```

Lần đầu, chấp nhận license và đăng nhập tài khoản. CLI in URL dạng:

```text
https://vscode.dev/tunnel/<TUNNEL_NAME>/
```

Mở URL ở thiết bị từ xa, đăng nhập cùng tài khoản, mở folder `D:\GitHub\congtamsoul-content-factory`.

Nếu muốn tunnel chạy khi VS Code đóng:

```powershell
code tunnel service install
code tunnel status
```

Tên command/options có thể thay đổi; `code tunnel --help` là nguồn trên máy đang chạy.

### Khi `tunnel=null` nhưng `service_installed=true`

Đừng cài service lặp lại. Làm theo thứ tự:

```powershell
code tunnel status
code tunnel --help
code tunnel service uninstall
code tunnel unregister
code tunnel
```

Sau khi tunnel chạy tương tác thành công và URL mở được, mới cài service lại:

```powershell
code tunnel service install
code tunnel status
```

Nếu không thấy tunnel ở máy client, kiểm tra:

- hai đầu đăng nhập cùng account;
- host không sleep;
- service/process còn chạy;
- outbound connection không bị firewall/proxy chặn;
- tunnel cũ đã unregister khi đổi account/name.

Tắt và gỡ:

```powershell
code tunnel service uninstall
code tunnel unregister
```

## Lỗi thường gặp, rollback và bảo mật

- **MCP Waiting for server:** test `http://localhost:5678/healthz`, kiểm tra Server URL và start server trong VS Code. Không thay token bằng cách commit thẳng vào JSON.
- **MCP báo OAuth nhưng bạn muốn API key:** xóa connection config cũ, chọn đúng tab API key trong n8n và restart MCP server. OAuth callback public có thể bị Cloudflare Access chặn.
- **Thấy workflow nhưng không thấy credential:** đây thường là ranh giới bảo mật đúng. MCP/workflow export chỉ giữ reference; credential được tạo thủ công trong n8n.
- **Agent tạo workflow trùng:** search exact tên trước; nếu có nhiều match, dừng và chọn ID thay vì tạo mới.
- **Workflow đã sửa nhưng repo chưa đổi:** n8n runtime và Git là hai nơi khác nhau. Export workflow sau khi chấp nhận.
- **Prompt chạy quá lâu:** stop Agent, kiểm tra thay đổi đã xảy ra ở file và n8n, rồi tiếp tục bằng prompt nhỏ hơn. Không giả định “stop” đã rollback MCP.
- **Copilot đọc `.env`:** thu hồi secret bị lộ, rotate token/password, xóa khỏi log/chat khi có thể và kiểm tra Git history. Chỉ nhắc Agent “quên” không đủ.
- **Tunnel dùng máy công cộng:** không lưu phiên đăng nhập, logout và revoke/unregister tunnel sau khi dùng.

## Tiêu chí hoàn thành

- Copilot đọc đúng repository instructions.
- Một prompt chỉ có một kết quả chính.
- `.vscode/mcp.json` không chứa token thật.
- Read-only MCP verification có tool call thực tế.
- Chỉ workflow DEV được expose.
- Có snapshot export trước mutation.
- Workflow mới/sửa giữ inactive cho đến review.
- Remote Tunnel truy cập được bằng cùng account và có cách unregister.
- Git working tree sạch sau commit được duyệt.

Commit file an toàn:

```powershell
git add .github/copilot-instructions.md docs/copilot-prompts .vscode/mcp.json .gitignore
git diff --cached
git commit -m "docs: add safe copilot and n8n mcp workflow"
```

## Kết luận và bước tiếp theo

Vibe coding an toàn không nằm ở việc viết prompt càng dài càng tốt. Hãy chia công việc nhỏ, yêu cầu Agent đọc trước khi sửa, đặt tiêu chí có thể kiểm tra và lưu snapshot trước khi thay đổi. n8n MCP không tự đồng bộ sang Git; sau khi chấp nhận thay đổi, bạn vẫn phải export workflow và xem lại.

Ở [Bài 6/10](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html), chúng ta dựng AI Gateway để n8n gọi Ollama qua một contract ổn định và nhận JSON tiếng Việt có schema.

**Tài liệu chính thức nên đối chiếu:** [n8n instance-level MCP](https://docs.n8n.io/connect/connect-to-n8n-mcp-server), [MCP tools reference](https://docs.n8n.io/connect/connect-to-n8n-mcp-server/mcp-server-tools-reference), [MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers), [VS Code Remote Tunnels](https://code.visualstudio.com/docs/remote/tunnels).
