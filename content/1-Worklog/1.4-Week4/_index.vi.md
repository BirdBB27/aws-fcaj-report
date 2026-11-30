---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Hiểu sự khác biệt và kịch bản sử dụng giữa cơ sở dữ liệu quan hệ (Amazon RDS PostgreSQL/MySQL) và NoSQL (Amazon DynamoDB, ElastiCache) trong hệ thống dữ liệu.
* Thực hành khởi tạo DB, tối ưu hóa truy vấn và di chuyển/đồng bộ dữ liệu lên đám mây với AWS DMS & SCT.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu Amazon RDS (Multi-AZ, Read Replicas, AWS Secrets Manager); **Thực hành:** Khởi tạo, cấu hình và vận hành cơ sở dữ liệu PostgreSQL trên Amazon RDS | 12/10/2026 | 12/10/2026 | <https://000005.awsfcaj.com/vi/>, <https://000096.awsfcaj.com/vi/>, <https://000115.awsfcaj.com/vi/>, <https://000116.awsfcaj.com/vi/> |
| 4 | Tìm hiểu cơ sở dữ liệu NoSQL Amazon DynamoDB (PK/SK, GSI/LSI, Streams) và Amazon ElastiCache; **Thực hành:** Nạp dữ liệu và truy vấn DynamoDB bằng Python (Boto3) | 14/10/2026 | 14/10/2026 | <https://000060.awsfcaj.com/vi/>, <https://000061.awsfcaj.com/vi/>, <https://000039.awsfcaj.com/vi/> |
| 6 | **Thực hành:** Di chuyển và đồng bộ cơ sở dữ liệu với AWS Database Migration Service (DMS) và Schema Conversion Tool (SCT) | 16/10/2026 | 16/10/2026 | <https://000043.awsfcaj.com/vi/>, <https://cloudjourney.awsfcaj.com/vi/2-migrate/> |

### Kết quả đạt được tuần 4:

* Triển khai, bảo mật (với AWS Secrets Manager) và vận hành thành công cơ sở dữ liệu quan hệ Amazon RDS PostgreSQL trong Private Subnet.
* Thiết kế bảng NoSQL trên Amazon DynamoDB, sử dụng chỉ mục phụ (GSI/LSI) và viết script Python (`boto3`) để thao tác dữ liệu tự động.
* Hiểu và thực hành quy trình dùng AWS DMS kết hợp SCT để trích xuất và đồng bộ dữ liệu (Full Load & Change Data Capture) từ cơ sở dữ liệu giao dịch (OLTP) lên đám mây.
