---
title: "Worklog Tuần 2"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

- Hiểu rõ kiến trúc mạng ảo Amazon VPC, cách quy hoạch địa chỉ IP CIDR và phân tách mạng Public/Private.
- Nắm vững cơ chế định tuyến, kiểm soát bảo mật mạng (Security Groups, Network ACLs) và thực hành thiết lập hạ tầng mạng Multi-AZ trên AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu kiến trúc mạng ảo Amazon VPC <br> - Tìm hiểu quy hoạch dải địa chỉ IP CIDR <br> - Phân chia Public Subnet và Private Subnet | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tìm hiểu cơ chế định tuyến mạng qua Route Tables <br> - Nghiên cứu vai trò của Internet Gateway (IGW) và NAT Gateway cho tài nguyên trong Private Subnet | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - **[Trực tiếp tại văn phòng AWS – Tầng 26]** Làm việc tại văn phòng AWS <br> - Nghiên cứu chuyên sâu về thiết kế mạng Multi-AZ <br> - Phân biệt cơ chế hoạt động giữa Security Groups (Stateful) và Network ACLs (Stateless) | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - **Thực hành:** <br>&emsp; + Thiết lập hạ tầng mạng VPC đa vùng sẵn sàng (Multi-AZ) tại Region Singapore (`ap-southeast-1`) <br>&emsp; + Cấu hình Route Tables, IGW và NAT Gateway | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - **Thực hành:** <br>&emsp; + Cấu hình kết nối VPC Peering giữa các VPC <br>&emsp; + Kiểm thử luồng truyền tải dữ liệu nội bộ giữa các Subnet | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Vẽ sơ đồ kiến trúc mạng VPC bằng công cụ Draw.io <br> - Tổng kết nội dung học tập và thực hành tuần 2 | 03/10/2026 | 03/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 2:

- Nắm vững kiến trúc mạng ảo Amazon VPC và biết cách chia dải địa chỉ IP CIDR hợp lý cho từng lớp Subnet.
- Hiểu rõ luồng đi của gói tin thông qua Route Tables, Internet Gateway (cho Public Subnet) và NAT Gateway (cho Private Subnet truy cập Internet chiều ra).
- Phân biệt được hai lớp bảo mật mạng: Security Groups (lọc lưu lượng ở cấp độ Instance, cơ chế Stateful) và Network ACLs (lọc lưu lượng ở cấp độ Subnet, cơ chế Stateless).
- Triển khai thành công hạ tầng VPC Multi-AZ tại Region `ap-southeast-1` và kết nối thông suốt giữa hai VPC thông qua VPC Peering.
- Hoàn thiện sơ đồ kiến trúc mạng VPC trực quan trên Draw.io phục vụ lưu trữ tài liệu kỹ thuật.