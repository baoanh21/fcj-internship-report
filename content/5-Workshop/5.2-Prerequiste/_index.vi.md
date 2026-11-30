---
title: "Chuẩn bị"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Trước khi bắt đầu

- Tài khoản AWS đã bật Root MFA và có quyền tạo các tài nguyên workshop.
- Chọn AWS Region `ap-southeast-1` (Singapore).
- Cấu hình AWS Budgets alert trước khi khởi chạy tài nguyên có thể tính phí.
- Có quyền truy cập repository mã nguồn ProShop v2 và hướng dẫn triển khai của ứng dụng.
- Có project/cluster MongoDB Atlas và quyền chỉnh Network Access.
- Có sender identity đã xác minh trong Amazon SES. Nếu tài khoản SES ở Sandbox, địa chỉ nhận dùng để kiểm thử cũng phải được xác minh.

## Bảo vệ thông tin xác thực

Chỉ dùng placeholder trong tài liệu này. Lưu MongoDB URI, JWT secret và các secret ứng dụng trong file môi trường trên EC2 với quyền truy cập hạn chế. Không commit `.env` hoặc đưa secret vào ảnh chụp. EC2 dùng IAM Role để gọi AWS API; không cấu hình access key trên instance.

## Minh chứng AWS Budgets & Region `ap-southeast-1`

{{< asset-image src="images/proshop/aws-budgets.jpg" alt="AWS Zero-Spend Budget ở trạng thái OK tại ap-southeast-1" >}}
