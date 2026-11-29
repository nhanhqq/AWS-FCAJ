---
title: "Dọn tài nguyên và xác nhận"
weight: 6
chapter: false
pre: " <b> 5.6 </b> "
---

## 1. Kết thúc lượt trial bình thường

Lệnh `trial` tự dọn tài nguyên sau smoke test. Để kết thúc `phone`, nhấn Enter tại terminal đang chờ rồi kiểm tra output báo đã xóa `LabelVoiceTrial` và bucket S3 tạm.

Nếu cần chụp bằng chứng Console, lưu tên bảng và bucket trước khi đóng phiên. Bảng và log của trial dùng `DESTROY`; script xử lý bucket staging riêng, bên ngoài stack.

## 2. Kiểm tra sau khi script kết thúc

Tại gốc LabelVoice trong Git Bash, chọn lại profile và region đã dùng cho lần chạy đó.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
bash scripts/aws_trial.sh status
aws cloudformation describe-stacks --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Sau khi stack bị xóa, `describe-stacks` có thể trả về trạng thái không tồn tại. Vì `status` bỏ qua lỗi đọc, hãy xác minh danh tính STS và gọi trực tiếp lệnh CLI nếu không thấy output.

Vào S3 Console tìm đúng tên bucket để xác nhận đã xóa. Dùng tên bảng đã lưu để kiểm tra trạng thái trong DynamoDB Console.

> **Ảnh cần bổ sung LV-23**  
> Chụp kết quả cleanup trong terminal và Console sau khi lọc theo tên tài nguyên của lượt thử. Gợi ý tệp `5-6-trial-cleanup.png`.

## 3. Khôi phục khi phiên bị gián đoạn

Trước khi chạy cleanup, kiểm tra stack và các tài nguyên trial còn lại.

```bash
aws sts get-caller-identity --profile "$AWS_PROFILE"
aws cloudformation describe-stack-resources --stack-name LabelVoiceTrial \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
bash scripts/aws_trial.sh destroy
```

Lệnh `destroy` chờ CloudFormation hoàn tất xóa stack. Nếu gặp `DELETE_FAILED`, xem Events để tìm resource gây lỗi, xử lý quyền hoặc phụ thuộc rồi thử lại.

Bucket staging còn sót từ phiên trước cần một lượt kiểm tra riêng. Dùng đúng tên đã ghi lại, xem danh sách object rồi mới xóa ZIP trial và bucket.

```bash
read -r -p "Exact temporary trial bucket to remove: " LV_TRIAL_BUCKET
aws s3api list-objects-v2 --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws s3api delete-bucket --bucket "$LV_TRIAL_BUCKET" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Trước khi xóa, dùng tên bucket, nội dung và ghi chú deploy để chắc chắn nó thuộc trial. Tìm hiểu các object lạ trước khi dọn tiếp. Xác nhận riêng kết quả xóa stack và bucket.

## 4. Ngừng production khi kết thúc sử dụng

Stack production bật termination protection, bảng bật deletion protection và bảng/log có chính sách `RETAIN`. Khi chủ dự án quyết định ngừng môi trường, hãy lưu tên tài nguyên, log group, endpoint cùng dữ liệu cần giữ trước.

Chọn lại production profile và region đã khai báo trong bài 5.5.2.

```bash
aws cloudformation list-stack-resources --stack-name LabelVoiceProduction \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
aws cloudformation update-termination-protection --no-enable-termination-protection \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
(
  cd infra/cdk
  npx cdk destroy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Khi chạy CDK destroy, giữ các biến synth production từ bài 5.5.2 vì CDK kiểm tra account/provider ngay lúc khởi động. Xem thông tin stack mục tiêu rồi mới xác nhận.

Stack bị xóa nhưng bảng cache và log vẫn còn do chính sách retention. Để dọn tiếp, tìm đúng bảng trong DynamoDB Console, tắt deletion protection và chỉ xóa sau khi lưu dữ liệu cần thiết. Các log group LabelVoice đã ghi tên có thể xóa khi không còn yêu cầu lưu.

Secret trong Secrets Manager có vòng đời độc lập. Hãy kiểm tra có ứng dụng nào khác dùng nó trước khi lên lịch xóa. CDK bootstrap cũng có thể phục vụ stack khác cùng account/region, nên cần xác nhận phạm vi sở hữu các asset và tài nguyên bootstrap trước khi gỡ.

CloudFormation có thể báo stack đã xóa dù tài nguyên `Retain` vẫn còn và vẫn có thể tính phí. [Tài liệu DeletionPolicy của AWS](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)

> **Ảnh cần bổ sung LV-24**  
> Nếu có ngừng production, chụp trạng thái stack cùng danh sách tài nguyên được giữ/xóa và xác nhận cuối cùng. Gợi ý tệp `5-6-production-retained.png`.

## 5. Kết thúc local và kiểm tra cuối

Dùng Ctrl+C để tắt server local. Nếu đã bật lưu trên trình duyệt, xóa history và các cụm từ theo dõi trong app. Muốn làm mới bài thử PWA, gỡ ứng dụng rồi xóa site data trong phần cài đặt browser.

| Hạng mục | Bằng chứng hoàn thành |
| --- | --- |
| Trial stack | Đã xóa hoặc ghi rõ lỗi cần xử lý |
| Trial S3 | Bucket cụ thể đã được kiểm tra và dọn |
| Trial table/log | Đã dọn cùng stack |
| Production nếu có | Ghi rõ tiếp tục vận hành hay đã ngừng |
| Tài nguyên retained | Có danh sách và quyết định lưu/xóa |
| Local/PWA | Server dừng và dữ liệu thử cục bộ được quản lý |

Kết thúc workshop sau khi đã lưu kết quả thực hành và xác định chủ sở hữu, trạng thái vòng đời cho từng tài nguyên còn lại.
