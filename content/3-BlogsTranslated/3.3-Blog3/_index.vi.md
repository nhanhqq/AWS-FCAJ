---
title: "Từ tài liệu doanh nghiệp đến AI Chatbot: Xây dựng hệ thống RAG với Amazon Bedrock Knowledge Bases"
menuTitle: "RAG với Amazon Bedrock"
description: "Khám phá RAG với Amazon Bedrock Knowledge Bases, từ nạp tài liệu đến truy xuất, tạo câu trả lời và đánh giá."
weight: 3
author: "Hoang Quang Nhan"
chapter: false
pre: " <b> 3.3. </b> "
---

**Tác giả:** Hoang Quang Nhan

Mô hình ngôn ngữ lớn có thể giải đáp nhiều vấn đề. Tuy nhiên, nếu câu hỏi liên quan đến quy trình nội bộ, tài liệu mới cập nhật hoặc dữ liệu chuyên ngành thì sao?

Mô hình có thể thiếu thông tin, dựa vào kiến thức cũ hoặc tạo ra câu trả lời nghe hợp lý nhưng sai lệch.

Vì vậy, Retrieval-Augmented Generation (RAG) là một hướng đáng tìm hiểu khi phát triển ứng dụng Generative AI.

Bài viết tìm hiểu cách Amazon Bedrock Knowledge Bases hỗ trợ RAG và các yếu tố cần cân nhắc khi làm AI Chatbot dựa trên nguồn dữ liệu riêng.

## 1. RAG khác gì với một Chatbot thông thường?

Trong Chatbot LLM thông thường, câu hỏi được gửi thẳng tới mô hình để tạo phản hồi.

RAG thêm bước tìm kiếm thông tin trước khi mô hình tạo câu trả lời.

Chẳng hạn, khi nhân viên hỏi về ngày nghỉ, hệ thống tìm các đoạn phù hợp trong tài liệu nhân sự rồi đưa chúng vào ngữ cảnh cho LLM trả lời.

Khi tài liệu được chỉnh sửa, chỉ cần cập nhật nguồn và đồng bộ Knowledge Base thay vì huấn luyện lại mô hình.

Amazon Bedrock Knowledge Bases hỗ trợ các bước xử lý tài liệu, tạo embedding, lập chỉ mục và truy xuất. Ví dụ ở đây lưu dữ liệu trên Amazon S3 và dùng vector store như Amazon OpenSearch Serverless; các hệ thống RAG khác có thể được xây dựng theo cách khác.

## 2. Bên trong kiến trúc RAG trên AWS có những gì?

Kiến trúc này gồm hai luồng tách biệt.

### Luồng thứ nhất – Data Ingestion

1. Tài liệu PDF, TXT hoặc các định dạng được hỗ trợ được lưu trữ trong Amazon S3.

2. Amazon Bedrock Knowledge Bases tiếp nhận dữ liệu thông qua quá trình đồng bộ.

3. Tài liệu được phân tích và chia thành những đoạn nhỏ, gọi là chunk.

4. Embedding Model chuyển nội dung các chunk thành vector biểu diễn ngữ nghĩa.

5. Các vector cùng thông tin liên quan được lập chỉ mục trong Vector Store, chẳng hạn Amazon OpenSearch Serverless.

### Luồng thứ hai – Retrieval and Generation

1. Người dùng gửi câu hỏi thông qua giao diện Chatbot.

2. Backend gọi Amazon Bedrock Knowledge Bases.

3. Hệ thống truy xuất các đoạn tài liệu liên quan từ Vector Store.

4. Câu hỏi và ngữ cảnh được cung cấp cho Foundation Model.

5. Mô hình tạo câu trả lời dựa trên thông tin được truy xuất và trả về các trích dẫn nguồn tương ứng khi sử dụng API hỗ trợ.

Hai luồng có thể diễn ra ở thời điểm khác nhau: tài liệu được chuẩn bị trước, còn việc truy xuất bắt đầu khi có câu hỏi.

{{< blog-figure src="images/3-Blog/3.3-Blog3/bedrock-rag-architecture.png" alt="Tài liệu S3 được chia đoạn, tạo embedding và lập chỉ mục; câu hỏi truy xuất vector store trước khi foundation model tạo câu trả lời có trích dẫn." caption="Hình 3. Hai luồng của hệ thống RAG: nạp và lập chỉ mục tài liệu; truy xuất ngữ cảnh và sinh câu trả lời." >}}

## 3. `Retrieve` và `RetrieveAndGenerate` khác nhau như thế nào?

Amazon Bedrock Knowledge Bases cung cấp hai API đáng chú ý:

### `Retrieve`

API này cung cấp những nội dung phù hợp được tìm thấy trong Knowledge Base. Sau đó, lập trình viên có thể chủ động xử lý reranking, context, prompt và lựa chọn mô hình tạo câu trả lời.

### `RetrieveAndGenerate`

API này gộp truy xuất và tạo câu trả lời trong cùng một thao tác, giúp giảm số thành phần cần tự quản lý khi làm ứng dụng RAG.

Theo mình, `Retrieve` phù hợp với nghiên cứu hoặc hệ thống cần kiểm soát kỹ pipeline RAG. Còn `RetrieveAndGenerate` đáng cân nhắc khi cần nhanh chóng tạo ứng dụng hỏi đáp trên tài liệu.

## 4. Những yếu tố ảnh hưởng đến chất lượng câu trả lời

Việc thêm tài liệu vào Knowledge Base không tự động bảo đảm Chatbot trả lời đúng.

### Chunking Strategy

Chunk quá ngắn có thể làm mất ngữ cảnh, còn chunk quá dài dễ đưa chi tiết không cần thiết vào prompt.

### Embedding Model

Khả năng nắm bắt ý nghĩa của mô hình embedding tác động đến kết quả tìm kiếm, nhất là với văn bản tiếng Việt và thuật ngữ chuyên môn.

### Metadata Filtering

Các trường như loại tài liệu, bộ phận hoặc ngày cập nhật có thể giúp giới hạn phạm vi tìm kiếm. Backend phải thực thi quy tắc phân quyền đáng tin cậy để ngăn người dùng lấy tài liệu ngoài quyền của họ.

### Data Synchronization

Sau khi cập nhật tệp trên S3, hãy đồng bộ nguồn để Knowledge Base sử dụng nội dung mới.

Trích dẫn nguồn không tự chứng minh câu trả lời là đúng. Cần đánh giá độ liên quan của kết quả truy xuất, độ chính xác của phản hồi và mức độ trung thành với tài liệu gốc.

## 5. Chi phí và khả năng ứng dụng

Chi phí RAG có thể bao gồm lưu trữ dữ liệu, tạo embedding, Vector Store và số token tiêu thụ khi gọi Foundation Model.

Với dự án quy mô nhỏ, mình sẽ chọn mô hình vừa đủ, giới hạn context và theo dõi chi phí Vector Store, thay vì mặc định chọn cấu hình mạnh nhất.

Các ứng dụng khả thi gồm Chatbot giúp sinh viên tìm tài liệu, trợ lý tri thức doanh nghiệp, dịch vụ chăm sóc khách hàng và công cụ hỗ trợ nghiên cứu.

## 6. Tổng kết

Amazon Bedrock Knowledge Bases giảm bớt phần việc hạ tầng khi tạo ứng dụng RAG trên AWS.

Tuy vậy, chất lượng hệ thống AI không chỉ do sức mạnh của LLM quyết định. Tổ chức dữ liệu, cách truy xuất, kiểm soát quyền và đánh giá câu trả lời cũng quan trọng tương đương.

Chatbot hữu ích không cần biết tất cả; điều cần thiết là tìm đúng thông tin và dựa vào đó để phản hồi.

## Tài liệu tham khảo

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)

- [Truy xuất dữ liệu từ Knowledge Base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html)

- [Chiến lược chia đoạn tài liệu](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html)

- [Đồng bộ dữ liệu với Knowledge Base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-sync-ingest.html)

- [Truy vấn và sinh câu trả lời từ dữ liệu truy xuất](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html)
