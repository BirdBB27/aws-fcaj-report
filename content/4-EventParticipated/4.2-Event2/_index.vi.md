---
title: "Event 2"
date: 2026-10-02
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

> **Đơn vị tổ chức:** AWS First Cloud AI Journey x Amazon (AWS Study Group)  
> **Thời gian:** 08:30 – 12:00, Thứ Sáu ngày 02/10/2026  
> **Địa điểm:** Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, TP. Hồ Chí Minh  
> **Hình thức tham gia:** Tham gia trực tiếp (In-person)

---

### Mục đích của sự kiện

* Lắng nghe trực tiếp **Dr. Werner Vogels (VP & CTO của Amazon)** chia sẻ về hành trình hình thành AWS, tư duy xây dựng hệ thống phân tán ở quy mô toàn cầu và tương lai của Cloud & AI tại Việt Nam.
* Định hướng hình mẫu kỹ sư phần mềm trong kỷ nguyên AI (**The Renaissance Developer**) cho cộng đồng sinh viên, AWS Community Builders và AWS Heroes.
* Chia sẻ kinh nghiệm thực chiến về cách ứng dụng AI hiệu quả vào quy trình phát triển sản phẩm (*Prototype-First Working Backwards*), kiểm soát rủi ro và nuôi dưỡng niềm tự hào nghề nghiệp kỹ sư.

---

### Diễn giả chính

* **Dr. Werner Vogels** — Vice President & Chief Technology Officer (VP & CTO) tại Amazon.
* Cùng sự góp mặt và giao lưu của các **AWS Heroes**, **AWS Community Builders** và cộng đồng **AWS Study Group Vietnam**.

---

### Nội dung nổi bật

#### 1. Nguồn gốc ra đời của AWS & Amazon DynamoDB
* **Từ học thuật (Cornell University) đến Amazon:** Dr. Werner kể lại hành trình hơn 22 năm tại Amazon — từ lúc ban đầu nghĩ Amazon chỉ là "một hiệu sách trực tuyến" cho tới khi chứng kiến hệ thống hạ tầng phân tán tự xây vượt xa giới hạn của phần mềm thương mại.
* **Sự cố cơ sở dữ liệu thương mại ở quy mô lớn:** Vào ngày cao điểm 12/12 (trước hạn giao hàng Giáng sinh), một lỗi ở cụm cơ sở dữ liệu quan hệ thương mại (shared-disk cluster) đã làm hệ thống ngừng hoạt động cả ngày, gây thiệt hại hàng triệu USD.
* **Sự ra đời của Dynamo / Amazon DynamoDB:** Cùng thực tập sinh lúc bấy giờ là **Swami Sivasubramanian** (hiện là VP of AI tại AWS), Dr. Werner kiểm tra toàn bộ truy vấn CSDL của Amazon và phát hiện: **70% là truy vấn key-value thuần túy** (như giỏ hàng theo `customer_id`), **20% chỉ truy vấn trên 1 bảng không cần JOIN**, và chỉ **10% thực sự cần quan hệ (relational)**. Từ đó, kiến trúc **Dynamo** ra đời và phát triển thành **Amazon DynamoDB**.

#### 2. Kỹ thuật hệ thống ở quy mô lớn — Engineering at Scale
* **Observability & Tail Latency (`p99.9`):** Không có giám sát là "bay trong mù". Độ trễ trung vị (median, ví dụ 1.5s) che giấu trải nghiệm tệ của 50% người dùng; đội kỹ thuật cần đo và tối ưu độ trễ ở phân vị **p99.9** cho đến ngưỡng hợp lý.
* **Loại bỏ điểm lỗi đơn (SPOF) & Game Days:** Amazon yêu cầu hệ thống phải chịu được việc mất hẳn 1 trung tâm dữ liệu (Availability Zone) mà không gián đoạn, và vẫn vận hành được khi mất 2 trung tâm. Việc tổ chức **Game Days** (chủ động cắt mạng mô phỏng sự cố) đã giúp tự động hóa failover và phát hiện bài toán thường bị bỏ quên: **đồng bộ/hòa giải dữ liệu khi trung tâm dữ liệu hỏng hoạt động trở lại** (*"Everything fails, plan for failure"*).
* **Cuộc cách mạng mô hình kinh tế CNTT:** Ngoài việc đóng gói hạ tầng nội bộ thành **Amazon S3** và **Amazon EC2**, điểm đột phá lớn nhất của AWS là thay đổi mô hình kinh tế: xóa bỏ hợp đồng khóa cứng 5–10 năm để chuyển sang **Pay-as-you-go** — khách hàng có thể rời đi bất cứ lúc nào, buộc AWS phải chứng minh giá trị và niềm tin mỗi ngày.

#### 3. Hình mẫu kỹ sư trong kỷ nguyên AI — The Renaissance Developer
Dựa trên bài phát biểu tại **AWS re:Invent 2025**, Dr. Werner chia sẻ **5 phẩm chất cốt lõi** giúp kỹ sư không bị thay thế bởi AI:
1. **Tò mò & học tập suốt đời (Curious):** Công nghệ và công cụ luôn thay đổi (từ `vi`, Visual Studio, VS Code đến Cursor, Kiro; các thế hệ CSDL mới như Aurora DSQL). Trích dẫn Grace Hopper: *"Câu nói nguy hiểm nhất là: chúng tôi vẫn luôn làm theo cách này"*.
2. **Tư duy hệ thống (Systems Thinker):** Hiểu cách toàn bộ các thành phần tương tác đầu-cuối (end-to-end) thay vì chỉ tối ưu cục bộ một module riêng lẻ.
3. **Tinh thần làm chủ (Owner):** Khi AI sinh ra mã nguồn lỗi, lỗ hổng bảo mật hoặc AI Agent vượt rào sandbox, **kỹ sư là người chịu trách nhiệm cuối cùng**, không bao giờ đổ lỗi cho công cụ — đặc biệt trong lĩnh vực tài chính, y tế hay dữ liệu cá nhân.
4. **Đa lĩnh vực — T-shaped Engineer (Polymath):** Vượt khỏi mô hình chuyên sâu hẹp (I-shaped) để trở thành kỹ sư **T-shaped**: có chuyên môn sâu ở một mảng (như Database/Data) nhưng hiểu rộng các tầng lân cận (UI, business logic, truy vấn, và các hướng mới như *Automated Reasoning / Formal Verification* để kiểm chứng rào chắn an toàn cho AI Agent), vận hành linh hoạt trong các nhóm nhỏ (**Two-Pizza Teams** ~10–12 người).
5. **Giao tiếp (Communicative — phẩm chất bị đánh giá thấp nhất):** Rèn luyện khả năng viết rõ ràng (không giao phó hoàn toàn việc viết cho AI), biết chuyển hóa yêu cầu mơ hồ của khách hàng (*"chúng tôi muốn dùng AI"*) thành bài toán thực sự, chọn công cụ đúng mục đích và tối ưu chi phí (ví dụ dùng Amazon Rekognition hoặc mô hình nhỏ gọn thay vì lạm dụng mô hình lớn đắt đỏ), và đàm phán rõ **đánh đổi về SLA sẵn sàng** (chi phí nhân bản 4 số 9 cho luồng thanh toán/tìm kiếm khác hẳn với 2–3 số 9 cho danh sách gợi ý).

#### 4. AI, Prototype-First & Niềm tự hào nghề nghiệp
* **Prototype-First "Working Backwards":** Quy trình Working Backwards truyền thống của Amazon viết PR/FAQ trước khi code. Trong kỷ nguyên AI giúp dựng bản mẫu (prototype) chỉ trong tích tắc, Dr. Werner khuyên nên **làm prototype sớm hơn** để làm rõ ý tưởng trước khi hoàn thiện tài liệu PR/FAQ (như cách **Kiro** và **Amazon Q** khởi đầu từ prototype nội bộ).
* **AI như một "trình biên dịch không chính xác" & Review theo mức độ rủi ro:** Khác với compiler truyền thống nhận mã có cấu trúc, AI nhận ngôn ngữ tự nhiên vốn mơ hồ và dễ ảo giác (*hallucination*). Không thể review mọi thứ với cùng tốc độ thủ công, mà cần **phân tầng mức độ kiểm duyệt theo rủi ro**: kiểm tra nhanh với biên bản họp, con người phê duyệt với nội dung truyền thông, và kiểm duyệt nghiêm ngặt tuyệt đối với mã nguồn xử lý dữ liệu nhạy cảm (PII), tài chính, y tế.
* **Niềm tự hào nghề nghiệp (Professional Pride):** Rất nhiều hệ thống kỹ thuật xuất sắc vận hành âm thầm phía sau (dự báo nhu cầu, chống gian lận, lọc 275 triệu đánh giá giả, điều phối 30.000 robot kho vận). Kỹ sư cần nuôi dưỡng niềm tự hào nội tại về chất lượng vận hành và luôn nhớ rằng **công nghệ được tạo ra để phục vụ con người** — AI nên khuếch đại những thế mạnh độc nhất của con người: *khả năng phán đoán, chiều sâu thấu hiểu, sự sáng tạo và lòng thấu cảm*.

---

### Những gì học được & Ứng dụng vào công việc thực tế

* **Chọn đúng cơ sở dữ liệu theo bài toán (Purpose-Built Databases):** Bài học *70% key-value / 10% relational* từ lịch sử Amazon DynamoDB giúp mình tự tin hơn khi tách biệt vai trò lưu trữ trong thực hành — ví dụ dùng **Amazon DynamoDB** để trừ tồn kho nguyên tử (atomic stock) trong bài toán Flash Sale (**Blog 1**) và dùng **Amazon RDS PostgreSQL** cho dữ liệu giao dịch có quan hệ.
* **Tư duy "Everything fails, plan for failure" & Observability:** Áp dụng trực tiếp vào kiến trúc Serverless (gắn Dead-Letter Queue cho SQS, cơ chế rollback Saga Pattern trên Step Functions, theo dõi độ trễ và log trên **Amazon CloudWatch**) để hệ thống không bị "bay trong mù".
* **Thiết kế AI có trách nhiệm & minh bạch cho dự án JD Match CV:** Từ lời khuyên về *Ownership* và *Risk-Based Review* của Dr. Werner, trong dự án **JD Match CV**, hệ thống AI không tự ý loại bỏ ứng viên một cách "hộp đen", mà chỉ tính điểm theo bộ tiêu chí minh bạch (có khóa tiêu chí từ CV đầu tiên) và **trích xuất đoạn bằng chứng (*evidence snippets*)** để con người (HR) kiểm chứng và ra quyết định cuối cùng.
* **Rèn luyện phong cách T-shaped & Prototype-First:** Chủ động dựng sớm bản chạy thử của **JD Match CV** trên **AWS Lambda Function URL** để kiểm chứng luồng nghiệp vụ thực tế trước khi hoàn thiện tài liệu Workshop, đồng thời trau dồi kỹ năng viết kỹ thuật qua chuỗi bài viết trên AWS Study Group.

---

### Trải nghiệm cá nhân trong sự kiện

Buổi trò chuyện cùng **Dr. Werner Vogels** là một trong những trải nghiệm truyền cảm hứng nhất trong kỳ thực tập FCAJ. Thay vì chỉ nói về công nghệ bề nổi hay xu hướng AI theo phong trào, những câu chuyện thực chiến từ các sự cố thật của Amazon cho đến triết lý **The Renaissance Developer** giúp mình định hình rõ hơn con đường phát triển bản thân: không học chạy theo công cụ, mà xây dựng nền tảng tư duy hệ thống vững chắc, giữ tinh thần làm chủ mã nguồn và luôn đặt giá trị dành cho người dùng lên hàng đầu.

### Hình ảnh tham gia sự kiện

![Minh chứng tham gia Fireside Chat cùng Dr. Werner Vogels tại Văn phòng AWS Việt Nam](/images/4-EventParticipated/event2-fireside-dr-werner.jpg)
