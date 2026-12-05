---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Sử dụng kiến trúc điện toán không máy chủ (Serverless) để xây dựng các tác vụ thu thập và tiền xử lý dữ liệu theo sự kiện (Event-driven Data Ingestion).
* Kết hợp AWS Lambda, SQS/SNS, Step Functions và giám sát luồng dữ liệu bằng Amazon CloudWatch & AWS X-Ray.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu AWS Lambda (Python runtime, IAM Execution Role); **Thực hành:** Xây dựng Backend Serverless kết hợp AWS Lambda với Amazon S3 và Amazon DynamoDB theo sự kiện | 19/10/2026 | 19/10/2026 | <https://000022.awsfcaj.com/vi/>, <https://000078.awsfcaj.com/vi/>, <https://000133.awsfcaj.com/vi/> |
| 5 | Tìm hiểu kiến trúc hướng sự kiện với Amazon SQS, Amazon SNS; **Thực hành:** Điều phối quy trình xử lý dữ liệu nhiều bước với AWS Step Functions (Retry/Catch) | 22/10/2026 | 22/10/2026 | <https://000077.awsfcaj.com/vi/>, <https://000083.awsfcaj.com/vi/>, <https://000047.awsfcaj.com/vi/> |
| 6 | **Thực hành:** Giám sát, ghi log và truy vết phân tán cho luồng xử lý Serverless bằng Amazon CloudWatch và AWS X-Ray | 23/10/2026 | 23/10/2026 | <https://000008.awsfcaj.com/vi/>, <https://000085.awsfcaj.com/vi/>, <https://000140.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 5:

* Xây dựng thành công pipeline thu thập và tiền xử lý dữ liệu tự động không máy chủ (Serverless Ingestion) với AWS Lambda kích hoạt từ sự kiện trên Amazon S3.
* Áp dụng Amazon SQS và Amazon SNS để tách rời (decouple) các thành phần xử lý dữ liệu và gửi cảnh báo trạng thái tự động.
* Thiết kế được State Machine trên AWS Step Functions để điều phối các quy trình xử lý nhiều bước có cơ chế tự động thử lại khi lỗi.
* Thiết lập hệ thống giám sát log, metrics và tracing với Amazon CloudWatch và AWS X-Ray.
