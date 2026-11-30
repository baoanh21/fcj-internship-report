---
title: "Cấu hình mạng (Default VPC và Security Group)"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Sử dụng Default VPC và Security Group

Để triển khai nhanh gọn trong phạm vi **AWS Free Tier** tại Region `ap-southeast-1`, dự án sử dụng **Default VPC (`172.31.0.0/16`)** đã được AWS tạo sẵn Internet Gateway, Public Subnets và Route Table mặc định ra Internet (`0.0.0.0/0 -> igw`).

Khi khởi chạy EC2 `ProShop-v2-Server`, cấu hình **Security Group** như sau:

1. **Inbound rules (Chiều vào):**
   - **HTTP (TCP `80`)** từ `0.0.0.0/0` — cho phép người dùng truy cập giao diện web ProShop Cloud qua Nginx Reverse Proxy.
   - **HTTPS (TCP `443`)** từ `0.0.0.0/0` — sẵn sàng cho trường hợp gắn tên miền và chứng chỉ SSL.
   - Không cần mở SSH cổng `22` công khai ra Internet vì quản trị viên truy cập trực tiếp bằng **AWS Systems Manager Session Manager**.
2. **Outbound rules (Chiều ra):**
   - Cho phép lưu lượng đi ra (HTTPS `443` tới S3, SES, SSM endpoints và TCP `27017` tới MongoDB Atlas).

> **Lưu ý cho môi trường Production:** Khi mở rộng lên hệ thống lớn nhiều tầng (Multi-AZ), có thể tách riêng một Custom VPC (ví dụ `10.0.0.0/16`) với Public Subnet đặt Application Load Balancer và Private Subnet đặt cụm EC2.
