---
title: "Hạ tầng CDK và dữ liệu"
weight: 3
chapter: false
pre: " <b> 5.3 </b> "
---

## Mục tiêu

Trước khi deploy, hãy xem lại cách khai báo hạ tầng. CDK tổng hợp template cho CloudFormation, còn CloudFormation chịu trách nhiệm tạo và quản lý tài nguyên. LabelVoice có cấu hình stack riêng cho trial và production.

## 1. Đọc các file hạ tầng

Trong editor, lần lượt xem các file sau.

| File | Nội dung cần tìm |
| --- | --- |
| `infra/cdk/bin/labelvoice.js` | Account, region, biến bật stack và kiểm tra tài khoản production |
| `infra/cdk/lib/labelvoice-trial-stack.js` | TrialData, TrialHandler, HTTP API và log |
| `infra/cdk/lib/labelvoice-production-stack.js` | ProductionCache, ba Lambda, route và quota |
| `infra/cdk/test/production.test.js` | Kiểm tra template và quyền của từng handler |
| `scripts/aws_trial.sh` | Đóng ZIP, S3, change set, smoke và cleanup |

## 2. So sánh cấu hình

| Thuộc tính | Trial | Production |
| --- | --- | --- |
| Stack | `LabelVoiceTrial` | `LabelVoiceProduction` |
| Lambda | Một `LabelVoiceTrialHandler` | Site, Product và Speech riêng |
| Nguồn sản phẩm | Fixture giả lập | Open Food Facts được cấu hình |
| DynamoDB | TrialData, on-demand, TTL | ProductionCache, on-demand, TTL |
| Khi xóa stack | Bảng/log theo `DESTROY` | Bảng/log theo `RETAIN` |
| Bảo vệ dữ liệu | Tài nguyên dùng ngắn hạn | Bảng có deletion protection, stack có termination protection |
| Triển khai mã | ZIP trong S3 tạm do script tạo | Asset do CDK đóng gói và xuất bản |
| Vòng đời | Tự dọn cuối lượt chạy | Vận hành đến khi chủ động ngừng |

## 3. Kiểm tra cấu hình mà chưa triển khai

Trong Git Bash, từ thư mục gốc repo đã cài dependency.

```bash
(cd infra/cdk && npm test)
```

Khối lệnh dưới đây dùng các giá trị giả định để minh họa việc synth template trial.

```bash
(
  export CDK_DEFAULT_ACCOUNT=111111111111
  export LV_AWS_REGION=ap-southeast-1
  export LV_BUILD_TRIAL_STACK=true
  export LV_BUILD_PRODUCTION_STACK=false
  export LV_LAMBDA_ASSET_BUCKET=labelvoice-template-example
  export LV_LAMBDA_ASSET_KEY=labelvoice-trial-lambda.zip
  cd infra/cdk
  npx cdk synth LabelVoiceTrial --strict --quiet
)
```

Mở `infra/cdk/cdk.out/LabelVoiceTrial.template.json` để xem kết quả. Account và bucket trong ví dụ chỉ phục vụ việc đọc template; khi triển khai, script trial sẽ truyền các giá trị thực tế.

> **Ảnh cần bổ sung LV-04**  
> Chụp template được synth, có các loại tài nguyên Lambda, DynamoDB và API Gateway. Gợi ý tệp `5-3-cdk-template.png`.

## 4. Kiểm tra trên Console sau khi trial chạy

Khi phiên thử điện thoại ở bài 5.5.1 vẫn chạy, vào CloudFormation, chọn `LabelVoiceTrial`, rồi xem **Resources**, **Outputs** và **Events**. Ghi lại API URL, tên bảng được tạo và S3 bucket tạm hiển thị trong terminal. CloudFormation tạo tên vật lý dựa trên các construct của CDK.

Tiếp tục với [gói mã và S3](5.3.1-Amazon-S3-Bucket/), sau đó [DynamoDB và quota](5.3.2-DynamoDB/).

[Tham khảo AWS CDK CLI](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)
