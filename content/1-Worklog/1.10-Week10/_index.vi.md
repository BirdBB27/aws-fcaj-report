---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Với vai trò **Kiến trúc hệ thống** (nhánh `feat/worker-matching-comm`), khởi tạo và kiểm chứng mẫu hạ tầng IaC **AWS SAM / CloudFormation (`infra/template.yaml`)** tại `ap-southeast-1`, luồng bất đồng bộ (`DynamoDB Streams → ReviewWorker → SQS`), cấu hình CI/đóng gói, giám sát CloudWatch và kế hoạch rollback.
* Hoàn thiện xong bài hướng dẫn thực hành song ngữ Việt – Anh **5. Workshop (`5-Workshop`)** cho dự án **JD Match CV** kèm bộ sơ đồ kiến trúc **D01–D05**, đồng thời xuất bản **Blog 1** trên AWS Study Group, cập nhật **Blog 1–3** (`3-BlogsPosted`) và sự kiện (`4-EventParticipated`).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Khởi tạo và kiểm chứng mẫu hạ tầng IaC **AWS SAM / CloudFormation (`infra/template.yaml`)** tại `ap-southeast-1` (Web/Worker IAM Roles, S3, DynamoDB, AWS Lambda Function URL, `ReviewWorker`) và nạp dữ liệu mẫu (54 vị trí việc làm, 8 công ty) | 23/11/2026 | 23/11/2026 | <https://000078.awsfcaj.com/vi/>, <https://000022.awsfcaj.com/vi/> |
| 3 | Hoàn thiện kiến trúc luồng bất đồng bộ (`DynamoDB Streams → ReviewWorker → SQS`), cấu hình CI/đóng gói (`npm run package:aws`, `check:security`), giám sát CloudWatch, kế hoạch rollback và đồng bộ nhánh `feat/worker-matching-comm` (**PR #2**, hợp nhất vào `main` qua **PR #6**) | 24/11/2026 | 24/11/2026 | <https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/>, <https://github.com/HauTrungThanh/Match-JD-CV/pull/6> |
| 5 | Tái hiện từng bước triển khai **JD Match CV** trên AWS, đối chiếu bộ sơ đồ kiến trúc **D01–D05** với tài nguyên thực tế và hoàn thiện xong tài liệu hướng dẫn song ngữ mục **5. Workshop (`5-Workshop`)** gồm phần kiểm chứng và dọn dẹp tài nguyên | 26/11/2026 | 26/11/2026 | <https://workshop-sample.awsfcaj.com/vi/5-workshop/>, <https://workshop-sample.awsfcaj.com/vi/5-workshop/5.1-workshop-overview/> |
| 6 | Xuất bản **Blog 1** trên AWS Study Group (*"Xử lý bài toán Flash Sale trên AWS với SQS FIFO + Step Functions"*), đồng bộ **Blog 1–3** vào `3-BlogsPosted`, cập nhật `4-EventParticipated` và rà soát nghiệm thu hoàn thành **Workshop JD Match CV** | 27/11/2026 | 27/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/permalink/2352575125507446/>, <https://workshop-sample.awsfcaj.com/vi/3-blogsposted/> |

### Kết quả đạt được tuần 10:

* Hoàn thiện kiến trúc hệ thống **JD Match CV** trên **AWS (`ap-southeast-1`)** qua SAM/CloudFormation (`infra/template.yaml`), phân quyền IAM Least Privilege, giám sát CloudWatch/Budgets và hợp nhất nhánh `feat/worker-matching-comm` vào `main` (**PR #2**, **PR #6**).
* Hoàn thiện xong 100% tài liệu hướng dẫn song ngữ Việt – Anh tại mục **5. Workshop (`5-Workshop`)** kèm đối chiếu sơ đồ **D01–D05**, ảnh chụp màn hình thao tác thực tế, kiểm chứng chi phí/vận hành và dọn dẹp tài nguyên.
* Xuất bản **Blog 1** trên cộng đồng AWS Study Group và đồng bộ đủ **Blog 1–3** cùng danh sách sự kiện đã tham gia trên website báo cáo Hugo.
