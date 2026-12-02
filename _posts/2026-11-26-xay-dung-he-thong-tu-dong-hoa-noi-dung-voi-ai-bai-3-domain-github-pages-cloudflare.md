---
layout: post
title: "Xây dựng hệ thống tự động hóa nội dung với AI — Bài 3/10: Cấu hình domain cho blog với GitHub Pages và Cloudflare"
seo_title: "GitHub Pages custom domain qua Cloudflare"
description: "Kết nối GitHub Pages với custom domain qua Cloudflare, bật HTTPS, sửa canonical URL, sitemap và feed còn trỏ về github.io bằng checklist dễ kiểm tra."
date: 2026-11-26
author: "Tam Nguyen"
reading_time: 8
topic: dx
thumb_label: "GITHUB PAGES"
image: /images/photo/49.jpg
tags:
- GitHub Pages
- Cloudflare
- DNS
- HTTPS
- Jekyll
card_tags:
- GitHub Pages
- Cloudflare
summary: "Đưa blog GitHub Pages về custom domain, kiểm tra HTTPS, canonical, sitemap, feed và redirect bằng bằng chứng rõ ràng."
redirect_from:
- /posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html
---
Blog đã chạy trên địa chỉ `github.io`, nhưng khi chuyển sang custom domain, Google và hệ thống automation vẫn có thể nhìn thấy URL cũ trong canonical, sitemap hoặc feed. Nếu ingest cả hai hostname, một bài có thể bị xem là hai bài khác nhau. Bài này cấu hình domain đúng từ DNS đến Jekyll và tạo checkpoint để bài 7 chỉ nhận một canonical URL.

**Tóm tắt nhanh:** domain có thể mua ở bất kỳ registrar nào; Cloudflare quản lý DNS sau khi bạn đổi nameserver. Cấu hình custom domain trong GitHub Pages, cập nhật `CNAME` và `_config.yml`, bật HTTPS rồi kiểm tra sitemap/feed không còn `github.io`.

**Series 10 bài:**

1. [Bài 1 — Tổng quan kiến trúc hệ thống](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-1-kien-truc.html>)
2. [Bài 2 — Chuẩn bị máy Windows](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-2-chuan-bi-windows.html>)
3. **[Bài 3 — Domain, GitHub Pages và Cloudflare](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-3-domain-github-pages-cloudflare.html>)** — đang đọc
4. [Bài 4 — n8n bằng Docker và Cloudflare Tunnel](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html>)
5. [Bài 5 — GitHub Copilot và n8n MCP](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-5-github-copilot-n8n-mcp.html>)
6. [Bài 6 — Ollama và AI Gateway](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-6-ollama-ai-gateway.html>)
7. [Bài 7 — n8n và PostgreSQL](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-7-n8n-postgresql.html>)
8. [Bài 8 — Tự động đăng Facebook](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-8-facebook.html>)
9. [Bài 9 — Tự động đăng LinkedIn](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-9-linkedin.html>)
10. [Bài 10 — Vận hành và xử lý lỗi](</posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-10-van-hanh.html>)

## Bối cảnh và những gì cần chuẩn bị

Bạn cần:

- một GitHub repository đang publish GitHub Pages;
- quyền quản trị repository;
- một domain, ví dụ `<YOUR_DOMAIN>`;
- quyền đổi nameserver tại registrar;
- tài khoản Cloudflare;
- biết GitHub Pages đang là **user site** (`<USER>.github.io`) hay **project site** (`<USER>.github.io/<REPO>`).

Domain **không bắt buộc mua tại Cloudflare Registrar**. Nếu mua ở nhà cung cấp khác, bạn vẫn thêm domain vào Cloudflare, đổi nameserver tại nơi mua rồi quản lý DNS ở Cloudflare.

Trước khi thay đổi, lưu bằng chứng hiện tại:

```powershell
Resolve-DnsName <YOUR_DOMAIN> -ErrorAction SilentlyContinue
curl.exe -I https://<YOUR_GITHUB_USER>.github.io/
git status
```

Nếu site đang production, chụp lại màn hình GitHub Pages settings và export DNS records hiện có. DNS thay đổi sai có thể ảnh hưởng email nếu bạn vô tình xóa MX/TXT record.

## Đưa domain vào Cloudflare

### Thêm site và đổi nameserver

1. Trong Cloudflare, chọn **Add a domain**.
2. Nhập `<YOUR_DOMAIN>` và chọn plan phù hợp.
3. Cloudflare quét DNS hiện có. So sánh từng record, đặc biệt MX, SPF, DKIM và verification record.
4. Cloudflare cấp hai nameserver.
5. Mở portal của registrar nơi mua domain, thay nameserver cũ bằng hai nameserver Cloudflare.
6. Chờ Cloudflare xác nhận zone Active.

Kiểm tra nameserver công khai:

```powershell
Resolve-DnsName <YOUR_DOMAIN> -Type NS
```

Kết quả phải là nameserver Cloudflare được cấp cho zone của bạn. DNS có cache nên thời gian cập nhật khác nhau; đừng liên tục xóa và tạo lại record khi propagation chưa hoàn tất.

### Tạo DNS record cho GitHub Pages

Cách dễ quản lý với Cloudflare:

- `CNAME` tên `www` → `<YOUR_GITHUB_USER>.github.io`.
- Với apex `<YOUR_DOMAIN>`, dùng `CNAME` về `<YOUR_GITHUB_USER>.github.io` nếu Cloudflare CNAME flattening đang được hỗ trợ cho zone của bạn; hoặc dùng các `A/AAAA` record **hiện hành** do GitHub công bố.

Không sao chép địa chỉ IP từ bài viết cũ. Mở [GitHub Docs: custom domain](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) và dùng đúng danh sách GitHub đang công bố tại thời điểm cấu hình.

Trong lần xác minh đầu, đặt record GitHub Pages ở **DNS only**. Sau khi GitHub cấp certificate và site ổn định, bạn có thể thử Cloudflare Proxy; nếu xuất hiện redirect loop hoặc GitHub không cấp certificate, quay lại DNS only để khoanh vùng.

**Checkpoint 1:**

```powershell
Resolve-DnsName <YOUR_DOMAIN> -Type CNAME -ErrorAction SilentlyContinue
Resolve-DnsName www.<YOUR_DOMAIN> -Type CNAME
Resolve-DnsName <YOUR_DOMAIN> -Type A
```

Apex dùng CNAME flattening có thể trả về A record khi query; đó không nhất thiết là lỗi.

## Cấu hình GitHub Pages và repository

### Đặt custom domain

Trong GitHub repository:

1. **Settings → Pages**.
2. Chọn đúng branch/folder hoặc GitHub Actions source đang deploy.
3. Ở **Custom domain**, nhập `<YOUR_DOMAIN>` hoặc `www.<YOUR_DOMAIN>` theo hostname chính bạn chọn.
4. Lưu và đợi DNS check thành công.
5. Khi certificate sẵn sàng, bật **Enforce HTTPS**.

Chọn **một hostname chính**. Ví dụ dùng apex `https://<YOUR_DOMAIN>` và redirect `www` về apex. Không để cả hai cùng phục vụ nội dung mà thiếu redirect/canonical.

GitHub thường tạo hoặc cập nhật file `CNAME`. Kiểm tra file ở source publish:

```text
<YOUR_DOMAIN>
```

Chỉ có hostname, không thêm `https://`, path hoặc dấu `/` cuối.

### Sửa cấu hình Jekyll

Trong `_config.yml`:

```yaml
url: "https://<YOUR_DOMAIN>"
baseurl: ""
```

Nếu là project site nhưng vẫn dùng custom domain ở root, `baseurl` thường là chuỗi rỗng. Hãy kiểm tra theme/plugin của bạn thay vì giữ `/repo` theo thói quen từ URL `github.io`.

Nếu site dùng `jekyll-seo-tag`, `jekyll-sitemap` và `jekyll-feed`:

```yaml
plugins:
  - jekyll-seo-tag
  - jekyll-sitemap
  - jekyll-feed
```

GitHub Pages chỉ hỗ trợ danh sách plugin nhất định. Nếu build bằng GitHub Actions, kiểm tra `Gemfile` và workflow build.

Commit:

```powershell
git add CNAME _config.yml
git commit -m "chore: configure custom domain"
git push
```

Đừng push nếu repository chứa `.env` hoặc thay đổi ngoài phạm vi. Luôn chạy `git diff --cached` trước.

## Kiểm tra HTTPS, canonical, sitemap và feed

Đợi deployment hoàn tất rồi chạy:

```powershell
curl.exe -I https://<YOUR_DOMAIN>/
curl.exe -L https://<YOUR_DOMAIN>/sitemap.xml -o sitemap.xml
curl.exe -L https://<YOUR_DOMAIN>/feed.xml -o feed.xml
Select-String -Path sitemap.xml,feed.xml -Pattern "github.io"
```

Kết quả mong đợi:

- trang chính trả `200` qua HTTPS;
- không có redirect loop;
- `sitemap.xml` và `feed.xml` tải được;
- lệnh `Select-String` không tìm thấy hostname `github.io` cũ.

Kiểm tra canonical của một bài:

```powershell
$html = curl.exe -L https://<YOUR_DOMAIN>/posts/<YOUR_POST_SLUG>.html
$html | Select-String 'rel="canonical"'
$html | Select-String 'og:url'
```

Canonical phải dùng đúng hostname chính. Nếu còn `github.io`, tìm các giá trị hard-code:

```powershell
Get-ChildItem -Recurse -File | Select-String -Pattern "github.io" | Select-Object Path, LineNumber, Line
```

Loại trừ `.git`, thư mục build và dependency nếu kết quả quá nhiều.

### Kiểm tra redirect từ URL cũ

```powershell
curl.exe -I https://<YOUR_GITHUB_USER>.github.io/
curl.exe -I https://www.<YOUR_DOMAIN>/
```

Bạn cần nhìn `Location` và chuỗi redirect thực tế. GitHub Pages thường chuyển hostname cũ sang custom domain khi cấu hình domain đúng, nhưng chỉ coi là thành công khi command trên chứng minh được.

**Checkpoint 2:** chọn ba URL bài cũ, chạy `curl -I` và xác nhận tất cả kết thúc ở cùng hostname chính, không tạo hai phiên bản nội dung.

### Sửa sitemap vẫn trỏ về github.io

Làm theo thứ tự, không sửa ngẫu nhiên nhiều nơi cùng lúc:

1. Xác nhận deployment mới nhất chứa `_config.yml` đã sửa.
2. Xác nhận source GitHub Pages đang dùng đúng branch/folder.
3. Tìm `github.io` hard-code trong layout, include, data và plugin config.
4. Xóa thư mục build local (`_site`) rồi build lại; không commit `_site` nếu pipeline không yêu cầu.
5. Kiểm tra GitHub Actions log, không chỉ nhìn commit đã push.
6. Purge Cloudflare cache cho URL cụ thể sau khi origin đã đúng.

Build local nếu repository có Jekyll environment:

```powershell
bundle exec jekyll clean
bundle exec jekyll build
Get-ChildItem _site -Recurse -File | Select-String -Pattern "github.io"
```

Nếu máy chưa có Ruby/Jekyll, không cài thêm chỉ để đoán. Dùng GitHub Actions log và file output của deployment.

## Lỗi thường gặp, rollback và bảo mật

- **GitHub báo DNS check failed:** hostname/record sai hoặc propagation chưa xong. So sánh với GitHub Docs và dùng `Resolve-DnsName`.
- **`Enforce HTTPS` bị mờ:** certificate chưa phát hành. Đặt DNS only, bỏ record mâu thuẫn và đợi GitHub kiểm tra lại.
- **Redirect loop:** Cloudflare SSL mode hoặc rule redirect xung đột với GitHub. Tắt proxy/rule tạm thời, xác minh origin trước.
- **Sitemap đúng nhưng một bài có canonical sai:** layout có hard-code hoặc front matter riêng ghi URL cũ.
- **Mất email sau đổi nameserver:** DNS import thiếu MX/TXT. Khôi phục record theo cấu hình mail provider; không đổi mail record dựa trên phỏng đoán.
- **Wildcard DNS không cần thiết:** tránh `*` trỏ về GitHub Pages vì tăng rủi ro domain takeover và khó kiểm soát hostname.

Rollback DNS:

1. Không xóa zone ngay.
2. Khôi phục record trước đó từ bản export.
3. Nếu cần quay lại nameserver cũ, dùng đúng cặp đã lưu và hiểu rằng propagation sẽ lặp lại.
4. Trong GitHub Pages, xóa custom domain chỉ khi đã quyết định quay về `github.io`.
5. Revert commit cấu hình:

```powershell
git log --oneline -n 5
git revert <COMMIT_ID>
git push
```

Không đưa Cloudflare API token, registrar password hoặc email nội bộ vào repository. Bật MFA cho GitHub, Cloudflare và registrar.

## Tiêu chí hoàn thành

Bài 3 hoàn thành khi có bằng chứng cho từng dòng:

- Cloudflare zone Active và nameserver đúng.
- GitHub Pages hiển thị custom domain.
- HTTPS hoạt động.
- Canonical của bài mẫu dùng custom domain.
- `sitemap.xml` và `feed.xml` không chứa `github.io` cũ.
- URL cũ redirect về hostname chính.
- Không có record database/Ollama/n8n bị public ngoài ý muốn.

Lưu kết quả command đã che thông tin nhạy cảm vào `docs/domain-validation.md` để bài 7 dùng làm nguồn canonicalization.

## Kết luận và bước tiếp theo

Custom domain không chỉ là thay địa chỉ đẹp hơn. Nó quyết định canonical URL, khóa chống trùng và link mà Facebook/LinkedIn sẽ chia sẻ. Chỉ khi DNS, HTTPS, sitemap, feed và redirect cùng nhất quán, workflow ingest mới có dữ liệu đáng tin cậy.

Ở [Bài 4/10](/posts/xay-dung-he-thong-tu-dong-hoa-noi-dung-voi-ai-bai-4-n8n-docker-cloudflare-tunnel.html), chúng ta chạy n8n và PostgreSQL bằng Docker Compose, giữ dữ liệu qua restart rồi public n8n an toàn qua Cloudflare Tunnel và Access.

**Tài liệu chính thức nên đối chiếu:** [GitHub Pages custom domain](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), [Cloudflare DNS](https://developers.cloudflare.com/dns/), [Securing a custom domain](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site/securing-your-github-pages-site-with-https).
