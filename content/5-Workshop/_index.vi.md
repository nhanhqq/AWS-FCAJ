---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Workshop này trình bày cách khởi chạy và triển khai LabelVoice, website hỗ trợ người lớn tuổi xem nhãn thực phẩm bằng chữ cỡ lớn và giọng đọc tiếng Việt. Lộ trình đi từ local đến lượt thử HTTPS trên AWS, rồi xem tiếp cấu hình production của repo.

Hướng dẫn ứng với commit `ac13457658214a346d6437fe648685a0287fbfbb`. Trên Windows, chạy ví dụ PowerShell trong PowerShell và lệnh Bash bằng Git Bash, bắt đầu từ thư mục gốc LabelVoice. Sau khi đổi terminal, xác nhận vị trí hiện tại bằng `pwd`.

## Kết quả sau workshop

- Chạy website và API Python trên `http://127.0.0.1:8080/`.
- Quét hoặc nhập mã vạch, đọc ảnh nhãn bằng Tesseract.js và nghe từng mục.
- Nhận biết nguồn dữ liệu, trường còn thiếu và nội dung OCR chưa xác minh.
- Đọc cấu hình ba Lambda production, bảng DynamoDB, IAM và nhật ký CloudWatch.
- Chạy stack thử nghiệm, kiểm tra PWA qua HTTPS và xác nhận tài nguyên tạm đã được dọn.

## Lộ trình thực hành

| Phần | Nội dung | Kết quả cần kiểm tra |
| --- | --- | --- |
| [5.1 Tổng quan](5.1-Workshop-overview/) | Đối tượng sử dụng và ba luồng xử lý | Hiểu phần chạy trên thiết bị và phần chạy trên AWS |
| [5.2 Chuẩn bị và chạy local](5.2-Prerequiste/) | Công cụ, clone repo, chạy Python, kiểm tra API | Website local và bản ghi minh họa hoạt động |
| [5.3 Hạ tầng AWS](5.3-Infrastructure/) | CDK, gói mã S3, cache và quota DynamoDB | Đối chiếu đúng tài nguyên của từng môi trường |
| [5.4 Xử lý và tích hợp](5.4-Backend/) | Tra cứu, OCR, speech, API và quyền | Xử lý thành công, dữ liệu thiếu và lỗi |
| [5.5 Triển khai và xác thực](5.5-Fullstack/) | Trial, điện thoại và production | Có bằng chứng kiểm tra theo từng môi trường |
| [5.6 Dọn tài nguyên](5.6-Cleanup/) | Stack tạm, S3 và tài nguyên được giữ lại | Kiểm tra kết quả dọn bằng CLI và Console |

## Cách bổ sung hình

Mỗi ghi chú **Ảnh cần bổ sung** nêu mã hình, nội dung cần thể hiện và tên file đề xuất. Lưu ảnh vào `static/images/5-Workshop/labelvoice/` của website workshop, sau đó thay ghi chú bằng Markdown.

```markdown
![Mô tả nội dung ảnh](/images/5-Workshop/labelvoice/5-2-local-home.png)
```

Ảnh chụp cần cho thấy thao tác lẫn kết quả hiện ra. Nếu chụp AWS Console, để tên dịch vụ và trạng thái tài nguyên trong khung hình. Ẩn API key, token và chi tiết tài khoản trước khi xuất bản.

## Tài liệu nguồn

- [Repo LabelVoice và hướng dẫn chạy](https://github.com/nhanhqq/LabelVoice)
- [Phạm vi PWA đang áp dụng](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [Danh mục dịch vụ AWS](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
