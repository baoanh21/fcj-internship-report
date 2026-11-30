---
title: "Worklog Tuần 3"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

- Nắm vững kiến thức cốt lõi về dịch vụ máy chủ ảo Amazon EC2, các dòng Instance Types, AMI và các mô hình tối ưu chi phí.
- Thực hành khởi chạy EC2 Linux, tự động hóa cấu hình qua User Data, kết nối an toàn bằng SSH / AWS Systems Manager (Session Manager) và tạo Custom AMI.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ máy chủ ảo Amazon EC2 <br> - Phân loại các dòng Instance Types (`t2`/`t3`, `m5`, `c5`...) <br> - Nghiên cứu Amazon Machine Image (AMI) và Key Pairs | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** <br>&emsp; + Khởi tạo máy chủ ảo EC2 Linux <br>&emsp; + Kết nối từ xa qua giao thức SSH <br>&emsp; + Cấu hình Security Group mở các cổng dịch vụ cần thiết | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Nghiên cứu các mô hình tính phí EC2: On-Demand, Reserved Instances, Spot Instances và Savings Plans nhằm tối ưu hóa chi phí vận hành | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - **Thực hành:** <br>&emsp; + Viết kịch bản User Data (Bash script) để tự động cài đặt web server (Nginx/Node.js) ngay khi khởi chạy EC2 Instance | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - **[Trực tiếp tại văn phòng AWS – Tầng 26]** Làm việc tại văn phòng AWS <br> - **Thực hành:** Truy cập máy chủ an toàn qua AWS Systems Manager (Session Manager) không cần mở cổng SSH <br> - Tự kiểm thử và gỡ lỗi cấu hình bài lab EC2 | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - **Thực hành:** Tạo Custom AMI để đóng gói và sao lưu cấu hình máy chủ <br> - Tổng hợp ghi chú và nhật ký thực hành tuần 3 | 10/10/2026 | 10/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

- Hiểu rõ đặc điểm của từng nhóm EC2 Instance Types để lựa chọn cấu hình phù hợp với bài toán thực tế.
- Khởi tạo thành công máy chủ EC2 Linux, quản lý quyền truy cập thông qua Key Pairs và quy tắc tường lửa Security Group.
- Phân biệt được ưu, nhược điểm của các gói cước EC2 (On-Demand, Reserved, Spot, Savings Plans) để tối ưu ngân sách vận hành.
- Tự động hóa quá trình cài đặt môi trường Nginx/Node.js khi boot máy chủ bằng EC2 User Data.
- Biết cách sử dụng AWS Systems Manager (Session Manager) kết hợp IAM Role để truy cập terminal máy chủ bảo mật mà không cần mở cổng 22 (SSH) ra Internet, đồng thời đóng gói thành công Custom AMI.