---
layout: post
title: "Cách triển khai một Business Case BRM: từ chẩn đoán đến kế hoạch 6 tháng"
seo_title: "Cách triển khai Business Case BRM trong 6 tháng"
description: "Hướng dẫn thực hành Business Case BRM: chẩn đoán quan hệ, lập RSOAP, chọn đối tác ưu tiên và triển khai lộ trình cải thiện thực tế trong 6 tháng."
date: 2026-12-03
author: "Tam Nguyen"
reading_time: 25
topic: dx
thumb_label: "BRM THỰC HÀNH"
image: /images/photo/59.jpg
tags:
  - Business Relationship Management
  - BRM
  - Leadership
card_tags:
  - BRM
  - Leadership
summary: "Cách biến một vấn đề phối hợp giữa IT và Business thành Business Case BRM có mục tiêu, người ưu tiên, sáng kiến, chỉ số và lộ trình 6 tháng."
redirect_from:
  - /posts/trien-khai-business-case-brm-thuc-hanh.html
---

Trong công việc, nhiều vấn đề nhìn bề ngoài giống lỗi hệ thống hoặc lỗi vận hành, nhưng nguyên nhân sâu hơn lại nằm ở **chất lượng mối quan hệ**: hai bên chỉ gặp nhau khi có sự cố, không thống nhất kỳ vọng, không rõ ai sở hữu kết quả cuối cùng và không có nhịp làm việc chung. Khi đó, xử lý thêm ticket chưa chắc tạo ra thay đổi bền vững.

Bài này ghi lại cách tôi xây dựng một Business Case cho môn *Business Relationship Management* (BRM), dựa trên tình huống giữa đội IT Enterprise Systems & Governance và Finance tại doanh nghiệp được đổi tên thành **Công Tâm**. Mục tiêu không phải trình bày lý thuyết BRM, mà là lưu lại **cách làm từng bước** để sau này có thể áp dụng tại những công ty khác.

> **Tóm tắt nhanh:** Một Business Case BRM nên bắt đầu từ vấn đề kinh doanh, xác định mức trưởng thành hiện tại và mục tiêu, chẩn đoán kỳ vọng chưa được đáp ứng, lập chiến lược quan hệ một trang, chọn đúng đối tác ưu tiên rồi chuyển thành kế hoạch 6 tháng có chỉ số và nhịp vận hành. BRM chỉ tạo giá trị khi chiến lược quan hệ được biến thành hành vi, nghi thức làm việc và kết quả kinh doanh đo được.

## 1. Bắt đầu từ Business Context

### Business Case Flow

Trước khi làm chi tiết, tôi dựng toàn bộ mạch Business Case. Đây là “xương sống” giúp tránh tình trạng mỗi công cụ BRM là một phần rời rạc:

1. **Business Context** — hiểu bối cảnh, vấn đề và mối quan hệ cần cải thiện.
2. **Partnering Mindset** — xác định tư duy cần thay đổi.
3. **Relationship Maturity Model** — đánh giá mức hiện tại và mức mục tiêu.
4. **Relationship Quality Diagnosis** — chẩn đoán kỳ vọng nào đang được hoặc chưa được đáp ứng.
5. **RSOAP** — tóm tắt chiến lược quan hệ trên một trang.
6. **Network Relationship Directory** — liệt kê mạng lưới người có liên quan.
7. **Value Mapping** — chọn người cần ưu tiên dựa trên ảnh hưởng và chất lượng quan hệ.
8. **Partner Value Hierarchy** — hiểu nhu cầu riêng của từng đối tác ưu tiên.
9. **Relationship Improvement Plan** — thiết kế cách tiếp cận cho từng người.
10. **Evolve Culture** — biến cách làm mới thành văn hóa vận hành.
11. **Leadership Actionable Plan** — lãnh đạo bằng hành động, nhịp làm việc và cơ chế củng cố.

Mạch này có quan hệ nhân quả. Nếu chưa chẩn đoán đúng vấn đề thì RSOAP chỉ là khẩu hiệu. Nếu chưa chọn đúng partner thì kế hoạch cải thiện dễ dàn trải. Nếu không có roadmap, scoreboard và nghi thức vận hành thì Business Case chỉ dừng ở slide.

### Doanh nghiệp và định hướng giá trị

Ở bước đầu, tôi không bắt đầu bằng câu hỏi “IT đang gặp lỗi gì?”, mà bắt đầu bằng bốn câu hỏi:

- Công ty đang tạo giá trị gì cho khách hàng và thị trường?
- Đơn vị Business đang chịu trách nhiệm cho kết quả nào?
- Hệ thống hoặc dịch vụ IT tác động trực tiếp đến kết quả đó ra sao?
- Mối quan hệ nào đang hạn chế khả năng tạo giá trị?

Trong case Công Tâm, quan hệ trọng tâm là **IT Enterprise Systems & Governance ↔ Finance Reporting & Costing**. Quy trình kinh doanh được chọn là *Month End Closing* (MEC), vì sự ổn định của SAP, tốc độ Costing và khả năng xử lý sự cố đều tác động trực tiếp đến thời điểm hoàn thành khóa sổ, chất lượng báo cáo và khối lượng làm việc ngoài giờ của Finance.

### Case owner và partner cần cải thiện quan hệ

Tiếp theo, tôi chốt rõ hai phía:

| Thành phần | Cách xác định trong case Công Tâm |
|---|---|
| **Case owner** | IT Manager phụ trách Enterprise Systems & Governance; chịu trách nhiệm cuối cùng với Business dù AMS vận hành hằng ngày |
| **Partner** | Finance Reporting, Finance Operations & Costing và lãnh đạo Finance liên quan |
| **Quy trình trọng tâm** | MEC, Costing, xử lý issue sau nâng cấp, continuity và recovery |
| **Nhóm hỗ trợ** | AMS, ITBP, IT Director, Regional và các owner nghiệp vụ |
| **Kết quả kinh doanh** | MEC đúng hạn, Costing nhanh hơn, ít issue lặp lại, giảm làm khuya và tăng độ tin cậy |

Một cách viết ngắn gọn cho problem statement là:

> “Quan hệ IT–Finance tại Công Tâm đang thiên về tiếp nhận và xử lý yêu cầu. IT chưa tham gia đủ sớm vào nhịp vận hành Finance; issue lặp lại, Costing kéo dài và ownership giữa các bên chưa rõ, làm tăng rủi ro trễ MEC và ảnh hưởng trải nghiệm làm việc của Finance.”

### Vấn đề hiện tại

Tôi gom vấn đề thành bốn nhóm để tránh sa vào danh sách ticket:

- **Business acumen:** IT hiểu hệ thống nhưng chưa hiểu đủ sâu quy trình Finance/MEC để chủ động tư vấn.
- **Ownership:** có giải pháp kỹ thuật từng bước nhưng thiếu owner, deadline và follow-to-close xuyên phòng ban.
- **Operating rhythm:** weekly AMS review hoặc post-MEC review đôi khi bị bỏ qua vì công việc khẩn cấp.
- **Value gap:** hệ thống đã nâng cấp nhưng tốc độ Costing và các issue tồn đọng chưa cải thiện như kỳ vọng; continuity giữa BCP và ITCP chưa được thiết kế như một kế hoạch chung.

<div class="callout warn">
  <span>⚠️</span>
  <div><b>Lưu ý</b>Đừng mô tả Business Case BRM như một dự án sửa lỗi hệ thống. Hãy chỉ ra vấn đề quan hệ đang cản trở kết quả kinh doanh: tham gia muộn, thiếu minh bạch, thiếu ownership, không thống nhất kỳ vọng hoặc không có cơ chế phối hợp.</div>
</div>

**Đầu ra của bước Business Context** nên gói gọn trong một trang: mục tiêu doanh nghiệp, case owner, partner, quy trình kinh doanh, vấn đề quan hệ, tác động và giá trị kỳ vọng.

## 2. Chuyển Partnering Mindset và đặt mục tiêu trưởng thành

### Partnering Mindset

BRM yêu cầu chuyển từ “phục vụ theo yêu cầu” sang “cùng chịu trách nhiệm tạo giá trị”. Tôi dùng bốn partnering mindset để kiểm tra cách hành xử:

| Mindset | Câu hỏi thực hành | Hành động trong case Công Tâm |
|---|---|---|
| **Connector** | Ai có năng lực, quyền quyết định hoặc dữ liệu để tháo gỡ vấn đề? | Kết nối Finance, AMS, ITBP, IT Director, Regional và vendor đúng thời điểm |
| **Cultivator** | Tôi đã hiểu pain-point bằng ngôn ngữ của partner chưa? | Nói về MEC, Costing, workload, risk và business impact thay vì chỉ nói log hoặc cấu hình |
| **Explorer** | Có cách làm mới nào tạo giá trị tốt hơn? | Cùng Finance tìm cơ hội giảm Costing runtime, tự động hóa và đơn giản hóa quy trình |
| **Investor** | Hai bên có cùng đầu tư nguồn lực và cùng chịu kết quả không? | Lập mini-project chung, KPI chung, owner chung và cơ chế ra quyết định chung |

Chuyển dịch quan trọng nhất của case là:

- Từ “tôi chưa đủ technical để advise” sang **“tôi có thể dẫn dắt value discussion dù không phải chuyên gia sâu nhất”**.
- Từ xử lý ticket sang chủ động tìm pain-point và đề xuất cải tiến.
- Từ “AMS đã trả lời” sang **end-to-end ownership cho đến khi Business xác nhận kết quả**.
- Từ ưu tiên ổn định hệ thống đơn thuần sang cân bằng ổn định, tốc độ, rủi ro, trải nghiệm người dùng và giá trị kinh doanh.

BRM không nhất thiết phải là SAP expert. Vai trò phù hợp hơn là **value orchestrator**: hiểu đủ Business, kết nối đúng chuyên gia, làm rõ quyết định và điều phối đến khi giá trị được hiện thực hóa.

### Relationship Maturity Model

Sau khi chốt mindset, tôi dùng thang trưởng thành để tạo một đích đến rõ ràng:

1. **L1 — Ad hoc:** phản ứng rời rạc, phụ thuộc cá nhân.
2. **L2 — Order Taker:** nhận và xử lý yêu cầu; chủ yếu được gọi khi có vấn đề.
3. **L3 — Service Provider:** cung cấp dịch vụ ổn định, có cam kết, chủ động vận hành và cải tiến.
4. **L4 — Trusted Advisor:** được partner tìm đến để tham vấn và cùng ra quyết định.
5. **L5 — Strategic Partner:** cùng định hình chiến lược và đồng sở hữu giá trị dài hạn.

Trong case Công Tâm, mức hiện tại được đánh giá là **L2 — Order Taker**; mục tiêu 6 tháng là **L3 — Service Provider**. Tôi không chọn L4 ngay vì mục tiêu cần đủ thách thức nhưng vẫn khả thi. Muốn trở thành Trusted Advisor, trước hết IT phải chứng minh năng lực vận hành ổn định, ownership, giao tiếp có cấu trúc và cải tiến có kết quả.

### Viết “bức tranh Level 3” trước khi viết KPI

Tôi mô tả Level 3 bằng hành vi quan sát được:

**IT/AMS sẽ:**

- chủ động engagement và chịu trách nhiệm end-to-end;
- giao tiếp rõ owner, action, deadline và next update;
- duy trì tư duy *no repeated issue*;
- chủ động tổ chức pre-MEC, war-room và post-MEC review;
- hiểu quy trình Finance đủ để đề xuất cải tiến.

**Finance sẽ:**

- đưa IT vào sớm hơn và cung cấp requirement rõ;
- cùng chẩn đoán, cùng thiết kế giải pháp;
- chia sẻ business impact và ưu tiên;
- coi IT là service provider đáng tin, không chỉ là bộ phận nhận yêu cầu.

### Chuyển Level 3 thành Relationship Objectives

Các mục tiêu phải vừa phản ánh chất lượng quan hệ, vừa gắn với kết quả Business:

- **MEC & Costing:** 100% MEC đúng hạn; không có issue nghiêm trọng làm ảnh hưởng timeline.
- **Issue elimination:** 100% issue lặp lại phải có root cause, owner và preventive action.
- **Improvement:** triển khai tối thiểu hai sáng kiến improvement hoặc automation.
- **Recovery:** có system recovery runbook, owner, recovery steps và kế hoạch rehearsal.
- **Trust:** IT được mời vào các regular meeting liên quan và Finance không phải đi hỏi trạng thái thủ công.
- **Culture:** Finance, IT và AMS có nguyên tắc phối hợp, ownership và giao tiếp minh bạch.

<div class="callout">
  <span>💡</span>
  <div><b>Tip</b>Đừng dùng “tăng cường quan hệ” làm mục tiêu. Hãy mô tả partner sẽ nhìn thấy điều gì khác, team sẽ làm gì khác và chỉ số kinh doanh nào sẽ thay đổi.</div>
</div>

## 3. Chẩn đoán chất lượng và lập RSOAP

### Partner Value Hierarchy cấp phòng

Tôi phân loại kỳ vọng của Finance thành ba tầng:

- **Table Stakes:** điều kiện tối thiểu bắt buộc phải có, như hệ thống ổn định, MEC đúng hạn, tuân thủ và khả năng phục hồi.
- **Satisfiers:** làm tốt hơn thì mức hài lòng tăng, như automation, đơn giản hóa, giảm Costing runtime và giảm workload.
- **Differentiators:** yếu tố khiến IT được nhìn nhận như một đối tác, ví dụ hiểu Business, chủ động tư vấn và cùng tạo sáng kiến.

Bảng chẩn đoán thực hành có thể dùng cấu trúc sau:

| Kỳ vọng của partner | Tầng giá trị | KPI/Minh chứng | Hiện tại | Mục tiêu |
|---|---|---|---|---|
| Operational stability | Table Stakes | SLA > 95% | M | M |
| MEC on-time | Table Stakes | 100% kỳ MEC đúng hạn | D | M |
| Governance & compliance | Table Stakes | Self-test > 90%, không critical finding | M | M |
| Recovery capability | Table Stakes | RTO 4 giờ, RPO 15 phút, có rehearsal | M/D | M |
| Automation & simplification | Satisfier | Tối thiểu 2 sáng kiến go-live | M | E |
| MEC excellence | Satisfier | Costing từ 6–7 giờ xuống dưới 3 giờ | D | M |
| Advisory value | Differentiator | IT tham gia sớm, có đề xuất dựa trên value | D | M |

Trong đó:

- `D` — *Does not meet*: chưa đáp ứng.
- `M` — *Meets*: đáp ứng kỳ vọng.
- `E` — *Exceeds*: vượt kỳ vọng.

Điểm quan trọng là đánh giá phải có **minh chứng**, không chỉ dựa trên cảm giác. Nguồn dữ liệu có thể là SLA, số lần escalation, thời gian Costing, số issue lặp, minutes cuộc họp, survey ngắn hoặc phỏng vấn partner.

### Relationship Quality Diagnosis

Khi chẩn đoán ở cấp team, tôi thực hiện theo bốn bước:

1. Liệt kê toàn bộ kỳ vọng của partner.
2. Phân loại Table Stakes, Satisfier và Differentiator.
3. Đánh dấu D/M/E dựa trên dữ liệu hoặc xác nhận trực tiếp với partner.
4. Chọn 3–4 khoảng trống có tác động lớn nhất thay vì cố xử lý tất cả.

Vùng tập trung của case Công Tâm gồm: MEC/Costing, issue lặp lại, integration giữa BCP và ITCP, early engagement và Finance business acumen.

### Relationship Strategy on a Page — RSOAP

Sau khi chẩn đoán, tôi nén chiến lược vào một trang gồm sáu ô. RSOAP là cầu nối giữa phân tích và triển khai:

| Thành phần RSOAP | Nội dung cần trả lời |
|---|---|
| **1. Diagnosing Quality** | Mức hiện tại, mức mục tiêu và các khoảng trống quan hệ lớn nhất là gì? |
| **2. Shared Vision** | Sau 6 tháng, hai bên cùng muốn tạo ra trạng thái nào? |
| **3. Relationship Characteristics** | Quan hệ mong muốn có đặc điểm và hành vi gì? |
| **4. Performance Measures** | Dùng chỉ số nào để biết quan hệ và kết quả Business đang tốt lên? |
| **5. Key Initiatives** | Những sáng kiến nào trực tiếp đóng khoảng trống? |
| **6. Operating Principles** | Hai bên cam kết làm việc với nhau theo nguyên tắc nào? |

**Shared Vision mẫu cho Công Tâm:** IT và Finance vận hành theo tinh thần “One Finance”, đưa quan hệ từ L2 lên L3 trong 6 tháng; SAP ổn định, nhanh và đáng tin; Costing dưới 3 giờ; 100% MEC đúng hạn; hai bên cùng triển khai improvement và automation để giảm workload.

**Relationship characteristics:** transparency, trust & respect, partnership và growth-oriented.

**Operating principles:**

- cùng chịu trách nhiệm về kết quả MEC;
- issue phải có owner, action, deadline và next update;
- không đóng việc chỉ vì đã trả lời ticket;
- issue lặp phải có root cause và preventive action trước kỳ MEC tiếp theo;
- weekly review và post-MEC review là lịch cố định, không bị hủy bởi ưu tiên ngắn hạn;
- quyết định dựa trên business impact và value, không chỉ dựa trên độ thuận tiện kỹ thuật.

### Chọn Key Initiatives

Từ RSOAP, tôi chọn bảy sáng kiến có liên kết trực tiếp với chẩn đoán:

1. **MEC Checklist & Tracking:** pre-MEC readiness, checklist và theo dõi từng kỳ.
2. **Recurring Finance–IT–AMS Meeting:** post-MEC review và weekly AMS performance review.
3. **Improvement/Automation:** mini-project chung để ổn định hệ thống và giảm Costing runtime.
4. **System Recovery Runbook:** scenario, recovery steps, owner, timeframe và rehearsal roadmap.
5. **Early Pain-point Discovery:** IT tham gia regular meeting của Finance để nghe vấn đề trước khi thành issue.
6. **Mini SOP/Guideline cho AMS:** hỗ trợ thành viên mới và củng cố end-to-end ownership.
7. **Culture & Behaviors:** One Finance, transparency, open feedback và no repeated issue.

Mỗi initiative phải trả lời được: **khoảng trống nào**, **owner nào**, **partner nào cùng tham gia**, **mốc nào**, **chỉ số nào** và **điều kiện hoàn thành là gì**.

## 4. Lập bản đồ quan hệ và chọn đúng partner

### Network Relationship Directory

Business Case ở cấp team chưa đủ. Quan hệ được tạo ra giữa những con người cụ thể, vì vậy tôi lập danh bạ mạng lưới với các cột:

| Trường | Cách ghi |
|---|---|
| Role/Title | Chức danh, không cần ghi tên cá nhân trong tài liệu chia sẻ rộng |
| Function | Finance, IT, AMS, Regional, Vendor… |
| Influence | Low, Medium, High, Very High |
| Relationship Quality | Weak, Moderate, Strong, Very Strong |
| Pain-point/Interest | Điều họ quan tâm hoặc chịu trách nhiệm |
| Decision Role | Decision maker, sponsor, owner, influencer, expert |
| Quadrant | Improve, Leverage, Maintain, Tolerate |

Không nên đánh giá influence chỉ theo cấp bậc. Một key user hoặc chuyên gia nghiệp vụ có thể ảnh hưởng lớn đến việc chấp nhận giải pháp dù không có chức danh quản lý.

### Value Mapping: Influence × Relationship Quality

Tôi đặt stakeholder lên ma trận hai chiều:

|  | Quan hệ Weak/Moderate | Quan hệ Strong/Very Strong |
|---|---|---|
| **Ảnh hưởng High/Very High** | **Improve** — ưu tiên đầu tư | **Leverage** — dùng làm sponsor, cầu nối hoặc người bảo trợ |
| **Ảnh hưởng Low/Medium** | **Tolerate** — theo dõi, không đầu tư quá mức | **Maintain** — duy trì quan hệ hiệu quả |

Trong case Công Tâm, bốn vai trò được ưu tiên là:

- Finance Manager — Operations & Costing: owner trực tiếp của pain-point Costing/MEC, thuộc nhóm **Improve**.
- Finance Director — Operations & Supply Chain Control: decision maker và có thể bảo trợ improvement, thuộc nhóm **Improve**.
- Finance Manager — Reporting: ảnh hưởng cao, là mô hình quan hệ tốt để nhân rộng, thuộc nhóm **Improve**.
- VP — Financial Controller: ảnh hưởng rất cao, quan hệ mạnh, nên **Leverage thành executive sponsor**.

Quy tắc chọn partner ưu tiên của tôi là: **ảnh hưởng cao + gắn trực tiếp với pain-point + có quyền quyết định hoặc khả năng bảo trợ + chất lượng quan hệ còn khoảng trống**.

### Partner Value Hierarchy cấp cá nhân

Cùng một kết quả mong muốn nhưng mỗi partner có cách nhìn khác nhau. Vì vậy, với từng partner, tôi ghi riêng:

- mục tiêu và áp lực của họ;
- kỳ vọng D/M/E;
- phong cách tiếp nhận thông tin;
- mức chi tiết họ cần;
- cách họ ra quyết định;
- người ảnh hưởng đến họ;
- sáng kiến phù hợp để cùng làm.

Ví dụ, Finance Manager phụ trách Costing cần war-room, bằng chứng xử lý và follow-up sát. Finance Director cần văn bản chốt, roadmap và business case của sáng kiến. VP cần dashboard ngắn, xu hướng, business outcome và đề xuất quyết định. Cùng một dữ liệu nhưng không thể dùng cùng một cách giao tiếp.

<div class="callout">
  <span>💡</span>
  <div><b>Nguyên tắc</b>Không ưu tiên partner vì “dễ làm việc”. Hãy ưu tiên người có ảnh hưởng lớn đến kết quả và thiết kế cách tiếp cận phù hợp với nhu cầu của họ.</div>
</div>

## 5. Viết Relationship Improvement Plan cho từng partner

### Cùng kỳ vọng, khác cách tiếp cận

Sau khi chọn partner, tôi không viết một kế hoạch chung cho tất cả. Mỗi kế hoạch cá nhân gồm sáu phần:

1. **Relationship Weaknesses:** điểm yếu hiện tại của quan hệ, viết bằng hành vi quan sát được.
2. **Relationship Importance:** tại sao người này quan trọng với Business Case.
3. **Unmet Expectations:** kỳ vọng nào đang ở mức D.
4. **Relationship Challenges:** rào cản về trust, phong cách, tần suất hoặc quyền quyết định.
5. **Improvement Strategy:** cách tiếp cận, nhịp giao tiếp và sáng kiến cùng làm.
6. **Needs Not Addressed:** phạm vi chưa ưu tiên để tránh mở rộng Business Case vô hạn.

Tôi bổ sung bốn trường triển khai:

- **Executive contact:** người bảo trợ hoặc cấp cần giữ nhịp.
- **Communication preference:** kênh, tần suất, mức chi tiết và dạng bằng chứng.
- **Special initiatives:** SMART goal cùng partner.
- **Allies:** người có thể tạo trust hoặc hỗ trợ thực thi.

### Mẫu kế hoạch cho Finance Manager — Operations & Costing

- **Weakness:** quan hệ thiên về complaint/escalation; IT chưa tham gia regular meeting; trust chưa cao.
- **Importance:** owner trực tiếp Costing/MEC, ảnh hưởng lớn đến kết quả và hình ảnh IT.
- **Unmet expectations:** MEC on-time, Costing dưới 3 giờ, issue lặp lại, BCP–ITCP và advisory value.
- **Strategy:** lead war-room khi có critical issue; co-create với Finance và AMS; xin tham gia meeting định kỳ; dùng checklist và bằng chứng step-by-step.
- **SMART actions:** pre-MEC checklist; post-MEC review; mini-project giảm Costing runtime; Top Repeated Issues Log.
- **Success evidence:** giảm escalation; issue có owner và deadline; Costing runtime giảm; partner chủ động mời IT tham gia sớm.

### Mẫu kế hoạch cho Finance Director

- Dùng roadmap, business impact, dependency và decision log.
- Chốt kỳ vọng bằng minutes hoặc văn bản để tránh thay đổi giữa các lần trao đổi.
- Mời làm đồng sponsor cho improvement/automation và recovery roadmap.
- Báo cáo tiến độ theo milestone, risk, benefit và quyết định cần hỗ trợ.

### Mẫu kế hoạch cho Finance Manager — Reporting

- Duy trì weekly hoặc periodic touchpoint.
- Dùng quan hệ này làm reference model cho MEC checklist, early engagement và post-MEC review.
- Kết nối các nhu cầu Reporting với Costing và Regional để tránh tối ưu cục bộ.
- Nâng từ “phối hợp tốt” lên “đồng kiến tạo”.

### Mẫu kế hoạch cho VP — Financial Controller

- Giao tiếp ở executive level: ngắn, có dashboard, xu hướng và đề xuất.
- Tập trung business outcome: MEC, Costing, risk, workload, compliance và value.
- Xin bảo trợ cho mini-project và tháo gỡ ưu tiên xuyên phòng ban.
- Không trình bày sâu technical trừ khi technical detail làm thay đổi quyết định.

**Một action tốt phải có dạng:**

> `[Ai]` thực hiện `[hành động]` trước `[thời điểm]`, cùng với `[partner]`, để cải thiện `[khoảng trống]`, đo bằng `[chỉ số]`.

Ví dụ: “IT Manager tổ chức post-MEC review trong hai ngày làm việc sau mỗi kỳ MEC, cùng Finance và AMS, để xử lý issue lặp lại; đo bằng tỷ lệ issue có root cause, owner, preventive action và số issue lặp qua hai kỳ.”

## 6. Triển khai: Evolve Culture và Roadmap 6 tháng

### Evolve Culture

Một Business Case BRM không bền nếu chỉ phụ thuộc vào case owner. Tôi dùng bốn nguyên tắc văn hóa:

- **One Finance:** IT, Finance và AMS cùng chịu trách nhiệm cho kết quả MEC.
- **Transparency:** owner, action, timeline, risk và next update phải rõ.
- **Open Feedback:** phản hồi hai chiều, nói sớm vấn đề và sửa hành vi tại thời điểm phát sinh.
- **No Repeated Issue:** không chấp nhận xử lý tạm lặp đi lặp lại; phải truy root cause và preventive action.

Ngôn ngữ cũng định hình hành vi. Một số chuyển đổi nên dùng hằng ngày:

- `stakeholder` → `partner`;
- `accountability` đơn phương → `shared ownership`;
- `align` → `converge` khi cần cùng đi đến một cách làm;
- `cost` → `value`;
- `single point of contact` → `single point of focus`;
- “AMS đang xử lý” → “Owner là ai, next update lúc nào, Business impact hiện tại là gì?”.

### Roadmap chi tiết: Level 2 → Level 3

Tôi chia 6 tháng thành ba phase thay vì triển khai tất cả cùng lúc.

| Giai đoạn | Mục tiêu | Việc chính | Dấu hiệu thành công |
|---|---|---|---|
| **Phase 0 — Evolve Culture** | Tạo ngôn ngữ và nguyên tắc chung | Shared Vision, One Finance, transparency, open feedback, no repeated issue | Hai bên thống nhất hành vi và nhịp làm việc |
| **Phase 1 — Stabilize** | Ổn định MEC và thiết lập ownership | Pre-MEC checklist, war-room, post-MEC review, weekly AMS governance, mini SOP | MEC đúng hạn; issue được follow-to-close; aging giảm |
| **Phase 2 — Improve & Automate** | Tạo value và tăng khả năng phục hồi | ≥2 sáng kiến, giảm Costing runtime, recovery runbook, BCP–ITCP roadmap | Costing dưới 3 giờ; sáng kiến go-live; runbook được duyệt và rehearsal |

### Scoreboard dùng chung

Scoreboard nên đủ ngắn để cập nhật đều đặn:

| Nhóm | Chỉ số |
|---|---|
| Business outcome | MEC on-time; Costing runtime; số giờ làm ngoài giờ liên quan |
| Service | SLA; ticket aging; số P1; thời gian phản hồi và phục hồi |
| Quality | Số repeat issue; tỷ lệ có root cause và preventive action |
| Relationship | Số regular meeting có IT tham gia; số escalation do thiếu status; pulse feedback |
| Value | Số improvement/automation; benefit đã xác nhận; tiến độ recovery roadmap |

Scoreboard không dùng để “chấm điểm Finance” hay “bảo vệ IT”. Nó là một **single source of truth** để hai bên cùng nhìn kết quả, thảo luận ưu tiên và ra quyết định.

### Operating rhythm cần khóa lịch

- **Hằng tuần:** AMS governance review — SLA, aging, top repeated issues, risk.
- **Trước MEC:** readiness review — checklist, dependency, owner, fallback.
- **Trong MEC:** war-room khi cần — cập nhật thật, không che issue, thống nhất next action.
- **Sau MEC:** review impact, root cause, solution và preventive action.
- **Hằng tháng:** relationship/scoreboard review với partner ưu tiên.
- **Hằng quý:** executive update, value review và recognition/storytelling.

Nếu một cuộc họp thường xuyên bị hủy, đó không chỉ là vấn đề lịch. Nó cho thấy operating principle chưa đủ mạnh hoặc cuộc họp chưa tạo đủ giá trị. Khi đó cần sửa agenda, dữ liệu đầu vào, quyền quyết định và output bắt buộc.

## 7. Leadership Actionable Plan và cách áp dụng lại

### Leadership Framework

Để biến RSOAP thành hành động, người dẫn dắt phải làm bốn việc:

1. **Establish a clear vision:** mô tả đích đến đủ rõ và jointly-owned.
2. **Share the vision:** làm mẫu, kể câu chuyện về giá trị và tạo sự tự nguyện tham gia.
3. **Provide method:** cung cấp checklist, scoreboard, SOP, quyền hạn và cách escalation.
4. **Coordinate conflicting interests:** cân bằng ưu tiên giữa Finance, IT, AMS, Regional và vendor.

Có ba đối tượng cần tác động đồng thời:

- **Bản thân:** thừa nhận điểm yếu, học business acumen và thay đổi cách giao tiếp trước.
- **IT/AMS:** reset hành vi từ ticket-driven sang ownership và value-driven.
- **Partner/Finance:** chuyển từ reactive–complaint–escalation sang transparency, early engagement và co-creation.

### Leadership Approach: Modeling, Rituals, Reinforcement

- **Modeling:** leader làm trước — nói thật rủi ro, own issue đến cùng, giao tiếp theo business value và không đổ lỗi.
- **Rituals:** duy trì weekly review, pre-MEC, war-room, post-MEC, scoreboard và executive cadence.
- **Reinforcement:** ghi nhận hành vi đúng; chỉnh hành vi sai ngay khi phát sinh; phân quyền đi cùng trách nhiệm.

Nếu chỉ truyền thông mà không có ritual, hành vi cũ sẽ quay lại. Nếu có ritual nhưng leader không làm mẫu, team sẽ xem đó là thủ tục. Nếu không reinforcement, nguyên tắc sẽ dần bị phá vỡ.

### Hai lộ trình chạy song song

**Lộ trình 1 — IT/AMS: Ownership → Value-driven**

1. Build trust và psychological safety.
2. Norm setting: issue phải có step, owner, deadline và escalation rule.
3. Weekly AMS governance và peer review.
4. Top Repeated Issues Log.
5. MEC scoreboard và war-room.
6. Ownership with authority theo module hoặc phạm vi.
7. Structured communication với next update rõ ràng.
8. Idea → Value qua mini improvement.
9. Recognition → Storytelling để nhân rộng hành vi tốt.

**Lộ trình 2 — Finance: Early Engagement → Co-creation**

1. Co-diagnosis và cùng xác nhận D/M/E.
2. Dùng chung MEC/relationship scoreboard.
3. Biến complaint thành item có owner, SLA và deadline.
4. IT tham gia sớm vào meeting nghiệp vụ phù hợp.
5. Post-MEC review chung.
6. Executive cadence với VP bằng ngôn ngữ value.
7. Mini-project cải tiến chung.
8. Co-design recovery/resilience và BCP–ITCP roadmap.
9. Ghi nhận partner qua storytelling.

### Những lỗi dễ gặp khi làm Business Case BRM

- **Bắt đầu từ giải pháp:** chọn automation hoặc meeting trước khi chẩn đoán expectation gap.
- **Đánh giá maturity bằng cảm tính:** không có hành vi và dữ liệu chứng minh L2 hay L3.
- **Lập stakeholder list nhưng không ưu tiên:** ai cũng quan trọng nên cuối cùng không ai được đầu tư đủ.
- **Dùng một cách giao tiếp cho mọi partner:** dashboard executive bị biến thành technical report dài.
- **Đo hoạt động thay vì kết quả:** đếm số meeting nhưng không đo MEC, repeat issue, escalation hoặc trust.
- **Giao ownership nhưng không giao authority:** owner vẫn phải chờ manager cho mọi quyết định.
- **Đóng ticket thay vì đóng impact:** kỹ thuật báo resolved nhưng người dùng vẫn chưa hoàn thành công việc.
- **Bỏ qua văn hóa:** quy trình mới tồn tại vài tuần rồi quay về cách làm cũ.

### Checklist tái sử dụng cho công ty khác

Khi áp dụng lại, tôi sẽ đi lần lượt qua checklist này:

- [ ] Xác định một quan hệ có ảnh hưởng rõ đến business outcome.
- [ ] Viết problem statement bằng ngôn ngữ Business.
- [ ] Chốt case owner, partner, quy trình và phạm vi.
- [ ] Đánh giá partnering mindset hiện tại.
- [ ] Xác định maturity level hiện tại, mục tiêu và thời hạn.
- [ ] Mô tả hành vi quan sát được ở mức mục tiêu.
- [ ] Lập Partner Value Hierarchy và đánh dấu D/M/E bằng minh chứng.
- [ ] Viết RSOAP một trang.
- [ ] Lập Network Relationship Directory.
- [ ] Chọn 3–5 partner ưu tiên bằng Influence × Relationship Quality.
- [ ] Viết improvement plan riêng cho từng partner.
- [ ] Chọn initiative gắn trực tiếp với expectation gap.
- [ ] Thiết kế scoreboard và operating rhythm.
- [ ] Chia roadmap thành stabilize, improve và co-create.
- [ ] Lãnh đạo bằng modeling, rituals và reinforcement.
- [ ] Review hằng tháng và điều chỉnh dựa trên dữ liệu cùng feedback của partner.

### Kết luận

Điểm tôi rút ra là **BRM Business Case không phải một bộ slide về mối quan hệ**. Đó là một chuỗi logic từ vấn đề kinh doanh đến hành vi, từ hành vi đến sáng kiến, từ sáng kiến đến chỉ số và nhịp vận hành. Giá trị của BRM xuất hiện khi partner tham gia sớm hơn, ownership rõ hơn, issue được xử lý tận gốc và hai bên cùng tạo ra kết quả mà một bên không thể tự làm.

Nếu phải bắt đầu nhỏ, tôi sẽ chọn một quy trình quan trọng, một nhóm partner ưu tiên và một chu kỳ 6 tháng. Làm tốt từ L2 lên L3 đã là một bước tiến có ý nghĩa; sau khi có độ tin cậy và kết quả thật, hành trình lên Trusted Advisor sẽ tự nhiên hơn.

Câu hỏi cuối cùng để tự kiểm tra là: **Trong mối quan hệ quan trọng nhất của mình hiện nay, tôi đang chỉ nhận yêu cầu, hay đã cùng partner sở hữu kết quả kinh doanh?**

<!--
Phần cuối bài (nút Chia sẻ LinkedIn, Facebook, Copy link, khung tác giả, bài trước/sau)
và Mục lục bên phải được layout tự thêm vào, không cần viết trong file này.
-->
