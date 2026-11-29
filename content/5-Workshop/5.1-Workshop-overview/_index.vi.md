---
title: "Overview"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

## Bài toán và người sử dụng

LabelVoice hướng đến người lớn tuổi và những ai khó xem phần chữ nhỏ trên bao bì thực phẩm. Ứng dụng kết hợp tra mã vạch, OCR từ ảnh và giọng đọc tiếng Việt. Từng trường thông tin đi kèm nguồn cùng trạng thái bằng chứng để tiện so sánh với nhãn.

## Kiến trúc tổng thể

![Sơ đồ kiến trúc LabelVoice](/images/2-Proposal/labelvoice-architecture.jpg)

Proposal cũng sử dụng sơ đồ này. Có thể kiểm tra các cấu hình triển khai trong `infra/cdk/lib/labelvoice-production-stack.js` và `labelvoice-trial-stack.js`.

| Thành phần | Vai trò |
| --- | --- |
| PWA trên trình duyệt | Camera, giải mã mã vạch, OCR, chữ lớn, điều khiển đọc |
| Amazon API Gateway | Nhận HTTP request và định tuyến đến Lambda |
| AWS Lambda | Phục vụ tệp web, tra cứu sản phẩm, xử lý speech |
| Amazon DynamoDB | Cache sản phẩm, kết quả không tìm thấy, quota và khóa GTIN |
| AWS IAM | Quyền thực thi riêng cho các Lambda |
| Amazon CloudWatch | Access log API và log của từng Lambda |
| AWS CloudFormation và CDK | Định nghĩa, tổng hợp template và triển khai stack |
| Amazon S3 | Gói mã tạm của trial và asset triển khai theo cơ chế CDK |
| AWS Secrets Manager | Tham chiếu secret có sẵn cho Google TTS khi được bật |

## Ba luồng thao tác

1. **Tra cứu mã vạch.** Quét hoặc nhập GTIN để API kiểm tra định dạng, xem cache và chỉ gọi Open Food Facts khi cần. Kết quả kèm nguồn, thời điểm và bằng chứng của từng trường.
2. **Đọc ảnh nhãn.** Chọn ảnh, cắt vùng cần đọc và rà lại kết quả từ Tesseract.js. Ảnh không rời thiết bị; chữ OCR có thể sửa nhưng vẫn hiển thị là chưa xác minh.
3. **Nghe thông tin.** Khi chưa thiết lập cloud speech, trình duyệt phát bằng giọng Việt có trên thiết bị. Nếu dùng Google TTS, Lambda speech chuyển tiếp nội dung đọc. Bản chép từ ảnh vẫn phát bằng giọng của thiết bị.

> **Ảnh cần bổ sung LV-01**  
> Chụp trang LabelVoice với hai thao tác chính quét mã vạch và chọn ảnh nhãn, chữ lớn và nút nghe. Gợi ý tệp `5-1-main-actions.png`.

## Các môi trường trong bài

| Môi trường | Dữ liệu và tài nguyên | Cách kiểm tra |
| --- | --- | --- |
| Local | Python HTTP server, fixture minh họa, OFF tùy chọn và cache RAM | Website cổng 8080 và health API |
| AWS trial | Một Lambda, HTTP API, DynamoDB và gói S3 tạm | Script `trial` hoặc `phone`, fixture `000000000000` |
| AWS production | Ba Lambda riêng, cache và quota chung, OFF được cấu hình rõ | CDK synth, diff, deploy và kiểm tra endpoint đích |

Trial chỉ truy xuất dữ liệu giả. Muốn tìm sản phẩm thật, cần chủ động bật OFF ở local hoặc dùng production đã cấu hình nguồn này.

## Checkpoint

Trình bày ảnh được xử lý ở đâu, trường hợp nào văn bản được gửi tới dịch vụ speech và cách nhận biết dữ liệu thiếu/chưa xác minh. Dùng `GET /v1/health` để xem mode đang chạy.

[Đọc README và sơ đồ trong repo](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb)
