---
title: "Event 6"
draft: true
weight: 1
chapter: false
pre: " <b> 4.6. </b> "
---
# **BUILDING AGENTIC AI - Context Optimization with Amazon Bedrock**

**Địa điểm**: Tầng 26, Tòa nhà Bitexco Financial, TP.HCM
**Thời gian**: 9:00 Thứ Sáu, ngày 05 tháng 12 năm 2026

## **Mục Đích Của Sự Kiện**

* Tìm hiểu định hướng Agentic AI của AWS và Amazon Bedrock AgentCore.  
* Khám phá giải pháp agentic của Diaflow, CloudThinker và các case study ứng dụng.  
* Trao đổi về thiết kế kiến trúc và best practices cho hệ thống Agentic AI.

## **Danh Sách Diễn Giả**

* **Nguyen Gia Hung** – Head of Solutions Architect, AWS  
* **Kien Nguyen** – Solutions Architect, AWS  
* **Viet Pham** – Founder & CEO, Diaflow  
* **Thang Ton** – Co-founder & COO, CloudThinker  
* **Henry Bui** – Head of Engineering, CloudThinker  
* **Kha Van** – Community Leader, AWS

## **Nội Dung Nổi Bật**

### **Opening – Nguyen Gia Hung**

* Trình bày mục tiêu workshop: nắm Agentic AI trên AWS, cách hệ thống hoạt động và cách xây dựng workflow thực tiễn.

### **Amazon Bedrock AgentCore – Kien Nguyen**

#### **1\. Tiến hóa của Agentic AI**

* Quá trình phát triển từ chatbot → agent → multi-agent.  
* Định hướng AWS là tạo nền tảng để xây dựng, mở rộng các AI agents.  
* Một số framework trong hệ sinh thái: CrewAI, Google ADK, LangGraph, LangChain, LlamaIndex, OpenAI Agents SDK, Strands Agents.

#### **2\. Kiến trúc AgentCore:**

**I. Enhance with tools & memory**

* **Memory:** lưu contextual \+ long-term và hỗ trợ self-managed storage.  
* **Gateway:** cung cấp API/Lambda dưới dạng tool, tích hợp MCP \+ IAM.  
* **Browser Tool:** cho agent truy cập web và các nguồn đã được cho phép.  
* **Interpreter:** tạo sandbox để phân tích data, viết mã và chạy script an toàn hơn.

**II. Deploy securely at scale**

* **Runtime:** môi trường serverless, chạy được long-running workloads, tối ưu chi phí và tách biệt session.  
* **Identity:** kiểm soát danh tính agent, quyền truy cập, audit và danh sách tool/API được gọi.

**III. Agentic operations**

* **Observability:** theo dõi plan → tool calls, các metrics như token và latency, cùng log chi tiết.

#### **3\. Key Benefits**

* Không phải trực tiếp vận hành hạ tầng.  
* Hỗ trợ performance, scalability, security và governance.  
* Chuẩn hóa cách xây hệ multi-agent cho enterprise.  
* Tìm thấy các giải pháp của đối tác trên AWS Marketplace.  
* Demo/POC: [agentcore.builderstudio.marketing.aws.dev](http://agentcore.builderstudio.marketing.aws.dev)

### **Diaflow – Use Case - Viet Pham**

#### **1\. Vấn đề doanh nghiệp**

* Những tác vụ lặp đi lặp lại tiêu tốn nhiều thời gian.  
* Sử dụng AI bên ngoài có thể tạo lo ngại về data privacy.  
   ➡ Diaflow hoạt động trong hạ tầng doanh nghiệp, nên dữ liệu không rời khỏi môi trường nội bộ.

#### **2\. Kiến trúc**

* Kiến trúc dựa trên nhiều agent.  
* Cho phép tạo workflow theo quy trình do doanh nghiệp định nghĩa.  
* Có thể đóng gói thành widget hoặc kết nối trực tiếp vào hệ thống.

#### **3\. Điểm nổi bật**

* Tự động xử lý công việc lặp lại để tăng hiệu suất.  
* Tiết kiệm chi phí nhờ rút ngắn thời gian và hạn chế sai sót thủ công.  
* Hỗ trợ đưa vào sử dụng nhanh.  
* Giao diện dễ tiếp cận với non-technical users.

#### **4\. Case Studies**

* Tự động trích xuất và phân tích dữ liệu.  
* Tự động hóa mua sắm.  
* Tự động hóa quy trình lâm sàng.  
* Số hóa chỉ số quan trọng từ hệ thống cũ.  
* Tự động xử lý thanh toán trực tuyến.

### **CloudThinker**

#### **CloudThinker Intro – Thang Ton**

**Focus:** Agentic AI dành cho Cloud Operations  
 **Capabilities:** phối hợp, tự động hóa, tối ưu, học liên tục và hỗ trợ multi-cloud  
 **Features:** review code, xử lý sự cố, tự động hóa vận hành, quan sát hạ tầng (Coming soon: Kubernetes management, Cloud Keeper)

#### **CloudThinker Agentic Orchestration & Context Optimization – Henry Bui**

**1\. So sánh Chatbot – Agent – Multi-Agent**
* Chatbot: phản hồi theo quy tắc khi được hỏi.  
* Agent: có khả năng lập kế hoạch \+ sử dụng tool.  
* Multi-agent: các vai trò phối hợp để giải quyết việc phức tạp.

**2\. Getting started with agents**
* Khởi đầu từ cách thiết kế gọn như ReAct.  
* Tích hợp evals & observability ngay từ bước đầu.  
* Thiết kế tool có ảnh hưởng đáng kể đến output.  
* Tận dụng “quick win techniques”.

**3\. Khi single-agent chạm giới hạn**
* Khi độ phức tạp tăng → cân nhắc multi-agent hoặc multi-session single-agent.  
   **Multi-agent components:** supervisor, transfer architecture, specialized agents.

**4\. Context Optimization Techniques**
* Caching prompt.  
* Nén context.  
* Gộp kết quả tool (reports, dashboards, slideshows).  
* Gọi nhiều tool song song.

#### **CloudThinker Hack: Hands-on Workshop – Kha Van**
Thực hành các use case khác nhau bằng CloudThinker.

## **Những Gì Học Được**
##### **Về AgentCore**

AgentCore cung cấp nền tảng để doanh nghiệp tạo AI agent an toàn và linh hoạt mà không phải tự quản lý hạ tầng.

##### **Về Diaflow**

Diaflow cho thấy lợi ích trong việc tự động hóa quy trình thường xuyên, bảo vệ dữ liệu và giảm chi phí.

##### **Về CloudThinker**

CloudThinker cải thiện cloud ops nhờ agentic orchestration và multi-agent optimization.

##### **Về Technical Practices**

* Khởi đầu với kiến trúc gọn.  
* Ưu tiên evals và observability.  
* Giảm context qua caching, compaction và parallel calling.

## **Ứng Dụng Vào Công Việc**

* Khám phá Amazon Bedrock AgentCore cho agentic AI nhiều bước cần scalability và security.  
* Ứng dụng Diaflow để tự động hóa quy trình doanh nghiệp có yêu cầu privacy cao.  
* Dùng CloudThinker cho cloud ops như quản lý cost, security và tối ưu infra.  
* Với hệ agentic phức tạp, bắt đầu theo hướng modular và bổ sung memory \+ observability sớm để hỗ trợ mở rộng.

## **Trải nghiệm trong event**

Workshop tổng hợp nhiều góc nhìn về Agentic AI: định hướng của AWS, kiến trúc AgentCore, các giải pháp Diaflow và CloudThinker, cùng phần thực hành.

### **Một số hình ảnh khi tham gia sự kiện**
* Thêm các hình ảnh của các bạn tại đây

