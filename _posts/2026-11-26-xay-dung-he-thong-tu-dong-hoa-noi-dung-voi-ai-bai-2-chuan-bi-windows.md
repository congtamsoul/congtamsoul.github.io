---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 2/10: Chuẩn bị máy Windows với Docker, Git, VS Code và Ollama"
seo_title: "Chuẩn bị Windows cho n8n, Docker và Ollama"
description: "Hướng dẫn chuẩn bị Windows từ đầu: kiểm tra cấu hình, bật WSL2, cài Docker Desktop, Git, VS Code, GitHub Copilot và Ollama qwen2.5:7b, kèm checkpoint."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 9
topic: dx
thumb_label: "WINDOWS LAB"
image: /images/photo/48.jpg
tags:
- Windows
- WSL2
- Docker Desktop
- Git
- VS Code
- Ollama
card_tags:
- Windows
- Docker
summary: "Chuẩn bị một máy Windows sạch để chạy n8n, PostgreSQL và AI local, kèm checkpoint và rollback cho người mới."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html
---
Khi mới học automation, nhiều người cài từng công cụ theo một hướng dẫn khác nhau. Docker chạy bằng backend này, Git lưu project ở chỗ khác, còn Ollama mở được trên Windows nhưng container lại không gọi tới. Đến lúc ghép n8n, PostgreSQL và AI, rất khó biết nên bắt đầu tìm lỗi từ đâu. Bài này giúp bạn chuẩn bị Windows theo một cách thống nhất và kiểm tra từng phần trước khi viết workflow.

**Tóm tắt nhanh:** trước hết bật virtualization và WSL2, rồi cài Docker Desktop với WSL2 backend. Tiếp theo là Git, VS Code, Copilot và Ollama. Mỗi công cụ có một lệnh kiểm tra riêng; nếu checkpoint chưa đạt, hãy xử lý xong rồi mới sang bước kế tiếp.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. **[Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)** — đang đọc
3. [Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Bối cảnh và điều kiện chuẩn bị

Trước khi bắt đầu, hãy chuẩn bị:

- Windows 10/11 64-bit được cập nhật;
- tài khoản có quyền cài phần mềm;
- Internet ổn định;
- tối thiểu khoảng 30 GB trống cho image, volume và model;
- RAM 16 GB để học; 32 GB giúp chạy model 7B dễ chịu hơn;
- backup dữ liệu quan trọng và tạo Restore Point nếu máy đang dùng cho công việc.

Nhấn `Ctrl + Shift + Esc`, mở **Performance → CPU** rồi kiểm tra dòng `Virtualization: Enabled`. Nếu đang Disabled, hãy bật Intel VT-x/AMD-V trong UEFI/BIOS. Tên mục có thể khác tùy hãng máy; đừng thay đổi các thiết lập khác nếu bạn chưa rõ tác dụng.

Kiểm tra Windows và tài nguyên bằng PowerShell:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsArchitecture
Get-CimInstance Win32_ComputerSystem | Select-Object TotalPhysicalMemory
Get-PSDrive C | Select-Object Used, Free
systeminfo | Select-String "Hyper-V Requirements"
```

Số RAM hiển thị theo byte. Có thể đổi sang GB:

```powershell
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
```

**Checkpoint 1:** hệ điều hành 64-bit, virtualization bật, ổ hệ thống còn đủ chỗ. Nếu máy chỉ có 8 GB RAM, vẫn có thể học Docker/n8n nhưng nên dùng model nhỏ hơn thay vì cố chạy `qwen2.5:7b`.

## Cài WSL2 và Docker Desktop

### Bật WSL2

Mở PowerShell **Run as administrator**:

```powershell
wsl --install
```

Khởi động lại máy khi được yêu cầu. Sau đó:

```powershell
wsl --status
wsl --version
wsl --list --verbose
```

Nếu chưa có distribution, cài Ubuntu:

```powershell
wsl --list --online
wsl --install -d Ubuntu
```

Mở Ubuntu lần đầu và tạo username/password riêng cho Linux. Password này không cần giống password Windows.

Đặt WSL2 làm mặc định:

```powershell
wsl --set-default-version 2
```

### Cài Docker Desktop

Tải từ [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/). Khi cài, chọn backend WSL2 nếu wizard hiển thị tùy chọn. Mở Docker Desktop → **Settings → General** và bật dùng WSL2-based engine. Có thể bật **Start Docker Desktop when you sign in** nếu máy này dành cho automation.

Kiểm tra:

```powershell
docker version
docker compose version
docker run --rm hello-world
```

`docker version` phải có cả **Client** và **Server**. `hello-world` phải kết thúc bình thường. Nếu chỉ có Client, Docker Desktop chưa chạy hoặc engine chưa sẵn sàng.

Xem Docker đang dùng WSL2:

```powershell
docker info | Select-String "Operating System|Kernel Version|OSType"
wsl --list --verbose
```

**Checkpoint 2:** `docker run --rm hello-world` thành công. Đây là checkpoint quan trọng hơn việc giao diện Docker Desktop báo màu xanh.

## Cài Git, VS Code và GitHub Copilot

### Git for Windows

Tải Git từ [git-scm.com](https://git-scm.com/download/win). Với người mới, giữ hầu hết giá trị mặc định. Chọn VS Code làm editor nếu installer hỏi.

```powershell
git --version
git config --global user.name "<YOUR_NAME>"
git config --global user.email "<YOUR_EMAIL>"
git config --global init.defaultBranch main
```

Nếu repository đã tạo ở bài 1:

```powershell
Set-Location D:\GitHub\congtamsoul-content-factory
git status
git log --oneline -n 5
```

Bạn sẽ gặp ba kiểu đăng nhập khác nhau:

- Git/GitHub dùng để clone, pull, push repository.
- GitHub Copilot dùng tài khoản có quyền sử dụng Copilot.
- VS Code Remote Tunnel dùng tài khoản xác thực tunnel.

Ba tài khoản có thể trùng, nhưng ba phiên xác thực không phải một. Khi lỗi, xác định đúng lớp trước khi logout tất cả.

### VS Code và extension

Cài [Visual Studio Code](https://code.visualstudio.com/). Trong Extensions, cài:

- GitHub Copilot;
- GitHub Copilot Chat;
- Docker;
- Remote Development hoặc Remote - Tunnels;
- PostgreSQL client chỉ khi cần đọc dữ liệu; không lưu password trong workspace.

Kiểm tra CLI:

```powershell
code --version
code --list-extensions | Select-String "copilot|docker|remote"
```

Mở đúng workspace:

```powershell
Set-Location D:\GitHub\congtamsoul-content-factory
code .
```

Trong VS Code, mở Chat và hỏi read-only:

```text
Read .github/copilot-instructions.md and summarize the project boundaries.
Do not edit files, run commands, read .env, create workflows, commit or push.
Separate evidence from assumptions.
```

Nếu Copilot chưa thấy file, kiểm tra bạn có mở **folder repository** thay vì mở riêng một file.

### GitHub Copilot CLI là tùy chọn

Tên package và tham số CLI có thể thay đổi theo thời gian. Chỉ cài Copilot CLI nếu tài liệu GitHub hiện hành yêu cầu, rồi xem các tùy chọn đang có bằng:

```powershell
copilot --help
```

Series này không phụ thuộc Copilot CLI; VS Code Agent là đủ.

## Cài và kiểm tra Ollama

Tải Ollama cho Windows từ [ollama.com](https://ollama.com/download/windows). Sau khi cài:

```powershell
ollama --version
ollama list
```

Tải model đã chọn cho project:

```powershell
ollama pull qwen2.5:7b
ollama list
```

Tên tag có thể thay đổi theo registry. Nếu lệnh báo không tìm thấy model, kiểm tra thư viện model chính thức và chọn tag đang tồn tại; không tự đoán.

Chạy thử:

```powershell
ollama run qwen2.5:7b "Trả lời đúng một câu tiếng Việt: hệ thống đã nhận được prompt."
```

Trong cửa sổ khác:

```powershell
ollama ps
```

Gọi API local:

```powershell
$body = @{
  model = "qwen2.5:7b"
  stream = $false
  messages = @(
    @{ role = "user"; content = "Trả về JSON có khóa status với giá trị ok" }
  )
  format = "json"
} | ConvertTo-Json -Depth 6

Invoke-RestMethod -Method Post `
  -Uri http://localhost:11434/api/chat `
  -ContentType "application/json" `
  -Body $body
```

Phần trả lời của model nằm trong `message.content`. Hãy thử parse nội dung đó thành JSON; HTTP 200 một mình chưa đủ để xác nhận kết quả đúng.

```powershell
$response = Invoke-RestMethod -Method Post -Uri http://localhost:11434/api/chat -ContentType "application/json" -Body $body
$response.message.content | ConvertFrom-Json
```

**Checkpoint 3:** `ollama list` có model, prompt trả lời được và API local phản hồi. Đây chưa phải bằng chứng container gọi được Ollama.

### Kiểm tra từ container

```powershell
docker run --rm curlimages/curl:8.12.1 `
  -s http://host.docker.internal:11434/api/tags
```

Nếu có JSON danh sách model, đường đi Docker → Windows host đã hoạt động.

Nếu lệnh trên Windows chạy được nhưng lệnh trong container thì không, Ollama có thể chỉ đang lắng nghe trên loopback. Bạn có thể đặt biến ở phạm vi user, sau đó **thoát hẳn Ollama** từ system tray rồi mở lại:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0:11434", "User")
```

Kiểm tra lại command từ container. Khi bind `0.0.0.0`, tạo Windows Firewall rule chỉ cho profile/private network cần thiết; **block port 11434 trên Public profile**. Không port-forward router và không tạo Cloudflare hostname cho Ollama.

Rollback biến:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_HOST", $null, "User")
```

Quit và mở lại Ollama.

### Tạo script preflight

Tạo `scripts/preflight.ps1`:

```powershell
$ErrorActionPreference = "Continue"
$checks = @(
  @{ Name = "WSL"; Command = { wsl --status } },
  @{ Name = "Docker"; Command = { docker version } },
  @{ Name = "Compose"; Command = { docker compose version } },
  @{ Name = "Git"; Command = { git --version } },
  @{ Name = "VS Code"; Command = { code --version } },
  @{ Name = "Ollama"; Command = { ollama --version } },
  @{ Name = "Ollama API"; Command = { Invoke-RestMethod http://localhost:11434/api/tags } }
)

$failed = 0
foreach ($check in $checks) {
  Write-Host "`n=== $($check.Name) ===" -ForegroundColor Cyan
  try {
    & $check.Command
    if ($LASTEXITCODE -and $LASTEXITCODE -ne 0) { throw "Exit code $LASTEXITCODE" }
    Write-Host "PASS" -ForegroundColor Green
  } catch {
    $failed++
    Write-Host "FAIL: $($_.Exception.Message)" -ForegroundColor Red
  }
}

if ($failed -gt 0) { exit 1 }
exit 0
```

Chạy:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\preflight.ps1
```

Script in output môi trường cục bộ; hãy xem lại trước khi chia sẻ log. Không thêm command đọc `.env`.

Commit:

```powershell
git add scripts/preflight.ps1
git commit -m "chore: add Windows preflight checks"
```

## Lỗi thường gặp và rollback

- **`wsl` không được nhận diện:** Windows chưa cập nhật hoặc feature chưa bật. Chạy Windows Update, sau đó thử lại với quyền Administrator.
- **Docker báo WSL kernel cũ:** chạy `wsl --update`, restart WSL bằng `wsl --shutdown`, rồi mở Docker Desktop.
- **`docker version` thiếu Server:** đợi engine khởi động; kiểm tra Docker Desktop logs trước khi reinstall.
- **Ổ C tăng nhanh:** image, volume và model chiếm dung lượng. Kiểm tra `docker system df` và `ollama list`. Không chạy lệnh prune/xóa volume khi chưa biết dữ liệu nào sẽ mất.
- **Ollama không chạy sau reboot:** mở Ollama và kiểm tra `Invoke-RestMethod http://localhost:11434/api/tags`. Chưa bật schedule n8n cho đến khi xác minh startup.
- **Model quá chậm hoặc hết RAM:** dừng model bằng `ollama stop qwen2.5:7b`, chọn model nhỏ hơn và giảm context. Không kết luận GPU đang được dùng chỉ vì model trả lời nhanh; xem `ollama ps` và công cụ giám sát phần cứng.
- **Copilot sửa nhầm file:** xem Source Control, chọn file và Discard Changes hoặc dùng `git restore <FILE>`.

Để gỡ Docker Desktop hoặc WSL distribution, đọc kỹ màn hình cảnh báo. Unregister distribution hoặc xóa Docker data có thể xóa container/volume; không dùng làm bước sửa lỗi đầu tiên.

## Bảo mật và tiêu chí hoàn thành

- Không dán password, token hoặc output chứa thông tin nhạy cảm vào chat.
- Không dùng chung Windows account với người khác trên máy host.
- Bật mã hóa ổ đĩa nếu thiết bị hỗ trợ và lưu recovery key an toàn.
- Không public port 11434, 5432 hoặc 8080.
- Không commit `.env`.
- Chỉ cài extension từ publisher tin cậy và gỡ extension không dùng.

Bài 2 hoàn thành khi các lệnh sau đều có kết quả hợp lệ trên máy bạn:

```powershell
wsl --status
docker version
docker compose version
git --version
code --version
ollama --version
ollama list
docker run --rm curlimages/curl:8.12.1 -s http://host.docker.internal:11434/api/tags
git status
```

Không cần output giống từng ký tự trong bài; cần đúng ý nghĩa: service tồn tại, command exit thành công và model xuất hiện.

## Kết luận và bước tiếp theo

Đến đây, bạn đã có một nền có thể kiểm chứng: WSL2 hoạt động, Docker chạy container, Git quản lý repository, VS Code mở đúng workspace và Ollama phản hồi từ cả Windows lẫn container. Nếu bài sau gặp lỗi, bạn có thể bắt đầu kiểm tra đúng phần thay vì thử mọi thứ cùng lúc.

Ở [Bài 3/10](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html), chúng ta kết nối GitHub Pages với custom domain qua Cloudflare, bật HTTPS và xử lý trường hợp sitemap vẫn trỏ về `github.io`.

**Tài liệu chính thức nên đối chiếu:** [Docker Desktop WSL2 backend](https://docs.docker.com/desktop/features/wsl/), [cài Docker Desktop trên Windows](https://docs.docker.com/desktop/setup/install/windows-install/), [VS Code](https://code.visualstudio.com/docs), [Ollama API chat](https://docs.ollama.com/api/chat).
