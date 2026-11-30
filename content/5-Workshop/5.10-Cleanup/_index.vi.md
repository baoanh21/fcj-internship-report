---
title: "Dọn dẹp tài nguyên"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

Sau khi hoàn tất kiểm thử E2E, quay video demo và đã được chấm điểm xong, bạn cần **dọn dẹp toàn bộ tài nguyên AWS theo đúng thứ tự bên dưới** để tránh phát sinh chi phí khi hết hạn Free Tier.

> **Lưu ý:** Không chạy bước dọn dẹp này trước khi giảng viên/mentor kiểm tra xong link demo `http://56.10.69.119`.

---

### Bước 1: Hủy máy chủ EC2 (`ProShop-v2-Server`) và kiểm tra ổ đĩa EBS

1. Truy cập **AWS Console → EC2 → Instances** (đảm bảo đang chọn đúng Region **`ap-southeast-1`**).
2. Tick chọn instance **`ProShop-v2-Server`**.
3. Bấm **Instance state → Terminate (delete) instance** → bấm **Terminate (delete)** để xác nhận.
4. Đợi trạng thái chuyển sang **`Terminated`**.
5. Vào mục **Elastic Block Store → Volumes** ở cột trái, kiểm tra chắc chắn ổ đĩa `20 GiB gp3` đã tự động biến mất (nếu còn trạng thái `Available` thì chọn **Actions → Delete volume** để tránh bị tính phí lưu trữ).

{{< asset-image src="images/proshop/cleanup-ec2.jpg" alt="Xác nhận Terminate máy chủ EC2 ProShop-v2-Server trên AWS Console" >}}

---

### Bước 2: Giải phóng Elastic IP (nếu có) và xóa Security Group

1. Trong **EC2 → Network & Security → Elastic IPs**: nếu bạn có cấp phát Elastic IP cho máy chủ, chọn IP đó → **Actions → Disassociate Elastic IP address** → sau đó **Actions → Release Elastic IP addresses** *(vì Elastic IP không gắn với EC2 đang chạy sẽ bị tính phí theo giờ)*.
2. Trong **EC2 → Network & Security → Security Groups**: chọn Security Group của ProShop (không xóa `default` Security Group) → **Actions → Delete security groups**.

---

### Bước 3: Làm trống và xóa S3 Bucket (`proshop-v2-images`)

AWS không cho xóa trực tiếp một S3 Bucket còn chứa file bên trong, nên cần làm đúng 2 bước:

1. Truy cập **Amazon S3 → Buckets**, tick chọn bucket **`proshop-v2-images`**.
2. Bấm nút **Empty** ở thanh trên cùng → gõ chính xác chữ `permanently delete` → bấm **Empty** → đợi thông báo thành công rồi bấm **Exit**.
3. Quay lại danh sách Buckets, tick lại **`proshop-v2-images`** → bấm **Delete** → nhập tên bucket `proshop-v2-images` → bấm **Delete bucket**.

{{< asset-image src="images/proshop/cleanup-s3.jpg" alt="Làm trống S3 Bucket proshop-v2-images trước khi xóa" >}}

---

### Bước 4: Xóa IAM Role (`ProShop-EC2-Role`)

1. Truy cập **IAM → Access management → Roles**.
2. Tìm và tick chọn **`ProShop-EC2-Role`**.
3. Bấm **Delete** → nhập tên role `ProShop-EC2-Role` để xác nhận xóa.

{{< asset-image src="images/proshop/cleanup-iam.jpg" alt="Xác nhận xóa IAM Role ProShop-EC2-Role" >}}

---

### Bước 5: Xóa Identity trên Amazon SES (tùy chọn)

1. Truy cập **Amazon SES → Configuration → Identities** (tại Region `ap-southeast-1`).
2. Chọn email đã xác minh → bấm **Delete** → xác nhận xóa nếu không còn sử dụng cho các bài lab khác.

{{< asset-image src="images/proshop/cleanup-ses.jpg" alt="Xác nhận xóa Identity trên Amazon SES" >}}

---

### Bước 6: Thu hồi quyền IP trên MongoDB Atlas

1. Đăng nhập **MongoDB Atlas → Security → Network Access**.
2. Tìm dòng IP của EC2 (`56.10.69.119/32` — *ProShop EC2*) → bấm **DELETE** → **Confirm**.
3. Nếu không dùng cơ sở dữ liệu nữa, vào **Database → Clusters** bấm dấu `...` ở cụm `minimusic-cluster` chọn **Pause** hoặc **Terminate**.

{{< asset-image src="images/proshop/cleanup-atlas.png" alt="Xóa địa chỉ IP EC2 56.10.69.119/32 khỏi MongoDB Atlas IP Access List" >}}

---

### Bước 7: Kiểm tra lại AWS Billing & AWS Budgets

1. Truy cập **Billing and Cost Management → Bills** và **Budgets (`My Zero-Spend Budget`)**.
2. Kiểm tra lại sau 24 giờ để chắc chắn không còn tài nguyên chạy ngầm (EC2, EBS, Elastic IP, NAT Gateway) và tổng chi phí vẫn giữ nguyên ở mức **\$0.00**.

{{< asset-image src="images/proshop/cleanup-budgets.jpg" alt="Kiểm tra AWS Zero-Spend Budget giữ nguyên ở mức 0.00 USD" >}}
