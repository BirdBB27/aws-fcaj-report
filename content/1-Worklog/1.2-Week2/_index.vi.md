---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu sâu kiến trúc mạng ảo Amazon VPC và cách phân tách môi trường Public / Private Subnet cho hệ thống dữ liệu.
* Thực hành cấu hình Routing, NAT Gateway, Security Group, Network ACL, VPC Peering và quản lý truy cập an toàn với AWS Systems Manager Session Manager.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu kiến trúc Amazon VPC: CIDR block, Public/Private Subnet, Route Tables, Internet Gateway (IGW) và NAT Gateway | 28/09/2026 | 28/09/2026 | <https://000003.awsfcaj.com/vi/> |
| 4 | **Thực hành:** Thiết kế và khởi tạo Custom VPC Multi-AZ, cấu hình Security Groups / Network ACLs và giám sát lưu lượng với VPC Flow Logs | 30/09/2026 | 30/09/2026 | <https://000092.awsfcaj.com/vi/>, <https://000074.awsfcaj.com/vi/> |
| 5 | Tìm hiểu kết nối liên mạng với VPC Peering, quản lý mạng tập trung với AWS Transit Gateway và DNS lai với Amazon Route 53 | 01/10/2026 | 01/10/2026 | <https://000019.awsfcaj.com/vi/>, <https://000020.awsfcaj.com/vi/>, <https://000010.awsfcaj.com/vi/> |
| 6 | **Thực hành:** Quản lý và truy cập máy chủ EC2 trong Private Subnet an toàn bằng AWS Systems Manager Session Manager (không cần mở port 22 hay Bastion Host) | 02/10/2026 | 02/10/2026 | <https://000031.awsfcaj.com/vi/>, <https://000058.awsfcaj.com/vi/> |

### Kết quả đạt được tuần 2:

* Thiết kế và triển khai thành công mô hình mạng Multi-AZ VPC chuẩn doanh nghiệp, tách biệt rõ tầng ứng dụng (Public Subnet) và tầng cơ sở dữ liệu/xử lý nội bộ (Private Subnet).
* Nắm vững cách kiểm soát luồng truy cập bằng Security Groups, Network ACLs và theo dõi gói tin qua VPC Flow Logs.
* Thực hành kết nối giữa nhiều mạng VPC bằng VPC Peering và Transit Gateway.
* Quản trị máy chủ EC2 nằm trong Private Subnet một cách bảo mật thông qua AWS Systems Manager Session Manager mà không cần mở cổng SSH ra Internet.
