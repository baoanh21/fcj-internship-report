---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# ProShop v2 — E-Commerce Platform on AWS
## Giải pháp triển khai nền tảng thương mại điện tử MERN Stack tích hợp Amazon EC2, Amazon S3 và Amazon SES

---

### 1. Tóm tắt điều hành

**ProShop v2** là nền tảng thương mại điện tử toàn diện xây dựng trên **MERN Stack** (MongoDB, Express.js, React 18 + Redux Toolkit, Node.js 18), cung cấp đầy đủ nghiệp vụ bán hàng trực tuyến: danh mục và tìm kiếm sản phẩm, đánh giá, giỏ hàng, quy trình thanh toán (PayPal), cùng hệ thống quản trị (Admin) cho sản phẩm, người dùng và đơn hàng.

Đề xuất này trình bày phương án chuyển dịch ProShop v2 từ môi trường phát triển cục bộ (`localhost`) lên hạ tầng đám mây **Amazon Web Services (AWS)** tại khu vực **Asia Pacific (Singapore) — `ap-southeast-1`**. Kiến trúc kết hợp **Amazon EC2** để vận hành ứng dụng web, **Amazon S3** để lưu trữ và phân phối hình ảnh sản phẩm, **Amazon SES** để tự động gửi email xác nhận đơn hàng, cùng **AWS IAM** để kiểm soát phân quyền an toàn không cần khóa cứng. Toàn bộ giải pháp được tối ưu nằm gọn trong **AWS Free Tier** cho giai đoạn workshop/demo và duy trì chi phí thấp khi vận hành thực tế.

---

### 2. Tuyên bố vấn đề

#### Vấn đề hiện tại
Ứng dụng ProShop v2 hiện chỉ vận hành trên máy cá nhân (`localhost:3000` và `localhost:5000`), tồn tại 3 hạn chế chính khiến hệ thống chưa thể đưa vào khai thác thực tế:
- **Chưa có hạ tầng lưu trữ ứng dụng công khai:** Không thể truy cập qua Internet 24/7; mọi dữ liệu phiên và tiến trình ứng dụng phụ thuộc hoàn toàn vào máy trạm phát triển.
- **Lưu trữ ảnh sản phẩm cục bộ (`uploads/` qua `multer.diskStorage`):** Ảnh gắn chặt vào ổ đĩa cục bộ của server, dễ mất dữ liệu khi thay mới hoặc mở rộng máy chủ, đồng thời gây lãng phí dung lượng EBS và băng thông ứng dụng.
- **Thiếu cơ chế thông báo giao dịch tự động:** Khi khách hàng đặt hàng (`POST /api/orders`) hoặc thanh toán thành công (`PUT /api/orders/:id/pay`), hệ thống chưa gửi email xác nhận đơn hàng, làm giảm trải nghiệm và độ tin cậy giao dịch.

#### Giải pháp
Hệ thống được tái cấu trúc theo hướng cloud-native trên AWS với 3 dịch vụ trọng tâm:
- Triển khai toàn bộ ứng dụng web (Express REST API + bản build React `frontend/build`) lên **Amazon EC2** chạy Ubuntu LTS, sử dụng **Nginx** làm Reverse Proxy và **PM2** quản lý tiến trình.
- Thay thế lưu trữ ảnh cục bộ trong `backend/routes/uploadRoutes.js` bằng **Amazon S3** thông qua AWS SDK v3 (`@aws-sdk/client-s3`), trả về đường dẫn HTTPS công khai trực tiếp từ S3.
- Tích hợp **Amazon SES** (`@aws-sdk/client-ses`) vào `backend/controllers/orderController.js` để tự động gửi email HTML xác nhận đơn hàng ngay sau khi đơn được tạo/thanh toán.
- Kết nối cơ sở dữ liệu đám mây **MongoDB Atlas** qua giao thức mã hóa TLS/SRV và sử dụng **IAM Role** gắn trực tiếp vào EC2 để gọi S3 và SES an toàn.

#### Mục tiêu & Phạm vi
- **Trong phạm vi (In-Scope):** Tích hợp S3 (upload ảnh sản phẩm) và SES (email xác nhận đơn hàng) vào mã nguồn backend; khởi tạo S3 Bucket, SES Identity, IAM Role, VPC Security Group, EC2 Ubuntu + PM2 + Nginx; xử lý cấu hình JWT cookie phù hợp môi trường deploy và kiểm thử đầu-cuối (E2E).
- **Ngoài phạm vi (Out-of-Scope):** Thiết lập Multi-AZ Auto Scaling / Application Load Balancer, triển khai CloudFront CDN / AWS WAF, di chuyển database từ MongoDB Atlas sang Amazon DocumentDB, và xây dựng pipeline CI/CD tự động.

#### Lợi ích và hoàn vốn đầu tư (ROI)
Giải pháp giúp tách biệt hoàn toàn lớp xử lý (Stateless Compute trên EC2) khỏi lớp lưu trữ media (S3) và lớp gửi thông báo (SES), tăng độ bền dữ liệu ảnh lên `99,999999999%` (11 số 9), tự động hóa quy trình xác nhận đơn hàng và sẵn sàng mở rộng quy mô. Trong 12 tháng đầu, toàn bộ hạ tầng tận dụng **AWS Free Tier** với chi phí ước tính **\$0.00/tháng** (sau Free Tier chỉ khoảng **\$12.36/tháng**), không phát sinh chi phí mua máy chủ vật lý.

---

### 3. Kiến trúc giải pháp

Nền tảng áp dụng kiến trúc ứng dụng web đám mây trên **AWS Cloud (`ap-southeast-1`)** tách bạch rõ giữa tầng tính toán, tầng lưu trữ tệp tĩnh, tầng gửi email giao dịch và tầng cơ sở dữ liệu. Yêu cầu từ người dùng và quản trị viên đi qua **Nginx Reverse Proxy** trên **Amazon EC2** (nằm trong **Public Subnet** của **Amazon VPC**) tới ứng dụng **Node.js / Express** chạy dưới **PM2** ở chế độ production (`NODE_ENV=production` phục vụ đồng thời REST API và giao diện tĩnh `frontend/build`). Khi Admin tải ảnh sản phẩm, backend sử dụng **IAM Role** và **AWS SDK v3** đẩy trực tiếp ảnh lên **Amazon S3** rồi trả URL công khai cho trình duyệt; khi khách hàng đặt hàng, backend lưu dữ liệu vào **MongoDB Atlas** và kích hoạt **Amazon SES** gửi email xác nhận đơn hàng tới hộp thư khách hàng.

![ProShop v2 AWS Architecture](/images/2-Proposal/aws_proshop_architecture.jpg)

#### Luồng nghiệp vụ chi tiết (Upload ảnh S3 & Gửi email SES)

```mermaid
sequenceDiagram
    actor User as Users / Admin
    participant EC2 as Amazon EC2 (Nginx + Express)
    participant S3 as Amazon S3 (Product Images)
    participant DB as MongoDB Atlas (proshop)
    participant SES as Amazon SES (Order Emails)

    Note over User,S3: Luồng 1 - Quản trị viên tải ảnh sản phẩm lên S3
    User->>EC2: 1. POST /api/upload (multipart/form-data)
    EC2->>S3: 2. PutObjectCommand (AWS SDK v3 + IAM Role)
    S3-->>EC2: Trả về trạng thái 200 OK
    EC2-->>User: 3. Trả về URL ảnh công khai trên S3

    Note over User,SES: Luồng 2 - Khách hàng đặt hàng & nhận email xác nhận
    User->>EC2: 1. POST /api/orders (thông tin đơn hàng)
    EC2->>DB: 2. Lưu bản ghi Order (TLS / MongoDB SRV)
    DB-->>EC2: Trả về createdOrder
    EC2->>SES: 3. SendEmailCommand (HTML hóa đơn xác nhận)
    SES-->>User: Gửi email tới Customer Inbox
    EC2-->>User: 201 Created (chi tiết đơn hàng)
```

#### Dịch vụ AWS sử dụng
- **Amazon EC2:** Máy chủ ảo Ubuntu LTS (`t3.micro` / `t2.micro`) lưu trữ và vận hành toàn bộ ứng dụng ProShop v2 (Nginx + Node.js/Express + PM2 + bản build React).
- **Amazon S3:** Lưu trữ tập trung toàn bộ hình ảnh sản phẩm (`1 bucket`), phân phối trực tiếp qua HTTPS URL công khai, thay thế hoàn toàn thư mục `uploads/` cục bộ.
- **Amazon SES:** Dịch vụ gửi email giao dịch tự động gửi thư xác nhận đơn hàng và xác nhận thanh toán tới khách hàng ngay khi phát sinh giao dịch.
- **AWS IAM:** Tạo **IAM Role (Instance Profile)** gắn trực tiếp cho EC2 với chính sách đặc quyền tối thiểu (*Least Privilege*), cho phép gọi `s3:PutObject` và `ses:SendEmail` mà không cần lưu khóa truy cập (`Access Key`) trong mã nguồn.
- **Amazon VPC & Security Group:** Cung cấp hạ tầng mạng và tường lửa trạng thái (stateful firewall), chỉ mở các cổng cần thiết (`80` HTTP, `443` HTTPS, `22` SSH giới hạn theo IP quản trị).
- **AWS Budgets & Amazon CloudWatch:** Giám sát tài nguyên EC2 cơ bản và thiết lập cảnh báo ngân sách tự động tránh phát sinh chi phí ngoài dự kiến.

#### Thiết kế thành phần
- **Tầng trình diễn & Reverse Proxy:** **Nginx** chạy trên EC2 tiếp nhận lưu lượng HTTP/HTTPS (cổng `80`/`443`), cấu hình giới hạn kích thước upload (`client_max_body_size 10M`) và chuyển tiếp yêu cầu tới Express ở `127.0.0.1:5000`.
- **Tầng xử lý ứng dụng (Backend & Frontend Build):** **Node.js 18 + Express.js** quản lý bởi **PM2** (tự khởi động lại khi gặp sự cố), xử lý API `/api/products`, `/api/users`, `/api/orders`, `/api/upload` và phục vụ giao diện React từ `frontend/build`.
- **Tầng lưu trữ tệp tĩnh (Object Storage):** **Amazon S3 Bucket** thiết lập *Bucket Policy* chỉ cho phép đọc công khai (`s3:GetObject`) để trình duyệt tải ảnh sản phẩm nhanh và ổn định; quyền ghi (`s3:PutObject`) chỉ dành riêng cho IAM Role của EC2.
- **Tầng gửi email giao dịch:** Module `backend/utils/sendEmail.js` tích hợp `@aws-sdk/client-ses` gửi email HTML (mã đơn hàng, danh sách sản phẩm, địa chỉ giao hàng, tổng tiền), bọc trong `try/catch` để lỗi email không làm gián đoạn giao dịch đặt hàng.
- **Tầng cơ sở dữ liệu:** **MongoDB Atlas** (`proshop` database) lưu trữ thông tin người dùng, sản phẩm, đánh giá và đơn hàng, chỉ cho phép kết nối từ địa chỉ IP của EC2 qua TLS/SRV.
- **Tầng bảo mật & định danh:** Xác thực người dùng bằng **JWT HTTP-only Cookie** (bổ sung biến `COOKIE_SECURE` để linh hoạt giữa HTTP và HTTPS), kết hợp **IAM Role** cho toàn bộ giao tiếp giữa EC2 với các dịch vụ AWS.

#### Đối chiếu AWS Well-Architected Framework
- **Bảo mật (Security):** Dùng IAM Role thay cho IAM User Access Key cứng; tách quyền Public Read / Private Write trên S3; giới hạn cổng trên Security Group.
- **Độ tin cậy (Reliability):** Lưu trữ ảnh trên S3 (`99,999999999%` durability), PM2 tự phục hồi tiến trình Node.js khi crash, lỗi gửi email SES được cô lập không ảnh hưởng đơn hàng.
- **Hiệu năng (Performance Efficiency):** Chọn vùng `ap-southeast-1` (Singapore) giảm độ trễ cho người dùng tại Việt Nam; trình duyệt tải trực tiếp ảnh từ S3 giúp giảm tải băng thông cho EC2.
- **Tối ưu chi phí (Cost Optimization):** Khai thác tối đa AWS Free Tier (`t3.micro`, S3 5 GB, SES 3.000 email/tháng) và MongoDB Atlas M0 miễn phí.

---

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai
Dự án gồm 2 phần — **tích hợp dịch vụ AWS vào mã nguồn** và **triển khai hạ tầng trên AWS** — trải qua 4 giai đoạn:
1. **Thiết kế kiến trúc & cấu hình tài nguyên AWS:** Tạo S3 Bucket + Bucket Policy, xác minh Email Identity trên Amazon SES, tạo IAM Policy/Role cho EC2, và bật AWS Budgets Alert.
2. **Tích hợp mã nguồn S3 & SES (Backend):** Cài đặt `@aws-sdk/client-s3` và `@aws-sdk/client-ses`; chuyển `backend/routes/uploadRoutes.js` từ `multer.diskStorage` sang `multer.memoryStorage()` + `PutObjectCommand`; xây dựng `backend/utils/sendEmail.js` và tích hợp vào `backend/controllers/orderController.js`; điều chỉnh `COOKIE_SECURE` trong `backend/utils/generateToken.js`.
3. **Khởi tạo & triển khai lên Amazon EC2:** Tạo EC2 Ubuntu gắn IAM Role, mở Security Group (`22`, `80`, `443`), thêm IP EC2 vào Network Access của MongoDB Atlas; cài Node.js 18, Git, PM2, Nginx; cấu hình `.env`, chạy `npm run build` và khởi chạy bằng PM2 + Nginx Reverse Proxy.
4. **Kiểm thử đầu-cuối (E2E) & nghiệm thu:** Kiểm thử đăng nhập, Admin tải ảnh sản phẩm lên S3, khách hàng đặt hàng và kiểm tra email xác nhận từ SES, rà soát log PM2/Nginx và bảo mật.

#### Yêu cầu kỹ thuật
- **Ứng dụng ProShop v2:** Node.js `v18.x`, Express 4, Mongoose 7, React 18 (Create React App build tĩnh), Multer (memory storage, lọc định dạng `jpg/jpeg/png/webp`, giới hạn `5 MB`).
- **Tích hợp AWS SDK v3:** `@aws-sdk/client-s3` (tải ảnh dạng buffer lên S3 với `ContentType` chuẩn) và `@aws-sdk/client-ses` (gửi email UTF-8 HTML).
- **Môi trường máy chủ EC2:** Ubuntu 22.04/24.04 LTS, tạo thêm `2 GB Swap` để tránh thiếu RAM khi build React trên instance `1 GB RAM`, PM2 cấu hình `pm2 startup` + `pm2 save`, Nginx reverse proxy.

---

### 5. Lộ trình & Mốc triển khai

| Giai đoạn | Thời gian | Nội dung thực hiện | Mốc bàn giao (Milestone) |
| --- | --- | --- | --- |
| **Giai đoạn 1: Thiết lập AWS** | Ngày 1 | Tạo S3 Bucket, xác minh SES Identity, tạo IAM Role (Least Privilege), thiết lập AWS Budgets. | Hạ tầng S3, SES, IAM sẵn sàng. |
| **Giai đoạn 2: Tích hợp Backend** | Ngày 2 | Viết code tích hợp S3 (`uploadRoutes.js`) và SES (`sendEmail.js`, `orderController.js`), chỉnh `generateToken.js`, test cục bộ. | Upload ảnh lên S3 và nhận email SES thành công ở local. |
| **Giai đoạn 3: Triển khai EC2** | Ngày 3 | Khởi tạo EC2 Ubuntu, cấu hình Swap/Node/PM2/Nginx, mở IP trên MongoDB Atlas, deploy `frontend/build` & backend. | Website ProShop v2 hoạt động công khai qua IP/tên miền EC2. |
| **Giai đoạn 4: Kiểm thử E2E** | Ngày 4 | Chạy toàn bộ kịch bản kiểm thử (đăng nhập, quản lý sản phẩm + ảnh S3, đặt hàng + email SES), kiểm tra bảo mật & log. | 100% kịch bản kiểm thử đạt yêu cầu. |
| **Giai đoạn 5: Tài liệu & Demo** | Ngày 5 | Hoàn thiện tài liệu hướng dẫn vận hành (Runbook), slide trình bày và demo trực tiếp Workshop. | Hoàn tất báo cáo & bản demo trực tuyến. |

---

### 6. Ước tính ngân sách

Chi phí được ước tính theo đơn giá khu vực **Asia Pacific (Singapore) — `ap-southeast-1`** (có thể đối chiếu trực tiếp trên [AWS Pricing Calculator](https://calculator.aws/)), giả định vận hành **24/7 (730 giờ/tháng)** với quy mô ~5 GB ảnh sản phẩm và 3.000 email xác nhận/tháng trong giai đoạn Free Tier (mở rộng lên 10 GB và 5.000 email/tháng ở giai đoạn vận hành chuẩn).

#### Chi phí hạ tầng

| Dịch vụ | Cấu hình / Mức sử dụng dự kiến | AWS Free Tier (12 tháng đầu) | Sau Free Tier (On-Demand / tháng) |
| --- | --- | --- | --- |
| **Amazon EC2** | 1 × `t3.micro` (2 vCPU, 1 GB RAM, Linux, 730 giờ/tháng) | \$0.00 *(750 giờ miễn phí/tháng)* | ~\$9.64 *(\$0.0132/giờ)* |
| **Amazon EBS** | 20 GB ổ đĩa `gp3` gắn cho EC2 | \$0.00 *(30 GB miễn phí/tháng)* | ~\$1.92 *(\$0.096/GB)* |
| **Amazon S3 (Standard)** | 5 GB lưu trữ (10 GB sau Free Tier), 20.000 GET, 2.000 PUT | \$0.00 *(5 GB + 20k GET + 2k PUT miễn phí)* | ~\$0.30 |
| **Amazon SES** | 3.000 email/tháng (5.000 email sau Free Tier) | \$0.00 *(3.000 email miễn phí/tháng)* | ~\$0.50 *(\$0.10 / 1.000 email)* |
| **Data Transfer Out** | Lưu lượng Internet đi ra < 100 GB/tháng | \$0.00 *(100 GB miễn phí/tháng)* | \$0.00 |
| **IAM / VPC / Security Group** | Quản lý phân quyền & mạng | \$0.00 | \$0.00 |
| **MongoDB Atlas** | M0 Shared Cluster (512 MB, miễn phí trọn đời) | \$0.00 | \$0.00 |
| **Tên miền + SSL (tùy chọn)** | Tên miền `.com` (~\$12/năm) + SSL Let's Encrypt (\$0) | ~\$1.00 *(nếu mua tên miền)* | ~\$1.00 |

#### Tổng ước tính
- **Trong AWS Free Tier (12 tháng đầu):** **\$0.00/tháng** (**\$0.00/năm**, hoặc ~\$12/năm nếu đăng ký tên miền riêng).
- **Sau AWS Free Tier (On-Demand):** **~\$12.36/tháng** (**~\$148.32/năm** chưa gồm tên miền).

---

### 7. Đánh giá rủi ro

#### Ma trận rủi ro
- **Amazon SES bị giới hạn ở chế độ Sandbox** (chỉ gửi được tới email đã xác minh): Ảnh hưởng **Cao**, xác suất **Cao** (mặc định trên tài khoản AWS mới).
- **Lỗi cookie đăng nhập (`secure: true`) khi chạy EC2 trên HTTP thuần:** Ảnh hưởng **Cao**, xác suất **Trung bình**.
- **Rò rỉ thông tin xác thực AWS hoặc cấu hình sai quyền Public Write trên S3:** Ảnh hưởng **Rất cao**, xác suất **Thấp**.
- **EC2 hết RAM (OOM) khi chạy `npm run build` frontend trên instance 1 GB RAM:** Ảnh hưởng **Trung bình**, xác suất **Trung bình**.
- **Mất kết nối giữa EC2 và MongoDB Atlas do đổi IP hoặc chưa whitelist:** Ảnh hưởng **Cao**, xác suất **Trung bình**.
- **Vượt ngân sách Free Tier do quên tắt tài nguyên hoặc upload quá tải:** Ảnh hưởng **Trung bình**, xác suất **Thấp**.

#### Chiến lược giảm thiểu
- **SES Sandbox:** Xác minh sẵn email gửi và các email nhận dùng cho demo trên SES Identities; ghi chú rõ quy trình *Request Production Access* khi triển khai thực tế.
- **Cookie & HTTPS:** Tách biến môi trường `COOKIE_SECURE` trong `generateToken.js`; khuyến nghị gắn tên miền + chứng chỉ SSL miễn phí (Certbot) để bật HTTPS.
- **Bảo mật AWS & S3:** Dùng **IAM Role** gắn trực tiếp cho EC2 (không lưu Access Key trong `.env`); S3 chỉ mở quyền `s3:GetObject` công khai, chặn mọi quyền ghi từ bên ngoài.
- **Tài nguyên EC2:** Tạo sẵn **2 GB Swap file** trước khi build frontend; giới hạn dung lượng ảnh upload (`5 MB`) trong Multer và Nginx.
- **Kết nối MongoDB Atlas:** Cấp **Elastic IP** cho EC2 và khai báo cụ thể IP đó trong mục *Network Access* của MongoDB Atlas.
- **Kiểm soát chi phí:** Tạo **AWS Budgets Alert** cảnh báo khi chi phí dự báo vượt \$1.00; bọc lời gọi gửi email SES trong `try/catch` để lỗi email không làm hỏng đơn hàng.

#### Kế hoạch dự phòng
- Nếu Amazon SES gặp sự cố hoặc chưa xác minh kịp địa chỉ nhận, hệ thống vẫn lưu đơn hàng thành công trên MongoDB Atlas và ghi log lỗi vào PM2 để xử lý gửi lại sau.
- Nếu quá trình build frontend trên EC2 bị thiếu bộ nhớ, thực hiện build `frontend/build` trên máy phát triển rồi đồng bộ sang EC2.
- Lưu trữ sẵn file cấu hình Nginx, cấu trúc `.env.example` và script cài đặt để có thể dựng lại EC2 mới trong vòng 15 phút khi cần khôi phục.

---

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật
Chuyển đổi hoàn toàn ProShop v2 từ ứng dụng chạy cục bộ sang hệ thống thương mại điện tử hoạt động thực tế trên hạ tầng AWS, tách biệt hoàn toàn ảnh sản phẩm lên **Amazon S3**, tự động hóa email xác nhận đơn hàng qua **Amazon SES** và áp dụng chuẩn bảo mật **IAM Role** trên **Amazon EC2**.

#### Giá trị dài hạn
Tạo nền tảng kiến trúc đám mây chuẩn mực theo **AWS Well-Architected Framework**, dễ dàng mở rộng thêm các dịch vụ AWS ở giai đoạn tiếp theo như **Amazon CloudFront** (tăng tốc tải ảnh S3 toàn cầu), **Application Load Balancer + Auto Scaling Group** (chịu tải cao), **AWS Secrets Manager** và **CI/CD (GitHub Actions / AWS CodeDeploy)**.