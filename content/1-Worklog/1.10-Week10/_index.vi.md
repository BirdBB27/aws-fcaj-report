---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Hiện thực hóa và triển khai ứng dụng **JD Match CV** lên **AWS (`ap-southeast-1`)** (IAM Roles, S3, DynamoDB, Lambda Function URL, `ReviewWorker`) cùng đầy đủ luồng Ứng viên / Nhà tuyển dụng (`#hr`) và nạp dữ liệu mẫu (54 việc làm, 8 công ty).
* Hoàn thiện xong bài hướng dẫn thực hành song ngữ Việt – Anh **5. Workshop (`5-Workshop`)** cho dự án **JD Match CV**, đồng thời xuất bản **Blog 1** trên AWS Study Group, cập nhật **Blog 1–3** (`3-BlogsPosted`) và sự kiện (`4-EventParticipated`).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Khởi tạo hạ tầng triển khai **JD Match CV** trên `ap-southeast-1` (IAM Roles, S3, DynamoDB, AWS Lambda Function URL, ReviewWorker) và nạp bộ dữ liệu mẫu (54 vị trí việc làm, 8 công ty) | 23/11/2026 | 23/11/2026 | <https://000078.awsfcaj.com/vi/>, <https://000022.awsfcaj.com/vi/> |
| 3 | Hoàn thiện các API cốt lõi, luồng Ứng viên và Nhà tuyển dụng (`#hr`), đối chiếu CV PDF kèm trích dẫn bằng chứng và gửi Pull Request phân hệ được giao (**PR #2**) lên GitHub | 24/11/2026 | 24/11/2026 | <https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/>, <https://github.com/HauTrungThanh/Match-JD-CV/pull/2> |
| 5 | Tái hiện từng bước triển khai **JD Match CV** trên AWS, chụp ảnh màn hình minh họa và hoàn thiện xong tài liệu hướng dẫn song ngữ mục **5. Workshop (`5-Workshop`)** gồm phần kiểm chứng và dọn dẹp tài nguyên | 26/11/2026 | 26/11/2026 | <https://workshop-sample.awsfcaj.com/vi/5-workshop/>, <https://workshop-sample.awsfcaj.com/vi/5-workshop/5.1-workshop-overview/> |
| 6 | Xuất bản **Blog 1** trên AWS Study Group (*"Xử lý bài toán Flash Sale trên AWS với SQS FIFO + Step Functions"*), đồng bộ **Blog 1–3** vào `3-BlogsPosted`, cập nhật `4-EventParticipated` và rà soát nghiệm thu hoàn thành **Workshop JD Match CV** | 27/11/2026 | 27/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/permalink/2352575125507446/>, <https://workshop-sample.awsfcaj.com/vi/3-blogsposted/> |

### Kết quả đạt được tuần 10:

* Triển khai hoàn chỉnh hệ thống **JD Match CV** trên **AWS (`ap-southeast-1`)** tại <https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/> và gửi thành công **Pull Request #2** (`feat/worker-matching-comm`) cho các phân hệ phụ trách.
* Hoàn thiện xong 100% tài liệu hướng dẫn song ngữ Việt – Anh tại mục **5. Workshop (`5-Workshop`)** cho dự án **JD Match CV**, đầy đủ sơ đồ kiến trúc, ảnh chụp màn hình thao tác thực tế, kiểm chứng vận hành và dọn dẹp tài nguyên.
* Xuất bản **Blog 1** trên cộng đồng AWS Study Group và đồng bộ đủ **Blog 1–3** cùng danh sách sự kiện đã tham gia trên website báo cáo Hugo.
