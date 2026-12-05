---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến trúc Object Storage của Amazon S3 — nền tảng cốt lõi để xây dựng Data Lake trên AWS.
* Làm chủ cơ chế bảo mật S3, mã hóa dữ liệu với AWS KMS, truy cập riêng tư qua VPC Endpoints, quản lý vòng đời dữ liệu (Lifecycle) và tối ưu hiệu năng lưu trữ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu Amazon S3 (Buckets, Storage Classes, Static Website Hosting) và bảo mật S3 (Bucket Policy, Block Public Access); **Thực hành:** Mã hóa dữ liệu với AWS KMS và phát hiện dữ liệu nhạy cảm với Amazon Macie | 05/10/2026 | 05/10/2026 | <https://000057.awsfcaj.com/vi/>, <https://000069.awsfcaj.com/vi/>, <https://000033.awsfcaj.com/vi/>, <https://000090.awsfcaj.com/vi/> |
| 3 | Tìm hiểu quản lý vòng đời dữ liệu (S3 Lifecycle Rules, Data Lifecycle Manager, AWS Backup) và phân phối nội dung qua Amazon CloudFront | 06/10/2026 | 06/10/2026 | <https://000088.awsfcaj.com/vi/>, <https://000013.awsfcaj.com/vi/>, <https://000094.awsfcaj.com/vi/> |
| 5 | **Thực hành:** Triển khai kết nối riêng tư từ VPC đến Amazon S3 qua VPC Gateway Endpoint & Interface Endpoint, đánh giá hiệu suất lưu trữ và tìm hiểu AWS Storage Gateway | 08/10/2026 | 08/10/2026 | <https://000111.awsfcaj.com/vi/>, <https://000068.awsfcaj.com/vi/>, <https://000024.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 3:

* Làm chủ các thao tác quản lý, phân quyền truy cập (IAM Policy & Bucket Policy) và bảo mật dữ liệu trên Amazon S3.
* Thực hành mã hóa dữ liệu bằng AWS KMS (SSE-KMS) và quét dữ liệu nhạy cảm (PII) trên S3 bằng Amazon Macie.
* Cấu hình chính sách S3 Lifecycle tự động chuyển dữ liệu ít truy cập sang tầng lưu trữ lạnh (Glacier) giúp tối ưu chi phí cho Data Lake.
* Triển khai thành công kết nối riêng tư từ môi trường VPC nội bộ tới S3 qua VPC Gateway Endpoint và Interface Endpoint mà không cần đi qua Internet.
