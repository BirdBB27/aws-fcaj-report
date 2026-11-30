---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Thiết kế kiến trúc Data Lake nhiều tầng (Bronze/Raw -> Silver/Cleaned -> Gold/Curated) trên Amazon S3 và làm chủ AWS Glue (Glue Crawler, Data Catalog, Glue ETL).
* Bắt đầu khảo sát bài toán thực tế và định hình ý tưởng đề tài dự án/Workshop **JD Match CV** (hệ thống ứng tuyển, lưu trữ CV PDF và đối chiếu hồ sơ theo tiêu chí tuyển dụng).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu kiến trúc Data Lake 3 tầng (Bronze/Silver/Gold) và định dạng Parquet/ORC; **Thực hành:** Xây dựng Data Lake trên S3 với Glue Crawler và Glue Data Catalog | 26/10/2026 | 26/10/2026 | <https://000035.awsfcaj.com/vi/>, <https://000070.awsfcaj.com/vi/> |
| 4 | **Thực hành:** Chuỗi bài lab **Data Engineering Immersion Day** — viết AWS Glue ETL Jobs (PySpark) chuyển đổi Raw sang Parquet và kiểm tra truy vấn với Amazon Athena | 28/10/2026 | 28/10/2026 | <https://000105.awsfcaj.com/vi/>, <https://000040.awsfcaj.com/vi/> |
| 6 | **Định hướng Workshop:** Khảo sát bài toán quản lý tuyển dụng thực tế, phác thảo ý tưởng hệ thống **JD Match CV** (lưu trữ hồ sơ CV PDF trên S3, chuẩn hóa dữ liệu mô tả công việc JD và bộ tiêu chí chấm điểm) | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/vi/6-dataandanalytic/> |

### Kết quả đạt được tuần 6:

* Thiết kế chuẩn cấu trúc thư mục 3 tầng (Bronze, Silver, Gold) trên S3 Data Lake và sử dụng thành thạo AWS Glue Crawler, Data Catalog và Glue ETL (PySpark).
* Chốt được hướng đề tài cho dự án và Workshop cuối kỳ (**JD Match CV**), xác định rõ nhu cầu lưu trữ tài liệu CV PDF và chuẩn hóa dữ liệu tuyển dụng (JD, công ty, tiêu chí đánh giá).
