---
title: "Worklog Tuần 10"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Hiện thực hóa và triển khai ứng dụng **JD Match CV** lên **AWS Lambda Function URL (`ap-southeast-1`)** với đầy đủ giao diện SPA, các API tuyển dụng (`/api/jobs`, `/api/companies`, `/api/session`) và luồng xác thực phân quyền Ứng viên / HR.
* Viết và xuất bản **Blog kỹ thuật số 1** lên cộng đồng **AWS Study Group** và cập nhật vào mục **3. Các bài blogs đã đăng (`3-BlogsPosted`)** trên báo cáo thực tập.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Khởi tạo hạ tầng triển khai **JD Match CV** trên `ap-southeast-1` (IAM Roles, S3, DynamoDB, AWS Lambda Function URL) và nạp bộ dữ liệu mẫu (54 vị trí việc làm, 8 công ty) | 23/11/2026 | 23/11/2026 | <https://000078.awsfcaj.com/vi/>, <https://000022.awsfcaj.com/vi/> |
| 3 | Phát triển các API cốt lõi (`/api/jobs`, `/api/companies`, `/api/session`), giao diện tìm kiếm/lọc việc làm, luồng xác thực phân quyền (`#hr`) và tích hợp tải/chấm điểm CV PDF lên **AWS Lambda Function URL** | 24/11/2026 | 24/11/2026 | <https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/>, <https://000066.awsfcaj.com/vi/>, <https://000008.awsfcaj.com/vi/> |
| 5 | Viết và xuất bản **Blog 1** trên AWS Study Group: *"Xử lý bài toán Flash Sale trên AWS: Tại sao càng dùng Lambda thì Database càng dễ sập, và cách xếp hàng bằng SQS FIFO + Step Functions"* kèm sơ đồ kiến trúc | 26/11/2026 | 26/11/2026 | <https://www.facebook.com/groups/awsstudygroupfcj/permalink/2352575125507446/> |
| 6 | Đưa nội dung song ngữ Việt – Anh của **Blog 1** lên mục `3-BlogsPosted` trên website báo cáo Hugo; rà soát và đồng bộ lại toàn bộ Worklog từ Tuần 1 đến Tuần 10 | 27/11/2026 | 27/11/2026 | <https://workshop-sample.awsfcaj.com/vi/3-blogsposted/> |

### Kết quả đạt được tuần 10:

* Triển khai thành công phiên bản hoạt động của ứng dụng **JD Match CV** trên **AWS Lambda Function URL** (`ap-southeast-1`) tại <https://rzknkxhn4fzh7jyinbmeckhtba0mwxmp.lambda-url.ap-southeast-1.on.aws/> với đầy đủ danh mục 54 việc làm, 8 công ty, hệ thống tìm kiếm/lọc đa tiêu chí và luồng xác thực phân quyền Ứng viên / HR.
* Xuất bản thành công **Blog 1** trên cộng đồng AWS Study Group và hoàn thiện trang Blog 1 song ngữ kèm sơ đồ kiến trúc trên website báo cáo Hugo.
* Rà soát và chuẩn hóa đồng nhất nhật ký công việc (Worklog) từ Tuần 1 đến Tuần 10.
