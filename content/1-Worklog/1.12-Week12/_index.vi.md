---
title: "Worklog Tuần 12"
weight: 2
chapter: false
pre: " <b> 1.12 </b> "
---

### MỤC TIÊU TUẦN 12

- Xây dựng kế hoạch đưa RAG lên AWS bằng Amazon RDS for PostgreSQL, pgvector và Amazon Bedrock.
- Mô tả hạ tầng có thể tái tạo với Terraform và luyện kiểm soát quyền tài nguyên AWS bằng IAM.
- Theo dõi mạng và ứng dụng qua VPC Flow Logs, Grafana và CloudWatch.

### CÔNG VIỆC TUẦN 12

| Thứ | Công việc | Start Date | Completion Date | Tài liệu tham khảo |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Chuẩn bị chuyển RAG lên AWS<br>- Lên phương án chuyển tài liệu, embedding và tìm kiếm văn bản sang PostgreSQL cùng pgvector.<br>- Xác định các phần cần gọi mô hình ngôn ngữ qua Amazon Bedrock. | 07/12/2026 | 07/12/2026 | [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)<br>[pgvector](https://github.com/pgvector/pgvector)<br>[Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | Lab 30–32 — IAM, log mạng và Grafana<br>- Đặt giới hạn IAM theo region, loại EC2 instance và thiết lập volume EBS.<br>- Bật VPC Flow Logs để xem lưu lượng mạng và dựng dashboard Grafana mẫu cho metrics AWS. | 08/12/2026 | 09/12/2026 | [Lab 30 — Quản trị IAM](https://000064.awsfcaj.com/vi/1-preparation/)<br>[Lab 31 — VPC Flow Logs](https://000074.awsfcaj.com/vi/1-introduce/)<br>[Lab 32 — Grafana](https://000029.awsfcaj.com/vi/1-introduce/) |
| 5 | Dự kiến — Triển khai với Terraform<br>- Khai báo hạ tầng RAG trong Terraform và xem plan trước khi triển khai.<br>- Kiểm tra kết nối, truy xuất dữ liệu và lời gọi mô hình trong AWS. | 10/12/2026 | 10/12/2026 | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/) |
| 6 | Dự kiến — Lab 33 về CloudWatch<br>- Tìm hiểu metric expressions, Logs Insights và metric filters.<br>- Tạo alarms cùng dashboard để phân tích sự cố sau triển khai. | 11/12/2026 | 11/12/2026 | [Lab 33 — CloudWatch](https://000036.awsfcaj.com/vi/1-introduce/) |
| 7 | Dự kiến ôn tập — Quản trị tài nguyên<br>- Xem lại các chính sách IAM cần có để hạn chế tạo tài nguyên trong lúc kiểm thử. | 12/12/2026 | 12/12/2026 | [Lab 30](https://000064.awsfcaj.com/vi/1-preparation/) |
| 7 | Dự kiến ôn tập — Kiểm tra trước khi hoàn tất di chuyển<br>- Kiểm tra các cập nhật Terraform, so sánh câu trả lời RAG mẫu và đọc tín hiệu giám sát để đánh giá khả năng sẵn sàng di chuyển. | 12/12/2026 | 12/12/2026 | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Lab 33](https://000036.awsfcaj.com/vi/1-introduce/) |

### KẾT QUẢ CẦN ĐẠT TRONG TUẦN 12

1. Xác minh thiết kế RAG trên AWS với PostgreSQL và pgvector đảm nhiệm truy xuất, Bedrock đảm nhiệm tạo câu trả lời.
2. Giải thích việc triển khai lặp lại hạ tầng bằng Terraform và giới hạn tạo tài nguyên qua IAM.
3. Nêu thông tin cần xem trong VPC Flow Logs, Grafana và CloudWatch để tìm sự cố.
