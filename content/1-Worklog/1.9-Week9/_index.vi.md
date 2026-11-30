---
title: "Worklog Tuần 9"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Triển khai mã nguồn ProShop v2 lên máy chủ AWS EC2 (`ap-southeast-1`), kiểm thử tích hợp các dịch vụ AWS và theo dõi vận hành trên CloudWatch.
- Biên soạn hoàn chỉnh tài liệu hướng dẫn vận hành và xử lý sự cố (**Operational Runbook**) cho hệ thống.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phối hợp triển khai mã nguồn ProShop v2 lên máy chủ AWS EC2 (`ap-southeast-1`) <br> - Kiểm tra cấu hình biến môi trường (`.env`) và tệp cấu hình Nginx | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Thực hiện kiểm thử tích hợp các luồng chức năng chính: đăng ký tài khoản, tải hình ảnh sản phẩm lên Amazon S3 và gửi email xác nhận qua Amazon SES | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Theo dõi chỉ số vận hành máy chủ trên **Amazon CloudWatch Metrics** <br> - Kiểm tra log ứng dụng trên PM2 và Nginx để xử lý kịp thời các lỗi phát sinh | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/> |
| 5 | - Biên soạn tài liệu hướng dẫn vận hành và xử lý sự cố (**Operational Runbook**) cho hệ thống ProShop v2 (quy trình khởi động, kiểm tra sức khỏe, sao lưu và khôi phục) | 19/11/2026 | 19/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - **[Trực tiếp tại văn phòng AWS – Tầng 26]** Làm việc tại văn phòng AWS <br> - Cùng nhóm rà soát tiến độ triển khai hệ thống ProShop v2, kiểm tra tài nguyên đang chạy và tối ưu chi phí vận hành (FinOps) | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Tổng hợp kết quả kiểm thử tích hợp <br> - Hoàn thiện bộ tài liệu Runbook vận hành phục vụ nghiệm thu nội bộ nhóm | 21/11/2026 | 21/11/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 9:

- Triển khai thành công ứng dụng ProShop v2 hoạt động ổn định trên môi trường AWS EC2 tại Region `ap-southeast-1`.
- Xác nhận toàn bộ luồng nghiệp vụ tích hợp với AWS vận hành trơn tru: upload ảnh sản phẩm trực tiếp lên S3 Bucket và gửi email giao dịch qua SES thành công.
- Giám sát hiệu năng CPU, bộ nhớ và lưu lượng mạng qua Amazon CloudWatch, đồng thời khắc phục triệt để các lỗi cấu hình reverse proxy trên Nginx.
- Hoàn thiện bộ tài liệu **Operational Runbook** chi tiết bao gồm danh mục lệnh quản trị PM2/Nginx, quy trình xử lý sự cố thường gặp và checklist kiểm tra định kỳ.
- Rà soát cùng nhóm tại văn phòng AWS để tắt các tài nguyên thử nghiệm dư thừa, tối ưu hóa chi phí vận hành thực tế.