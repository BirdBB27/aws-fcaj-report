---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: “First Cloud AI Journey: Weekly Meet Up 24/10”

> **Đơn vị tổ chức:** AWS First Cloud AI Journey (FCAJ) / AWS Study Group  
> **Thời gian:** 09:00 – 12:00, Thứ Bảy ngày 24/10/2026  
> **Địa điểm:** Văn phòng AWS Việt Nam, Tầng 26, Tòa nhà Bitexco Financial Tower, số 02 đường Hải Triều, TP. Hồ Chí Minh  
> **Hình thức tham gia:** Tham gia trực tiếp (In-person)

---

### Mục đích của sự kiện

* Giao lưu kỹ thuật hàng tuần trong cộng đồng **First Cloud AI Journey (FCAJ)** và các câu lạc bộ sinh viên AWS tại TP. Hồ Chí Minh.
* Tiếp cận chuỗi 5 chuyên đề thực chiến trải dài từ **Voice-AI Contact Center tiếng Việt trên AWS**, quản trị tài nguyên đa tài khoản với **AWS RAM**, kiểm thử bảo mật tự động với **AWS Security Agent**, đến xây dựng hệ thống AI Agent production-ready cùng **Amazon Bedrock AgentCore** và **Kiro**.
* Trao đổi trực tiếp kinh nghiệm triển khai thực tế, tối ưu chi phí và bảo mật cùng các kỹ sư doanh nghiệp (Revve AI, Steel Solution, ACB) và các AWS Student Club Leaders.

---

### Danh sách diễn giả

* **Kiệt Trần** — AI Engineer, Revve AI
* **Anh Long** — Ops / Infrastructure Engineer, Steel Solution (Cựu FCJ Admin)
* **Anh Thịnh** — Engineer, Steel Solution
* **Nguyễn Sơn An** — FCJ Admin, Leader AWS Student Group
* **Hiếu Nghị** — Student Club Leader & **Anh Khoa** — Tech Lead, ACB

---

### Nội dung nổi bật

#### 1. Hear, Think, Speak — Xây dựng tổng đài Voice-AI tiếng Việt trên AWS (Kiệt Trần — Revve AI)
* **Bài toán độ trễ hội thoại:** Khoảng nghỉ tự nhiên giữa hai người nói chuyện chỉ khoảng `~200 ms`. Nếu tổng đài AI phản hồi chậm (5 giây), khách hàng sẽ cúp máy; Revve AI tối ưu toàn trình đạt khoảng `~1.8 giây` trong thực tế tại Việt Nam với chi phí vận hành trung bình chỉ khoảng `~3.000 VNĐ/cuộc gọi`.
* **Ba kiến trúc Voice AI:**
  * *Cascaded (ASR/STT → LLM → TTS):* Hiện chín muồi và tùy biến tốt nhất cho tiếng Việt (chuẩn hóa từ viết tắt, đơn vị tiền tệ như `"500k"`, tên miền đặc thù; kết hợp Amazon Transcribe, Amazon Bedrock, Amazon Polly hoặc model tự host).
  * *Speech-to-Speech (ví dụ Amazon Nova Sonic):* Độ trễ rất thấp và tự nhiên, nhưng khả năng suy luận phức tạp và dữ liệu tiếng Việt còn hạn chế.
  * *Full Speech-to-Speech (mô hình thoại kết hợp LLM suy luận nền):* Xu hướng tương lai kết hợp phản hồi tức thì với suy luận sâu.
* **Hạ tầng triển khai trên AWS:** SIP Server → Media Server (**WebRTC over UDP**) → Noise Cancellation → VAD (Voice Activity Detection / Smart Turn-taking) → STT → LLM + Guardrails → TTS; chạy **Multi-AZ**, dùng **GPU** cho suy luận ASR/TTS và bảo mật mạng nội bộ qua **AWS PrivateLink**. Phần demo trực tiếp AI HR phỏng vấn ứng viên AWS Cloud Engineer cho thấy độ chính xác nhận diện ý định đạt ~90%.

#### 2. Chia sẻ tài nguyên đa tài khoản với AWS Resource Access Manager (AWS RAM) (Anh Long — Steel Solution)
* **Tư duy quản trị tập trung:** **AWS RAM** cho phép chia sẻ hơn 40 loại tài nguyên AWS (Subnets/VPC, cấu hình bảo mật, **EC2 Reserved Instances** chưa dùng hết...) tới các AWS Account, Organizational Units (OUs) hoặc toàn bộ AWS Organization mà **không mất phí dịch vụ RAM**.
* **Kinh nghiệm thực chiến với Terraform & Multi-Account:**
  * Luôn ánh xạ theo **Availability Zone ID (`AZ ID`)** thay vì tên AZ (như `ap-southeast-1a`) khi chia sẻ subnet đa tài khoản để tránh phát sinh cước truyền dữ liệu cross-AZ.
  * Kết hợp **AWS RAM** với **IAM Policies**, **Organization SCPs** (ví dụ chặn `s3:DeleteBucket` toàn tổ chức), cấu trúc **Control Tower / Landing Zone OU** (*Infrastructure OU → Security OU → Workload OU*), và giám sát thay đổi bằng **Amazon EventBridge + AWS CloudTrail**.

#### 3. Kiểm thử bảo mật & Pen Testing tự động với AWS Security Agent (Anh Thịnh — Steel Solution)
* **Ba năng lực cốt lõi:**
  1. **Design Review:** Rà soát kiến trúc và mã IaC/Terraform ngay trước khi triển khai (ví dụ cảnh báo EC2 nằm nhầm ở public subnet).
  2. **Security Review:** Tích hợp thẳng vào GitHub / GitLab Pull Requests và CI/CD, đọc toàn bộ codebase để hiểu luồng ứng dụng, phát hiện lỗ hổng và bình luận gợi ý bản vá trực tiếp trên PR.
  3. **Automated Penetration Testing:** Tự động khám phá ứng dụng đang chạy, lập đồ thị tấn công và giả lập luồng đăng nhập/tương tác thật — báo cáo rõ điểm rủi ro, tác động, bước tái hiện và bằng chứng.
* **Lưu ý sống còn:** Tuyệt đối chỉ chạy Pen Test tự động trên môi trường **SIT/UAT**, **không bao giờ chạy trên Production**; đồng thời nhấn mạnh tầm quan trọng của các chốt chặn bảo mật tự động trong kỷ nguyên *“vibe coding”* dễ làm lộ API key hoặc mở nhầm quyền bucket/port.

#### 4. Nền tảng vận hành AI Agent: Amazon Bedrock AgentCore Runtime & Memory (Nguyễn Sơn An)
* **Hệ sinh thái AgentCore:** Phân biệt rõ *AI Agent*, *Agentic AI* và *Agentic System*; giới thiệu 7 trụ cột của **Amazon Bedrock AgentCore** (**Runtime, Memory, Gateway, Browser, Code Interpreter, Identity, Observability**) hỗ trợ các giao thức **HTTP, MCP, A2A, A2U**.
* **AgentCore Runtime:** Mô hình serverless cách ly từng phiên bằng **microVM**, hỗ trợ đóng gói Docker (ECR) hoặc Zip (CodeBuild), quản lý phiên bản như Git, và chỉ tính phí CPU trong thời gian thực sự thực thi (không tính lúc chờ).
* **AgentCore Memory:** Cách ly phiên chặt chẽ theo `session_id`; tách **Short-Term Memory** (hỗ trợ *Git-like Branching* cho đa tác tử song song) và **Long-Term Memory** bất đồng bộ với 4 chiến lược dựng sẵn: **Summary** (giảm token), **User Preference**, **Semantic** và **Episodic**.

#### 5. Kiro — Autonomous AI Agent 24/7 & Demo Code Review tự động (Hiếu Nghị & Anh Khoa — ACB)
* **Hệ sinh thái 5 client của Kiro:** Kiro IDE, Kiro CLI, **Kiro R** (daemon chạy 24/7 trên VM/EC2), Kiro Web và Kiro Mobile (Beta); kết hợp **Spec-driven development** (*Plan → Design → Tasks*), bộ nhớ bền vững (*Skills* + *Semantic Knowledge Graph*) và kết nối từ xa qua Telegram / Slack / Discord.
* **Rào chắn bảo mật & Demo thực tế:** Chặn tự động các thao tác phá hủy tài nguyên AWS (như xóa stack CloudFormation) để chờ con người phê duyệt, tự động che giấu secrets trong log. Phần demo trực tiếp trình diễn Kiro chạy 24/7 qua **Telegram bot** (tự tạo PR, kiểm tra sức khỏe AWS mỗi 5 phút bằng Cron Job, tổng hợp tin AI mỗi sáng 8h, và **Custom Code Review App** tự động review PR trên GitHub theo bộ tiêu chuẩn bảo mật/PII của doanh nghiệp).
* **Tối ưu ngữ cảnh & chi phí token:** Sử dụng **Auto-Compact**, phân tách **Sub-agents** (giao tác vụ phụ cho model nhỏ như Haiku), và kiểm soát các file **steering (`.md`)** nạp tự động để tránh lãng phí hàng trăm nghìn token không cần thiết.

---

### Những gì học được & Ứng dụng vào công việc

* **Tư duy bảo mật cho ứng dụng Serverless & AI:** Bài chia sẻ về **AWS Security Agent** và **AWS RAM** củng cố trực tiếp cách kiểm soát quyền tối thiểu (Least Privilege) mà nhóm áp dụng trong **JD Match CV** (tách biệt hoàn toàn Web IAM Role và Worker IAM Role, khóa Private S3, kiểm tra quyền theo công ty) và trong **Blog 2** (Multi-Account IAM Governance).
* **Hiểu sâu cách đưa AI Agent lên Production:** Chuyên đề về **Amazon Bedrock AgentCore** giúp mình hiểu tường tận cơ chế cách ly microVM, Runtime và Memory — bổ trợ trực tiếp cho kiến thức ở **Blog 3** (*AgentCore Harness cho doanh nghiệp*) và mở ra hướng nâng cấp tương lai cho luồng sàng lọc ứng viên của **JD Match CV** (tương tự demo AI HR của Revve AI).
* **Tối ưu quy trình làm việc kỹ sư với Spec-driven Development & Kiro:** Áp dụng tư duy lập kế hoạch rõ ràng (*Plan → Design → Tasks*), quản lý ngữ cảnh gọn gàng và luôn đặt rào chắn kiểm duyệt của con người trước mọi thao tác thay đổi hạ tầng cloud.

---

### Trải nghiệm cá nhân trong sự kiện

Buổi **Weekly Meet Up 24/10** kéo dài hơn 3 tiếng với 5 chủ đề liên tiếp nhưng vô cùng cuốn hút nhờ sự kết hợp giữa các kiến trúc thực tế từ doanh nghiệp (Revve AI, Steel Solution, ACB) và các bản demo chạy trực tiếp trên sân khấu. Việc được ngồi nghe, đặt câu hỏi trực tiếp cho các anh kỹ sư giàu kinh nghiệm và giao lưu cùng các bạn sinh viên từ nhiều trường đại học giúp mình mở rộng góc nhìn toàn diện từ hạ tầng, bảo mật cho đến vận hành AI Agent thực chiến.
