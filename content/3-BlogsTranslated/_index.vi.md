---
title: "Các bài blog đã đăng"
description: "Ba bài viết về xử lý bất đồng bộ với SQS và Lambda, tải tệp bằng S3 Presigned URL và xây dựng RAG với Amazon Bedrock."
weight: 3
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3. </b> "
---

Ba bài viết này chia sẻ những cách thiết kế ứng dụng trên AWS mà mình đã tìm hiểu, gồm xử lý tác vụ ngoài luồng request, tải trực tiếp lên S3 và tạo chatbot dựa trên dữ liệu riêng. Mỗi bài đều kèm sơ đồ kiến trúc và tài liệu AWS để người đọc xem thêm.

**Tác giả:** Hoang Quang Nhan

## [Blog 1 · Amazon SQS và AWS Lambda]({{< relref "/3-BlogsTranslated/3.1-Blog1" >}})

Với những việc backend không cần hoàn tất ngay, Amazon SQS có thể xếp các tác vụ vào hàng đợi để AWS Lambda xử lý sau. Bài viết lần theo quy trình phân tích ảnh bằng AI, từ lúc nhận yêu cầu, tạo Job ID cho đến lưu kết quả và kiểm tra trạng thái.

**Nội dung chính:** Standard/FIFO Queue, Visibility Timeout, Dead-Letter Queue, Partial Batch Response, idempotency và giám sát bằng CloudWatch.

## [Blog 2 · Amazon S3 Presigned URL]({{< relref "/3-BlogsTranslated/3.2-Blog2" >}})

Ứng dụng có thể cấp URL có thời hạn để người dùng tải tệp thẳng lên Amazon S3, không cần chuyển từng tệp qua backend. Bài viết mô tả quy trình upload cùng các biện pháp giảm tải mà vẫn giữ bucket ở chế độ private.

**Nội dung chính:** Cấp quyền upload, thời hạn URL, Object Key, Least Privilege, Conditional Writes, CORS và xử lý tệp lớn.

## [Blog 3 · RAG với Amazon Bedrock Knowledge Bases]({{< relref "/3-BlogsTranslated/3.3-Blog3" >}})

Chatbot có thể tham chiếu tài liệu doanh nghiệp để tạo ngữ cảnh, thay vì chỉ dùng kiến thức tích hợp sẵn trong mô hình. Bài viết giải thích cách nạp và truy xuất tài liệu để tạo câu trả lời, đồng thời đề cập các yếu tố chi phối chất lượng RAG.

**Nội dung chính:** Chunking, embedding, vector store, Retrieve, RetrieveAndGenerate, metadata filtering, đồng bộ dữ liệu và đánh giá câu trả lời.
