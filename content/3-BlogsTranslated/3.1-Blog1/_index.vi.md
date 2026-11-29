---
title: "Khi backend không cần xử lý mọi thứ ngay lập tức: Amazon SQS và AWS Lambda"
menuTitle: "SQS và Lambda"
description: "Xây dựng backend bất đồng bộ với Amazon SQS và AWS Lambda, bao gồm retry, DLQ và giám sát."
weight: 1
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3.1. </b> "
---

**Tác giả:** Hoang Quang Nhan

Hãy hình dung một ứng dụng cho phép người dùng gửi ảnh để một dịch vụ AI phân tích nội dung.

Nếu backend chỉ phản hồi sau khi việc phân tích kết thúc, người dùng sẽ phải chờ theo tốc độ xử lý của mô hình AI. Lượng truy cập tăng cũng có thể khiến backend chịu tải lớn.

Để giải quyết tình huống đó, mình tìm hiểu một mẫu thiết kế thường dùng trên AWS: phối hợp Amazon Simple Queue Service (SQS) và AWS Lambda để xử lý bất đồng bộ.

## 1. Tại sao cần một hàng đợi trong hệ thống?

Amazon SQS là dịch vụ hàng đợi được AWS quản lý, cho phép các thành phần trao đổi công việc mà không phải thực hiện cùng lúc.

Backend có thể ghi thông tin tác vụ vào hàng đợi rồi xác nhận đã nhận yêu cầu, còn việc xử lý sẽ diễn ra sau.

SQS có hai loại hàng đợi chính:

- **Standard Queue:** Phù hợp với hệ thống cần khả năng xử lý lớn và không yêu cầu thứ tự tuyệt đối giữa các message.

- **FIFO Queue:** Phù hợp với các nghiệp vụ cần duy trì thứ tự xử lý trong từng nhóm message, đồng thời hỗ trợ cơ chế chống gửi trùng.

Hàng đợi không giúp một tác vụ AI riêng lẻ hoàn tất nhanh hơn. Thay vào đó, nó giúp hệ thống tiếp nhận và điều phối công việc khi request tăng đột ngột.

## 2. Thiết kế kiến trúc với SQS và Lambda

Giả sử ứng dụng cần phân tích ảnh sau khi người dùng tải ảnh lên thành công.

Quy trình có thể gồm các bước sau:

1. Người dùng gửi yêu cầu phân tích ảnh thông qua Amazon API Gateway.

2. Lambda tiếp nhận yêu cầu, tạo mã định danh cho tác vụ (Job ID), lưu trạng thái ban đầu trong Amazon DynamoDB và gửi message chứa Job ID cùng vị trí ảnh trên Amazon S3 đến Amazon SQS.

3. API trả về `HTTP 202 Accepted` cùng với Job ID.

4. Lambda Event Source Mapping đọc các message từ SQS và gọi Worker Lambda để xử lý.

5. Worker Lambda lấy ảnh từ Amazon S3, gọi dịch vụ AI và lưu kết quả vào Amazon DynamoDB.

6. Người dùng sử dụng Job ID để kiểm tra trạng thái và nhận kết quả qua API tra cứu. API cần kiểm tra quyền truy cập của người dùng đối với tác vụ tương ứng.

Khi hàng nghìn yêu cầu đến cùng lúc, SQS có thể giữ message lại để hệ thống xử lý với tốc độ phù hợp.

Nhờ tách khâu tiếp nhận khỏi khâu thực thi, hai thành phần không phải chờ nhau hoàn tất công việc.

{{< blog-figure src="images/3-Blog/3.1-Blog1/sqs-lambda-architecture.png" alt="Client gửi tác vụ qua API Gateway và Lambda đến SQS; Worker Lambda đọc ảnh từ S3, gọi AI và lưu kết quả vào DynamoDB; có DLQ và API tra cứu trạng thái." caption="Hình 1. Luồng tiếp nhận tác vụ và xử lý ảnh bất đồng bộ với Amazon SQS, AWS Lambda, Amazon S3 và Amazon DynamoDB." >}}

## 3. Điều gì xảy ra khi Lambda xử lý thất bại?

Trước khi áp dụng kiến trúc này vào hệ thống thực tế, cần xem xét kỹ các tình huống lỗi sau.

### Visibility Timeout

Sau khi Lambda nhận message, SQS tạm ẩn message đó với các consumer khác trong thời gian Visibility Timeout. Lambda xóa message khi xử lý batch thành công; nếu có lỗi, message có thể quay lại hàng đợi khi thời hạn này kết thúc.

AWS khuyên đặt Visibility Timeout ít nhất bằng sáu lần Function Timeout và cộng thêm batching window nếu có cấu hình.

### Dead-Letter Queue (DLQ)

Message chứa dữ liệu sai có thể thất bại lặp đi lặp lại. Redrive policy trên hàng đợi SQS nguồn có thể chuyển message sang Dead-Letter Queue khi số lần nhận vượt `maxReceiveCount`. DLQ này thuộc cấu hình hàng đợi SQS, không phải DLQ cho lời gọi Lambda bất đồng bộ.

### Partial Batch Response

Trong một lần chạy, Lambda có thể nhận nhiều message. Nếu chỉ một message lỗi mà phải chạy lại toàn bộ batch thì tài nguyên sẽ bị sử dụng không cần thiết.

Để bật Partial Batch Response, cấu hình `ReportBatchItemFailures` trên Event Source Mapping và yêu cầu Worker trả danh sách `batchItemFailures` gồm ID của các message lỗi. Nếu dùng FIFO Queue, Worker nên dừng ở lỗi đầu tiên và báo lại cả message đó lẫn các message chưa chạy để duy trì thứ tự.

### Idempotency

Do một message có thể được gửi đến xử lý nhiều lần, logic của Worker cần bảo đảm thao tác lặp lại không gây tác dụng phụ như tạo bản ghi trùng hoặc tính phí khách hàng nhiều lần.

## 4. Những chỉ số nên theo dõi

Khi đưa hệ thống vào vận hành, mình sẽ theo dõi trước các chỉ số Amazon CloudWatch sau:

- `ApproximateNumberOfMessagesVisible`: Số lượng message đang chờ xử lý.

- `ApproximateAgeOfOldestMessage`: Thời gian chờ của message cũ nhất.

- **Lambda Errors:** Số lần thực thi Lambda gặp lỗi.

- **Lambda Throttles:** Số lần Lambda bị giới hạn thực thi.

Ngoài ra, đặt giới hạn concurrency cho Worker giúp tránh mở quá nhiều kết nối đến database hay dịch vụ AI trong cùng thời điểm.

## 5. Tổng kết

Có thể cân nhắc kết hợp SQS và Lambda cho việc xử lý ảnh, gửi email, tạo báo cáo và chạy tác vụ AI nền.

Bài học mình rút ra là không phải request nào cũng cần nhận kết quả cuối ngay. Phân chia riêng khâu nhận yêu cầu và khâu xử lý có thể giúp backend ổn định, linh hoạt và thuận tiện mở rộng hơn.

## Tài liệu tham khảo

- [Sử dụng AWS Lambda với Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

- [Cấu hình SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)

- [Xử lý lỗi và phản hồi từng phần của batch](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)

- [Cấu hình khả năng mở rộng cho SQS event source mapping](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html)
