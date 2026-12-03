---
layout: post
title: "Thực hành DITS: cách mình dựng một business case chiến lược số từ A đến Z"
seo_title: "Thực hành DITS: dựng business case chiến lược số"
description: "Ghi lại cách nhóm mình làm 4 assignment ITIL 4 DITS với case Công Tâm Beauty: phân tích môi trường, định vị, sáng kiến, roadmap và VUCA. Dùng lại được cho doanh nghiệp thật."
date: 2026-12-03
author: "Tam Nguyen"
reading_time: 14
topic: dx
thumb_label: "DIGITAL STRATEGY"
image: /images/photo/58.jpg
tags:
  - ITIL 4
  - DITS
  - Digital Transformation
  - Business Case
card_tags:
  - ITIL 4 DITS
summary: "Từng bước dựng business case chiến lược số theo ITIL 4 DITS, từ PESTLE, SWOT/TOWS đến roadmap và VUCA, kèm checklist áp dụng cho công ty thật."
redirect_from:
  - /posts/thuc-hanh-business-case-dits.html
---

Học xong ITIL 4 Digital and IT Strategy (DITS), điều mình nhớ nhất không phải định nghĩa mà là 4 buổi làm assignment theo nhóm. Đề bài yêu cầu chọn một doanh nghiệp thật, đủ phức tạp, rồi đi trọn hành trình: chúng ta đang ở đâu, muốn đi đâu, đi bằng cách nào, và làm sao giữ được đà. Nhóm mình chọn **Công Tâm Beauty**, chuỗi bán lẻ mỹ phẩm chính hãng với hơn 100 cửa hàng, 700+ Beauty Advisor (BA), 200+ thương hiệu và khoảng 800K hội viên. Bài này mình ghi lại **cách làm**, theo đúng mạch slide, để sau này mang ra áp dụng cho chính công ty mình đang làm.

**Tóm tắt nhanh:** Một business case DITS đi theo 5 chặng: Phân tích môi trường → Disruption & Định vị → Trọng tâm & Sáng kiến → Tầm nhìn & Triển khai → VUCA & Duy trì đà. Mỗi chặng có công cụ riêng, và output của chặng trước là input của chặng sau. Xuyên suốt tất cả là 7 nguyên tắc dẫn đường của ITIL 4.

## Trước khi bắt đầu: chọn đúng doanh nghiệp

Bước này quyết định 50% chất lượng bài. Tài liệu hướng dẫn của khóa học đưa ra vài tiêu chí mình thấy rất đáng giữ lại:

- **Có khoảng trống chiến lược (strategic gap):** chưa có digital vision rõ, hoặc các sáng kiến số đang rời rạc, không gắn mục tiêu kinh doanh.
- **Có căng thẳng thật giữa các ưu tiên:** ví dụ áp lực tăng trưởng vs. năng lực vận hành.
- **Chịu nhiều tác động PESTLE và disruption.**
- **Đủ phức tạp:** thị trường, tổ chức, công nghệ, con người.
- **Người làm case hiểu rõ cách doanh nghiệp kiếm tiền.**

Những case nên tránh: dự án thuần kỹ thuật (ERP, cloud migration) không có bối cảnh chiến lược; tổ chức đã có digital strategy rõ ràng và chỉ cần thực thi; case quá nhỏ (1 phòng ban, 1 hệ thống).

> Bài học cho dân IT như mình: đừng chọn "dự án migrate hệ thống" làm business case. DITS là chiến lược **của doanh nghiệp**, công nghệ chỉ là phương tiện.

## Phần A: Phân tích môi trường – "Chúng ta đang ở đâu?"

Đây là phần nền, làm kỹ thì 4 assignment sau mới có căn cứ. Thứ tự mình làm:

### 1. Business Model Canvas (BMC)

Phác đủ 9 khối để hiểu doanh nghiệp tạo và thu giá trị thế nào. Với Công Tâm, vài con số quan trọng hiện ra ngay:

| Khối | Điểm đáng chú ý |
|---|---|
| Channels | Store ~60%, Shopee/Lazada ~15%, TikTok ~12%, Web/App ~13% |
| Cost Structure | Hàng hóa 50%, Rent 15%, Labor 12%, Marketing 7%, IT 5%, Margin 11% |
| Revenue Streams | Bán lẻ sản phẩm >95%, quảng cáo cho đối tác <5% |
| Value Proposition | Hàng chính hãng, giá tốt, giao nhanh, tư vấn chuyên sâu |

**Mẹo:** khi đọc BMC, hãy hỏi 4 câu: phân khúc khách nào có nguy cơ bị đối thủ số hóa lấy mất? Giá trị hiện tại có bị disrupt không? Hoạt động nào đang phụ thuộc con người mà số hóa được? Doanh thu/chi phí có cải thiện được nhờ digital không?

### 2. PESTLE – nhìn ra bên ngoài

Không chỉ liệt kê yếu tố, mà **chấm mức tác động** (Cao/Trung bình/Thấp). Kết luận của nhóm: Economic, Social, Technological tác động mạnh nhất tới Công Tâm (trung lưu mở rộng, Gen Z chịu ảnh hưởng KOL, TMĐT/livestream/AI).

### 3. Five Forces – nhìn áp lực cạnh tranh

Công Tâm chịu áp lực **Cao ở 3/5 lực lượng** (nhà cung cấp, khách hàng, cạnh tranh nội ngành). Từ đó rút ra một câu chốt rất quan trọng: **không cạnh tranh bằng giá, mà bằng niềm tin, trải nghiệm và dữ liệu.**

### 4. Competitor analysis – chấm điểm đối thủ

So Công Tâm với Watsons và Guardian trên 7 tiêu chí, thang 5 điểm. Kết quả: Công Tâm 29, Watsons 26, Guardian 20. Nhưng điểm cao của Công Tâm nằm ở độ phủ, tốc độ giao và giá – những lợi thế **dễ bị san bằng**. Khoảng trống thật nằm ở trải nghiệm và dữ liệu cá nhân hóa.

### 5. Four Dimensions – nhìn vào bên trong

Dùng 4 chiều của ITIL (Organizations & People, Information & Technology, Partners & Suppliers, Value Streams & Processes). Kết luận: mạnh về độ phủ và dữ liệu thô; yếu về kỹ năng số tuyến đầu, dữ liệu phân mảnh và không sở hữu sản phẩm.

### 6. Đánh giá năng lực & Digital Readiness Assessment

Hai bước này theo đúng sách DITS:

- **Evaluating Current Organizational Capabilities** trên 6 khu vực: Strategy & Digital Positioning, Value streams & practices, Information & technology, Org. development & learning, Risk, Innovation.
- **Digital Readiness Assessment** trên 9 mục (cultural readiness, skills, level of innovation, automation, value streams, bản chất sản phẩm, customer personas, leadership style, controls & governance), chấm theo thang 5.

### 7. Gap Analysis

Đây là bảng mình thấy dùng lại được nhiều nhất. Mỗi dòng có 4 cột: **Mục tiêu tương lai → Hiện trạng → Cần có → Hành động thu hẹp.** Ví dụ:

| Mục tiêu | Hiện trạng | Cần có | Hành động |
|---|---|---|---|
| Dữ liệu hợp nhất cho cá nhân hóa | Dữ liệu lớn nhưng phân mảnh | Nền tảng dữ liệu khách hàng (CDP) | Xây CDP, hợp nhất online–offline |
| Năng lực số tuyến đầu | Kỹ năng số BA còn yếu | Reskilling + công cụ số | Đào tạo, gắn KPI số |

### 8. SWOT → TOWS

SWOT chỉ là liệt kê. **TOWS mới biến nó thành chiến lược**: ghép S/W với O/T để ra 4 nhóm hướng đi (SO tấn công, WO cải thiện, ST phòng thủ, WT hạn chế). Ví dụ SO: dùng độ phủ + dữ liệu + quan hệ hãng để dẫn đầu truy xuất nguồn gốc, chiếm định vị "tin cậy" trước đối thủ.

## Assignment 1: Digital Disruption & Định vị

Mạch: quét môi trường → hiểu tác động → định vị → chọn nguyên tắc dẫn đường.

**Bước 1 – Chọn 3 disruption và phân cấp.** DITS chia disruption thành 3 cấp: Ecosystem, Industry/Market, Organization. Nhóm chọn:

| Disruption | Cấp độ | Gốc PESTLE |
|---|---|---|
| Social Commerce & Livestream | Market | Social + Technological |
| GenAI & Conversational Commerce | Ecosystem | Technological + Social |
| Cross-Border E-Commerce | Market | Technological + Legal |

**Bước 2 – Với mỗi disruption, trình bày theo cùng một khung:** cấp độ → gốc PESTLE → 3 cơ chế tác động cụ thể lên doanh nghiệp → nền tảng công nghệ đứng sau → số liệu thị trường → **ước tính tác động trực tiếp**. Ví dụ với livestream: USP "tư vấn BA tại cửa hàng" bị xói mòn, mất quyền sở hữu customer data trên TikTok Shop, và 27% chi phí rent + labor thành gánh nặng. Nhóm ước tính 15–20% doanh thu offline có thể mất trong 18 tháng nếu không có chiến lược omnichannel.

**Bước 3 – Định vị chiến lược** bằng digital positioning tool: đặt doanh nghiệp và đối thủ trên ma trận, vẽ mũi tên hướng dịch chuyển. Công Tâm giữ lợi thế giá (nhãn riêng + tự động hóa) và bồi đắp thêm trải nghiệm để tiến về vùng "dẫn đầu kép".

**Bước 4 – Viết tuyên ngôn định vị** trong 1 câu, đủ: ai, giá trị gì, khác biệt gì.

**Bước 5 – Chọn 3 nguyên tắc dẫn đường** gắn trực tiếp với disruption và định vị: Focus on Value, Start Where You Are, Think & Work Holistically.

## Assignment 2: Trọng tâm chiến lược & Sáng kiến

Mạch: đã biết mình ở đâu → chọn hướng đầu tư chính → cụ thể hóa thành sáng kiến → gắn với nguyên tắc.

**Chọn trọng tâm theo Balanced Approach.** DITS nhấn mạnh không nên tách 2 chiến lược riêng cho Customer/Market Relevance và Operational Excellence. Nhóm chọn: ưu tiên Customer/Market Relevance (niềm tin + trải nghiệm + dữ liệu) trên nền Operational Excellence sẵn có.

**Viết 5 sáng kiến**, mỗi sáng kiến có 3 phần: tên dạng mục tiêu, phương pháp triển khai, và **liên kết với định vị**. Kèm theo là cách tiếp cận Build/Buy/Partner:

| Sáng kiến | Nhóm | Triển khai |
|---|---|---|
| SK1: Xác thực chính hãng 100% kiểm chứng được | CR | Buy + Build |
| SK2: Cá nhân hóa mọi điểm chạm bằng CDP/AI | CR | Build + Buy |
| SK3: AI Beauty Advisor, online–offline liền mạch | CR | Buy + Partner |
| SK4: Nhãn riêng (private label) | OpEx | Partner + Build |
| SK5: Tối ưu chuỗi cung ứng bằng AI & tự động hóa | OpEx | Build + Buy |

**Map sáng kiến ↔ nguyên tắc.** Mỗi sáng kiến chọn 1 nguyên tắc nổi bật nhất. Ví dụ SK5 gắn với Optimize and Automate: tối ưu quy trình trước, rồi mới tự động hóa dự báo và tồn kho.

> Một góp ý từ buổi review: nên có thêm một sáng kiến về workforce (đào tạo kỹ năng mới cho nhân sự). Chiến lược số thiếu con người thì sáng kiến công nghệ khó chạy.

## Assignment 3: Tầm nhìn, Triển khai & Stakeholders

Mạch: định nghĩa khát vọng → đặt mục tiêu đo được → phân bổ theo thời gian → chọn cách đi → lường rủi ro → truyền thông đúng nhóm.

### Purpose tách khỏi Vision

Sách DITS nhắc rõ: **Purpose** là lý do tồn tại, **Vision** là khát vọng tương lai có mốc thời gian. Không gộp chung.

- Purpose: giúp mọi người Việt tiếp cận làm đẹp chính hãng, an toàn, trải nghiệm tốt nhất.
- Vision: đến 2030, trở thành nền tảng làm đẹp đáng tin cậy và cá nhân hóa số 1 Việt Nam.

### Mục tiêu phải đo được

Bản đầu viết mục tiêu kiểu khẩu hiệu. Sau review, nhóm viết lại thành con số. Ví dụ: đến cuối 2029, ≥90% SKU ưu tiên có xác thực chính hãng, NPS ≥70, tỷ lệ mua lại tăng ≥25% so với 2025. Đây chính là tinh thần OKR trong chương "Did we get there?".

### Roadmap theo 3 Horizon

| Horizon | Thời gian | Trọng tâm | Kết quả |
|---|---|---|---|
| H1 | 2026 | Pilot truy xuất, CDP bước đầu, reskilling BA | Chứng minh giá trị, đặt nền dữ liệu |
| H2 | 2027–2028 | Mở rộng xác thực, Personalization Engine, nhãn riêng | Cá nhân hóa và biên lợi nhuận tăng |
| H3 | 2029+ | Chuẩn ngành, hệ sinh thái, OpEx AI toàn diện | Vị thế "đáng tin cậy số 1" |

### 7S Model

Dùng để kiểm tra tổ chức đã sẵn sàng chưa: đánh dấu mỗi S là Strength hay Gap. Với Công Tâm, Strategy, Style và Shared Values là điểm mạnh; Structure, Systems, Skills, Staff là gap.

### Chọn cách tiếp cận triển khai

So sánh 4 cách của DITS: Large-scale, Incremental, M&A, Individual changes. Mỗi cách đánh giá ✓ / △ / ✗ kèm lý do. Nhóm chọn **Incremental**: pilot → học → nhân rộng, vì 100+ cửa hàng đang vận hành và kỹ năng số chưa sẵn sàng.

### Lường 3 rủi ro của cách đã chọn

Mỗi rủi ro trình bày 4 phần: mức độ, mô tả, **dấu hiệu cảnh báo sớm**, cách giảm thiểu. Ba rủi ro của Incremental:

1. Mất đà, đối thủ chiếm định vị trước.
2. Hệ thống phân mảnh, dữ liệu cát cứ.
3. Kẹt ở pilot, không scale được.

Câu chốt: Incremental chỉ thắng khi có **mốc thời gian cứng theo Horizon + kiến trúc dữ liệu chuẩn từ đầu + tiêu chí scale và cam kết ngân sách trước khi pilot.**

### Stakeholder

Chia Internal / External, ghi rõ vai trò của từng nhóm. Mỗi nhóm cần cách tương tác riêng; quản trị thay đổi và truyền thông minh bạch là chìa khóa giảm kháng cự.

## Assignment 4: VUCA & Duy trì đà tiến

Mạch: nhận diện 4 yếu tố VUCA → đề xuất cách xử lý → chọn nguyên tắc.

**Bước 1 – Mô tả VUCA bằng tác động số cụ thể**, không chung chung. Ví dụ Ambiguity: dữ liệu lớn nhưng phân mảnh, tín hiệu số dễ đọc sai, chưa rõ ROI đầu tư công nghệ.

**Bước 2 – Áp khuyến nghị của sách DITS** cho từng yếu tố:

| VUCA | Khuyến nghị DITS | Áp dụng cho Công Tâm |
|---|---|---|
| Volatility | Dự trữ nguồn lực | Cloud co giãn, kiến trúc module, ngân sách thử nghiệm |
| Uncertainty | Tăng năng lực hấp thụ tri thức | Theo dõi công nghệ mới, phân tích kịch bản trước khi đầu tư |
| Complexity | Tự tổ chức & agile | API-first, đội digital product tự tổ chức |
| Ambiguity | Thử nghiệm | MVP, A/B test, đo ROI từng bước, fail fast |

**Bước 3 – Map nguyên tắc dẫn đường** cho từng yếu tố VUCA, dựa theo bảng mapping VUCA ↔ 7 guiding principles trong sách.

## Những lỗi nhóm mình đã gặp

- **Liệt kê công cụ mà không rút kết luận** – slide PESTLE, 5 Forces ban đầu chỉ là danh sách. Cách sửa: mỗi slide phân tích phải kết bằng một câu "điểm chốt" dẫn sang bước sau.
- **Mục tiêu viết như khẩu hiệu** – "dẫn đầu về niềm tin" không đo được. Cách sửa: viết lại theo OKR, có con số và mốc năm.
- **Sáng kiến thiếu yếu tố con người** – 5 sáng kiến đều nặng công nghệ. Cách sửa: bổ sung reskilling/workforce và gắn KPI số cho tuyến đầu.
- **Số liệu và đánh số slide không nhất quán** – vài slide còn ghi "9/36", "27/36" từ bản cũ. Lỗi nhỏ nhưng làm giảm độ tin cậy khi trình bày cho lãnh đạo.

## Áp dụng cho công ty thật: checklist mình sẽ dùng

Khi mang về công ty, mình sẽ đi theo đúng thứ tự này:

1. Vẽ BMC của công ty (hoặc của một business unit đủ lớn).
2. PESTLE + Five Forces + đối thủ, chấm mức tác động và chốt "không cạnh tranh bằng gì".
3. Four Dimensions + Digital Readiness, chấm điểm thang 5.
4. Gap Analysis 4 cột → SWOT → TOWS.
5. Chọn 2–3 disruption, phân cấp, ước tính tác động bằng con số.
6. Định vị + tuyên ngôn 1 câu.
7. Balanced focus + 4–5 sáng kiến, mỗi cái ghi Build/Buy/Partner.
8. Purpose, Vision, mục tiêu OKR, roadmap 3 Horizon.
9. 7S + chọn cách tiếp cận triển khai + 3 rủi ro có dấu hiệu cảnh báo sớm.
10. Stakeholder map + kế hoạch VUCA.
11. Rà lại 7 nguyên tắc dẫn đường ở mọi bước.

Với vai trò IT System, mình thấy phần đáng giá nhất là bước 4 và 7: Gap Analysis buộc mình nói chuyện bằng ngôn ngữ kinh doanh, còn Build/Buy/Partner giúp đề xuất công nghệ có lý do rõ ràng thay vì chạy theo xu hướng.

## Kết luận

DITS không dạy thêm công cụ mới, mà dạy cách **xâu chuỗi** các công cụ quen thuộc thành một câu chuyện chiến lược có logic: từ môi trường, đến định vị, đến sáng kiến, đến roadmap và khả năng chống chịu. Nếu bạn đang làm IT và muốn đề xuất một sáng kiến với lãnh đạo, hãy thử đi qua ít nhất Gap Analysis, TOWS và roadmap 3 Horizon trước khi viết slide đầu tiên. Bạn đang gặp khó ở bước nào khi biến một ý tưởng công nghệ thành business case? Để lại bình luận, mình rất muốn trao đổi.
