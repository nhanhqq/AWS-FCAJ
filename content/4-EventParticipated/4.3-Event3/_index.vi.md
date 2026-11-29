---
title: "Cloud Mastery"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**Thời gian:** Thứ Bảy, ngày 14 tháng 11 năm 2026, 9AM - 12AM
**Địa điểm:** AWS Event Hall, tầng 26, Bitexco Tower, TP. Hồ Chí Minh

## **Mục tiêu sự kiện**

* Khám phá AI/ML trên AWS, từ ML truyền thống và foundation model đến quy trình tác nhân hoàn chỉnh với **Amazon Bedrock AgentCore**.
* Tìm hiểu về **IT Assistant** được xây dựng bằng Strands Agents SDK, RAG và AgentCore Memory. [Strands Agents](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/)
* Thiết lập phạm vi người dùng và tài nguyên cho agent với **AgentCore Identity**. Dùng **Bedrock Guardrails** để hỗ trợ an toàn AI, quản trị và kiểm soát nội dung. [Xác thực trong AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)
* Theo dấu lời gọi model, tool, độ trễ và lỗi bằng **AgentCore Observability** cùng **Amazon CloudWatch**. [Khả năng quan sát tác nhân](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
* So sánh **chi phí cho mỗi tác vụ thành công** khi chọn model, đặt ngưỡng token và lượt gọi tool. Cải thiện **độ tin cậy** bằng timeout, retry có giới hạn và phương án dự phòng. [Tối ưu chi phí](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/cost-optimization.html) · [Xử lý lỗi công cụ](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops04-bp03.html)


## **Cấu trúc chương trình & Nội dung nổi bật**

### **Giới thiệu — From Prototype to Production**

Prototype chứng minh agent AI có thể thực hiện nhiệm vụ xác định bằng một model và nhóm tool. Trước khi đưa vào production, cần quy định người dùng được phép, dữ liệu agent có thể xem và cách xử lý khi một dịch vụ phụ thuộc lỗi. Dùng lại cùng bộ kiểm thử giúp đánh giá chất lượng, độ tin cậy và chi phí theo mục tiêu.

Chương trình bắt đầu với phần kết nối người tham dự và giới thiệu AI/ML trên AWS. Phiên Amazon SageMaker trình bày chuẩn bị dữ liệu, huấn luyện, triển khai và theo dõi model.

### **Live Demo — Trợ lý CNTT trên Amazon Bedrock AgentCore**

Demo trực tiếp sử dụng **Amazon Bedrock AgentCore** để xây dựng **IT Assistant**. Chẳng hạn, nhân viên có thể cần hướng dẫn đăng ký quyền VPN. Retrieval-Augmented Generation (RAG) giúp trợ lý tìm tài liệu nội bộ tương ứng, tóm tắt quy trình và dẫn nguồn.

Hãy thử cả các bước đã được tài liệu hóa lẫn yêu cầu không có trong hướng dẫn IT. Khi có câu trả lời, cần xác minh nguồn được trích đúng; nếu thông tin thiếu, trợ lý nên hỏi lại hoặc hướng người dùng tới bộ phận hỗ trợ CNTT.

### **Thiết kế luồng tác nhân với Strands Agents và AgentCore Memory**

Khi dùng **Strands Agents SDK**, có thể cung cấp chức năng tìm tài liệu IT như một tool chỉ đọc. Nhà phát triển mô tả nhiệm vụ và tool được phép dùng, sau đó model chọn thời điểm gọi. Nếu nhân viên hỏi tiếp “Tôi nộp yêu cầu ở đâu?”, **AgentCore Memory** có thể duy trì ngữ cảnh về VPN, còn retrieval tìm thông tin để trả lời câu hỏi mới. [Tài liệu AWS về AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

### **Kiểm soát quyền truy cập và nội dung khi vận hành**

Trong trường hợp IT Assistant, **AgentCore Identity** xác định ai được dùng agent và agent có thể truy cập tài nguyên nào khi xử lý việc. Chỉ cấp quyền với tài liệu và công cụ IT cần thiết. **Bedrock Guardrails** giúp áp dụng quy định nội dung; cần thử cả request hợp lệ và request phải bị chặn.

### **Theo dõi lỗi, độ tin cậy và chi phí**

Khi dùng **AgentCore Observability** cùng **Amazon CloudWatch**, trace cho biết retrieval, lời gọi model hay tool bên ngoài là nguyên nhân gây chậm hoặc thất bại. Timeout và số lần retry hữu hạn giúp request không chờ vô thời hạn nếu tool ngừng phản hồi. Nếu vấn đề chưa khắc phục, agent có thể nêu phần đã xác minh và nội dung còn thiếu.

Muốn so sánh hai cấu hình, hãy chạy cùng các câu hỏi và ghi nhận độ chính xác có dẫn nguồn, thời gian phản hồi cùng chi phí cho mỗi tác vụ được xử lý đúng. Dựa trên dữ liệu này, nhóm có thể tinh chỉnh model, giới hạn token và số lần gọi tool.

## **Những điều học được**

* Amazon SageMaker là **nền tảng ML đầy đủ**, giúp đơn giản hóa một phần công việc vận hành.  
* Khi chọn foundation model cần cân nhắc **khả năng, chi phí và mục tiêu sử dụng**.  
* **Prompt engineering** là kỹ năng quan trọng, tác động trực tiếp đến chất lượng đầu ra.  
* RAG hữu ích với ứng dụng cần dùng **dữ liệu nội bộ hoặc thường xuyên được cập nhật**.  
* An toàn và quản trị AI cần được **tính đến trong thiết kế ban đầu**.


## **Ứng dụng vào công việc**

* Phát triển **ứng dụng GenAI dựa trên RAG** bằng Amazon Bedrock cho tài liệu nội bộ hoặc hệ thống tri thức.  
* Chuẩn bị các **template prompt và best practices** có thể tái sử dụng.  
* Bổ sung **Bedrock Guardrails** để hỗ trợ an toàn và tuân thủ trong ứng dụng GenAI.


## **Trải nghiệm sự kiện**

Đây là workshop AI có nhiều nội dung **thực hành nhất** trong số những chương trình tôi từng tham gia.  
Demo **IT Assistant trên Amazon Bedrock AgentCore** giúp tôi gắn kiến thức GenAI với việc xử lý yêu cầu hỗ trợ của nhân viên.

* Phần tôi thấy hữu ích nhất là cách trợ lý chia yêu cầu IT thành các bước và sử dụng tool được cấp để xử lý từng bước.  
* Hiểu Guardrails rõ hơn giúp tôi tự tin quản lý nội dung do AI tạo ra trong ứng dụng thực tế.


## **Kết luận chính**

* **RAG kết nối GenAI với dữ liệu doanh nghiệp**: hệ thống có thể tra cứu tri thức nội bộ mà không cần huấn luyện lại model mỗi khi có thay đổi.  
* **Prompt engineering kết hợp sáng tạo với tính kỷ luật**: những điều chỉnh nhỏ cũng có thể làm kết quả khác đáng kể.  
* **An ninh và an toàn AI là yêu cầu thiết yếu**: cần đưa Guardrails vào thiết kế GenAI ngay từ đầu thay vì thêm vào sau.

### **Một số hình ảnh tại sự kiện**

![Slide trình bày về phân quyền trong Bedrock AgentCore Gateway](/images/4-Event/Event-3/3.1.jpg)

![Ảnh selfie nhóm trong hội trường Community Day](/images/4-Event/Event-3/3.2.jpg)

![Người tham dự theo dõi phần trình bày tại Community Day](/images/4-Event/Event-3/3.3.jpg)

![Ảnh tập thể Community Day tại địa điểm AWS](/images/4-Event/Event-3/3.4.jpg)
