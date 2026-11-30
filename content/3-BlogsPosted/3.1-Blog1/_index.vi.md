---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tụi mình đóng cổng 22 rồi mà vẫn vào server ngon lành

Hồi đầu làm đồ án nhóm, cả team 5 người xài chung một con **Amazon EC2**. Mình tạo key pair, tải file `.pem` về rồi gửi thẳng vào group chat cho mọi người. Nghe quen không? Kết quả là bạn thì lưu file trong `Downloads`, bạn thì gửi tiếp cho người khác, bạn đổi máy thì mất luôn key. Nhìn **Security Group** mở inbound port `22` cho mọi IP (`0.0.0.0/0`) để tiện demo mà thấy hơi rờn rợn.

Lúc đó mình mới nghiêm túc đọc về **Session Manager** của **AWS Systems Manager**. Điểm mình thích nhất là cách nó **đảo ngược chiều kết nối**: thay vì mở cửa trên server chờ người ngoài gõ vào, con EC2 tự chủ động gọi ra cho AWS (SSM Agent kết nối tới các endpoint của Systems Manager qua cổng HTTPS `443`), còn mình chỉ việc mở phiên làm việc từ AWS Console hoặc CLI. Theo tài liệu của AWS, cách này giúp loại bỏ hoàn toàn nhu cầu mở inbound port, không cần bastion host và không cần quản lý file SSH key. Security Group của tụi mình giờ không còn bất kỳ rule nào cho port `22`, nhìn sạch hẳn.

![Vào EC2 mà không mở cổng 22](/images/3-Blog/blog1-session-manager.jpg)

### Những điểm rút ra trong quá trình triển khai

- **Bắt buộc gắn IAM Role cho EC2:** Để Session Manager hoạt động, EC2 cần một **Instance Profile** đính kèm policy **`AmazonSSMManagedInstanceCore`**. Lần đầu làm mình quên đúng bước này: tạo máy xong, mở Session Manager bấm hoài mà không thấy instance đâu. Gắn xong role và đợi agent đăng ký lại thì máy mới hiện lên — một lỗi nhỏ nhưng tốn gần nửa buổi chiều.
- **Phân quyền linh hoạt theo từng thành viên:** Quyền mở phiên được kiểm soát hoàn toàn bằng **IAM Policy**. Khi có thành viên nghỉ hoặc đổi nhân sự, chỉ cần thu hồi quyền IAM của người đó mà không phải xoay vòng (rotate) key `.pem` hay gửi lại cho 4 người còn lại.
- **Giám sát và ghi log phiên làm việc:** **AWS CloudTrail** tự động ghi nhận *ai* đã kết nối và vào *lúc nào*. Nếu muốn lưu lại toàn bộ câu lệnh đã gõ cùng kết quả đầu ra, bạn có thể bật tính năng ghi log phiên (Session Logging) đẩy về **Amazon S3** hoặc **Amazon CloudWatch Logs**.
- **Lưu ý quan trọng khi chạy SSH qua Session Manager:** Tài liệu AWS nêu rõ tính năng ghi log câu lệnh **không áp dụng** cho các phiên đi qua đường hầm SSH (`ProxyCommand` với `AWS-StartSSHSession`) hoặc Port Forwarding. Cách này rất tiện khi cần truyền file bằng `scp`, nhưng sẽ mất phần log chi tiết. Nếu đóng cổng `22` vì yêu cầu kiểm toán (audit), bạn không nên dùng đường này cho các thao tác quan trọng.
- **Hạ tầng mạng cho Private Subnet:** Nếu đặt EC2 trong **Private Subnet**, máy vẫn cần đường ra tới các endpoint của SSM thông qua **NAT Gateway** hoặc **VPC Endpoints** (nhóm mình đặt EC2 ở Public Subnet nên kết nối trực tiếp được ngay).

Mình nghĩ đây là một trong những thay đổi nhỏ nhất nhưng đáng làm nhất khi mới bắt đầu học AWS. Còn chỗ các bạn hiện tại đang quản lý truy cập server theo cách nào — giữ bastion host truyền thống hay đã chuyển hẳn sang Session Manager?

### Hướng dẫn cấu hình nhanh

1. **Tạo IAM Role cho EC2:** Vào **IAM → Roles → Create role**, chọn Trusted entity là **AWS service → EC2**, gắn policy **`AmazonSSMManagedInstanceCore`**.
2. **Gắn Role vào EC2:** Chọn instance cần quản lý → **Actions → Security → Modify IAM role** và chọn Role vừa tạo (đợi 1–2 phút để SSM Agent đăng ký).
3. **Đóng cổng SSH (`22`):** Vào **Security Group** của EC2 và xóa toàn bộ Inbound rule của port `22`.
4. **Kết nối & bật Log (tùy chọn):** Vào **AWS Systems Manager → Session Manager → Start session** để truy cập terminal trực tiếp trên trình duyệt; vào mục **Preferences** nếu muốn bật lưu log lệnh sang S3 hoặc CloudWatch Logs.

### Tài liệu tham khảo

- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Ghi log phiên làm việc (Session Manager Logging)](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html)
- [Bật kết nối SSH qua Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)

`#AWS` `#SystemsManager` `#EC2` `#CloudSecurity` `#DevOps`