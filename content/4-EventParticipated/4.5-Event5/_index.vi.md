---
title: "Event 5"
draft: true
weight: 1
chapter: false
pre: " <b> 4.5. </b> "
---
# **AWS Cloud Mastery Series #3: ​Theo AWS Well-Architected Security Pillar**

**Thời gian:** 8:30 – 12:00 Thứ Bảy, ngày 29 tháng 11 năm 2026
**Địa điểm:** AWS Event Hall, Tầng 26 – Bitexco Tower, TP. Hồ Chí Minh

## **Mục tiêu sự kiện**

Workshop phân tích **trụ cột Security của AWS Well-Architected Framework** và cách thiết kế, triển khai, vận hành workload AWS an toàn.  
Chương trình đi qua **cả 5 miền bảo mật**, từ danh tính đến xử lý sự cố, đồng thời giới thiệu **best practices thực tiễn** có thể áp dụng vào công việc hằng ngày.


## **Cấu trúc chương trình & Nội dung chính**

### **Khai mạc & Nền tảng bảo mật**

* Giới thiệu **Security Pillar** thuộc AWS Well-Architected Framework  
* Những nguyên tắc bảo mật nền tảng:
  * **Least Privilege**  
  * **Zero Trust**  
  * **Defense in Depth**  
* Ôn lại **AWS Shared Responsibility Model**


### **Pillar 1 — Identity & Access Management (IAM)**

* Các cách thiết kế IAM hiện nay:
  * Users – Roles – Policies  
* **IAM Identity Center**:
  * Single Sign-On (SSO)  
  * Permission sets  
* Thực hành bảo mật nên áp dụng:
  * Multi-Factor Authentication (MFA)  
  * Credential rotation  
  * IAM Access Analyzer  


### **Pillar 2 — Detection & Monitoring**

* Theo dõi, phát hiện liên tục thông qua:
  * AWS CloudTrail  
  * Amazon GuardDuty  
  * AWS Security Hub  
* Thu thập log trên các lớp:
  * VPC Flow Logs  
  * Application Load Balancer logs  
  * Amazon S3 access logs  
* Làm quen với khái niệm **Detection-as-Code**


### **Pillar 3 — Infrastructure Protection**

* Bảo vệ mạng và workload bằng:
  * Chiến lược phân tách VPC  
  * So sánh Security Groups và Network ACLs  
* Kết hợp nhiều lớp bảo vệ:
  * AWS WAF  
  * AWS Shield  
  * AWS Network Firewall  


### **Pillar 4 — Data Protection**

* Các phương thức mã hóa dữ liệu:
  * Mã hóa at-rest  
  * Mã hóa in-transit  
* Quản trị khóa và secrets thông qua:
  * AWS KMS  
  * AWS Secrets Manager  
  * AWS Systems Manager Parameter Store  


### **Pillar 5 — Incident Response**

* Chuẩn bị cho vòng đời xử lý sự cố (Incident Response lifecycle)  
* Playbook dùng trong các tình huống:
  * IAM key bị lộ  
  * S3 bucket public ngoài ý muốn  
* Tự động hóa phản ứng bằng:
  * AWS Lambda  
  * AWS Step Functions  


### **Tổng kết & Hỏi đáp**

* Nhắc lại các chủ điểm bảo mật  
* Trao đổi câu hỏi và kịch bản thực tiễn


## **Những điều học được**

* **Least Privilege là nền tảng**  
  * Khởi đầu với phạm vi quyền nhỏ nhất rồi chỉ bổ sung khi có lý do cần thiết.

* **Zero Trust Architecture**  
  * Mọi thành phần, kể cả nội bộ, đều cần được xác thực thay vì mặc định tin cậy.

* **Defense in Depth**  
  * Cần phối hợp nhiều lớp kiểm soát để tạo hệ thống bảo vệ hiệu quả.

* **Tự động hóa phát hiện sự cố**  
  * Giám sát an ninh nên diễn ra liên tục và có tự động hóa hỗ trợ.

* **Chuẩn bị Incident Response**  
  * Cần ghi lại, thử nghiệm và rà soát playbook định kỳ.


## **Ứng dụng vào công việc**

* Bật **IAM Access Analyzer** trên các AWS account đang sử dụng.  
* Dùng **GuardDuty** và **Security Hub** để tập trung quan sát bảo mật.  
* Soạn và lưu **playbook ứng phó sự cố** cho tình huống thường gặp.  
* Kiểm tra, thu hẹp **Security Group rules** theo least privilege.  
* Mã hóa tất cả data store:
  * Amazon S3  
  * Amazon RDS  
  * Amazon DynamoDB  


## **Trải nghiệm sự kiện**

Trước kia, tôi thường thấy bảo mật khá trừu tượng và khó nắm bắt; workshop đã chuyển chủ đề này thành **các bài toán tình huống cụ thể**.

* Các ví dụ **access key bị lộ** và **S3 bucket public** cho thấy lỗi cấu hình nhỏ cũng có thể dẫn đến rủi ro lớn.  
* **Zero Trust** khiến tôi nhìn lại cách thiết kế hệ thống: không thành phần nào được mặc nhiên tin cậy.  
* Công cụ như **GuardDuty** và **Security Hub** giúp theo dõi môi trường liên tục, từ đó giảm bớt áp lực vận hành.


## **Kết luận chính**

* **Security by Design**  
* Đưa yêu cầu bảo mật vào quyết định kiến trúc đầu tiên thay vì bổ sung khi sản phẩm đã xong.

* **Nguyên tắc Least Privilege**  
* Cấu hình IAM kỹ lưỡng cần thời gian nhưng giúp thu hẹp phạm vi ảnh hưởng khi gặp sự cố.

* **Luôn sẵn sàng ứng phó**  
* Sự cố vẫn có thể phát sinh dù đã có biện pháp phòng ngừa.  
* Playbook được chuẩn bị tốt giúp nhóm phản ứng nhanh, bình tĩnh và theo trình tự.

### Hình ảnh sự kiện

![img](/images/4-Event/Event-5/z7309533778160_d73d04090668200f3e05d45a25f251ba.jpg)
![img](/images/4-Event/Event-5/z7309533786182_0826a264ad96bc67fdfcc6cec7146286.jpg)
![img](/images/4-Event/Event-5/z7309533793690_64f27fd001e9424f6b408301a5a19bcc.jpg)
