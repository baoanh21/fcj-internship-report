---
title: "Worklog Tuần 5"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

- Nắm vững kiến trúc các dịch vụ cơ sở dữ liệu được quản lý trên AWS gồm cơ sở dữ liệu quan hệ (Amazon RDS, Aurora) và phi quan hệ (Amazon DynamoDB, MongoDB Atlas).
- Thực hành triển khai cơ sở dữ liệu trong Private Subnet, thiết lập sao lưu tự động và khôi phục dữ liệu theo thời điểm (Point-in-Time Recovery).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu tổng quan các dịch vụ cơ sở dữ liệu được quản lý trên AWS: Amazon RDS, Amazon Aurora và Amazon DynamoDB | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu kiến trúc tính sẵn sàng cao (Multi-AZ Deployment) và cơ chế mở rộng khả năng đọc (Read Replicas) trên Amazon RDS | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **Thực hành:** <br>&emsp; + Khởi tạo cơ sở dữ liệu quan hệ trong Private Subnet <br>&emsp; + Cấu hình Security Group chỉ cho phép kết nối bảo mật từ máy chủ ứng dụng EC2 | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Nghiên cứu cơ sở dữ liệu NoSQL (Amazon DynamoDB và MongoDB Atlas trên hạ tầng AWS) <br> - Tìm hiểu cách thiết kế khóa chính: Partition Key và Sort Key | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - **[Trực tiếp tại văn phòng AWS – Tầng 26]** Làm việc tại văn phòng AWS <br> - **Thực hành:** Thiết lập sao lưu tự động (Automated Backups) và quy trình khôi phục dữ liệu Point-in-Time Recovery (PITR) trên Amazon RDS | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Đánh giá tiêu chí lựa chọn giữa cơ sở dữ liệu quan hệ (SQL) và NoSQL cho bài toán thương mại điện tử <br> - Tổng hợp nhật ký tuần 5 | 24/10/2026 | 24/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 5:

- Hiểu rõ sự khác biệt giữa cơ sở dữ liệu quan hệ (RDS/Aurora) và NoSQL (DynamoDB/MongoDB Atlas) cũng như trường hợp ứng dụng phù hợp.
- Nắm vững cơ chế hoạt động của Multi-AZ Deployment (tự động chuyển đổi dự phòng - Failover) và Read Replicas (chia tải truy vấn đọc).
- Triển khai thành công cơ sở dữ liệu cô lập hoàn toàn trong Private Subnet, kiểm soát truy cập chặt chẽ thông qua Security Group referencing.
- Thực hành thành thạo quy trình sao lưu tự động và khôi phục dữ liệu chính xác đến từng giây với Point-in-Time Recovery (PITR).
- Xác định được định hướng sử dụng cơ sở dữ liệu linh hoạt dạng tài liệu (MongoDB Atlas) cho dữ liệu sản phẩm và đơn hàng thương mại điện tử.