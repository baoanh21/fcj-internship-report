---
title: "Các bài blogs đã đăng"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây liệt kê và giới thiệu các bài viết kỹ thuật mà nhóm đã chia sẻ trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) từ quá trình tìm hiểu và triển khai thực tế trên AWS.

### [Blog 1 - Tụi mình đóng cổng 22 rồi mà vẫn vào server ngon lành](3.1-Blog1/)
- **Link bài viết gốc:** [Xem trên AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352733262158299&hoisted_section_header_type=recently_seen&locale=vi_VN)
- **Tóm tắt:** Bài viết chia sẻ trải nghiệm chuyển từ cách dùng chung file key `.pem` và mở cổng `22` trên Security Group sang sử dụng **AWS Systems Manager Session Manager**. Nội dung đi sâu vào cơ chế đảo ngược chiều kết nối của SSM Agent, cách gắn IAM Role `AmazonSSMManagedInstanceCore`, ghi log phiên qua CloudTrail/S3/CloudWatch Logs cũng như các lưu ý về SSH tunneling và private subnet.

### [Blog 2 - Email xác nhận đơn hàng chạy ngon trên máy mình, gửi cho khách thì im re](3.2-Blog2/)
- **Link bài viết gốc:** [Xem trên AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2353316268766665&hoisted_section_header_type=recently_seen&locale=vi_VN)
- **Tóm tắt:** Bài viết đúc kết kinh nghiệm thực tế khi tích hợp **Amazon SES** để gửi email xác nhận đơn hàng tự động. Nội dung giải thích giới hạn của chế độ SES Sandbox trên tài khoản mới, quy trình chuẩn bị xin Production Access, cách bắt sự kiện bounce/complaint qua Configuration Set và Amazon SNS, cùng kinh nghiệm cô lập lỗi gửi mail bằng `try/catch` để không làm gián đoạn luồng đặt hàng.

### [Blog 3 - AWS Cost Optimization – Làm thế nào để tiết kiệm chi phí trên AWS?](3.3-Blog3/)
- **Link bài viết gốc:** [Xem trên AWS Study Group (Facebook)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352451235519835?locale=vi_VN)
- **Tóm tắt:** Bài viết tổng hợp kiến thức FinOps thực tiễn giúp nhận diện các nguồn gây lãng phí tài nguyên và tối ưu hóa chi phí vận hành trên AWS. Nội dung hướng dẫn sử dụng **Cost Explorer**, **AWS Budgets**, **Cost Anomaly Detection**, tối ưu cấu hình với **Compute Optimizer** và **Cost Optimization Hub**, kết hợp tự động hóa lịch tắt/mở tài nguyên bằng **EventBridge Scheduler**, **Step Functions** và **Lambda**.