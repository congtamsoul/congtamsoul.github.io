---
layout: post
title: "Sau môn Enterprise Data Management: nhìn công việc sysadmin trong toàn cảnh dữ liệu"
seo_title: "Từ sysadmin đến Enterprise Data Management"
description: "Bài học về Enterprise Data Management qua góc nhìn System Administrator: data owner, data governance, DAMA-DMBOK, DCAM và quy trình cấp quyền thực tế."
date: 2026-12-03
author: "Tam Nguyen"
reading_time: 8
topic: career
thumb_label: "ENTERPRISE DATA"
image: /images/photo/57.jpg
tags:
  - Enterprise Data Management
  - Data Governance
  - DAMA-DMBOK
  - DCAM
  - Career
card_tags:
  - EDM
  - Career
summary: "Từ một ticket cấp quyền Share Folder, nhìn lại vai trò của IT trong toàn cảnh Data Management và hành trình chuyển sang tư duy tạo giá trị."
redirect_from:
  - /posts/tu-system-administrator-den-enterprise-data-management.html
---

Trước khi học môn **Enterprise Data Management (EDM)**, mình từng nghĩ công việc đang làm là Data Management chỉ vì nó có dữ liệu và cần quản lý: Share File, SMB, SharePoint, grant quyền theo từng request, backup và bảo vệ dữ liệu khỏi truy cập ngoài ý muốn.

Ở vị trí System Administrator, cách làm đó nhìn qua là hợp lý. Ticket xin quyền vào một folder được tạo ra, mình check approval, add người xin vào group phù hợp, rồi đóng ticket. Công việc đi qua vài bước ngắn, có ghi log, có owner hoặc approver theo quy trình và kết quả là người dùng truy cập được dữ liệu cần thiết.

Nhưng EDM đã mở ra một câu hỏi mà trước đó mình chưa từng thực sự dừng lại để hỏi:

**Ai có quyền quyết định ai được xem dữ liệu đó?**

> **Tóm tắt nhanh:** Enterprise Data Management không thay thế các việc kỹ thuật như phân quyền, lưu trữ hay backup. Nó đặt những việc đó vào toàn cảnh lớn hơn, giúp tổ chức xác định dữ liệu thuộc về ai, vì sao được dùng, ai chịu trách nhiệm và công nghệ phải phục vụ quyết định kinh doanh nào.

## Một ticket nhỏ và một bức tranh lớn

Câu hỏi nghe có vẻ đơn giản, nhưng câu trả lời trong thực tế không hẳn đơn giản. Approver có thể là manager của người xin quyền. Có thể là người tạo ra folder. Cũng có thể là một người đã giữ group lâu năm, hoặc không còn đúng vai trò hiện tại.

Trong nhiều môi trường, folder được tạo từ mấy năm trước. Người tạo đã nghỉ. Quyền được cấp theo từng request, nhóm cũ vẫn còn, nhóm mới được thêm vào, có lúc hai nhóm lại có quyền chồng chéo. Một người xin quyền được duyệt chỉ vì manager cấp dưới ký, trong khi không ai xác nhận manager đó có hiểu dữ liệu hay không.

Lúc đó, IT chỉ còn làm một công việc rất cụ thể: giữ chìa khóa cho một cái kho. Cái kho có thể chứa tài liệu quan trọng, thông tin nhân sự, dữ liệu khách hàng hoặc tài liệu tài chính, nhưng IT không chắc dữ liệu trong đó thuộc quy định nào, ai sở hữu, ai được quyết định và ai chịu trách nhiệm về chất lượng.

Chính chỗ này khiến mình thấy **Data Owner và Data Steward không phải là hai khái niệm chỉ để có trong slide**.

- **Data Owner** chịu trách nhiệm về việc dữ liệu được sử dụng đúng mục đích, được bảo vệ phù hợp và phải đưa ra quyết định liên quan đến dữ liệu thuộc phạm vi của mình.
- **Data Steward** có vai trò gần với hoạt động hàng ngày hơn: giúp duy trì chất lượng, ý nghĩa, phân loại, quyền truy cập và quy trình liên quan đến dữ liệu.

Khi không rõ role nào quyết định và role nào vận hành, incident rất dễ rơi vào trạng thái “ai cũng dính một chút, nhưng không ai xử lý đến cùng”. Cấp nhầm quyền, quyền thừa, quyền cũ không được thu hồi hoặc dữ liệu sai không có nguồn điều chỉnh đều có thể bắt đầu từ một quy trình nhỏ chưa ai đặt ra trách nhiệm rõ ràng.

## EDM thay đổi thứ tự suy nghĩ

Trước đây, mình thường nghe yêu cầu rồi suy ra công nghệ rất nhanh:

1. Cần dùng tool nào?
2. Viết script thế nào?
3. Tích hợp với hệ thống nào?
4. Cấp qua group hay assign trực tiếp?

Đó là tư duy kỹ thuật tự nhiên của dân hệ thống. Nó giúp việc triển khai nhanh và đúng bước, nhưng **chưa chắc giúp giải đúng vấn đề**.

EDM kéo mình lùi lại vài bước. Trước hết phải hiểu business đang muốn đạt điều gì và cần đưa ra những quyết định nào. Từ đó mới biết cần thông tin gì, thông tin ấy thuộc dữ liệu nào, dữ liệu ấy cần quản lý ra sao và cuối cùng công nghệ mới được chọn để hỗ trợ.

Nghe có vẻ hiển nhiên, nhưng lâu nay mình đã làm ngược khá nhiều mà không hay biết.

Một request cấp quyền chỉ là một đầu vào. Câu hỏi trước mắt không chỉ là “làm sao để người này truy cập được?”, mà còn có thể là:

- Người dùng cần dữ liệu để làm việc hay chỉ là để xem một lần?
- Dữ liệu thuộc loại gì và mức độ nhạy cảm ra sao?
- Ai là người có thẩm quyền phê duyệt?
- Quyền truy cập cần hết hạn hay review định kỳ?
- Khi người dùng chuyển team, quyền cũ có được thu hồi?
- Việc truy cập được ghi log và kiểm tra như thế nào?

Thứ tự suy nghĩ thay đổi không làm công việc kỹ thuật ít quan trọng hơn. Nó giúp công việc kỹ thuật trở thành một phần của quyết định đúng, thay vì chỉ là cách hoàn thành request nhanh nhất.

## Business case nhắc mình rằng “đi đủ” chưa chắc là “đi đúng”

Phần làm business case theo nhóm là phần vừa khó vừa đáng nhớ nhất.

Có lúc cả nhóm hì hục liệt kê đủ loại dữ liệu: hồ sơ nhân viên, dữ liệu bán hàng, dữ liệu tài chính, tài liệu vận hành, dữ liệu khách hàng. Khi liệt kê thì mọi thứ đều có vẻ cần thiết. Nhưng khi bị hỏi **từng loại dữ liệu này giúp business đạt quyết định hoặc outcome nào**, câu trả lời lại không rõ ràng.

Từ đó mới hiểu rằng một business case không nên bắt đầu bằng danh sách thứ muốn có. Nó nên bắt đầu bằng:

- Vấn đề hoặc cơ hội.
- Decision cần được hỗ trợ.
- Stakeholder liên quan.
- Dữ liệu hiện có và chưa có.
- Giá trị mong đợi.
- Chi phí, rủi ro và cách đo lường.

Một vài ý tưởng ban đầu bị loại bỏ không phải vì người đề xuất tệ hay dữ liệu đó vô dụng. Chỉ là dữ liệu chưa gắn rõ với một mục tiêu hoặc một quyết định cụ thể. Có trường hợp phải quay lại đào sâu: nói thế nào để business case kết nối được với lợi ích thực, chứ không chỉ mô tả công nghệ.

Từng phần nhìn riêng có thể đều ổn. Ghép lại mới phát hiện chỗ không khớp. Có buổi cả nhóm cãi nhau khá lâu chỉ để thống nhất một định nghĩa tưởng ai cũng hiểu. Nhưng chính mấy lần bị hỏi vặn và sửa đi sửa lại mới khiến bài học ngấm thật sự. Đọc slide giúp hiểu khái niệm nhanh, còn làm bài mới biết chỗ nào mình vẫn đang giả định thay vì suy luận.

## DAMA-DMBOK và DCAM là hai cách nhìn bổ sung

Trong EDM, hai tài liệu mình hay mở nhất là **DAMA-DMBOK** và **DCAM**.

Với mình, DMBOK giống một tấm bản đồ. Nó cho thấy Data Management gồm những vùng như:

- Data Governance.
- Data Architecture.
- Data Modeling and Design.
- Data Storage and Operations.
- Data Security.
- Data Quality.
- Metadata.
- Reference and Master Data.
- Data Integration.
- Document and Content Management.
- Data Warehousing and Business Intelligence.
- Data and Records Management.

Nhìn qua bánh xe DAMA, mấy việc mình làm hằng ngày như phân quyền, lưu trữ và backup chỉ là vài phần trong một hệ thống lớn hơn. Chúng không biến mất, nhưng không thể đại diện cho toàn bộ Data Management.

DCAM thì giống một cái thước. DCAM giúp đánh giá tổ chức đang đứng ở mức trưởng thành nào, năng lực nào đã tồn tại, năng lực nào còn thiếu, nên ưu tiên cải tiến phần nào và cần bằng chứng gì để chứng minh mức trưởng thành đó.

DMBOK và DCAM không phải hai tài liệu cạnh tranh. DMBOK giúp hiểu **cần quản lý những gì**, còn DCAM giúp hỏi **tổ chức đang làm đến đâu và phải cải thiện theo hướng nào**.

## Dữ liệu là tài sản, nhưng không giống tài sản hình thành

Mình thấy dữ liệu là một loại tài sản khá lạ.

Dùng bao nhiêu lần cũng không hao mòn. Một dataset có thể hỗ trợ nhiều báo cáo, ứng dụng và nhóm khác nhau mà không cần “mòn đi” như tài nguyên vật lý. Nhưng dữ liệu lại có thể trở nên cũ, sai hoặc bị hiểu sai nếu thiếu ngữ cảnh.

Xưa giờ tư duy của mình là giữ được càng nhiều càng an toàn. Nhiều nơi vẫn nghĩ thu thập, lưu trữ và backup là cách giữ tài sản an toàn nhất.

Sau EDM, mình hiểu giữ không đúng chỗ, không đúng thời hạn, không đúng người cũng là rủi ro. Dữ liệu cần:

- Được phân loại theo mức độ nhạy cảm.
- Được lưu trữ ở nơi phù hợp.
- Có retention và deletion phù hợp.
- Chỉ được truy cập bởi người cần biết.
- Có metadata để người dùng hiểu ý nghĩa và độ tin cậy.
- Có owner chịu trách nhiệm khi dữ liệu sai hoặc sử dụng ngoài mục đích.

Các quy định bảo vệ dữ liệu ngày càng chặt càng làm rõ rằng “giữ hết” không đồng nghĩa “quản lý tốt”.

Quyền truy cập còn ảnh hưởng trực tiếp tới chuyện AI. Khi triển khai các công cụ AI trong tổ chức, AI sẽ nhìn thấy những gì user được cấp quyền nhìn thấy.

Nếu nền phân quyền hỗn loạn, dữ liệu trùng lặp, owner không rõ hoặc folder chứa cả dữ liệu công khai lẫn dữ liệu nhạy cảm, AI không tự động dọn cho mình. AI chỉ làm cái lộn xộn đó lộ ra nhanh hơn.

Nên trước khi hỏi AI có thể làm được gì, tổ chức cần hỏi:

- Dữ liệu nào AI được phép sử dụng?
- Kết quả AI dựa trên dữ liệu nào?
- Dữ liệu đó có đáng tin không?
- Người dùng có đúng quyền để xem dữ liệu nguồn và output không?
- AI có tạo ra dữ liệu mới cần owner, retention và audit hay không?

Lúc đó mình mới thấy công việc của một System Administrator quan trọng hơn mình nghĩ. Không phải vì sysadmin biết hết mọi khía cạnh dữ liệu, mà vì nhiều quyết định về quyền truy cập, lưu trữ, audit và lifecycle đang nằm trên vai họ.

## Từ vận hành hệ thống sang tạo giá trị

Sau EDM, mình muốn dịch chuyển dần từ vai trò chỉ vận hành hệ thống sang vai trò hiểu business đang cần gì và dùng hiểu biết kỹ thuật để góp phần tạo ra giá trị.

Đây không nhất thiết là một bước nhảy nghề ngay lập tức. Với mình, nó là cách đặt câu hỏi khác trong công việc hiện tại:

- Ticket này phản ánh quy trình nào?
- Quyền nào nên là quyền truy cập chứ không phải trạng thái được giữ mãi mãi?
- Có nên review hay recertify không?
- Dữ liệu có owner rõ ràng không?
- Người dùng đang cần dữ liệu để quyết định hay chỉ cần truy cập theo thói quen?

Mình cũng hiểu là không cần chờ một dự án thật lớn mới bắt đầu. Có thể bắt đầu từ những quick win:

- Rà lại một Share Folder quan trọng.
- Xác định rõ Data Owner và các approver thực sự.
- Chuẩn hóa quy trình xin, duyệt và thu hồi quyền.
- Loại bỏ group hoặc quyền thừa.
- Ghi rõ mục đích lưu trữ và retention cho tài liệu.
- Kiểm tra xem quyền truy cập hiện tại có còn phù hợp sau mỗi thay đổi vai trò.

Những việc này có thể không nghe hoành tráng. Nhưng nếu làm đúng và có thể lặp lại, chúng giúp chứng minh Data Governance không chỉ tồn tại trong tài liệu. Governance bắt đầu từ việc biết dữ liệu thuộc ai, ai được xem, ai được quyết định và ai chịu trách nhiệm khi có sai sót.

## Kết luận

Cảm giác lớn nhất sau môn EDM không phải là đã biết hết Data Management. Ngược lại, mình bớt tin rằng công việc của mình là “giữ hệ thống chạy ổn” hoặc “đóng ticket nhanh” là đã thấy hết.

EDM giúp mình nhìn thấy mối quan hệ giữa business, quyết định, dữ liệu và công nghệ. Cũng giúp mình đặt câu hỏi trách nhiệm ngay từ những request nhỏ nhất.

Hành động tiếp theo với mình rất cụ thể: chọn một Share Folder quan trọng, xác định owner, rà quyền và đề xuất quy trình review. Nếu chỉ làm được một quick win, ít nhất đó là một phần của Data Governance đang chạy trong thực tế chứ không nằm trong slide.

Bạn đang giữ một phần nào của quy trình dữ liệu trong tổ chức mình, và phần đó có đang được nhìn dưới góc độ Owner, Steward hay chỉ còn là một request để hoàn thành?
