---
title: "Tổng quan và kiến trúc"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Mục tiêu

Tài liệu này hướng dẫn quy trình triển khai dự kiến cho ứng dụng MERN ProShop v2 theo báo cáo. Kiến trúc tách điểm truy cập web, tầng chạy ứng dụng và tầng dữ liệu/tích hợp.

> **Trạng thái hiện tại:** AWS chưa được tích hợp và ứng dụng chưa được triển khai live. Xem các kiến trúc và bước dưới đây là tài liệu chuẩn bị cho đến khi tài nguyên được cấu hình và xác minh.

{{< asset-image src="images/proshop/arch-diagram.png" alt="Kiến trúc AWS ProShop v2" >}}

### Kiến trúc ba tầng

1. **Trình diễn và reverse proxy:** Nginx trên EC2 Ubuntu nhận lưu lượng web ở cổng 80/443, phục vụ bản build React và chuyển tiếp `/api/*` tới Express tại `127.0.0.1:5000`.
2. **Ứng dụng:** Node.js 18 và Express chạy bằng PM2. Ứng dụng dùng IAM Role gắn với EC2 để gọi dịch vụ AWS, không cần AWS access key tĩnh.
3. **Lưu trữ và tích hợp:** S3 lưu ảnh sản phẩm, SES gửi email đơn hàng và MongoDB Atlas lưu dữ liệu qua TLS/SRV. Báo cáo mô tả quyền đọc `s3:GetObject` công khai cho ảnh sản phẩm và chỉ cấp quyền ghi cho EC2 Role.

Region được nêu trong báo cáo là Asia Pacific (Singapore), `ap-southeast-1`. Quản trị viên kết nối qua Systems Manager Session Manager; không cần mở cổng SSH 22.

{{< asset-image src="images/proshop/erd-diagram.png" alt="ERD cơ sở dữ liệu ProShop v2" >}}

ERD thể hiện ba collection chính (`users`, `products`, `orders`) cùng các tài liệu nhúng review, order item, địa chỉ giao hàng và kết quả thanh toán.

> Application Load Balancer, Auto Scaling, CloudFront và Bedrock là hướng phát triển hoặc nội dung lab khác; không thuộc kiến trúc ProShop một EC2 được mô tả ở đây.
