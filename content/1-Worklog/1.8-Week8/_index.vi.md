---
title: "Worklog Tuần 8"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

- Thiết kế sơ đồ kiến trúc triển khai hệ thống ProShop v2 chuẩn AWS Architecture Icons.
- Nghiên cứu tích hợp dịch vụ gửi email Amazon SES, phân quyền bảo mật qua AWS IAM Role và quy trình vận hành ứng dụng Node.js với PM2 và Nginx.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thiết kế sơ đồ kiến trúc triển khai hệ thống ProShop v2 trên AWS bằng **Draw.io** sử dụng bộ biểu tượng chuẩn AWS Architecture Icons | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Nghiên cứu dịch vụ gửi email giao dịch **Amazon SES** (Simple Email Service), quy trình xác thực tên miền/email và cơ chế Sandbox | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/> |
| 4 | - Phối hợp cấu hình **IAM Role** và **Policy** cấp quyền tối thiểu (Least Privilege) cho máy chủ EC2 truy cập bảo mật vào Amazon S3 và Amazon SES | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/> |
| 5 | - Tìm hiểu quy trình triển khai ứng dụng Node.js thực tế trên EC2 sử dụng trình quản lý tiến trình **PM2** và cấu hình **Nginx** làm Reverse Proxy | 12/11/2026 | 12/11/2026 | <https://docs.aws.amazon.com/> |
| 6 | - Rà soát luồng kết nối bảo mật và phân quyền giữa máy chủ EC2, Amazon S3, Amazon SES và cụm cơ sở dữ liệu MongoDB Atlas | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Cập nhật tài liệu thiết kế kiến trúc hệ thống <br> - Chuẩn hóa quy trình cấu hình biến môi trường phát triển cho nhóm | 14/11/2026 | 14/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 8:

- Hoàn thiện sơ đồ kiến trúc tổng thể của ProShop v2 trên Draw.io thể hiện rõ luồng request từ người dùng qua Nginx đến Backend/Frontend trên EC2, lưu trữ ảnh trên S3, gửi mail qua SES và lưu dữ liệu trên MongoDB Atlas.
- Nắm vững quy trình cấu hình Amazon SES để gửi email xác nhận đơn hàng/tài khoản tự động.
- Áp dụng thành công nguyên tắc bảo mật không lưu cứng Access Key/Secret Key trong mã nguồn bằng cách gắn trực tiếp **IAM Role** cho EC2 Instance.
- Hiểu rõ cơ chế hoạt động của **Nginx Reverse Proxy** (điều hướng cổng 80/443 vào cổng ứng dụng nội bộ) và **PM2** (duy trì tiến trình chạy ngầm, tự khởi động lại khi gặp lỗi).
- Chuẩn hóa xong bộ tài liệu thiết kế kiến trúc và hướng dẫn cấu hình môi trường thống nhất cho toàn nhóm.