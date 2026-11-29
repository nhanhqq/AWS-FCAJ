---
title: "Worklog Tuần 11"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### MỤC TIÊU TUẦN 11

- Dùng Hybrid Search cùng mô hình ngôn ngữ cho quy trình hỏi đáp RAG.
- Triển khai thử ứng dụng serverless bằng AWS SAM.
- Xử lý dữ liệu và triển khai XGBoost trên SageMaker, đồng thời khám phá công cụ AI hỗ trợ lập trình trong VS Code.

### CÔNG VIỆC TUẦN 11

| Thứ | Công việc | Start Date | Completion Date | Tài liệu tham khảo |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Đưa Hybrid Search vào quy trình RAG<br>- Mô tả cách các đoạn phù hợp được chuyển từ bộ truy xuất đến mô hình.<br>- Thiết kế luồng chat khai thác những đoạn này để xử lý câu hỏi ngôn ngữ tự nhiên. | 30/11/2026 | 30/11/2026 | [Bài nghiên cứu RAG](https://arxiv.org/pdf/2005.11401)<br>[Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |
| 3 | Lab 26–27 — API Gateway và AWS SAM<br>- Triển khai frontend mẫu và kiểm tra request API bằng Postman.<br>- Tạo backend Lambda và API Gateway bằng AWS SAM, thử các chức năng mẫu về thời gian chuyến đi và xử lý ảnh rồi dọn tài nguyên. | 01/12/2026 | 01/12/2026 | [Lab 26 — Frontend và API Gateway](https://000135.awsfcaj.com/en/1-front-end-deployment/)<br>[Lab 27 — AWS SAM](https://000066.awsfcaj.com/vi/1-introduce/) |
| 4 |  Immersion Day<br>- Biến đổi đặc trưng bằng SageMaker Data Wrangler rồi xuất dataset đã xử lý.<br>- Thực hành huấn luyện, điều chỉnh, triển khai và đánh giá model XGBoost. | 02/12/2026 | 02/12/2026 | []() |
| 5 | Kiểm tra và cải thiện RAG<br>- Chạy thử trên các tài liệu thu thập được và so sánh phản hồi với đoạn truy xuất.<br>- Xem các trường hợp truy xuất kết quả chưa phù hợp hoặc còn thiếu thông tin. | 03/12/2026 | 03/12/2026 | [Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[Bài nghiên cứu RAG](https://arxiv.org/pdf/2005.11401) |
| 6 | Lab 29 — AWS Toolkit và công cụ lập trình AI<br>- Tìm hiểu cách cài AWS Toolkit và xác thực trong VS Code.<br>- Khám phá việc Amazon Q và phần hướng dẫn CodeWhisperer trong lab hỗ trợ viết mã như thế nào. | 04/12/2026 | 04/12/2026 | [Lab 29 — AWS Toolkit](https://000087.awsfcaj.com/vi/1-introduce/) |
| 7 | Ôn tập bổ sung — Kiểm thử RAG và SageMaker<br>- Xem lại các ví dụ đánh giá RAG và phân biệt bước kiểm tra truy xuất, tạo phản hồi, đánh giá model. | 05/12/2026 | 05/12/2026 | [Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[]() |

### KẾT QUẢ CẦN ĐẠT TRONG TUẦN 11

1. Trình bày cách giao diện chat dùng kết quả Hybrid Search làm cơ sở để mô hình trả lời.
2. Triển khai và xác minh stack serverless mẫu với AWS SAM.
3. Chuẩn bị đặc trưng và kiểm tra model XGBoost được triển khai trên SageMaker.
4. Mô tả vai trò của AWS Toolkit và công cụ lập trình AI trong quy trình VS Code.
