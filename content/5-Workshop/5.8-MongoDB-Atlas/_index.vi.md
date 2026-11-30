---
title: "Kết nối MongoDB Atlas"
date: 2026-11-29
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Cho phép địa chỉ EC2

1. Trong MongoDB Atlas **Network Access**, thêm Elastic IP của EC2 dưới dạng `/32`. Tránh dùng `0.0.0.0/0`.
2. Dùng SRV connection string của Atlas với TLS và database `proshop`. Giữ URI thật và mật khẩu ở chế độ riêng tư:

```text
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>/<database>?retryWrites=true&w=majority
```

3. Đặt giá trị trong environment file backend trên EC2, giới hạn quyền đọc file rồi khởi động lại tiến trình PM2. Không commit file môi trường.
4. Kiểm tra backend logs và xác nhận ứng dụng đọc/ghi được các collection.

Ảnh Compass bên dưới ghi nhận các collection trong minh chứng môi trường phát triển cục bộ đã cung cấp. Ảnh này tự nó không chứng minh kết nối tới Atlas đang chạy.

{{< asset-image src="images/proshop/mongo-compass.png" alt="Các collection trong MongoDB Compass" >}}

## Minh chứng Network Access trên MongoDB Atlas

{{< asset-image src="images/proshop/aws-atlas-ip.jpg" alt="MongoDB Atlas IP Access List cho phép địa chỉ IP của EC2 ProShop" >}}
