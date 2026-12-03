---
layout: post
title: "Thực hành EDM: từ một bài toán kinh doanh đến Data Requirement và Data Architecture"
seo_title: "Thực hành EDM: Business case đến Data Requirement"
description: "Cách mình triển khai business case môn Enterprise Data Management: đi từ mục tiêu kinh doanh, value stream, quyết định, thông tin đến data requirement và data architecture."
date: 2026-12-03
author: "Tam Nguyen"
reading_time: 12
topic: dx
thumb_label: "DATA MANAGEMENT"
image: /images/photo/60.jpg
tags:
  - Enterprise Data Management
  - DMBOK
  - Data Governance
  - Business Case
card_tags:
  - EDM
  - DMBOK
summary: "Ghi lại cách làm business case EDM: bắt đầu từ bài toán kinh doanh, rồi mới đi xuống dữ liệu, quy tắc chất lượng và kiến trúc dữ liệu."
redirect_from:
  - /posts/edm-business-case-tu-bai-toan-kinh-doanh-den-data-requirement.html
---

Khi học môn Enterprise Data Management (EDM), phần lý thuyết DMBOK với 11 knowledge area khá dễ đọc, nhưng đến lúc phải làm business case thì câu hỏi đầu tiên luôn là: *bắt đầu từ đâu?* Nhóm mình chọn một bài toán của **Công ty Công Tâm**, một doanh nghiệp vận tải liên tỉnh: xe chạy chiều về có khoảng 1/5 quãng đường là xe trống (nhóm ước tính 20%). Xe trống vẫn tốn dầu, lương tài xế, phí đường, nên chi phí mỗi đơn (CPO) bị đẩy lên. Bài này mình ghi lại *cách làm* từng bước, để sau này áp dụng cho chính công ty mình đang làm.

**Tóm tắt nhanh:** Đừng bắt đầu từ bảng dữ liệu. Hãy đi từ mục tiêu kinh doanh → value stream → business decision → information requirement → data requirement → data architecture. Cuối cùng chốt những việc cần duyệt để đi tiếp. Mỗi tầng trả lời một câu hỏi, và tầng sau phải truy được về tầng trước.

## Mạch tư duy: đi từ bài toán kinh doanh xuống dữ liệu

Bài trình bày của nhóm có 6 phần, và đây cũng là khung mình sẽ dùng lại cho mọi business case dữ liệu:

| # | Phần | Câu hỏi cần trả lời |
|---|------|---------------------|
| 1 | Business Context | Mục tiêu là gì, đo bằng chỉ số nào, định nghĩa thế nào? |
| 2 | Value Stream | Quy trình tạo giá trị gồm những bước nào? |
| 3 | Business Decision & Information Requirement | Ở mỗi bước ai quyết định gì, cần thông tin gì? |
| 4 | Data Requirement | Thông tin đó cần dữ liệu gì, quy tắc gì, ai chịu trách nhiệm? |
| 5 | Data Architecture | Dữ liệu tổ chức thành entity nào, chạy qua hệ thống nào? |
| 6 | Cần chốt để đi tiếp | Những gì phải được phê duyệt trước khi triển khai? |

Trước khi đi vào chi tiết, nhóm viết một slide **tóm tắt cho lãnh đạo** gồm 6 ô: vấn đề, cách phân tích, cần dữ liệu gì, hiện trạng cần xác nhận, đo kết quả thế nào và cần duyệt gì. Kết quả cuối: mục tiêu đề xuất là *giảm tỷ lệ km rỗng chiều về từ 20% xuống 18%*, cần 21 nhóm data requirement, xuống chi tiết là 28 entity, 231 attribute, trong đó 29 CDE (Critical Data Element) phải có DQ rule.

> **Mẹo:** Viết slide tóm tắt *sau cùng*, nhưng đặt nó *ở đầu*. Lãnh đạo chỉ cần đọc slide này là biết bạn xin gì.

## Bước 1: Business Context – chốt mục tiêu và định nghĩa dùng chung

### Biến mục tiêu chung thành yêu cầu đo được

Mục tiêu lớn là giảm CPO mà vẫn giao đúng hẹn. Từ đó nhóm rút ra một yêu cầu kinh doanh cụ thể: *ghép thêm hàng cho xe chạy chiều về trên tuyến liên tỉnh để giảm km chạy rỗng*. Kèm theo là 3 tiêu chí thành công:

1. **Ghép đúng** – không có lần giữ chỗ nào sai điều kiện; tỷ lệ giao đúng hẹn không thấp hơn hiện nay.
2. **Đo được mức giảm** – đo cùng một định nghĩa, ước lượng tác động bằng chênh lệch giữa nhóm pilot và nhóm đối chứng.
3. **Quy ra CPO** – giai đoạn pilot ước tính theo định mức, giai đoạn 2 mới đối soát chi phí thực.

### Viết định nghĩa dùng chung cho cả công ty

Đây là phần mình thấy quan trọng nhất (thuộc *Data Governance* trong DMBOK). Nếu không thống nhất định nghĩa, mỗi phòng sẽ ra một con số khác nhau:

| Thuật ngữ | Định nghĩa |
|-----------|-----------|
| Tuyến thiếu hàng | Dự báo chiều về còn trống từ 30% sức chở; từ 40% thì ưu tiên gọi trước |
| Xe chạy rỗng | Chở dưới 10% sức chở (đề xuất, chờ duyệt) |
| Xe chạy non tải | Chở từ 10% đến dưới 50%; theo dõi riêng |
| Đủ dữ liệu để công bố | Có dữ liệu cho 95% quãng đường toàn tuyến và 90% ở mỗi hub |

Thêm hai quy ước nhỏ nhưng quyết định độ tin cậy: *sức chở* tính theo kg hoặc m³, cái nào đầy trước thì lấy cái đó; *đoạn nào thiếu lượt quét* thì không xếp loại rỗng hay đầy, chỉ ghi nhận là thiếu dữ liệu.

### Chọn một chỉ số chính, một điều kiện công bố, ba chỉ số báo sớm

Theo góc nhìn *Data Warehousing & BI*, nhóm thiết kế cây KPI gọn:

- **Chỉ số chính:** Tỷ lệ km rỗng = km chạy rỗng / km chiều về đã biết xe chở bao nhiêu.
- **Điều kiện công bố:** chỉ công bố khi độ phủ dữ liệu đạt ngưỡng 95% / 90%.
- **Ba chỉ số báo sớm:** cơ hội đủ dữ liệu, cơ hội chuyển thành nhu cầu, hàng thực chở truy được về cơ hội.

### Định nghĩa đơn vị đo ở mức dữ liệu

Cuối phần này, nhóm xác định *km chiều về được tính theo từng đoạn có tải không đổi* (Data Modeling & Design). Một chặng giữa hai điểm dừng có thể gồm nhiều đoạn tải. Tải của mỗi đoạn = tải mở đầu + tải xếp − tải dỡ đến đầu đoạn; km thực lấy từ GPS.

> **Bài học:** Nếu đơn vị đo chưa rõ đến mức "một dòng dữ liệu là gì" thì KPI sẽ không bao giờ đo được.

## Bước 2: Value Stream – 5 stage, mỗi stage một quyết định

Value stream "lấp hàng chiều về" bắt đầu khi *dự báo tuần tới có tuyến chiều về thiếu hàng* và kết thúc khi *ít km rỗng, CPO thấp hơn, khách có chỗ đúng hẹn*. Mỗi stage gắn với một business capability, một value item và một business decision:

| Value stage | Business capability | Business decision |
|-------------|--------------------|-------------------|
| 1. Tìm tuyến thiếu hàng | Hoạch định tuyến; Dự báo thiếu tải | Tuần tới tuyến nào thiếu hàng đủ để báo Sales? Ưu tiên tuyến nào? |
| 2. Tìm hàng chiều về | Quản lý cơ hội khách B2B | Gọi khách nào, lô hàng nào để lấp tuyến thiếu? |
| 3. Ghép hàng, giữ chỗ | Lập kế hoạch tải và ghép hàng | Kiện nào lên chuyến nào, giữ bao nhiêu chỗ? |
| 4. Cho xe chạy | Vận hành hub; Vận hành đội xe | Xe có được xuất phát với lượng hàng này không? |
| 5. Đo kết quả, quy ra tiền | Quản trị hiệu quả và chi phí | Đã đạt mục tiêu chưa? Có mở rộng sang vùng khác không? |

> **Nguyên tắc:** Bước cuối của value stream luôn là *đo kết quả bằng tiền*, để quay lại kiểm tra mục tiêu ban đầu.

## Bước 3: Business Decision & Information Requirement

### Xác định ai quyết, quyết lúc nào

Mỗi quyết định phải có người chịu trách nhiệm và thời điểm cụ thể. Ví dụ: Trưởng Kế hoạch quyết danh sách tuyến thiếu hàng *trước 12:00 thứ Năm*; Sales tìm hàng *thứ Sáu đến thứ Ba*; Điều phối ghép hàng *mỗi ngày trước giờ xe rời hub*; kết quả được công bố *thứ Hai hằng tuần* và Data Governance Council xem xét, Ban điều hành quyết mở rộng.

### Mỗi quyết định cần thông tin gì, thiếu thì hỏng ở đâu

Bảng information requirement có 4 cột: *Value stage → Information Requirement → Thiếu thì sao → Data Need (DRQ)*. Cột "thiếu thì sao" là cách nhanh nhất để thuyết phục lãnh đạo đầu tư vào dữ liệu. Ví dụ:

- Thiếu mã điểm, tuyến, chiều thống nhất → không xác định được chiều về, chuỗi khóa đứt ở mọi bước; Sales gọi đại trà, bỏ sót tuyến thiếu nhiều nhất.
- Thiếu thông tin cơ hội đầy đủ → cơ hội không ghép được, không đo được Sales tìm hàng hiệu quả không.
- Thiếu tải mở đầu, quét xếp/dỡ → quá tải hoặc trễ hàng do ghép sai điều kiện.
- Thiếu km GPS, độ phủ, baseline, chi phí → không chứng minh được mục tiêu giảm km rỗng, không quy được ra CPO.

## Bước 4: Data Requirement – đi từ quyết định xuống data element

### Tổng quan và cách đánh mã

Kết quả phần này: **21 data requirement (DRQ)**, **115 detailed requirement** (93 cái bắt buộc cho pilot), **25 business rule**; 19 DRQ ưu tiên P1 và 2 DRQ ưu tiên P2. Mỗi DRQ có **7 thành phần**: thuộc tính, chất lượng, trách nhiệm, metadata, quyền truy cập, tích hợp và bảo mật.

### Template một trang cho mỗi value stage

Với mỗi stage (S01–S05), nhóm dùng cùng một bố cục 5 khối. Đây là template mình sẽ tái sử dụng:

1. **Business Decision** – câu hỏi cần trả lời, ai quyết, khi nào.
2. **Data Requirement** – danh sách DRQ phục vụ quyết định đó.
3. **Business Rule** – quy tắc nghiệp vụ có mã (BRL-xx).
4. **Dữ liệu trọng yếu** – entity (ENxx) và các trường khóa.
5. **Nghiệm thu** – các ca kiểm thử *phải bị chặn hoặc phát hiện*.

Dưới cùng là dải luồng dữ liệu (Fxx) cho biết dữ liệu chạy từ hệ thống nào sang hệ thống nào.

### Ví dụ: S03 – Kiện này có đủ điều kiện giữ chỗ không?

- **Business Decision:** Kiện nào được giữ chỗ trên chặng nào? Điều phối quyết trước giờ xe rời hub.
- **Data Requirement:** DRQ05 (kiện ở đúng hub, đã sẵn sàng, có số đo thực), DRQ06 (chặng còn bao nhiêu kg/m³, ETA), DRQ07 (ghi giữ chỗ và kết quả kiểm tra), DRQ04 (hạn giao cam kết), DRQ20 (mã lý do khi hủy – P2).
- **Business Rule:** BRL-07 chỉ giữ chỗ cho kiện đã có mặt và đã cân đo; BRL-08 chặn khi vượt kg hoặc m³, trễ hạn hoặc trùng giữ chỗ; BRL-09 giữ chỗ là tải kế hoạch, tải thực lấy từ sự kiện xếp/dỡ.
- **Nghiệm thu:** 6 ca phải bị chặn – kiện chưa sẵn sàng, vượt kg/m³, trễ hạn giao, thiếu ETA hoặc hạn giao, trùng giữ chỗ, hai yêu cầu cùng nhắm phần tải cuối.
- **Luồng:** F6 PMS cấp dữ liệu kiện cho TMS → F7 TMS ghi nhận và đồng bộ kết quả giữ chỗ.

Các stage còn lại làm tương tự: S01 (dự báo thiếu tải, chạy lại cùng snapshot phải ra cùng kết quả), S02 (cơ hội đủ 4 nhóm thông tin, một khách một mã giữa CRM và PMS), S04 (sự kiện xếp dỡ không sửa, không xóa; đoạn thiếu GPS không được tự điền), S05 (đoạn thiếu scan không được xếp trạng thái, baseline không đổi sau khi chốt).

> **Mẹo:** Viết phần *Nghiệm thu* dưới dạng "các ca phải bị chặn". Cách này biến yêu cầu dữ liệu thành test case mà đội IT có thể làm ngay.

### Phân tích 7 thành phần cho từng DRQ

Ba bảng phân tích 21 DRQ chia theo nhóm: (1) ghép hàng và dữ liệu đầu vào, (2) dự báo, cơ hội và tải thực, (3) đo lường và bảo vệ dữ liệu. Mỗi dòng trả lời đủ 7 câu hỏi:

| Thành phần | Câu hỏi | Ví dụ (DRQ07 – Giữ chỗ đúng điều kiện) |
|-----------|---------|------------------------------------|
| Attribute | Cần trường nào? | Mã giữ chỗ, mã kiện, mã chặng, kết quả kiểm tra |
| Quality | Ngưỡng chất lượng? | 0 giữ chỗ vi phạm điều kiện |
| Owner / Steward | Ai sở hữu, ai chăm sóc? | Vận hành / Điều độ vận tải |
| Metadata | Lưu lịch sử thế nào? | Lưu mọi phiên bản giữ chỗ |
| Permission | Ai ghi, ai xem? | Ghi: Điều phối; Xem: Kế hoạch, Hub, Kỹ thuật dữ liệu |
| Integration | Đi qua hệ thống nào? | TMS đồng bộ kết quả về PMS (≤ 60 giây, đề xuất) |
| Security | Phân loại bảo mật? | Nội bộ, phân quyền và ghi log |

Phụ lục có một trang đi sâu cho DRQ03 (cơ hội đủ thông tin để ghép) với 19 attribute, đánh dấu CDE bằng chữ đỏ, và ghi rõ bảo mật: liên hệ khách là PII, Sales chỉ thấy khách mình phụ trách, ghi nhật ký truy cập, mã hóa khi lưu và truyền.

## Bước 5: Data Architecture – từ requirement xuống entity và luồng dữ liệu

### Gom thành 28 entity theo 5 nhóm

Từ 21 DRQ, nhóm mô hình hóa thành **28 entity, 231 attribute** (187 bắt buộc), **29 CDE** và **28 quy tắc DQ**, chia thành 5 nhóm: Mạng lưới và chiều về; Nhu cầu và cơ hội; Kiện và giữ chỗ; Bằng chứng hàng trên xe; Đo lường và chi phí. Các entity như dự báo, đoạn tải, lần tính, KPI, baseline, CPO được đánh dấu là *số liệu tính ra từ dữ liệu gốc, không nhập tay*.

### Vẽ quan hệ và so sánh As-Is → To-Be

Sau sơ đồ quan hệ entity, nhóm làm mô hình logical **As-Is → To-Be** cho 28 bảng:

- **Có sẵn – 3 bảng:** Khách hàng B2B (CRM), Vận đơn (PMS), Kiện trong bao (PMS).
- **Bổ sung – 10 bảng:** đã có nhưng thiếu khóa hoặc trường, ví dụ Nhu cầu thiếu OpportunityID; Kiện thiếu m³ đo thực; Sự kiện xếp dỡ còn bị ghi đè.
- **Tạo mới – 15 bảng:** dồn ở stage 5 và danh mục dùng chung; cơ hội và giữ chỗ hôm nay nằm ở Excel, Zalo hoặc chưa có.

Cách phân loại này giúp ước lượng effort rất nhanh: biết ngay phần nào chỉ cần sửa, phần nào phải xây mới.

### Data Flow Matrix và Data Dependencies

- **Data Flow Matrix (CRUD):** đọc theo cột để biết capability cần dữ liệu gì, đọc theo dòng để biết entity do ai tạo, ai dùng. Chữ **C** cho biết nơi tạo bản ghi, đối chiếu với nguồn có thẩm quyền và Data Owner. Entity dùng chung nhiều nhất (Điểm mạng lưới, Tuyến và quy tắc chiều, Phương tiện) chính là *ứng viên master data, reference data*.
- **Data dependencies:** capability nào cần dữ liệu của capability nào, để thấy điểm nghẽn nếu một nguồn chậm hoặc sai.

### Luồng tích hợp hôm nay và sau khi làm

Phần Data Integration mô tả dữ liệu chạy qua 8 bước xử lý và 4 thay đổi chính:

1. **Ghi cơ hội vào CRM** – thay Excel và Zalo bằng mẫu bắt buộc 4 thông tin; khi khách chốt, đơn mang mã cơ hội sang PMS.
2. **Giữ chỗ trên TMS** – hệ thống tự chặn khi quá tải, trễ hạn hoặc trùng, thay cho ghép qua điện thoại.
3. **Quét bao không sửa đè** – quét sai thì thêm bản sửa, không ghi đè bản cũ.
4. **Danh mục dùng chung** – một nơi gốc cho mã điểm, mã khách, giá chiều về, mã lý do, lịch mùa vụ.

## Bước 6: Năm việc cần chốt trước khi đi tiếp

Business case không kết thúc bằng "xin tiền" mà bằng danh sách quyết định cần duyệt, mỗi việc có lý do, người chịu trách nhiệm và hạn:

| # | Cần chốt | Vì sao | Ai | Hạn |
|---|----------|--------|----|-----|
| 1 | Ai quyết ở bước ghép hàng và cho xe chạy | Quyết định không có người chịu thì dữ liệu cũng không có người chịu | Khối vận hành | Ngày 15 |
| 2 | Quy định chiều về và ngưỡng xe rỗng < 10% | Chưa có quy định thì không đo được km rỗng | Data Governance Council; Khai thác | Ngày 30 |
| 3 | Đo đủ 8 tuần baseline, chốt T0 trước pilot | 20% mới là ước tính | Kế hoạch | Ngày 90: rà sẵn sàng |
| 4 | Xác nhận độ phủ lượt quét, GPS, mẫu số KPI | Cần tách thiếu GPS với thiếu bằng chứng tải | Khai thác | Ngày 30 |
| 5 | Xác nhận dữ liệu tại hub pilot và khảo sát hiện trạng | Kiểm mẫu kiện có kg/m³ đo thực | Các phòng | Ngày 30 |

## Những lỗi mình đã gặp

- **Lỗi 1 — Nhảy thẳng vào bảng dữ liệu.** Ban đầu nhóm liệt kê bảng và trường trước, rồi không trả lời được "dữ liệu này phục vụ quyết định nào". Cách sửa: luôn đi từ value stream → decision → information → data, mỗi DRQ phải chỉ ra stage nó phục vụ.
- **Lỗi 2 — Định nghĩa mơ hồ.** "Xe rỗng" lúc đầu không có ngưỡng, "sức chở" không rõ kg hay m³. Cách sửa: viết bảng định nghĩa dùng chung ngay ở phần Business Context và đưa vào danh sách cần Data Governance Council duyệt.
- **Lỗi 3 — Coi số ước tính là baseline.** Con số 20% km rỗng chỉ là ước tính từ khảo sát. Cách phòng: ghi rõ "ước tính", đặt điều kiện đo đủ 8 tuần baseline hợp lệ và chốt T0 trước khi công bố mục tiêu.

## Kết luận

Điều lớn nhất mình rút ra từ môn EDM là *dữ liệu chỉ có giá trị khi gắn với một quyết định kinh doanh cụ thể*. Khung 6 bước ở trên giúp mọi yêu cầu dữ liệu đều truy được về mục tiêu, có người sở hữu, có quy tắc chất lượng và có cách nghiệm thu. Nếu bạn đang muốn bắt đầu quản trị dữ liệu ở công ty mình, hãy thử chọn **một chỉ số kinh doanh** đang gây tranh cãi, vẽ value stream của nó và viết bảng định nghĩa dùng chung trước, mọi thứ khác sẽ rõ dần từ đó.

Còn bạn, ở công ty bạn có chỉ số nào mà mỗi phòng ban đang tính ra một con số khác nhau không? Chia sẻ ở phần bình luận để mình cùng trao đổi nhé.
