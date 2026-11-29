---
title: "Upload file trực tiếp lên Amazon S3: Làm thế nào để giảm tải Backend mà vẫn đảm bảo bảo mật?"
menuTitle: "S3 Presigned URL"
description: "Dùng Presigned URL để tải tệp thẳng lên Amazon S3, giảm tải backend và quản lý quyền truy cập."
weight: 2
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3.2. </b> "
---

**Tác giả:** Hoang Quang Nhan

Khi tìm hiểu kiến trúc Cloud, mình nhận ra backend không phải lúc nào cũng cần nhận trực tiếp toàn bộ dữ liệu người dùng tải lên.

Chẳng hạn, ứng dụng có thể nhận ảnh, video hoặc PDF. Với cách làm truyền thống, frontend gửi tệp đến backend, rồi backend chuyển tiếp tệp sang nơi lưu trữ.

Phương án này dễ triển khai, song khi tệp lớn dần và lượng người dùng tăng, backend phải tiêu tốn thêm tài nguyên để làm nhiệm vụ trung chuyển.

Amazon S3 Presigned URL đem đến một cách xử lý khác cho bài toán đó.

## 1. Presigned URL hoạt động như thế nào?

Presigned URL được ký bằng thông tin xác thực AWS và cho phép người có URL thực hiện một thao tác cụ thể trên Amazon S3 trong thời hạn nhất định.

Người dùng có thể upload file mà không cần tài khoản AWS hay AWS Access Key.

Backend xác thực quyền truy cập rồi dùng AWS SDK tạo URL upload có thời hạn.

Sau đó người dùng gửi file trực tiếp đến S3 bằng URL này, còn bucket vẫn được giữ private.

## 2. Thay đổi luồng upload trong kiến trúc hệ thống

Trong kiến trúc Serverless, quy trình dùng Presigned URL có thể diễn ra như sau:

1. Người dùng đăng nhập và lựa chọn file cần upload.

2. Frontend gửi yêu cầu đến Amazon API Gateway, kèm theo thông tin như tên file, định dạng và kích thước dự kiến.

3. AWS Lambda xác thực quyền truy cập, tạo Object Key riêng và sử dụng AWS SDK để sinh Presigned URL.

4. Backend trả đường dẫn đã ký về frontend.

5. Frontend sử dụng `HTTP PUT` để upload file trực tiếp lên Amazon S3.

6. Sau khi file được lưu thành công, S3 Event Notification có thể kích hoạt một Lambda khác để kiểm tra file, xử lý ảnh hoặc cập nhật thông tin vào database.

Với cách này, backend kiểm tra quyền và điều phối luồng upload thay vì vận chuyển toàn bộ dữ liệu tệp.

Mô hình trên cũng minh họa việc tách Control Plane khỏi Data Plane khi thiết kế ứng dụng Cloud.

{{< blog-figure src="images/3-Blog/3.2-Blog2/s3-presigned-url-architecture.png" alt="Luồng truyền thống gửi tệp qua backend; luồng Presigned URL nhận URL từ backend rồi dùng HTTP PUT gửi tệp trực tiếp đến S3 private." caption="Hình 2. So sánh luồng tải tệp qua backend với luồng tải trực tiếp lên Amazon S3 bằng Presigned URL." >}}

## 3. Presigned URL có thực sự an toàn không?

Presigned URL không để lộ AWS Credentials cho người dùng, nhưng chỉ sử dụng URL này chưa đủ để bảo đảm an toàn cho ứng dụng.

Có một số nguyên tắc mình cho rằng cần được chú ý:

- **Giới hạn thời gian sử dụng:** Chỉ cấp URL trong khoảng thời gian vừa đủ để hoàn thành thao tác upload, chẳng hạn 5 phút đối với file nhỏ. URL cũng có thể hết hạn sớm hơn nếu thông tin xác thực dùng để ký không còn hiệu lực.

- **Sử dụng Object Key duy nhất:** Có thể kết hợp User ID và UUID để giảm nguy cơ người dùng ghi đè file của nhau.

- **Áp dụng Least Privilege:** IAM Role của Lambda chỉ nên có quyền trên bucket và prefix thực sự cần thiết.

- **Không công khai bucket:** Không cần tắt S3 Block Public Access chỉ để sử dụng Presigned URL.

- **Kiểm tra file sau khi upload:** Không nên tin tưởng hoàn toàn vào tên file hoặc `Content-Type` do frontend cung cấp.

Mặc định, Presigned URL không giới hạn một lần sử dụng. Bất kỳ ai có URL đều có thể dùng lại cho đến khi URL hết hạn.

Để tránh ghi đè dữ liệu, có thể dùng Conditional Writes cùng header `If-None-Match: *` và bucket policy phù hợp. Header phải nằm trong phần ký và được gửi giống nhau khi upload.

## 4. Một số vấn đề có thể gặp khi triển khai

### Lỗi CORS

Khi frontend và S3 khác origin, trình duyệt có thể từ chối request upload. Hãy cấu hình CORS trên S3 để cho phép origin, HTTP method và header cần dùng. CORS không thay cho xác thực hay quyền truy cập bucket.

### Lỗi `SignatureDoesNotMatch`

Lỗi này thường xảy ra nếu URL bị chỉnh sửa hoặc header của request thực tế không trùng với phần đã ký.

### File quá lớn

Với video hay tài liệu lớn, có thể kết hợp Presigned URL và S3 Multipart Upload để chia tệp thành nhiều phần và gửi lại riêng phần nào bị lỗi.

### Giới hạn kích thước

Nếu cần để S3 kiểm soát giới hạn kích thước ngay khi nhận tệp, hãy cân nhắc Presigned POST kèm điều kiện `content-length-range`. Không nên chỉ dựa vào kích thước frontend cung cấp.

## 5. Góc nhìn về tối ưu kiến trúc

Presigned URL hấp dẫn mình không chỉ vì chức năng tải tệp, mà còn bởi cách tiếp cận kiến trúc mà nó thể hiện.

Thay vì liên tục tăng quy mô backend để gánh thêm lưu lượng, trước hết có thể xác định phần việc nào không nhất thiết phải đi qua backend.

Với hệ thống quản lý tài liệu, thương mại điện tử, xử lý ảnh bằng AI hoặc lưu trữ video, cách làm này giúp giảm việc cho backend và tận dụng khả năng mở rộng của Amazon S3.

## Tài liệu tham khảo

- [Tải lên và tải xuống với Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

- [Tải đối tượng lên S3 bằng Presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)

- [Conditional Writes trong Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)

- [Cấu hình CORS cho Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/enabling-cors-examples.html)
