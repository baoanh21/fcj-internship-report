---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Email xác nhận đơn hàng chạy ngon trên máy mình, gửi cho khách thì im re

Chuyện hơi buồn cười. Mình viết xong hàm gửi email hóa đơn cho shop, test bằng email của chính mình thì thư về ngay, đẹp luôn. Mình khoe với nhóm. Một bạn đặt thử đơn bằng email của bạn ấy, đợi mãi không thấy gì. Mở log backend không có lỗi, kiểm tra code cũng không sai. Ngồi gãi đầu một lúc mới nhớ ra: tài khoản AWS mới thì **Amazon SES** luôn mặc định nằm trong chế độ **Sandbox**.

**Sandbox** nghĩa là gì? Theo tài liệu của AWS, ở chế độ này bạn chỉ gửi được thư tới những địa chỉ đã được xác minh (**Verified Identities**) và **Mailbox Simulator**, với giới hạn tối đa **200 thư mỗi ngày**. Mail của mình chạy được vì trước đó mình đã verify rồi, còn mail của bạn cùng nhóm thì chưa. Cách tụi mình xử lý tạm lúc demo là verify sẵn vài email nhận thử trong mục **SES Identities**, còn muốn gửi cho khách hàng thật thì bắt buộc phải gửi yêu cầu mở quyền **Production Access**.

![Email đơn hàng với SES: chạy được khác gửi được cho khách](/images/3-Blog/blog2-ses-sandbox.jpg)

### Những điểm rút ra trong quá trình triển khai

- **Chuẩn bị kỹ trước khi xin Production Access:** Blog của AWS khuyên nên kiểm thử quy trình xử lý **Bounce** (thư bị trả lại), **Complaint** (báo cáo spam) và **Unsubscribe** trước khi nộp đơn xin lên Production. Khi điền biểu mẫu, cần mô tả cụ thể loại thư (Transactional hay Marketing), nguồn thu thập danh sách email và cách hệ thống loại bỏ email lỗi thay vì viết chung chung kiểu *"xin chuyển khỏi sandbox"*. SES kiểm soát rất chặt danh tiếng người gửi (*Sender Reputation*): tỷ lệ bounce hoặc complaint cao sẽ làm giảm uy tín tài khoản.
- **Theo dõi sự kiện Bounce qua Configuration Set và SNS:** SES bắn thông báo sự kiện thông qua **Amazon SNS** theo hai cách: gắn trực tiếp trên Verified Identity hoặc tạo **Configuration Set** rồi thêm **Event Destination** trỏ tới **SNS Topic**. Cách thứ hai gọn và linh hoạt hơn vì gom được sự kiện theo từng luồng email.
- **3 cái bẫy dễ quên khi cấu hình SES + SNS:**
  1. Lúc gọi API gửi thư (`SendEmailCommand`), bắt buộc phải truyền đúng tham số `ConfigurationSetName` thì SES mới phát sinh sự kiện.
  2. **SNS Topic** phải nằm cùng **AWS Region** với SES.
  3. Phải cấp quyền trong **Access Policy** của SNS Topic để dịch vụ SES được phép `sns:Publish` vào topic đó (lưu ý SNS có tính phí gửi thông báo theo đơn giá tiêu chuẩn, dù rất nhỏ).
- **Mở rộng xử lý tự động từ SNS:** Từ một SNS Topic, có thể rẽ ra hai hướng: gửi email cảnh báo cho nhóm vận hành khi tỷ lệ bounce tăng đột biến, và gọi tới một **HTTPS Endpoint** của backend (ví dụ `/ses-events`) để tự động đánh dấu email lỗi trong database, tránh gửi lặp lại ở các lần sau.
- **Cô lập lỗi gửi mail bằng `try/catch`:** Lệnh gọi SES trong luồng đặt hàng của tụi mình được bọc khối `try/catch` riêng. Nếu SES gặp sự cố hoặc chạm giới hạn Sandbox, đơn hàng vẫn được lưu thành công vào database và khách vẫn đặt hàng bình thường — không ai muốn mất đơn chỉ vì một email chưa gửi được.

Nếu bạn đang làm tính năng gửi email xác nhận, hãy nhớ test thử với một địa chỉ **chưa verify** trước khi báo *"xong rồi"* — mình đã học được bài học đó bằng một pha mất mặt nhẹ trước cả nhóm.

Ở dự án của mọi người, các bạn đang xử lý email bị bounce theo cách nào — tự động gắn cờ trong database qua webhook hay thỉnh thoảng mới vào Console kiểm tra?

### Hướng dẫn cấu hình nhanh

1. **Xác minh danh tính gửi/nhận (Sandbox):** Vào **Amazon SES → Identities → Create identity**, xác minh địa chỉ email gửi và các email nhận thử nghiệm (hoặc dùng tính năng *Request production access* khi triển khai thực tế).
2. **Tạo SNS Topic nhận sự kiện:** Vào **Amazon SNS → Topics → Create topic** (chọn loại *Standard*, cùng Region với SES) và đảm bảo Access Policy cho phép `ses.amazonaws.com` thực hiện `SNS:Publish`.
3. **Tạo Configuration Set:** Vào **Amazon SES → Configuration sets → Create set**, thêm **Event destination** chọn các sự kiện `Hard bounces` và `Complaints` trỏ về SNS Topic vừa tạo.
4. **Truyền tham số trong code & bọc `try/catch`:** Khi gọi `SendEmailCommand` từ AWS SDK v3, truyền thêm thuộc tính `ConfigurationSetName: "<tên-configuration-set>"` và đặt toàn bộ lời gọi gửi mail bên trong khối `try/catch` độc lập với luồng lưu đơn hàng.

### Tài liệu tham khảo

- [Cấu hình thông báo sự kiện SES qua Amazon SNS](https://docs.aws.amazon.com/ses/latest/dg/configure-sns-notifications.html)
- [Hướng dẫn chuyển từ SES Sandbox lên Production Access](https://aws.amazon.com/blogs/messaging-and-targeting/how-large-senders-can-move-from-sandbox-to-production-using-amazon-ses)
- [Thiết lập cảnh báo Bounce và Complaint trên Amazon SES](https://aws.amazon.com/blogs/messaging-and-targeting/amazon-ses-set-up-notifications-for-bounces-and-complaints)

`#AWS` `#AmazonSES` `#SNS` `#BackendDev` `#CloudComputing`