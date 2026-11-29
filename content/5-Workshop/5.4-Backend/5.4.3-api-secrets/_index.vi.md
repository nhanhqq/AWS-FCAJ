---
title: "API Gateway, IAM và Secrets"
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

## 1. Định tuyến production

Trong `infra/cdk/lib/labelvoice-production-stack.js`, tìm `targets` để xem khai báo route production. HTTP API dùng payload format 2.0, còn stage `$default` tự động triển khai.

| Route | Lambda đích | Kết quả |
| --- | --- | --- |
| `GET /` | Site | Trang HTML |
| `GET /{proxy+}` | Site | CSS, JavaScript, model OCR và asset được handler cho phép |
| `GET /v1/health` | Site | Trạng thái handler, version, mode và cờ speech |
| `GET /v1/products/{gtin}` | Product | JSON sản phẩm hoặc trạng thái lỗi |
| `POST /v1/speech` | Speech | MP3 hoặc JSON lỗi |

Các route phục vụ việc đọc nhãn không yêu cầu đăng nhập. API giới hạn ở 10 request/giây với burst 20; reserved concurrency đặt Site là 8, Product là 2 và Speech là 1. Nhờ tách giới hạn này, tải tài nguyên OCR không dùng chung số lượt xử lý với tra cứu.

Sau khi deploy production, vào **API Gateway → LabelVoiceProduction → Routes** trong AWS Console và kiểm tra integration của từng route. Ở trial, các request cùng đi qua một handler và chỉ có những route đã khai báo trong trial stack.

> **Ảnh cần bổ sung LV-12**  
> Chụp Routes và Integrations với route product, health và speech của production. Nếu dùng trial, chụp route của `LabelVoiceTrial` và ghi đúng môi trường. Gợi ý tệp `5-4-api-routes.png`.

## 2. Quyền thực thi

| Role | Quyền phục vụ luồng |
| --- | --- |
| Site | Ghi log vào log group của Site |
| Product | Get/Put/Update/Delete item trong bảng cache, ghi log riêng |
| Speech | UpdateItem cho khóa quota speech, ghi log riêng, đọc đúng secret khi cấu hình có ARN |

Resource policy của Lambda cho phép API Gateway gọi hàm, giới hạn theo source account/API ARN. Mở từng hàm trong Console, vào **Configuration → Permissions** để xem execution role và nguồn gọi được phép.

## 3. Secret cho Google TTS production

Chỉ thực hiện nếu nhóm đã có Google Cloud project phù hợp. Tại Secrets Manager trong region đích, tạo hoặc chọn secret do nhóm quản lý. Theo hướng dẫn repo, lưu raw API key ở **Plaintext**, giới hạn key cho Google Cloud Text-to-Speech và dùng khóa mã hóa mặc định của Secrets Manager.

Sao chép ARN của secret. Trong Git Bash dùng để triển khai production, nhập ARN.

```bash
read -r -p "Google TTS secret ARN: " LABELVOICE_GOOGLE_TTS_SECRET_ARN
export LABELVOICE_GOOGLE_TTS_SECRET_ARN
```

Tiếp theo, làm theo bài 5.5.2 để synth, xem diff và triển khai lại. CDK trỏ đến secret hiện có; Speech Lambda dùng ARN để đọc `SecretString` ở phía server.

Nếu không đặt ARN, cloud speech không được bật và giao diện sử dụng giọng của thiết bị. Health cho biết cờ cấu hình, nhưng cần thử phát thực tế để xác nhận nhà cung cấp truy cập được.

> **Ảnh cần bổ sung LV-13**  
> Chụp tên secret/ARN đã che phần tài khoản và quyền đọc secret trong role Speech. Giữ giá trị secret ngoài khung ảnh. Gợi ý tệp `5-4-speech-secret.png`.

## 4. Xem log và chẩn đoán

Stack production duy trì bốn log group trong 14 ngày. Trên CloudWatch, vào **Logs → Log groups** rồi lọc theo `LabelVoice`.

| Log group | Mục đích |
| --- | --- |
| `/aws/apigateway/LabelVoiceProduction` | requestId, routeKey, status, responseLength |
| `/aws/lambda/LabelVoiceSiteHandler` | Lỗi phục vụ tệp hoặc health |
| `/aws/lambda/LabelVoiceProductionHandler` | Lỗi lookup, bảng hoặc provider |
| `/aws/lambda/LabelVoiceSpeechHandler` | Lỗi speech hoặc secret |

Chọn production profile và region trong Git Bash trước khi dùng các lệnh sau.

```bash
MSYS_NO_PATHCONV=1 aws logs tail /aws/lambda/LabelVoiceProductionHandler \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
MSYS_NO_PATHCONV=1 aws logs tail /aws/apigateway/LabelVoiceProduction \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Với lỗi 403 khi lấy secret, rà lại ARN cùng execution role của Speech. Nếu product trả 503, so log với `DATA_TABLE`, cấu hình OFF và thời điểm gửi request. Khi nhận 429, kiểm tra quota và giá trị `Retry-After`.

> **Ảnh cần bổ sung LV-14**  
> Chụp access log một request thành công và một lỗi có status rõ ràng. Gợi ý tệp `5-4-cloudwatch-logs.png`.

[Định nghĩa production API và role](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)
