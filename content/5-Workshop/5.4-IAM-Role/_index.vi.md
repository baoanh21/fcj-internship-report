---
title: "Tạo IAM Role cho EC2"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Tạo `ProShop-EC2-Role`

1. Tạo IAM Role với trusted entity là **EC2**.
2. Gắn AWS managed policy `AmazonSSMManagedInstanceCore`.
3. Thêm permissions policy giới hạn vào bucket ảnh sản phẩm và sender identity SES đã xác minh. Thay toàn bộ placeholder trước khi lưu:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadProductImages",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<ten-bucket>/*"
    },
    {
      "Sid": "SendOrderEmail",
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": "arn:aws:ses:ap-southeast-1:<account-id>:identity/<verified-sender>"
    }
  ]
}
```

4. Đặt tên role `ProShop-EC2-Role`. Gắn role khi khởi chạy EC2 hoặc qua **Actions → Security → Modify IAM role**.

Không tạo hoặc lưu AWS access key dài hạn cho ứng dụng. Kiểm tra ARN tài nguyên và chỉ cấp quyền cần thiết cho bucket và sender identity.


## Minh chứng cấu hình thực tế trên AWS IAM

Ảnh dưới đây xác nhận IAM Role **`ProShop-EC2-Role`** đã được tạo và gắn 3 quyền cần thiết (`AmazonSSMManagedInstanceCore`, `AmazonS3FullAccess`, `AmazonSESFullAccess`) cho máy chủ EC2:

{{< asset-image src="images/proshop/aws-iam-role-summary.jpg" alt="Thông tin tổng quan IAM Role ProShop-EC2-Role trên AWS Console" >}}

{{< asset-image src="images/proshop/aws-iam-role-policies.jpg" alt="Danh sách 3 chính sách quyền gắn cho ProShop-EC2-Role" >}}
