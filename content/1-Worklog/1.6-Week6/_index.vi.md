---
title: "Worklog Tuần 6"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

- Nắm vững kiến trúc cân bằng tải (Elastic Load Balancing), tự động mở rộng (EC2 Auto Scaling) và giám sát hệ thống (Amazon CloudWatch, AWS CloudTrail).
- Hoàn thiện kiến thức hạ tầng AWS lõi và thống nhất định hướng đề tài dự án nhóm cuối kỳ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ cân bằng tải Elastic Load Balancing: Application Load Balancer (ALB), Network Load Balancer (NLB) và cơ chế Health Checks | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Nghiên cứu dịch vụ tự động mở rộng Amazon EC2 Auto Scaling: Launch Templates, Auto Scaling Groups và Scaling Policies | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **Thực hành:** <br>&emsp; + Cấu hình ALB phân phối lưu lượng truy cập đến cụm nhiều EC2 Instances đặt tại các Availability Zones khác nhau <br>&emsp; + Kiểm thử cơ chế Health Check tự động loại bỏ node lỗi | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu dịch vụ giám sát hệ thống Amazon CloudWatch (Metrics, Logs, Alarms, Dashboards) và kiểm toán hoạt động AWS CloudTrail | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - **[Trực tiếp tại văn phòng AWS – Tầng 26]** Làm việc tại văn phòng AWS <br> - **Thực hành:** Tạo CloudWatch Alarm gửi cảnh báo qua Amazon SNS <br> - Thảo luận cùng các thành viên trong nhóm để thống nhất định hướng đề tài dự án | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Hệ thống hóa toàn bộ kiến thức hạ tầng lõi (VPC, EC2, S3, RDS, ELB, Auto Scaling, CloudWatch) phục vụ giai đoạn triển khai dự án | 31/10/2026 | 31/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 6:

- Phân biệt được ứng dụng của Application Load Balancer (Layer 7) và Network Load Balancer (Layer 4) trong kiến trúc phân tán.
- Triển khai thành công ALB kết hợp Target Groups phân phối tải đồng đều qua nhiều Availability Zones và tự động điều hướng khi một máy chủ gặp sự cố.
- Nắm vững cách cấu hình Launch Templates và Auto Scaling Policies để hệ thống tự động co giãn tài nguyên theo mức tải CPU/mạng.
- Thiết lập thành công CloudWatch Alarm tích hợp Amazon SNS để gửi thông báo cảnh báo tức thời khi chỉ số vượt ngưỡng.
- Hoàn tất giai đoạn đào tạo nền tảng 6 tuần và thống nhất cùng nhóm lựa chọn đề tài triển khai nền tảng thương mại điện tử **ProShop v2** trên AWS.