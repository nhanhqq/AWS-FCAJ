---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LabelVoice – Công cụ đọc nhãn thực phẩm bằng tiếng Việt

## Ứng dụng web hỗ trợ đọc nhãn với kiến trúc AWS serverless

### 1. Tóm tắt

Chữ nhỏ trên nhãn thực phẩm gây khó khăn cho người lớn tuổi và những người khó đọc chữ li ti khi tìm thông tin thành phần, dinh dưỡng. LabelVoice là progressive web app (PWA) có thể cài đặt, thiết kế ưu tiên điện thoại, hiển thị nội dung cỡ lớn và đọc thành tiếng bằng tiếng Việt.

Người dùng có thể quét hoặc nhập mã vạch để tìm sản phẩm trong Open Food Facts, hoặc chụp nhãn để thiết bị nhận dạng chữ. Nếu kết quả tra cứu thiếu trường hoặc không có sản phẩm phù hợp, người dùng vẫn đọc được thông tin trên bao bì, xem lại và chỉnh sửa văn bản OCR. LabelVoice cho biết nguồn và tình trạng kiểm chứng của từng mục, kể cả khi dữ liệu thiếu, không thống nhất giữa các nguồn hay nhận dạng từ ảnh nhưng chưa được xác minh. Kết hợp tra cứu mã vạch với đọc ảnh giúp ứng dụng không phụ thuộc hoàn toàn vào một cơ sở dữ liệu.

Amazon API Gateway và AWS Lambda cung cấp ứng dụng, tra cứu sản phẩm và hỗ trợ giọng đọc đám mây nếu được bật. Amazon DynamoDB giữ kết quả cache và bộ đếm quota. AWS IAM giới hạn quyền thực thi, Amazon CloudWatch thu thập log, còn AWS CDK cùng CloudFormation tạo và triển khai hạ tầng. Thiết kế serverless có thể điều chỉnh theo nhu cầu, trong khi cache giảm các lần gọi đến nhà cung cấp bên ngoài.

---

### 2. Vấn đề và giải pháp

#### Vấn đề

Thông tin về thành phần, dinh dưỡng và cảnh báo thường được in nhỏ hoặc nằm trên bề mặt cong, dễ phản sáng. Tra cứu mã vạch có thể thuận tiện, nhưng bản ghi trực tuyến đôi khi thiếu dữ liệu hoặc không khớp sản phẩm thực tế. Người dùng cần thấy nguồn của từng thông tin và biết lúc nào cần xác minh lại trên bao bì.

#### Giải pháp

1. **Tra cứu theo mã vạch.** Có thể dùng camera để quét hoặc nhập mã bằng tay. Nếu Open Food Facts được tích hợp, ứng dụng hiển thị các trường có sẵn như thành phần, dinh dưỡng và thông tin dị nguyên trên nhãn.
2. **Đọc chữ trên bao bì.** Nếu kết quả tra cứu chưa đầy đủ, người dùng chọn hoặc chụp ảnh, cắt vùng cần đọc rồi xem và sửa văn bản OCR tiếng Việt. Thiết bị tự xử lý ảnh. Nội dung nhận dạng được đánh dấu chưa xác minh và tách khỏi bản ghi nguồn.
3. **Xem nguồn và nghe từng mục.** Giao diện mặc định dùng chữ lớn và giọng đọc chậm. Các trường bị thiếu hoặc mâu thuẫn được nêu rõ. Người dùng có thể phát từng mục và thay đổi tốc độ đọc.

Ứng dụng cho phép đặt hai sản phẩm cạnh nhau, xem nguồn của từng trường, tùy chọn lưu mã vạch gần đây trên thiết bị và xuất nội dung đang xem thành bản tóm tắt. Người dùng cũng có thể tìm cụm từ cần chú ý trong nội dung nhãn. Tính năng này chỉ kiểm tra chuỗi văn bản có khớp hay không. Nếu thông tin thiếu, chưa xác minh hoặc khác nhau, người dùng cần xem lại bao bì, đặc biệt với dị nguyên và cảnh báo có thể chứa. Sản phẩm bàn giao hiện tại là PWA. [Phạm vi chức năng](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)

#### Lợi ích và cách đánh giá

- **Khả năng tiếp cận.** Chữ lớn và lời đọc tiếng Việt nhằm giúp người dùng tự tìm hiểu thông tin quan trọng. Trong buổi thử, ghi lại mức hoàn thành, thời gian và sự hỗ trợ cần dùng.
- **Khả năng tra cứu khi nguồn trực tuyến thiếu dữ liệu.** Theo dõi tần suất mã vạch tìm được đúng sản phẩm và khả năng lấy thông tin cần thiết từ ảnh nhãn khi bản ghi trực tuyến chưa đủ.
- **Mức độ rõ ràng của thông tin.** Đánh giá người dùng có xác định được nguồn, nhận ra dữ liệu chưa kiểm chứng hay mâu thuẫn không. Đo riêng độ trễ tra cứu và thời gian OCR trên các thiết bị thử nghiệm.

---

### 3. Kiến trúc giải pháp

LabelVoice thực hiện một phần xử lý trong trình duyệt và phần còn lại ở backend serverless. Sơ đồ bao gồm môi trường production, trial tách biệt và thiết lập phát triển local; Spoonacular được dùng cho công thức nấu ăn trong môi trường local.

![Sơ đồ kiến trúc LabelVoice](/images/2-Proposal/labelvoice-architecture.jpg)

Sơ đồ dùng AWS Architecture Icons, thể hiện ranh giới AWS Cloud/Region, phân tách tài nguyên production và trial, xử lý local cùng các nhà cung cấp bên ngoài. Gói đính kèm có template CloudFormation trial đã synth, định nghĩa stack production/trial bằng CDK, script triển khai và dữ liệu ước tính chi phí. [Tải bộ hạ tầng và script (ZIP)](/attachments/LabelVoiceInfrastructure.zip) · [Template CloudFormation trial](/attachments/LabelVoiceInfrastructure/cloudformation/LabelVoiceTrial.template.json) · [Hướng dẫn trong gói](/attachments/LabelVoiceInfrastructure/README.md) · [Mã stack production](/attachments/LabelVoiceInfrastructure/infra/cdk/lib/labelvoice-production-stack.js) · [Script triển khai trial](/attachments/LabelVoiceInfrastructure/scripts/aws_trial.sh)

#### Các dịch vụ AWS sử dụng

| Dịch vụ | Chức năng |
| --- | --- |
| Amazon API Gateway | Cung cấp HTTP API công khai qua HTTPS, chuyển yêu cầu web và API đến Lambda, đồng thời giới hạn tốc độ yêu cầu ở production và môi trường thử nghiệm. |
| AWS Lambda | Chạy ba hàm production gồm Site để phục vụ PWA và kiểm tra trạng thái, Product để tra cứu mã vạch, và Speech để tạo giọng đọc trên đám mây. Môi trường thử nghiệm dùng một hàm với dữ liệu giả lập. |
| Amazon DynamoDB | Dùng các bảng theo nhu cầu để lưu kết quả tra cứu, bộ đếm hạn mức và khóa GTIN ngắn hạn. TTL đặt thời hạn cho các bản ghi tạm. |
| AWS Identity and Access Management (IAM) | Tạo vai trò thực thi Lambda và cấp quyền cần thiết cho nhật ký, DynamoDB và secret của giọng đọc tùy chọn. |
| Amazon CloudWatch | Thu thập nhật ký truy cập API và nhật ký Lambda trong CloudWatch Logs để theo dõi và xử lý sự cố. |
| Amazon Simple Storage Service (Amazon S3) | Lưu gói triển khai production trong bucket CDK bootstrap và lưu tạm tệp ZIP của Lambda thử nghiệm. |
| AWS CloudFormation | Triển khai và quản lý các stack production và thử nghiệm do AWS CDK tạo. |
| AWS Secrets Manager (tùy chọn) | Cung cấp khóa API Google Cloud Text-to-Speech từ secret hiện có cho hàm Speech khi đã cấu hình ARN của secret. |

AWS CDK dùng để mô tả hạ tầng. Các dịch vụ và tích hợp tùy chọn trong bảng tương ứng với cấu hình triển khai trong repo. [Danh mục dịch vụ AWS của LabelVoice](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)

#### Thiết kế thành phần

- **Trình duyệt.** PWA dùng BarcodeDetector hoặc ZXing để đọc mã vạch và Tesseract.js để nhận dạng tiếng Việt. Service worker giữ lại giao diện chính và tài nguyên OCR đã tải để dùng khi offline. Tra cứu sản phẩm vẫn cần mạng. Khung hình camera và ảnh nhãn không rời trình duyệt. Khi bật lịch sử, chỉ mã và thời gian được lưu cục bộ.
- **API và dữ liệu.** API Gateway HTTP API chuyển tài nguyên web và health check tới Site, truy vấn GTIN tới Product, còn yêu cầu âm thanh tới Speech. Product kiểm tra cache DynamoDB trước khi gọi Open Food Facts. Cùng bảng đó lưu kết quả có và không tìm thấy, bộ đếm hạn mức và khóa tạm thời. Mặc định có 100 lượt tra cứu sản phẩm/ngày; hạn mức gọi nguồn ngoài là 10 lượt/phút và 25 lượt/ngày. API được công khai và không cần tài khoản.
- **Giọng đọc.** Khi cloud speech tắt, dùng giọng tiếng Việt của thiết bị; chức năng đọc trực tiếp phần văn bản từ ảnh cũng hoạt động bằng giọng này. Nếu bật cloud speech, luồng đọc kết quả sản phẩm gửi chữ đến Google Cloud Text-to-Speech qua `POST /v1/speech`. Lambda Speech xác nhận quota trước khi lấy khóa API trong Secrets Manager. Cần hiển thị thông báo ở mọi luồng đọc, kể cả trường hợp ảnh dẫn tới tra cứu.
- **Phân quyền và giám sát.** Mỗi Lambda có IAM role riêng. CloudWatch lưu log API và Lambda trong 14 ngày ở production. Health route cung cấp chế độ, phiên bản và cấu hình speech của handler. Các nhà cung cấp bên ngoài cần được kiểm tra riêng.
- **Triển khai.** AWS CDK tạo các CloudFormation stack riêng cho production và trial. Trial trả dữ liệu mẫu và đặt ZIP Lambda trong bucket S3 tạm; production xuất bản asset thông qua CDK bootstrap. Repo định nghĩa stack nhưng cần xác nhận việc triển khai trên tài khoản AWS đích. [Stack production](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)

---

### 4. Triển khai kỹ thuật

#### Các hạng mục triển khai

- **Luồng đọc nhãn trên thiết bị.** Thiết kế PWA xoay quanh quét mã vạch và nhận dạng chữ từ ảnh. Vẫn cung cấp nhập mã bằng tay nếu camera bị từ chối hoặc tính năng quét gặp trục trặc.
- **Tra cứu và hiển thị dữ liệu.** Xác thực GTIN, kết nối Open Food Facts, cache kết quả và trình bày nguồn cùng trạng thái bằng chứng cho từng trường. Khi có đủ dữ liệu, tách biệt dị nguyên đã khai báo với cảnh báo có thể chứa.
- **OCR và giọng đọc.** Hỗ trợ khoanh vùng chữ, kiểm tra kết quả OCR, phát từng mục và chỉnh tốc độ. Xác minh giọng đọc trên thiết bị hoạt động dự phòng khi cloud speech không sẵn sàng.
- **Hạ tầng và kiểm thử.** Rà CDK, route API, IAM và quota. Dùng dữ liệu giả để thử trial trước, rồi kiểm tra camera, OCR, giọng Việt và cài PWA trên điện thoại thật.

#### Yêu cầu kỹ thuật

- Sử dụng HTTPS khi thử trên điện thoại. Xác minh quyền camera, cài PWA và hỗ trợ giọng tiếng Việt trên những browser mục tiêu.
- Trước production, kiểm tra AWS account/region, endpoint Open Food Facts chính thức, email liên hệ thật trong User-Agent, điều kiện attribution và điều khoản dùng dữ liệu. Ghi lại kết quả đánh giá nhà cung cấp trước khi triển khai stack. [API Open Food Facts](https://openfoodfacts.github.io/openfoodfacts-server/api/)
- Giữ key Google Cloud Text-to-Speech tùy chọn trong secret hiện có, chỉ cho role Speech đọc. Đảm bảo thông báo hiện ra trước mọi thao tác gửi chữ đi và xác nhận giọng thiết bị làm phương án dự phòng nếu có.

#### Bằng chứng kiểm thử và tiêu chí nghiệm thu pilot

Repo đã lưu kết quả kiểm tra backend, CDK và trình duyệt ở môi trường local. Phần còn lại cần thử trên điện thoại thật, quan sát người dùng đọc nhãn, xác minh nhà cung cấp và thu thập đầu vào tính phí ở mục 6. Bắt đầu kiểm tra thiết bị bằng trial HTTPS với dữ liệu giả lập. [Báo cáo kiểm thử local](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/FEATURE_TEST_AUDIT.md) · [Kế hoạch xác thực trên điện thoại và nhãn sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

| Hạng mục nghiệm thu | Bằng chứng cần ghi nhận |
| --- | --- |
| Mã vạch và phương án dự phòng | Với từng điện thoại mục tiêu, xác minh quyền camera, nhập mã thủ công, mã hợp lệ, mã không có bản ghi và tình huống mất mạng. Ghi mẫu máy, browser, mức hoàn thành và lỗi quan sát được. |
| OCR và khả năng tiếp cận | Đối chiếu kết quả nhận dạng với nhãn rõ và khó đọc. Kiểm tra lần tải đầu và OCR ngoại tuyến sau đó, chữ lớn, điều hướng bàn phím/công cụ hỗ trợ cùng điều khiển tiếng Việt. Ghi thời gian, phần cần sửa và nhu cầu hỗ trợ. |
| Dữ liệu và mức sẵn sàng vận hành | Xem nhãn nguồn, cách xử lý dữ liệu thiếu/mâu thuẫn, lưu trữ cục bộ có lựa chọn, thông báo speech và quota. Lưu mức dùng tài nguyên, bằng chứng dọn trial và các quyết định trước khi duyệt vận hành dài hạn. |

---

### 5. Tiến độ và mốc bàn giao dự kiến

Lộ trình gồm sáu giai đoạn trải dài **12 tuần**. Mỗi mốc chỉ được khép lại sau khi kiểm tra bằng chứng triển khai hoặc xác thực tương ứng.

| Thời gian | Mốc bàn giao |
| --- | --- |
| Tuần 1–2 | Chốt đối tượng sử dụng, luồng đọc nhãn và tiêu chí đánh giá khả năng tiếp cận. |
| Tuần 3–4 | Dựng PWA và hoàn thành luồng tra cứu bằng mã nhập tay hoặc camera. |
| Tuần 5–6 | Tích hợp Open Food Facts và hiển thị nguồn, trạng thái dữ liệu theo từng mục. |
| Tuần 7–8 | Hoàn thành luồng ảnh nhãn, xem lại OCR, giọng đọc và phương án xử lý khi tra cứu thiếu dữ liệu. |
| Tuần 9–10 | Kiểm tra triển khai stack AWS thử nghiệm với dữ liệu giả lập, gồm định tuyến, bộ nhớ đệm, hạn mức và nhật ký. |
| Tuần 11–12 | Xác thực trên điện thoại và với người dùng mục tiêu, rà soát điều kiện vận hành production và bàn giao hướng dẫn. |

Khoảng 90 ngày trong mục 6 chỉ dùng để dự trù ngân sách AWS. Khi bắt đầu pilot, cần ghi lại ngày thử nghiệm và giai đoạn theo dõi thực tế.

---

### 6. COST: Ước tính ngân sách

Mục này đặt **mục tiêu AWS 200 USD trong 90 ngày** và nêu ví dụ tính lại được khoảng **0,23 USD/tháng** theo giả định request đã ghi. Có thể tải script cùng dữ liệu FinOps trong [gói hạ tầng](/attachments/LabelVoiceInfrastructure.zip), hoặc xem [script ước tính](/attachments/LabelVoiceInfrastructure/scripts/finops/estimate.py) và [các giả định](/attachments/LabelVoiceInfrastructure/scripts/finops/ASSUMPTIONS.md).

#### Ước tính thời gian thực hiện

Phép tính giả định 5 thành viên, mỗi người làm 20 giờ/tuần trong 2 tuần cho một giai đoạn. Tổng cộng là 6 tuần công sức nhóm trong lịch triển khai 12 tuần ở mục 5. Khoản nhân công bằng 0 USD vì giả sử cả 5 thành viên tham gia tự nguyện.

| Giai đoạn dự án | Tổng số giờ dự kiến |
| :---: | :---: |
| Giai đoạn 1. Xây dựng nền tảng | 200 giờ (5 người × 20 giờ/tuần × 2 tuần) |
| Giai đoạn 2. Phát triển tính năng chính | 200 giờ (5 người × 20 giờ/tuần × 2 tuần) |
| Giai đoạn 3. Kiểm thử, triển khai và bàn giao | 200 giờ (5 người × 20 giờ/tuần × 2 tuần) |
| **Tổng số giờ** | **600 giờ** |
| **Chi phí nhân sự dự kiến** | **0 USD** |

#### Biện pháp tối ưu chi phí

- **OCR và giọng đọc trên thiết bị.** Cho Tesseract chạy trong trình duyệt, dùng speech synthesis của thiết bị nếu khả dụng. Báo giá riêng phần giọng Google Cloud nếu bật.
- **Bộ nhớ đệm.** Giữ cả kết quả tra cứu thành công và không có kết quả trong DynamoDB để hạn chế gọi lại nguồn. Service worker lưu PWA shell và tài nguyên OCR nhằm tránh tải lặp.
- **Giới hạn sử dụng.** Quản lý nhu cầu bằng DynamoDB on-demand, Lambda ARM64, API throttling, reserved concurrency và quota của ứng dụng.
- **Lưu nhật ký và dọn môi trường thử nghiệm.** Duy trì log production 14 ngày và xác nhận stack thử cùng các tệp S3 được dọn sau khi kiểm tra điện thoại.

#### Kiểm soát ngân sách

- **Mục tiêu chi phí AWS.** Đặt mức chi AWS **200 USD cho 90 ngày** trong Proposal, chưa khấu trừ credit. Hạch toán tách biệt Google Cloud tùy chọn, thiết bị, buổi thử với người dùng và nhân công có trả phí nếu có.
- **Theo dõi.** Chỉ định người phụ trách billing. Tạo cảnh báo chi phí đã phát sinh và dự báo trong AWS Budgets, rồi xem lại Cost Explorer hoặc bản xuất billing. Nếu bật cloud speech, theo dõi cả Google Cloud. [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- **Duyệt dự toán.** Dựa trên số liệu pilot để lập ba kịch bản sử dụng thấp, thông thường và cao. Cộng phí AWS của production và trial, xác minh allowance, credit, hỗ trợ và thuế, rồi tính thêm Google Cloud cùng khoản triển khai đã được chấp thuận.

<details>
<summary>Đơn giá và cách tính chi tiết</summary>

Các mức giá công khai này được ghi bằng USD tại **Asia Pacific (Singapore), `ap-southeast-1`**, region mặc định trong CDK, kiểm tra vào **29/11/2026**. [AWS Pricing Calculator](https://calculator.aws/)

##### Chi phí production

| Hạng mục | Đơn giá công khai tại Singapore | Khối lượng cần xác định |
| --- | --- | --- |
| API Gateway HTTP API | 1,25 USD/triệu đơn vị yêu cầu tính phí ở bậc đầu | Tính lưu lượng tải trang, tài nguyên tĩnh, health check, tra cứu và giọng nói. Dùng đơn vị yêu cầu tính phí cho dự toán và theo dõi riêng số byte phản hồi để tính lưu lượng ra Internet. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonApiGateway/current/ap-southeast-1/index.json) |
| AWS Lambda ARM64 | 0,20 USD/triệu lượt gọi và 0,0000133334 USD/GB-giây ở bậc tính toán đầu | Site, Product và Speech đều dùng 256 MiB. Với từng hàm, nhân số lượt gọi với thời gian chạy trung bình được tính phí (giây) và 0,25 GB, rồi cộng GB-giây của ba hàm. Reserved concurrency giới hạn số lượt chạy đồng thời. Stack không cấu hình provisioned concurrency. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSLambda/current/ap-southeast-1/index.json) |
| DynamoDB Standard theo nhu cầu | 0,1425 USD/triệu đơn vị đọc (RRU), 0,71 USD/triệu đơn vị ghi (WRU), 0,285 USD/GB-tháng ở bậc lưu trữ tính phí | Tính dữ liệu đệm khi tìm thấy và không tìm thấy sản phẩm, bộ đếm tra cứu và giọng nói, cùng khóa GTIN. Số đơn vị đọc phụ thuộc kích thước và chế độ nhất quán. Khi ghi còn có cập nhật bộ đếm, khóa và ghi cache. Cần đo đơn vị tiêu thụ khi trúng cache, trượt cache, bị giới hạn hoặc điều kiện ghi thất bại. Xác nhận hạn mức lưu trữ miễn phí còn áp dụng cho tài khoản. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonDynamoDB/current/ap-southeast-1/index.json) |
| CloudWatch Logs | 0,70 USD/GB nhật ký Standard tiếp nhận ở bậc đầu áp dụng và 0,03 USD/GB-tháng lưu trữ | Theo dõi dung lượng tiếp nhận và lưu trữ ở một nhóm log API và ba nhóm log Lambda. Production giữ log 14 ngày. Tính thêm dung lượng truy vấn Logs Insights ở mức 0,007 USD/GB quét nếu sử dụng, cùng chi phí cảnh báo, chỉ số tùy chỉnh hoặc dashboard nếu bổ sung. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonCloudWatch/current/ap-southeast-1/index.json) |
| Lưu lượng ra Internet | 0,12 USD/GB ở bậc tính phí đầu tại Singapore sau hạn mức miễn phí dùng chung nếu áp dụng | Đo riêng lần tải đầu và các lần dùng cache. Site Lambda trả PWA, bộ OCR và mô hình tiếng Việt qua API Gateway. Cộng cả phản hồi JSON và MP3 nếu bật giọng đọc đám mây. Dùng dung lượng truyền thực tế và kiểm tra hạn mức còn lại của tài khoản trước khi tính số GB chịu phí. [Giá API Gateway](https://aws.amazon.com/api-gateway/pricing/#Additional_Charges) · [Bảng giá truyền dữ liệu AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/ap-southeast-1/index.json) |
| S3 cho gói triển khai | Standard từ 0,025 USD/GB-tháng. PUT/COPY/POST/LIST giá 0,005 USD/1.000 lượt, GET và hầu hết yêu cầu khác giá 0,0004 USD/1.000 lượt. | Tính phần lưu gói mã qua CDK bootstrap, lượt tải gói lên/xuống và các bản ZIP còn giữ. Phân bổ phần sử dụng nếu bucket bootstrap dùng chung. Ảnh nhãn được xử lý trên trình duyệt. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/ap-southeast-1/index.json) · [CDK bootstrap](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) |
| IAM, AWS CDK và CloudFormation | Không có phí dịch vụ riêng cho vai trò thực thi, công cụ CDK và việc CloudFormation dùng các loại tài nguyên AWS gốc trong các stack này | Tính chi phí tài nguyên được tạo và gói triển khai ở từng dòng tương ứng. [IAM](https://aws.amazon.com/iam/faqs/) · [Giá CloudFormation](https://aws.amazon.com/cloudformation/pricing/) |

**Ví dụ có thể tái lập.** Dựa theo giả định minh họa trong repo: 100.000 request mỗi tháng và Lambda có thời lượng trung bình được tính phí 250 ms. Mỗi request được tính là một HTTP API unit chịu phí và một lượt gọi Lambda. Với cấu hình 256 MiB, tổng thời lượng tương đương 6.250 GB-giây. API Gateway tiêu tốn 0,125 USD, lượt gọi Lambda 0,020 USD và phần compute Lambda khoảng 0,0833 USD. Tổng ba dòng là **xấp xỉ 0,23 USD/tháng hoặc 0,69 USD trong ba tháng tương tự**, chưa trừ allowance, credit hay thuế. Đây chỉ là phí request và compute; cần đo DynamoDB, CloudWatch, data transfer và asset triển khai để ước tính production đầy đủ. Ví dụ Lambda 128 MiB trước đây trong repo được lập trước khi tách ba hàm production. [Giả định đầu vào](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/finops/ASSUMPTIONS.md)

Khi chạy Site handler local có gzip, bộ OCR cùng model tiếng Việt trả tổng cộng 2.204.518 byte. Theo bậc data transfer tính phí đầu, 1.000 lượt tải hai phần này vào khoảng 0,25 USD. Để tính đủ trang, lượt truy cập sau đó và âm thanh, cần dùng số liệu mạng từ pilot.

##### Giọng đọc tùy chọn và môi trường thử nghiệm

| Hạng mục | Đơn giá và cách tính |
| --- | --- |
| AWS Secrets Manager | Nếu bật giọng đám mây, tính 0,40 USD/secret-tháng và 0,05 USD/10.000 lượt gọi API. Hàm Speech đọc secret có sẵn sau khi yêu cầu qua kiểm tra hạn mức. Tính số lần đọc thực tế và thời gian secret được lưu, kể cả khi secret còn tồn tại mà không có lượt đọc. [Bảng giá AWS](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSSecretsManager/current/ap-southeast-1/index.json) |
| Google Cloud Text-to-Speech | Adapter dùng giọng `vi-VN-Neural2-A`. Tính 16 USD/triệu ký tự chịu phí theo bảng giá Neural2 và xác nhận riêng hạn mức miễn phí của Google. Mã giới hạn 5 lượt/phút, 100 lượt/ngày UTC và 4.500 byte UTF-8/yêu cầu. Đây là giới hạn theo lượt và byte. Google tính phí theo ký tự. Phí Lambda Speech, ghi bộ đếm, đọc secret và truyền âm thanh thuộc các dòng AWS. [Bảng giá Google](https://cloud.google.com/text-to-speech/pricing) · [Adapter giọng đọc](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice/google_tts.py) |
| Thử nghiệm HTTPS ngắn hạn | Tính theo mỗi lần chạy, gồm yêu cầu HTTP, một Lambda ARM64 128 MiB, DynamoDB theo nhu cầu, log API và Lambda, lưu lượng ra và gói ZIP tạm trên S3. Log API giữ 3 ngày và log Lambda giữ 7 ngày. Chế độ kiểm tra bằng điện thoại tự kích hoạt dọn dẹp sau 30 phút. Tính cả thời gian dựng và dọn môi trường, rồi kiểm tra stack, ZIP và bucket đã được xóa. [Stack thử nghiệm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-trial-stack.js) · [Script thử nghiệm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh) |

Đưa lưu lượng phân phối PWA và OCR vào các khoản AWS. Trước production, rà soát điều khoản sử dụng, attribution và hạn mức Open Food Facts. Trong ngân sách triển khai, ghi riêng phí mua/mượn thiết bị, kết nối mạng và hỗ trợ người tham gia đã được duyệt. Dựa trên traffic thực đo mỗi tháng để dự báo xa hơn.

</details>

---

### 7. Đánh giá rủi ro

| Rủi ro | Biện pháp giảm thiểu |
| --- | --- |
| Ảnh mờ, phản sáng hoặc nhãn cong làm OCR đọc sai. | Cho phép chọn lại vùng chữ, chụp lại hoặc chỉnh văn bản. Giữ trạng thái chưa xác minh cho nội dung OCR. |
| Open Food Facts thiếu dữ liệu hoặc có khác biệt với bao bì. | Hiển thị nguồn và trạng thái theo từng mục. Đánh dấu dữ liệu chưa rõ hoặc mâu thuẫn, đồng thời cho phép đọc trực tiếp từ ảnh nhãn để người dùng đối chiếu. |
| Trình duyệt không cấp quyền camera hoặc thiếu giọng tiếng Việt. | Duy trì nhập mã thủ công và hiển thị chữ lớn. Kiểm tra camera và giọng đọc trên thiết bị thật, đồng thời cho người dùng lựa chọn giọng đám mây khi dịch vụ đã được cấu hình. |
| Dịch vụ bên ngoài chậm, gián đoạn hoặc vượt hạn mức. | Dùng bộ nhớ đệm, giới hạn yêu cầu và theo dõi lỗi qua CloudWatch. Khi tra cứu không khả dụng, hướng người dùng tới luồng đọc ảnh nhãn. |
| Văn bản được gửi ra ngoài khi dùng giọng đám mây. | Xử lý ảnh trên thiết bị. Thông báo ngay tại nút nghe và chỉ gửi phần văn bản cần đọc. Giữ khóa API ở phía máy chủ. |
| Lưu lượng đột biến, tải tài nguyên lặp lại hoặc dùng giọng đám mây làm tăng chi phí. | Theo dõi đơn vị tính phí theo tuyến và nhà cung cấp, duy trì giới hạn yêu cầu và phân công người xử lý cảnh báo, kể cả tắt giọng tùy chọn khi cần. |
| Hạn chế tương thích thiết bị hoặc độ bao phủ nhãn ảnh hưởng triển khai. | Thử trên các mẫu Android và iOS cụ thể với bao bì thật và người dùng mục tiêu. Ghi nhận mức hoàn thành, lỗi và mức hỗ trợ trước khi kết luận về khả năng tiếp cận hoặc độ bao phủ. |

---

### 8. Kết quả kỳ vọng

- **Đối với người dùng.** Pilot đánh giá người lớn tuổi và người gặp khó khăn khi đọc chữ nhỏ có thể tự tra cứu, đọc bằng chữ lớn, nghe bằng tiếng Việt và nhận biết khi nào cần đối chiếu bao bì hay không.
- **Đối với hệ thống.** PWA hỗ trợ cả mã vạch và OCR tiếng Việt, với luồng thay thế khi nguồn trực tuyến thiếu dữ liệu. Hạ tầng AWS được định nghĩa bằng CDK, có cấu hình production và thử nghiệm riêng cùng cơ chế phân quyền, hạn mức và nhật ký để phục vụ vận hành.
- **Đối với bước xác thực.** Hoàn tất kiểm thử trên điện thoại thật và thử nghiệm với người dùng mục tiêu. Ghi nhận khả năng hoàn thành tác vụ, chất lượng nhận dạng và độ dễ nghe trước khi đánh giá mức độ sẵn sàng đưa vào sử dụng.

#### Tài liệu kỹ thuật

- [Mã nguồn và hướng dẫn triển khai LabelVoice](https://github.com/nhanhqq/LabelVoice)
- [Phạm vi chức năng của PWA](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [Danh mục dịch vụ AWS và vai trò trong kiến trúc](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
- [Kế hoạch xác thực trên điện thoại và nhãn sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)

Các liên kết mã nguồn cần quyền truy cập repo LabelVoice.
