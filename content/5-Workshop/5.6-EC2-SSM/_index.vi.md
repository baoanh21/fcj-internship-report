---
title: "Khởi chạy EC2 và kết nối bằng SSM"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Khởi chạy instance

1. Khởi chạy EC2 Ubuntu LTS loại `t3.micro` trong Public Subnet đã tạo.
2. Chọn Security Group dành cho web và gắn `ProShop-EC2-Role`.
3. Allocate rồi associate Elastic IP. Ghi lại địa chỉ để khai báo Network Access của MongoDB Atlas.
4. Mở **Systems Manager → Session Manager**, chọn instance và bắt đầu phiên. Nếu instance chưa xuất hiện, kiểm tra IAM role, SSM Agent và kết nối outbound HTTPS. Không mở cổng SSH 22 để thay thế.

Báo cáo mô tả một EC2 cho triển khai ProShop. Thiết kế multi-AZ với ALB/Auto Scaling là hướng phát triển, không phải bước của cấu hình một instance này.

## Minh chứng EC2 đang chạy và kết nối qua SSM Session Manager

{{< asset-image src="images/proshop/aws-ec2-running.jpg" alt="EC2 ProShop-v2-Server trạng thái Running tại ap-southeast-1" >}}

{{< asset-image src="images/proshop/aws-ssm-deploy.jpg" alt="Kết nối và triển khai trên EC2 qua AWS SSM Session Manager" >}}
