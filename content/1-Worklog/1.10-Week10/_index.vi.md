---
title: "Worklog Tuần 10"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### MỤC TIÊU TUẦN 10

- Xây dựng thiết kế backend kết hợp tìm kiếm từ khóa với truy xuất ngữ nghĩa.
- Thực hành tích hợp Amazon S3, AWS Lambda, DynamoDB và API Gateway.
- Dùng AWS CodePipeline để tự động triển khai serverless, đồng thời tìm lỗi bằng CloudWatch và X-Ray.

### CÔNG VIỆC TUẦN 10

| Thứ | Công việc | Start Date | Completion Date | Tài liệu tham khảo |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Thiết kế Hybrid Search<br>- So sánh truy xuất bằng từ khóa với truy xuất vector.<br>- Trình bày cách từng phương pháp tạo các kết quả tiềm năng và cách backend kết hợp chúng. | 23/11/2026 | 24/11/2026 | [Bài nghiên cứu Hybrid Search](https://arxiv.org/pdf/2408.09236)<br>[Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 3 | Lab 22 — Lambda, S3 và DynamoDB<br>- Cấu hình Lambda xử lý sự kiện S3 để resize ảnh.<br>- Ghi bản ghi vào DynamoDB từ Lambda, kiểm tra execution role và xóa tài nguyên lab sau khi thử. | 24/11/2026 | 24/11/2026 | [Lab 22](https://000078.awsfcaj.com/en/1-introduce/) |
| 4 | Lab 23 — Kết nối frontend với API Gateway<br>- Cấu hình frontend mẫu và các API dựa trên Lambda để đọc, ghi, xóa bản ghi DynamoDB.<br>- Cài đặt CORS và xác minh request từ Postman lẫn frontend. | 25/11/2026 | 25/11/2026 | [Lab 23](https://000079.awsfcaj.com/en/1-introduce/) |
| 5 | Họp nhóm và rà soát Workshop<br>- Cùng team xem lại yêu cầu Workshop và thống nhất luồng trọng tâm.<br>- Rà soát kết quả ban đầu và nêu các điểm còn vướng.<br>- Kiểm tra lần cuối phần triển khai, kiến trúc và hướng dẫn thực hành.<br>- Trình diễn luồng chính, thu nhận góp ý và chốt các chỉnh sửa còn lại. | 26/11/2026 | 26/11/2026 | [Hướng dẫn Workshop]({{< relref "/5-Workshop" >}}) |
| 6 | Lab 24–25 — CI/CD và giám sát serverless<br>- Tạo pipeline từ kho mã nguồn cho backend AWS SAM và frontend, sau đó kiểm tra triển khai.<br>- Dùng log, metrics, alarms của CloudWatch và trace từ X-Ray để tìm nguyên nhân lỗi. | 27/11/2026 | 27/11/2026 | [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25 — CloudWatch và X-Ray](https://000085.awsfcaj.com/en/1-preparation/) |
| 7 | Ôn tập bổ sung — Kết quả truy xuất<br>- So sánh truy vấn từ khóa chính xác với truy vấn được diễn đạt lại để xem cách tìm nào phù hợp trong từng trường hợp. | 28/11/2026 | 28/11/2026 | [Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 7 | Ôn tập bổ sung — Triển khai và truy vết<br>- Xem lại lần chạy pipeline và xác định log, trace có thể giúp phân tích một request thất bại. | 28/11/2026 | 28/11/2026 | [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25](https://000085.awsfcaj.com/en/1-preparation/) |

### KẾT QUẢ CẦN ĐẠT TRONG TUẦN 10

1. Trình bày đóng góp của truy xuất từ khóa và ngữ nghĩa trong nguyên mẫu Hybrid Search.
2. Nối frontend với backend serverless và thiết lập CORS cho API Gateway.
3. Giải thích quá trình commit được xử lý qua CodePipeline và cách CloudWatch, X-Ray hỗ trợ chẩn đoán vấn đề.
4. Hoàn tất Workshop.
