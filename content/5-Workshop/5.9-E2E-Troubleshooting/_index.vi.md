---
title: "Kiểm thử E2E và xử lý sự cố"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## Checklist E2E

Chạy các bước kiểm thử dưới đây trực tiếp trên Public IP của EC2 (`http://56.10.69.119`) và ghi nhận kết quả thực tế:

1. Đăng nhập, tải lại trang và xác nhận phiên đăng nhập vẫn còn.
2. Mở trang sản phẩm, thêm vào giỏ hàng và gửi đơn kiểm thử.
3. Trong admin UI, tạo hoặc cập nhật sản phẩm rồi upload ảnh. Xác nhận URL ảnh trả về thuộc S3 bucket dự kiến.
4. Kiểm tra đơn hàng đã lưu trong MongoDB Atlas và email SES đã tới địa chỉ nhận kiểm thử.
5. Rà soát log PM2 và Nginx.

{{< asset-image src="images/proshop/ui-home.png" alt="Trang chủ ProShop (kiểm thử local)" >}}
{{< asset-image src="images/proshop/ui-product-detail.png" alt="Chi tiết sản phẩm và form đánh giá (kiểm thử local)" >}}
{{< asset-image src="images/proshop/ui-cart.png" alt="Giỏ hàng (kiểm thử local)" >}}
{{< asset-image src="images/proshop/ui-admin-products.png" alt="Danh sách sản phẩm Admin (kiểm thử local)" >}}

## Xử lý sự cố theo báo cáo thực tập

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
| --- | --- | --- |
| SES từ chối gửi tới người nhận bên ngoài | Tài khoản SES còn Sandbox; địa chỉ nhận chưa xác minh | Xác minh sender và địa chỉ kiểm thử trong SES Identities. Bắt lỗi gửi email để email lỗi không hủy việc tạo đơn hàng. |
| Đăng nhập được nhưng mất phiên sau khi tải lại qua HTTP | Cookie đặt `secure: true` | Dùng `COOKIE_SECURE=false` cho demo HTTP; chỉ đặt `true` sau khi bật HTTPS. |
| EC2 treo khi chạy `npm run build` | `t3.micro` có 1 GB RAM | Tạo swap 2 GB như hướng dẫn trước khi build React. |
| Backend EC2 không kết nối Atlas | Elastic IP chưa được khai báo trong Atlas Network Access | Allowlist đúng Elastic IP dạng `/32`; kiểm tra TLS/SRV URI. |
| Session Manager không kết nối | IAM role/profile hoặc SSM Agent chưa sẵn sàng | Gắn `ProShop-EC2-Role` có `AmazonSSMManagedInstanceCore`; kiểm tra SSM Agent và kết nối outbound. |
| ALB báo target unhealthy | Health check trả 404 hoặc Security Group của target chặn ALB | Chọn health-check path trả HTTP 200 và chỉ cho phép inbound từ Security Group của ALB. Tình huống này thuộc ALB lab/hướng mở rộng, không thuộc ProShop một EC2. |

## Minh chứng kiểm thử E2E trực tuyến trên AWS

Toàn bộ luồng E2E đã được kiểm thử thành công trực tiếp qua Public IP EC2 (`http://56.10.69.119`): hiển thị 30/30 sản phẩm với ảnh tải từ Amazon S3, thêm vào giỏ hàng, đặt hàng & thanh toán thử nghiệm lưu trên MongoDB Atlas và nhận email hóa đơn HTML từ Amazon SES:

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="Trang chủ ProShop Cloud trực tuyến trên AWS EC2" >}}
{{< asset-image src="images/proshop/aws-live-cart.png" alt="Giỏ hàng trực tuyến trên AWS EC2" >}}
{{< asset-image src="images/proshop/aws-live-order.png" alt="Trang chi tiết đơn hàng và thanh toán thử nghiệm trên AWS EC2" >}}
{{< asset-image src="images/proshop/aws-ses-email-received.jpg" alt="Email xác nhận đơn hàng HTML từ Amazon SES nhận thực tế trong Gmail" >}}
