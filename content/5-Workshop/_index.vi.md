---
title: "Workshop ProShop v2"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Triển khai ProShop v2 trên AWS

Workshop này hệ thống hóa quy trình trong báo cáo thực tập: triển khai ứng dụng web ba tầng tại `ap-southeast-1` với EC2, S3, SES, IAM và MongoDB Atlas. Đây là hướng dẫn thao tác, không phải bằng chứng rằng mọi tài nguyên AWS hiện đang hoạt động.

> **Chi phí và bảo mật:** Tài nguyên AWS có thể phát sinh phí. Dùng tài khoản workshop, kiểm tra AWS Budgets, không lưu thông tin xác thực trong repository và thực hiện bước dọn dẹp sau khi hoàn tất.

## Các bước workshop

1. [Tổng quan và kiến trúc](5.1-Workshop-overview/)
2. [Chuẩn bị](5.2-Prerequisites/)
3. [Tạo VPC và Public Subnet](5.3-VPC/)
4. [Tạo IAM Role cho EC2](5.4-IAM-Role/)
5. [Cấu hình S3 và SES](5.5-S3-SES/)
6. [Khởi chạy EC2 và kết nối bằng SSM](5.6-EC2-SSM/)
7. [Triển khai ứng dụng](5.7-App-Deployment/)
8. [Kết nối MongoDB Atlas](5.8-MongoDB-Atlas/)
9. [Kiểm thử E2E và xử lý sự cố](5.9-E2E-Troubleshooting/)
10. [Dọn dẹp tài nguyên](5.10-Cleanup/)
