---
title: "Cấu hình S3 và SES"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## S3 bucket lưu ảnh sản phẩm

1. Tạo một S3 bucket trong `ap-southeast-1`; tên bucket phải duy nhất toàn cầu, ví dụ `<ten-bucket>`.
2. Kiến trúc ứng dụng mô tả trình duyệt tải ảnh trực tiếp từ S3. Nếu dùng mô hình public-read trong báo cáo, thêm bucket policy chỉ cấp `s3:GetObject`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadProductImages",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<ten-bucket>/*"
    }
  ]
}
```

Public read chỉ hoạt động khi các cấu hình S3 Block Public Access liên quan cho phép bucket policy này. Không tắt bảo vệ ở cấp tài khoản nếu chưa được phê duyệt; tuyệt đối không cấp `PutObject` hoặc `DeleteObject` công khai. Nếu chính sách không cho phép public access, dừng lại và dùng phương án phân phối riêng tư đã được phê duyệt.

3. Nếu JavaScript trên trình duyệt cần truy cập cross-origin, cấu hình CORS với origin chính xác của ứng dụng; tránh wildcard không cần thiết. Backend upload lên S3 theo luồng server-to-server nên không cần CORS upload từ trình duyệt.

{{< asset-image src="images/proshop/code-uploadroutes.png" alt="Mã xử lý upload S3" >}}

## Sender identity trên SES

1. Trong SES, tạo và xác minh sender identity mà ứng dụng sẽ dùng.
2. Nếu tài khoản còn ở SES Sandbox, xác minh từng địa chỉ nhận dùng để kiểm thử. Sandbox không cho gửi tới địa chỉ bất kỳ.
3. Đảm bảo ứng dụng xử lý lỗi SES mà không làm thất bại việc tạo đơn hàng.

{{< asset-image src="images/proshop/code-sendorderemail.png" alt="Mã xử lý email đơn hàng qua SES" >}}

## Minh chứng cấu hình thực tế trên AWS S3 và Amazon SES

Ảnh dưới đây xác nhận bucket `proshop-v2-images` đã nhận tệp ảnh tải lên trực tiếp từ ứng dụng và danh tính gửi email trên Amazon SES ở trạng thái **Verified** tại `ap-southeast-1`:

{{< asset-image src="images/proshop/aws-s3-uploads.jpg" alt="Amazon S3 bucket proshop-v2-images nhận ảnh tải lên trong thư mục uploads/" >}}

{{< asset-image src="images/proshop/aws-ses-verified.png" alt="Amazon SES Identity ở trạng thái Verified tại ap-southeast-1" >}}
