---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

### Mục Đích Của Sự Kiện

- Chia sẻ bài học thực tiễn từ hơn hai thập kỷ xây dựng các hệ thống phân tán quy mô toàn cầu tại Amazon và AWS
- Làm rõ vai trò đang chuyển dịch cùng 5 phẩm chất cốt lõi của kỹ sư phần mềm trong kỷ nguyên AI (*Renaissance Developer*)
- Định hướng cách ứng dụng AI hiệu quả vào việc tạo nguyên mẫu nhanh (*prototyping*), phát triển sản phẩm (*Working Backwards*) và kiểm soát rủi ro kỹ thuật
- Truyền cảm hứng cho cộng đồng lập trình viên và sinh viên công nghệ tại Việt Nam lấy bài toán của khách hàng làm trọng tâm

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** – Vice President & Chief Technology Officer (CTO), Amazon.com
- **Điều phối viên chương trình** – AWS Hero / Community Builder, AWS Study Group Vietnam

### Nội Dung Nổi Bật

#### Hành trình xây dựng hạ tầng quy mô lớn và sự ra đời của DynamoDB

- **Vượt qua giới hạn của phần mềm thương mại:** Hơn 22 năm trước, tốc độ tăng trưởng bùng nổ của Amazon khiến các hệ quản trị cơ sở dữ liệu quan hệ truyền thống gặp nút thắt nghiêm trọng trong những mùa mua sắm cao điểm
- **Thiết kế lại kiến trúc dựa trên dữ liệu thực tế:** Phân tích truy vấn nội bộ cho thấy 70% thao tác chỉ là truy xuất *key-value* đơn giản (như giỏ hàng), 20% là truy vấn bảng đơn không có liên kết, và chỉ 10% thực sự cần mô hình quan hệ — đặt nền móng trực tiếp cho **Amazon Dynamo** và sau này là **Amazon DynamoDB**
- **Tự xây dựng các dịch vụ nền tảng:** Để đáp ứng quy mô lưu lượng khổng lồ, đội ngũ kỹ sư Amazon đã tự phát triển hệ thống hàng đợi thông điệp, quy trình CI/CD và hạ tầng dùng chung

#### Văn hóa vận hành bền bỉ và độ trễ đuôi (`p99.9` & Game Days)

- **Đo lường ở phân vị `99.9%` (`p99.9`):** Chỉ số độ trễ trung bình dễ che khuất trải nghiệm kém của người dùng; tập trung tối ưu phân vị `p99.9` buộc đội ngũ kỹ sư phải xử lý tận gốc các điểm nghẽn hiếm gặp
- **Loại bỏ điểm lỗi đơn (*Single Point of Failure*):** Vận hành đồng thời trên tối thiểu ba trung tâm dữ liệu độc lập (tiền thân của Availability Zones) để hệ thống vẫn hoạt động ngay cả khi một hoặc hai cụm gặp sự cố
- **Diễn tập sự cố định kỳ (*Game Days*):** Chủ động ngắt kết nối mạng của cả một trung tâm dữ liệu để kiểm chứng khả năng tự động chuyển đổi dự phòng (*failover*) không cần con người can thiệp, đồng thời xây dựng quy trình đồng bộ dữ liệu khi trung tâm dữ liệu đó hoạt động trở lại

#### Thay đổi mô hình kinh tế ngành CNTT (Pay-as-You-Go)

- **Phá bỏ hợp đồng trả trước cứng nhắc:** Thay thế các hợp đồng bản quyền phần mềm kéo dài 5–10 năm bằng mô hình **trả phí theo mức sử dụng (*pay-as-you-go*)**, trao quyền chủ động hoàn toàn cho khách hàng
- **Phổ cập hạ tầng quy mô toàn cầu:** Ra mắt **Amazon S3** (*lưu trữ cho Internet*) và **Amazon EC2**, giúp các doanh nghiệp trẻ và nhóm phát triển dễ dàng mở rộng quy mô mà không cần đầu tư phần cứng ban đầu

#### Năm phẩm chất của “Renaissance Developer” trong kỷ nguyên AI

- **Ham học hỏi suốt đời (*Curious*):** Ngôn ngữ lập trình và công cụ luôn thay đổi không ngừng (từ Assembly, Java đến Rust; từ trình soạn thảo truyền thống đến môi trường tích hợp AI); kỹ sư cần duy trì tinh thần học hỏi liên tục
- **Tư duy hệ thống (*Systems Thinker*):** Nhìn được bức tranh tổng thể về mối liên kết giữa các dịch vụ trong kiến trúc thay vì chỉ tập trung cục bộ vào một module đơn lẻ
- **Kỹ năng giao tiếp (*Communicative*):** Được nhấn mạnh là kỹ năng dễ bị đánh giá thấp nhất — kỹ sư cần biết đặt câu hỏi để tìm ra bài toán thực chất phía sau yêu cầu "ứng dụng AI" của khách hàng, đồng thời giải thích rõ sự đánh đổi chi phí (ví dụ giữa mức sẵn sàng `99.99%` và `99.9%`)
- **Tinh thần làm chủ (*Owner*):** AI chỉ là một công cụ hỗ trợ; lập trình viên phải chịu trách nhiệm hoàn toàn về chất lượng mã nguồn, lỗ hổng bảo mật và sự cố vận hành, kết hợp nguyên tắc **Disagree and Commit** trong làm việc nhóm
- **Kiến thức đa lĩnh vực (*Polymath*):** Phát triển theo mô hình chữ T — vừa đào sâu chuyên môn cốt lõi vừa hiểu biết rộng về giao diện, cơ sở dữ liệu và nghiệp vụ để phối hợp hiệu quả trong các nhóm tinh gọn (*two-pizza teams* từ 10–12 người)

#### Ứng dụng AI tạo nguyên mẫu nhanh và quy trình Working Backwards

- **Rút ngắn thời gian dựng prototype:** Công cụ AI giúp nén quá trình xây dựng nguyên mẫu thử nghiệm từ vài tuần xuống chỉ còn vài ngày, hỗ trợ kiểm chứng ý tưởng song song với bộ tài liệu **Working Backwards** của Amazon (**Press Release**, **10–15 FAQs** và **User Manual**)
- **Chọn đúng công cụ cho từng bài toán:** AI tạo sinh (GenAI) không phải giải pháp duy nhất cho mọi vấn đề — các dịch vụ chuyên biệt như **Amazon Rekognition** hoặc mô hình học máy truyền thống thường nhanh hơn, tiết kiệm hơn và ổn định hơn cho các tác vụ đặc thù

#### Kiểm duyệt mã nguồn theo mức độ rủi ro và kiểm chứng hình thức

- **Phân tầng kiểm duyệt theo rủi ro:** Do câu lệnh ngôn ngữ tự nhiên có độ mơ hồ nhất định, kỹ sư cần phân bổ mức độ rà soát tương xứng — từ kiểm tra nhanh đối với các công cụ tóm tắt nội bộ đến kiểm duyệt nghiêm ngặt với hệ thống xử lý dữ liệu cá nhân (PII), y tế hoặc tài chính
- **Hàng rào an toàn bằng kiểm chứng hình thức (*Formal Verification*):** Ứng dụng suy luận tự động và kiểm chứng hình thức ở lớp nền để đảm bảo các AI Agent vận hành an toàn trong phạm vi được cấp phép

### Những Gì Học Được

#### Tư Duy Thiết Kế & Kỹ Thuật

- **Lấy bài toán khách hàng làm điểm xuất phát:** Luôn bắt đầu từ nhu cầu thực tế của người dùng và nghiệp vụ thay vì chạy theo công nghệ AI một cách hình thức
- **Trách nhiệm và niềm tự hào nghề nghiệp:** Những nỗ lực tối ưu hạ tầng tốt nhất thường thầm lặng phía sau giao diện người dùng, đòi hỏi sự chỉn chu và tinh thần chịu trách nhiệm tuyệt đối với từng dòng mã
- **Giao tiếp kỹ thuật rõ ràng:** Khả năng diễn giải các đánh đổi về chi phí, độ trễ và độ ổn định thành ngôn ngữ dễ hiểu là cầu nối quan trọng giữa đội ngũ kỹ thuật và các bên liên quan

#### Kiến Trúc Kỹ Thuật & Độ Bền Vững

- **Thiết kế sẵn sàng cho sự cố (*Everything fails, all the time*):** Tự động hóa cơ chế phục hồi, theo dõi độ trễ đuôi (`p99.9`) và chủ động diễn tập sự cố trước khi lỗi xảy ra trên môi trường thực tế
- **Lựa chọn công nghệ sát với mẫu truy cập:** Chọn loại cơ sở dữ liệu (*key-value* hay quan hệ) và dịch vụ lưu trữ phù hợp với đặc thù dữ liệu thực tế thay vì áp đặt một khuôn mẫu cứng nhắc

#### Chiến Lược Ứng Dụng AI & Phát Triển Sản Phẩm

- **Thử nghiệm nhanh, kiểm chứng chặt:** Tận dụng AI để tăng tốc giai đoạn làm nguyên mẫu ban đầu nhưng vẫn giữ vững quy trình đánh giá sản phẩm (**PR/FAQ**) và kiểm duyệt mã nguồn theo mức độ rủi ro
- **Phối hợp liên chức năng theo mô hình chữ T:** Kết hợp chiều sâu chuyên môn với sự thấu hiểu các mảng liên quan giúp nhóm phát triển nhỏ gọn vận hành linh hoạt và đồng bộ

### Ứng Dụng Vào Công Việc

- **Tối ưu kiến trúc dự án ProShop v2 theo tinh thần *pay-as-you-go*:** Tách biệt lưu trữ hình ảnh tĩnh lên **Amazon S3**, xử lý gửi email xác nhận đơn hàng bất đồng bộ qua **Amazon SES** và giữ cấu hình EC2/VPC gọn nhẹ, tiết kiệm chi phí
- **Kiểm soát chặt chẽ mã nguồn và cấu hình sinh bởi AI:** Luôn rà soát kỹ các đoạn mã backend, chính sách **IAM Policy** và quy tắc **Security Group** trước khi triển khai lên môi trường chạy thật
- **Nâng cao chất lượng tài liệu hóa và giao tiếp nhóm:** Chuyển hóa các sơ đồ kiến trúc triển khai và quy trình vận hành thành tài liệu rõ ràng, dễ hiểu cho các thành viên trong nhóm và giảng viên hướng dẫn
- **Áp dụng tư duy thử nghiệm sớm (*rapid prototyping*):** Kiểm thử nhanh các tình huống biên (như giới hạn SES Sandbox hay kết nối không mở cổng 22 qua SSM Session Manager) để phát hiện và xử lý sớm các vướng mắc kỹ thuật

### Trải nghiệm trong event

Tham dự buổi tọa đàm **“Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”** là một trải nghiệm truyền cảm hứng sâu sắc, giúp tôi kết nối những nguyên lý nền tảng của hệ thống phân tán với thực tiễn phát triển phần mềm trong kỷ nguyên AI. Một số trải nghiệm nổi bật gồm:

#### Học hỏi từ lãnh đạo công nghệ hàng đầu

- Lắng nghe **Tiến sĩ Werner Vogels** chia sẻ trực tiếp những câu chuyện hậu trường từ những ngày đầu tại Amazon — từ quá trình hình thành **DynamoDB** đến văn hóa diễn tập **Game Days** — giúp các khái niệm kiến trúc đám mây trở nên gần gũi và dễ hình dung hơn.
- Góc nhìn về mô hình tính phí *pay-as-you-go* giúp tôi hiểu rõ tại sao việc tối ưu tài nguyên ngay từ khâu thiết kế lại mang ý nghĩa sống còn đối với các sản phẩm công nghệ.

#### Củng cố tư duy kiến trúc và vận hành thực tế

- Hiểu được lý do tại sao độ trễ phân vị `p99.9` phản ánh trung thực trải nghiệm người dùng hơn chỉ số trung bình giúp tôi thay đổi cách đánh giá hiệu năng ứng dụng.
- Nắm rõ cơ chế dự phòng đa trung tâm dữ liệu và tự động phục hồi sau sự cố giúp củng cố tư duy xây dựng hệ thống có tính sẵn sàng cao.

#### Ứng dụng công cụ AI hiện đại có trách nhiệm

- Phần phân tích về sự cân bằng giữa tốc độ tạo nguyên mẫu bằng AI và mức độ rủi ro khi đưa vào vận hành giúp tôi xác định rõ quy trình kiểm duyệt mã nguồn phù hợp cho từng loại tác vụ.
- Nhận thức rõ sự kết hợp giữa các dịch vụ AI chuyên biệt của AWS và GenAI giúp tránh tâm lý lạm dụng một công cụ cho mọi bài toán.

#### Nâng cao kỹ năng giao tiếp và phối hợp nhóm

- Quan điểm xem giao tiếp là kỹ năng quan trọng bậc nhất của lập trình viên rất sát với thực tế khi tôi đảm nhận phần phân tích yêu cầu, thiết kế sơ đồ kiến trúc và viết tài liệu kỹ thuật trong dự án nhóm.
- Mô hình nhóm tinh gọn *two-pizza team* và nguyên tắc *Disagree and Commit* mang lại bài học hữu ích về cách thảo luận và thống nhất giải pháp kỹ thuật hiệu quả.

#### Bài học rút ra

- **Công cụ thay đổi, nền tảng trường tồn:** Ngôn ngữ lập trình và trợ lý AI liên tục đổi mới, nhưng sự tò mò học hỏi, tư duy hệ thống và tinh thần làm chủ mới là giá trị cốt lõi của một kỹ sư giỏi.
- **Không ủy thác trách nhiệm cho AI:** Lập trình viên phải chịu trách nhiệm hoàn toàn về chất lượng và độ an toàn của sản phẩm bất kể mã nguồn được viết theo cách nào.
- **Giao tiếp bằng giá trị thực tế:** Trình bày các lựa chọn kỹ thuật gắn liền với chi phí, độ tin cậy và trải nghiệm người dùng giúp thu hẹp khoảng cách giữa đội ngũ kỹ thuật và nghiệp vụ.

#### Một số hình ảnh khi tham gia sự kiện

- *Bản ghi hình sự kiện:* [Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam — AWS Study Group (YouTube)](https://www.youtube.com/watch?v=jWjOIfMA9qc)

![Check-in sự kiện Fireside Chat with Dr. Werner Vogels](/images/4-EventParticipated/event1-checkin.jpg)

> Tổng thể, sự kiện không chỉ giúp tôi củng cố kiến thức về kiến trúc hệ thống phân tán và văn hóa lấy khách hàng làm trung tâm của AWS, mà còn định hình rõ lộ trình phát triển bản thân để trở thành một kỹ sư toàn diện, giao tiếp hiệu quả và có trách nhiệm trong kỷ nguyên AI.