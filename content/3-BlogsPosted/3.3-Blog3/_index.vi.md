---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS Cost Optimization – Làm thế nào để tiết kiệm chi phí trên AWS?

Khi sử dụng AWS, có bao giờ mọi người thắc mắc tại sao ứng dụng không có nhiều người truy cập nhưng hóa đơn hàng tháng vẫn tăng? Đôi khi nguyên nhân không nằm ở lượng người dùng mà đến từ việc quản lý tài nguyên chưa hợp lý, chẳng hạn như quên tắt EC2, sử dụng cấu hình máy chủ quá lớn hoặc lưu trữ những dữ liệu không còn cần thiết.

Trong bài viết này, mình muốn chia sẻ một số kiến thức tìm hiểu được về **AWS Cost Optimization** và cách áp dụng vào thực tế.

### 1. FinOps và những nguyên nhân gây lãng phí

**FinOps** là phương pháp quản lý chi phí Cloud thông qua ba giai đoạn: **Inform** (phân tích), **Optimize** (tối ưu) và **Operate** (vận hành, cải tiến).

Một số nguyên nhân khiến AWS Bill tăng mà chúng ta dễ bỏ qua:
- **Amazon EC2** và **Amazon RDS** chạy 24/7 dù không có nhu cầu sử dụng ngoài giờ.
- **EBS Volume** mồ côi (không còn gắn với bất kỳ EC2 instance nào).
- **NAT Gateway** chạy liên tục và chi phí truyền tải dữ liệu (Data Transfer).
- **Load Balancer** vẫn bật dù không còn phục vụ ứng dụng nào phía sau.
- **Snapshot** và **CloudWatch Logs** lưu trữ vô thời hạn.
- Cấu hình tài nguyên (Instance Type) lớn hơn nhiều so với nhu cầu tải thực tế.

Điều đáng chú ý là nhiều tài nguyên vẫn phát sinh chi phí đều đặn ngay cả khi hệ thống không có người dùng truy cập.

### 2. Làm thế nào để biết tiền đang được sử dụng vào đâu?

AWS cung cấp bộ ba công cụ cốt lõi để theo dõi và minh bạch hóa chi phí:
- **AWS Cost Explorer:** Giúp phân tích chi phí theo từng dịch vụ, Region, Account hoặc dự án. Khi hóa đơn tăng bất thường, chúng ta có thể dùng Cost Explorer để xác định ngay dịch vụ nào đang chiếm tỷ trọng cao nhất.
- **AWS Budgets:** Cho phép đặt hạn mức ngân sách và gửi cảnh báo khi chi phí thực tế hoặc dự báo đạt ngưỡng đã thiết lập. Ví dụ, nếu ngân sách mỗi tháng là `100 USD`, bạn có thể đặt cảnh báo tại các mốc `50%`, `80%` và `100%`. Tuy nhiên, AWS Budgets **không phải là giới hạn chi tiêu tuyệt đối** — đặt ngân sách `100 USD` không có nghĩa là AWS sẽ tự động ngừng tính phí khi chạm con số này (trừ khi bạn cấu hình thêm **AWS Budget Actions**).
- **AWS Cost Anomaly Detection:** Sử dụng Machine Learning để phát hiện những biến động bất thường trong chi phí — chẳng hạn một hệ thống thường tiêu tốn `5 USD/ngày` nhưng đột ngột tăng lên `30 USD/ngày` sau một bản cập nhật ứng dụng.

*Lưu ý:* Cả ba công cụ đều phụ thuộc vào dữ liệu Billing nên thông tin chi phí sẽ có độ trễ nhất định chứ không cập nhật theo thời gian thực tức thời.

### 3. Tối ưu tài nguyên với Compute Optimizer và Cost Optimization Hub

Giả sử một ứng dụng đang chạy trên EC2 với `8 vCPU` và `32 GB RAM`, nhưng trong phần lớn thời gian chỉ sử dụng một phần nhỏ tài nguyên. Việc duy trì cấu hình dư thừa này gây lãng phí đáng kể.

- **AWS Compute Optimizer:** Phân tích lịch sử mức độ sử dụng tài nguyên và đưa ra đề xuất cấu hình phù hợp hơn — quá trình này được gọi là **Rightsizing**. Tuy nhiên, không nên chỉ nhìn vào CPU trung bình để quyết định hạ cấu hình mà còn phải xem xét **Memory, Network, Disk I/O** và các khung giờ cao điểm của hệ thống.
- **AWS Cost Optimization Hub:** Giúp tập hợp và xếp hạng ưu tiên các đề xuất tiết kiệm trên toàn bộ tài khoản như:
  - Giảm kích thước tài nguyên (Rightsizing).
  - Dừng tài nguyên nhàn rỗi.
  - Xóa tài nguyên không sử dụng.
  - Nâng cấp lên thế hệ Instance mới hiệu quả hơn (Instance Generation).
  - Áp dụng **Savings Plans** hoặc **Reserved Instances**.

Một điểm rất hay của **Cost Optimization Hub** là khả năng **loại bỏ các khoản tiết kiệm bị trùng lặp (deduplication)**. Ví dụ, nếu hạ cấu hình một EC2 tiết kiệm được `20 USD/tháng`, trong khi xóa hẳn EC2 đó tiết kiệm được `50 USD/tháng`, hệ thống sẽ không cộng dồn sai thành `70 USD/tháng`.

### 4. Một số phương pháp tiết kiệm chi phí AWS

- **Compute:**
  - Sử dụng **On-Demand** khi nhu cầu tải chưa ổn định.
  - Cân nhắc **Savings Plans** hoặc **Reserved Instances** khi workload chạy ổn định dài hạn.
  - Sử dụng **Spot Instances** cho các tác vụ xử lý hàng loạt có khả năng chịu gián đoạn.
  - Tắt tài nguyên môi trường Dev/Test ngoài giờ làm việc.
  - *Nguyên tắc:* Nên tối ưu cấu hình (Rightsizing) và nhu cầu sử dụng trước khi mua các gói cam kết dài hạn.
- **Storage:**
  - Thiết lập **S3 Lifecycle** để tự động chuyển dữ liệu cũ sang tầng lưu trữ rẻ hơn hoặc xóa khi hết hạn.
  - Lựa chọn **S3 Storage Class** phù hợp (không phải Storage Class có đơn giá lưu trữ rẻ hơn thì tổng chi phí cũng thấp hơn, vì còn đi kèm phí truy xuất dữ liệu và thời gian lưu trữ tối thiểu).
  - Rà soát và xóa **EBS Volume** và **Snapshot** không còn sử dụng.
  - Thiết lập thời gian lưu giữ (**Retention Policy**) cho **CloudWatch Logs** thay vì giữ vĩnh viễn.
- **Networking & Tagging:**
  - Kiểm tra kỹ chi phí **NAT Gateway** (tính phí theo giờ chạy và dung lượng dữ liệu đi qua).
  - Hạn chế truyền dữ liệu **Cross-AZ** và **Cross-Region** không cần thiết.
  - Sử dụng **Amazon CloudFront** để cache nội dung tĩnh, giảm băng thông trực tiếp từ origin.
  - Sử dụng **Gateway VPC Endpoint** miễn phí cho **Amazon S3** và **DynamoDB** để tránh đi vòng qua NAT Gateway.
  - Gắn **Cost Allocation Tags** như `Project`, `Owner`, `Environment` và `CostCenter` để phân tách chi phí rõ ràng theo từng dự án hoặc bộ phận.

### 5. Tự động hóa việc tiết kiệm chi phí

Thay vì phải đăng nhập AWS Console mỗi ngày để kiểm tra và tắt tài nguyên thủ công, chúng ta có thể xây dựng quy trình tự động hóa.

Ví dụ, môi trường **Development** chỉ được sử dụng từ `8:00` sáng đến `18:00` chiều, từ thứ Hai đến thứ Sáu. Nếu để EC2 chạy liên tục, máy chủ sẽ hoạt động `168 giờ/tuần`, trong khi nhu cầu thực tế chỉ khoảng `50 giờ/tuần`.

Bạn có thể kết hợp **Amazon EventBridge Scheduler** với **AWS Lambda** để tự động bật và tắt EC2 theo lịch, và dùng **AWS Step Functions** nếu quy trình có nhiều bước kiểm tra phức tạp. Tuy nhiên, cần lưu ý rằng **dừng (Stop) EC2 không đồng nghĩa với việc toàn bộ chi phí liên quan biến mất** — ổ đĩa **EBS**, **Snapshot** và **Elastic IP** không gắn với máy đang chạy vẫn tiếp tục phát sinh phí.

### 6. Phân tích sơ đồ Architecture

![AWS Cost Optimization Architecture](/images/3-Blog/blog3-cost-optimization.jpg)

Trong sơ đồ đính kèm, hệ thống quản trị và tối ưu chi phí được chia thành 4 khối chức năng chính vận hành theo vòng lặp cải tiến liên tục:

1. **Cost Monitoring & Optimization (FinOps):** Tập hợp các công cụ theo dõi và phát hiện cơ hội tiết kiệm gồm **AWS Cost Explorer**, **AWS Budgets**, **AWS Cost Anomaly Detection**, **AWS Cost Optimization Hub** và **AWS Compute Optimizer**.
2. **Automation Workflow:** **Amazon EventBridge Scheduler** kích hoạt quy trình theo lịch, **AWS Step Functions** điều phối các bước kiểm tra và **AWS Lambda** thực thi hành động tối ưu; đồng thời **Amazon SNS** gửi thông báo qua email hoặc kênh chat cho đội ngũ vận hành.
3. **AWS Resources (Examples):** Các tài nguyên mục tiêu được tác động như **Amazon EC2** (Start/Stop/Rightsize), **Amazon RDS** (Start/Stop/Resize), **Amazon S3** (Lifecycle/Delete), **Elastic Load Balancing** (Cleanup), **Amazon EBS** (xóa volume dư thừa) và **NAT Gateway** (rà soát/gỡ bỏ).
4. **Governance & Observability:** **AWS IAM** kiểm soát chặt quyền thực thi của Lambda, **Amazon CloudWatch** theo dõi metrics/alarms và **AWS CloudTrail** lưu vết kiểm toán mọi thay đổi. Đối với môi trường **Production**, mọi thao tác thay đổi hoặc xóa tài nguyên đều cần quy trình đánh giá và phê duyệt trước để tránh ảnh hưởng tới hệ thống đang vận hành.

### 7. Tổng kết

Qua chủ đề này, mình nhận thấy việc tiết kiệm chi phí AWS không nhất thiết phải bắt đầu bằng những thay đổi kiến trúc phức tạp. Đôi khi chỉ cần rà soát tài nguyên đang chạy, chọn đúng cấu hình cần thiết và thiết lập lịch bật/tắt tự động cũng đã giảm được đáng kể chi phí lãng phí.

Điều quan trọng nhất là **tiết kiệm đúng chỗ** — tối ưu ngân sách dựa trên số liệu thực tế chứ không đánh đổi hiệu năng, bảo mật hay tính ổn định của hệ thống chỉ để có một hóa đơn thấp hơn.

### Hướng dẫn thiết lập nhanh

1. **Bật Cost Explorer & Cost Allocation Tags:** Truy cập **AWS Billing and Cost Management → Cost Explorer** để kích hoạt phân tích chi phí, đồng thời vào **Cost allocation tags** để kích hoạt các tag quản lý (`Project`, `Environment`, `Owner`).
2. **Tạo cảnh báo ngân sách với AWS Budgets:** Vào **Budgets → Create budget → Cost budget**, đặt hạn mức tháng và cấu hình ngưỡng cảnh báo email (`50%`, `80%`, `100%`) qua **Amazon SNS**.
3. **Kích hoạt Cost Optimization Hub & Compute Optimizer:** Mở **Cost Optimization Hub** và **Compute Optimizer** để hệ thống bắt đầu thu thập dữ liệu sử dụng và đề xuất Rightsizing cho EC2/EBS.
4. **Lập lịch tắt/mở tài nguyên Dev/Test:** Sử dụng **Amazon EventBridge Scheduler** kết hợp **AWS Lambda** (gắn IAM Role giới hạn quyền `ec2:StartInstances`, `ec2:StopInstances`) để tự động tắt các instance ngoài giờ làm việc.

### Tài liệu tham khảo

- [AWS Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Managing Costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Budget Actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
- [AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [AWS Compute Optimizer](https://aws.amazon.com/compute-optimizer/)
- [AWS Savings Plans User Guide](https://docs.aws.amazon.com/savingsplans/latest/userguide/)
- [Cost Efficiency Metric in Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-cost-efficiency.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)

`#AWS` `#FinOps` `#CostOptimization` `#AWSBilling` `#CloudFinancialManagement` `#CloudComputing` `#CloudArchitecture` `#WellArchitected`