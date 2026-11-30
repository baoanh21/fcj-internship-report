---
title: "Worklog Tuần 4"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

- Nắm vững các dịch vụ lưu trữ cốt lõi trên AWS bao gồm Amazon EBS (Block Storage), Amazon EFS (File Storage) và Amazon S3 (Object Storage).
- Thực hành quản lý vòng đời dữ liệu S3, mở rộng ổ đĩa EBS và phân phối nội dung tĩnh hiệu năng cao qua Amazon CloudFront.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu giải pháp lưu trữ khối Amazon EBS <br> - Phân biệt các loại ổ đĩa (`gp3`, `io2`) và cơ chế tạo EBS Snapshot sao lưu dữ liệu | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - **Thực hành:** <br>&emsp; + Gắn thêm ổ đĩa EBS vào máy chủ EC2 <br>&emsp; + Mở rộng dung lượng phân vùng trên hệ điều hành Linux <br>&emsp; + Khôi phục dữ liệu từ EBS Snapshot | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Nghiên cứu dịch vụ lưu trữ đối tượng Amazon S3: Buckets, Objects, Versioning, Bucket Policies và cơ chế Block Public Access | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu các lớp lưu trữ S3 Storage Classes (Standard, Intelligent-Tiering, Glacier) <br> - Thiết lập S3 Lifecycle Rules tự động chuyển đổi lớp lưu trữ và xóa dữ liệu hết hạn | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - **[Trực tiếp tại văn phòng AWS – Tầng 26]** Làm việc tại văn phòng AWS <br> - **Thực hành:** Triển khai lưu trữ tài nguyên tĩnh trên Amazon S3 kết hợp mạng phân phối nội dung Amazon CloudFront | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - So sánh đặc điểm kỹ thuật, độ trễ và chi phí giữa EBS, EFS và S3 <br> - Tổng kết kiến thức tuần 4 | 17/10/2026 | 17/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

- Phân biệt được các loại ổ đĩa EBS (`gp3`, `io2`) và thực hành thành công thao tác gắn volume, mở rộng phân vùng Linux không gián đoạn dịch vụ cũng như khôi phục từ Snapshot.
- Làm chủ các tính năng bảo mật và quản trị trên Amazon S3 như Versioning, Bucket Policy và Block Public Access.
- Biết cách tối ưu chi phí lưu trữ dài hạn bằng S3 Storage Classes và cấu hình quy tắc tự động S3 Lifecycle Rules.
- Triển khai thành công mô hình kết hợp Amazon S3 và Amazon CloudFront để phân phối tệp tĩnh với tốc độ phản hồi nhanh và bảo mật.
- Hệ thống hóa được bảng tiêu chí lựa chọn giữa EBS, EFS và S3 cho từng thành phần của ứng dụng web.