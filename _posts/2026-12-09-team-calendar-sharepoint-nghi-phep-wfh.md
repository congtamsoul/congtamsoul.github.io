---
layout: post
title: "Team Calendar trên SharePoint: cả team cùng thấy lịch nghỉ phép, WFH để chủ động backup"
seo_title: "Team Calendar SharePoint cho lịch nghỉ phép, WFH"
description: "Cách dựng một Team Calendar trên SharePoint, gắn vào Teams và Outlook để mọi thành viên cùng thấy lịch nghỉ phép, WFH và chủ động backup."
date: 2026-12-09
author: "Tam Nguyen"
reading_time: 6
topic: m365
thumb_label: "MICROSOFT 365"
image: /images/photo/61.jpg
tags:
  - Microsoft 365
  - SharePoint
  - Microsoft Teams
  - Outlook
card_tags:
  - SharePoint
  - Teams
summary: "Dựng Team Calendar trên SharePoint, gắn vào Teams và Outlook để cả team cùng biết ai nghỉ phép, ai WFH và chủ động backup."
redirect_from:
  - /posts/sharepoint-team-calendar-lich-nghi-phep-wfh.html
---

Sáng thứ Hai, một user gọi lên báo lỗi gấp. Mình chuyển cho bạn phụ trách mảng đó thì mới biết bạn ấy đang nghỉ phép từ hôm thứ Sáu. Người duy nhất biết chuyện này là quản lý trực tiếp, vì đơn nghỉ phép chỉ gửi cho quản lý duyệt. Team mình có 6 người, cùng vận hành hệ thống cho hàng nghìn người dùng, nên chỉ cần một người vắng mà không ai biết là công việc bị hụt ngay.

**Tóm tắt nhanh:** Mình tạo một **Team Calendar** trên SharePoint, gắn nó thành một tab trong kênh Teams và kết nối vào Outlook. Mỗi người tự ghi lịch nghỉ phép (AL) hoặc WFH của mình lên đó. Cả team nhìn chung một lịch, nên ai cũng biết hôm nào thiếu người và chủ động sắp xếp backup. Không tốn thêm license, làm trong khoảng 15 phút.

## Bối cảnh: vì sao mình làm chuyện này

Ở nhiều công ty, quy trình xin nghỉ phép hay WFH chỉ đi theo một chiều: **nhân viên → quản lý trực tiếp**. Quản lý biết, hệ thống HR biết, nhưng đồng nghiệp ngồi cạnh thì không.

Hậu quả thường gặp:

- Có việc gấp mới phát hiện người phụ trách đang nghỉ.
- Hai người trong team cùng xin nghỉ một ngày, không ai trực mảng quan trọng.
- Người ở lại phải nhận bàn giao vội, không kịp chuẩn bị.
- Quản lý phải làm "tổng đài", liên tục trả lời câu hỏi "hôm nay bạn X có đi làm không?".

Thứ team cần không phải là một hệ thống mới, mà chỉ là **một nơi chung để nhìn thấy lịch của nhau**. Microsoft 365 đã có sẵn công cụ cho việc này.

## Giải pháp: một lịch chung, ba nơi xem

Ý tưởng rất đơn giản: tạo một lịch trên SharePoint site của team, rồi đưa nó tới những nơi mọi người mở hằng ngày.

<table>
  <tr>
    <th>Nơi xem</th>
    <th>Cách truy cập</th>
    <th>Phù hợp khi</th>
  </tr>
  <tr>
    <td>SharePoint</td>
    <td>Mở trực tiếp trang Calendar trên site của team</td>
    <td>Cần thêm, sửa, xóa sự kiện</td>
  </tr>
  <tr>
    <td>Microsoft Teams</td>
    <td>Tab trong kênh của team</td>
    <td>Đang làm việc trong Teams, cần xem nhanh</td>
  </tr>
  <tr>
    <td>Outlook</td>
    <td>Hiện trong mục <code>Other Calendars</code></td>
    <td>Muốn xem song song với lịch họp của mình</td>
  </tr>
</table>

Dữ liệu chỉ nằm ở một nơi là SharePoint. Teams và Outlook chỉ là "cửa sổ" nhìn vào, nên không bị lệch lịch giữa các nơi.

## Bước 1: Tạo Calendar trên SharePoint

1. Mở SharePoint site của team → bấm biểu tượng **Settings** (bánh răng) → **Add an app**.
2. Chọn **Classic experience** để thấy danh sách app kiểu cũ.
3. Chọn app **Calendar**, đặt tên dễ hiểu, ví dụ `System Team Calendar`.
4. Bấm **Create**. Lịch mới sẽ xuất hiện trong thanh điều hướng bên trái của site.

> **Lưu ý:** Ai có quyền **Edit** trên site thì mới thêm được sự kiện. Nếu muốn mọi thành viên tự ghi lịch, hãy kiểm tra họ đã nằm trong nhóm **Members** của site.

## Bước 2: Gắn Calendar vào Teams và Outlook

### Gắn vào kênh Teams

1. Trên SharePoint, mở Calendar vừa tạo và **copy đường link** trên thanh địa chỉ.
2. Vào kênh Teams của team → bấm **+ (Add a tab)** → chọn **Website**.
3. Đặt tên tab, dán link Calendar → **Save**.

Từ giờ, cả team mở kênh Teams là thấy ngay tab lịch, không cần nhớ link SharePoint.

### Kết nối vào Outlook

1. Trên trang Calendar ở SharePoint, mở tab **Calendar** trên ribbon.
2. Bấm **Connect to Outlook** → chọn **Yes** khi trình duyệt hỏi.
3. Lịch sẽ tự xuất hiện trong mục **Other Calendars** của Outlook.

## Bước 3: Quy ước ghi lịch cho cả team

Công cụ chỉ phát huy tác dụng khi mọi người ghi lịch giống nhau. Team mình thống nhất vài quy ước đơn giản:

- **Tên sự kiện:** `Tên - Loại`, ví dụ `Phong - WFH`, `Trang AL`.
- **Loại nghỉ:** `WFH` (làm việc tại nhà), `AL` (nghỉ phép năm). Có thể thêm `SL` (nghỉ ốm), `Training`, `Onsite` nếu cần.
- **Nghỉ nhiều ngày:** tạo một sự kiện kéo dài, đánh dấu **All Day Event**, không tạo từng ngày.
- **Lịch lặp lại:** ai WFH cố định một ngày mỗi tuần thì dùng **Recurrence** để khỏi tạo lại.
- **Thời điểm ghi:** ngay sau khi quản lý duyệt đơn, không đợi tới sát ngày.

Cách tạo sự kiện: bấm vào ô ngày trên Calendar → nhập thông tin → **Save**.

> **Mẹo:** Calendar này không thay thế quy trình xin nghỉ chính thức. Đơn vẫn gửi quản lý duyệt như cũ; Calendar chỉ để **chia sẻ thông tin** cho đồng nghiệp.

## Kết quả sau khi áp dụng

Nhìn vào lịch tháng 12 của team, mọi người thấy ngay:

- Một bạn WFH cố định thứ Tư hằng tuần, nên việc cần có mặt tại văn phòng sẽ dời sang ngày khác.
- Quản lý nghỉ phép dài cuối năm, team biết trước để chốt các việc cần duyệt.
- Có ngày hai người cùng WFH, team chủ động phân người trực tại văn phòng.

Lợi ích lớn nhất không nằm ở công cụ mà ở thói quen: **mọi người tự nhìn lịch để lên kế hoạch backup cho nhau**, thay vì đợi quản lý phân công hay đến lúc có sự cố mới hỏi.

## Những lỗi mình đã gặp

- **Không thấy app Calendar khi Add an app** — giao diện mới không liệt kê app này. Cách xử lý: chọn **Classic experience** rồi tìm lại.
- **Nút Connect to Outlook không hoạt động** — tính năng này cần **Outlook bản desktop** trên Windows. Outlook trên web hoặc Outlook bản mới có thể không mở được. Cách xử lý: mở lại trên máy có Outlook desktop.
- **Thành viên không thêm được sự kiện** — họ chỉ có quyền **Read** trên site. Cách xử lý: thêm họ vào nhóm **Members** hoặc cấp quyền Edit riêng cho Calendar.
- **Tab Teams hiện trang đăng nhập** — thường do phiên đăng nhập SharePoint trong Teams hết hạn. Cách xử lý: đăng nhập lại một lần trong tab là xong.

## Kết luận

Một lịch chung trên SharePoint, gắn vào Teams và Outlook, là cách rẻ và nhanh nhất để cả team biết ai nghỉ, ai WFH. Không cần license mới, không cần hệ thống mới, chỉ cần 15 phút cài đặt và một quy ước ghi lịch rõ ràng. Nếu team bạn vẫn đang hỏi nhau "hôm nay bạn X có đi làm không?", hãy thử dựng một Team Calendar ngay trong tuần này.

Team bạn đang chia sẻ lịch nghỉ phép, WFH với nhau bằng cách nào? Để lại bình luận để mình học hỏi thêm nhé.
