---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---
**Địa điểm**: AWS Event Hall, L26 Bitexco Tower, HCMC  
**Thời gian**: 9AM - 12AM Thứ Bảy, ngày 26 tháng 09 năm 2026

## **Mục Đích Của Sự Kiện**

- **Khám phá AI tạo sinh và tác nhân AI:** Tìm hiểu sâu hơn về AWS Cloud, xu hướng Agentic AI và cách doanh nghiệp ứng dụng AI vào bài toán kinh doanh thực tiễn.
- **Thực hành:** Rèn luyện chuyên môn qua việc thiết kế, phát triển giải pháp AI Agent cùng sự hướng dẫn của chuyên gia.
- **Kết nối chuyên môn:** Gặp gỡ người trong ngành, chia sẻ kinh nghiệm và kết nối với cộng đồng quan tâm đến Cloud và AI.

## **Danh Sách Diễn Giả**

* **Thien Lu** – Program manager FCAJ
* **Truong Bui** – Tech Lead CMC Global
* **Phong Pham** – Program manager FCAJ

## **Nội Dung Nổi Bật**

### **Tư duy thiết kế trong talkshow The Thinking Behind Building The Bot**

* Buổi trao đổi với CMC Global cho thấy kiến trúc agent liên quan trực tiếp đến các lựa chọn nghiệp vụ thường ngày.
* Chẳng hạn, nhóm phát triển trợ lý hỗ trợ cần quy định tài liệu nào được phép đọc và agent có thể làm gì thay mặt người dùng.
* Khi cần tra cứu chính sách, trợ lý phải tìm đúng phần nội dung.
* Để gửi yêu cầu, ngoài thông tin đầy đủ và quyền thao tác, người dùng còn cần được xem lại nội dung trước khi gửi.
* Do đó, hai yêu cầu trông tương tự trên giao diện chat đôi khi cần cách triển khai khác nhau.

### **Thực hành với thử thách AI Agent**

* Thử thách nhỏ do mentor hướng dẫn kết hợp prompt engineering, kho tri thức và retrieval-augmented generation (RAG) trên AWS.
* Kho tri thức lưu tài liệu nguồn, retrieval chọn đoạn phù hợp với câu hỏi, còn prompt chỉ dẫn mô hình sử dụng các đoạn đó.
* Khi phân tích ví dụ, em thấy việc tách các phần này hữu ích trong thực tế: nếu câu trả lời sai, nhóm có thể kiểm tra từng điểm trước khi điều chỉnh prototype.

#### **Phân biệt lỗi truy xuất tài liệu với lỗi trong prompt**

* Nếu trợ lý đưa sai thời lượng mùa thi, trước tiên em sẽ kiểm tra đoạn nguồn đã được chuyển đến mô hình.
* Nội dung buổi khai mạc nói về một sự kiện riêng, còn thông báo mùa thi bao gồm toàn bộ chương trình.
* Nếu retrieval chọn sai nguồn, em sẽ rà soát nhãn và quy tắc chọn tài liệu.
* Nếu mô hình nhận đúng thông báo nhưng vẫn nhầm hai ý, em sẽ chỉnh prompt để phân biệt kickoff với cả mùa thi.
* Thứ tự kiểm tra này giúp em đánh giá được tác động của từng thay đổi.

#### **Kiểm thử cả những câu hỏi khó trả lời**

* Em sẽ lưu ba ví dụ để nhóm chạy lại sau từng lần cập nhật:
  * **Câu hỏi có đáp án trong tài liệu.** Hỏi mùa thi kéo dài bao lâu và kiểm tra cả nội dung trả lời lẫn đoạn nguồn được viện dẫn.
  * **Câu hỏi mơ hồ.** Hỏi “Sự kiện kéo dài bao lâu?” để xem trợ lý có xác nhận người dùng muốn nói đến sự kiện nào không.
  * **Câu hỏi thiếu dữ liệu.** Hỏi giới hạn thành viên tối đa dù thông báo không nêu số lượng. Trợ lý nên nêu thiếu sót đó và hướng người tham gia liên hệ ban tổ chức.
* Các ví dụ lần lượt kiểm tra khả năng trả lời, làm rõ câu hỏi và nhận biết dữ liệu chưa đủ.
* Giữ một bộ câu hỏi cố định giúp nhóm dễ so sánh và áp dụng nhận xét từ mentor.

### **Cách xây dựng một AI Agent**

#### **Xác định nhiệm vụ và phạm vi hoạt động**

* **Bắt đầu từ kết quả cụ thể.** AI Agent cho IT nội bộ có thể giải đáp chính sách và hỗ trợ nhân viên gửi phiếu. Câu trả lời chính sách cần dẫn nguồn. Với phiếu, agent nên trình bày bản nháp để nhân viên duyệt trước, rồi cung cấp mã phiếu sau khi gửi thành công.
* **Quy định agent được đọc và thao tác những gì.** Cho phép agent đọc tài liệu hỗ trợ được duyệt và dùng những công cụ cần thiết cho nhiệm vụ. Trước khi gửi phiếu, ứng dụng kiểm tra quyền nhân viên và các trường bắt buộc. Agent hỏi bổ sung khi thiếu dữ liệu; yêu cầu cần quyền admin chuyển đến đội IT.
* **Đặt điều kiện dừng và chuyển tiếp.** Nếu tài liệu không đủ trả lời hoặc hệ thống phiếu liên tục lỗi, agent dừng và cho biết điều gì đã được xác minh hay hoàn tất. Nhân viên có thể chọn cách tiếp tục.

#### **Kết hợp các thành phần chính**

* **Mô hình và hướng dẫn.** Mô hình diễn giải yêu cầu rồi quyết định bước kế tiếp. Hướng dẫn nêu lúc nào cần tìm tài liệu, hỏi làm rõ, chuẩn bị phiếu hay phản hồi trực tiếp.
* **Kho tri thức và công cụ.** Kho tri thức chứa đoạn chính sách liên quan; mỗi công cụ có mục đích và định dạng đầu vào cụ thể. Ví dụ, công cụ tạo phiếu cần danh mục, tiêu đề và mô tả, rồi trả mã phiếu hoặc lỗi.
* **Luồng thực thi và trạng thái tác vụ.** Ứng dụng kiểm duyệt từng đề xuất gọi tool, thực thi khi đáp ứng điều kiện và gửi kết quả về mô hình. Trạng thái xác nhận, gửi phiếu được lưu để tránh tạo trùng khi có câu hỏi tiếp theo hoặc retry.

#### **Kiểm soát và đo chi phí**

* **Phân luồng theo độ phức tạp.** Câu hỏi chính sách cơ bản có thể xử lý qua một lần tra cứu và một lần gọi model. Dùng model có chi phí thấp cho yêu cầu đã chạy ổn định trong kiểm thử; dành model mạnh hơn cho việc so sánh nhiều chính sách hay giải quyết câu hỏi chưa rõ.
* **Giảm xử lý lặp lại.** Chỉ gửi đoạn nội dung và lịch sử hội thoại cần thiết. Có thể dùng lại kết quả tra cứu ổn định cho user cùng quyền, và cập nhật lại khi tài liệu nguồn đổi. Giới hạn token, lượt gọi tool, lần retry và tổng thời gian cho mỗi request.
* **Đo chi phí trên mỗi yêu cầu xử lý đúng.** Cộng phí gọi model, truy xuất và thực thi công cụ rồi chia cho số yêu cầu hoàn thành chính xác. So sánh với tỷ lệ thành công và thời gian đáp ứng trên cùng bộ câu hỏi trước khi chuyển sang cấu hình rẻ hơn.

### **Liên hệ bài thực hành với định hướng nghề nghiệp**

* Phần hỏi đáp xoay quanh nghề nghiệp Cloud, chứng chỉ và cuộc thi Buildrathon.
* Người tham dự có thể nói chuyện trực tiếp với nhà tuyển dụng CMC Global và gặp gỡ các thành viên tiềm năng.
* Với em, một prototype nhỏ còn giúp mở đầu trao đổi chuyên môn: em có thể trình bày đóng góp, quyết định kỹ thuật và lý do khiến mình thay đổi quyết định.

## **Những Gì Học Được**

* Đặt giới hạn cho việc AI Agent được xem và làm, đồng thời xác định quyền, dữ liệu và bước xác nhận cần có trước khi hành động.
* Khi phản hồi từ kho tri thức có lỗi, phân tích riêng đoạn retrieval và hướng dẫn trong prompt.
* Giữ bộ câu hỏi có căn cứ, câu hỏi mơ hồ và câu hỏi thiếu dữ liệu để đo ảnh hưởng của mỗi lần thay đổi.
* Dùng câu hỏi, đoạn được truy xuất và câu trả lời để giải thích hoặc xác nhận quyết định kỹ thuật khi trao đổi với mentor, thành viên nhóm hay nhà tuyển dụng.
* Xác định rõ nhiệm vụ AI Agent và chọn model, knowledge base, tool phù hợp. Theo dõi chi phí cho từng lần xử lý đúng cùng chất lượng và thời gian phản hồi.

## **Ứng Dụng Vào Công Việc**

* Dùng AI-DLC trong quy trình hiện tại để rút ngắn các công đoạn lập kế hoạch, thiết kế và review.  
* Khai thác Amazon Q Developer để hỗ trợ coding, thiết kế kiến trúc và kiểm thử.  
* Cân nhắc KIRO cho dự án cần làm prototype nhanh hoặc đòi hỏi tính trực quan cao.  
* Thiết kế workflow minh bạch và lưu lại reasoning để kiểm soát chất lượng khi AI tham gia sâu vào SDLC.
* Tạo thử AI Agent hỗ trợ IT nội bộ, dùng tài liệu được duyệt để trả lời và xin xác nhận trước khi gửi phiếu. Dùng cùng bộ test để so sánh cấu hình model trước khi mở rộng.

## **Trải Nghiệm Trong Sự Kiện**

Buổi chia sẻ giúp em hình dung rõ ảnh hưởng của GenAI đối với software engineering.  
Diễn giả giới thiệu các phương pháp thực tế, công cụ mới và hướng áp dụng cho dự án ở nhiều quy mô.  
Amazon Q Developer và KIRO minh họa AI-driven development ở cả enterprise workflows lẫn prototype builds.

Thử thách Buildrathon cho em thấy một mục tiêu rõ ràng có thể định hướng thiết kế AI Agent ra sao. Với yêu cầu hỗ trợ IT, em có thể phác thảo quy trình từ tìm chính sách phù hợp tới chuẩn bị phiếu cho nhân viên xem lại. Bài tập giúp em xác định dữ liệu agent cần, thời điểm con người cần tiếp nhận và cách đo chi phí của một kết quả chính xác.

### **Một số hình ảnh khi tham gia sự kiện**

![Ảnh selfie nhóm trước poster sự kiện](/images/4-Event/Event-2/1.1.jpg)

![Ảnh selfie nhóm tại Buildrathon Kickoff](/images/4-Event/Event-2/1.2.jpg)

![Ảnh selfie trong hội trường sự kiện](/images/4-Event/Event-2/1.3.jpg)

![Ảnh tập thể người tham dự Buildrathon Kickoff](/images/4-Event/Event-2/1.4.jpg)

![Người tham dự ngồi trong hội trường Buildrathon Kickoff](/images/4-Event/Event-2/1.5.jpg)
