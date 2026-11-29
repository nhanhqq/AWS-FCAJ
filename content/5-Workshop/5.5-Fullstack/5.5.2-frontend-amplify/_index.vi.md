---
title: "Triển khai production và PWA"
weight: 2
chapter: false
pre: " <b> 5.5.2 </b> "
---

## 1. Đối chiếu cấu hình production

Ở production, Site Lambda phục vụ giao diện qua API Gateway cùng origin với API. CDK đưa `backend/src/labelvoice/web/` vào gói Lambda, đồng thời khai báo ba hàm riêng và bảng cache có bảo vệ.

Hãy chuẩn bị profile được cấp quyền trên account dự án, region đích, email OFF đang dùng và kết quả kiểm tra điều khoản nguồn. Trong lần deploy đầu, cloud speech có thể vẫn tắt.

## 2. Đặt account và cấu hình nguồn

Trong Git Bash tại thư mục gốc LabelVoice.

```bash
export AWS_PROFILE=labelvoice-production
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
read -r -p "Expected 12-digit production account ID: " LABELVOICE_EXPECTED_AWS_ACCOUNT
export LABELVOICE_EXPECTED_AWS_ACCOUNT
export CDK_DEFAULT_ACCOUNT="$(aws sts get-caller-identity --profile "$AWS_PROFILE" --query Account --output text)"
export CDK_DEFAULT_REGION="$LV_AWS_REGION"
export LV_BUILD_TRIAL_STACK=false
export LV_BUILD_PRODUCTION_STACK=true
export LABELVOICE_OFF_ENABLED=true
read -r -p "Real project contact email: " LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_CONTACT_EMAIL
export LABELVOICE_OFF_BASE_URL=https://world.openfoodfacts.org
```

So sánh account được in ra với đích triển khai. Repo sẽ đối chiếu account từ profile, account CDK và giá trị `LABELVOICE_EXPECTED_AWS_ACCOUNT`.

Khi đã xem điều khoản OFF và yêu cầu attribution, đặt biến xác nhận của repo. Nếu bật cloud speech, khai báo ARN theo bài 5.4.3 trước thao tác synth.

```bash
export LABELVOICE_OFF_PRODUCTION_APPROVED=true
```

## 3. Tổng hợp, xem thay đổi và triển khai

```bash
(
  cd infra/cdk
  npm ci
  npm test
  npx cdk synth LabelVoiceProduction --strict
  npx cdk bootstrap "aws://$CDK_DEFAULT_ACCOUNT/$LV_AWS_REGION" --profile "$AWS_PROFILE"
  npx cdk diff LabelVoiceProduction --profile "$AWS_PROFILE"
  npx cdk deploy LabelVoiceProduction --profile "$AWS_PROFILE"
)
```

Trước khi triển khai, xem diff kỹ, nhất là quyền IAM và thay đổi thay thế bảng. Bootstrap chuẩn bị các tài nguyên CDK cần trong account/region để xuất bản asset. Các tài nguyên production vẫn hoạt động sau khi lệnh trả về.

> **Ảnh cần bổ sung LV-18**  
> Chụp CDK diff và CloudFormation `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE`, kèm Outputs production. Gợi ý tệp `5-5-production-stack.png`.

## 4. Lấy URL và kiểm tra

Trong cùng Git Bash terminal.

```bash
LV_PRODUCTION_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceProduction --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ProductionWebsiteUrl'].OutputValue | [0]" --output text)
echo "$LV_PRODUCTION_URL"
curl -i "$LV_PRODUCTION_URL/v1/health"
curl --silent --show-error --dump-header - --output /dev/null "$LV_PRODUCTION_URL/"
```

Endpoint health cần trả `mode=aws-production` và cờ speech đúng với cấu hình. Vào website, quét mã trên bao bì thật, kiểm tra nguồn và so sánh dữ liệu trả về. Xem Network để xác nhận API cùng các asset dùng chung endpoint.

Phát thử một mục. Khi cloud speech chưa bật, nghe bằng voice của thiết bị; nếu đã bật, xem response speech và log của Speech Lambda. Tham khảo phần 5.4 khi gặp 202, 429 hoặc 503.

## 5. Cài PWA

Trên browser Android tương thích, chọn **Cài ứng dụng** hoặc **Thêm vào màn hình chính**. Với iPhone, mở bằng Safari rồi nhấn **Chia sẻ → Thêm vào màn hình chính**.

Sau khi tải tài nguyên lần đầu, mở lại PWA để kiểm tra giao diện và OCR từ cache cùng thông báo khi offline. Request product, health và speech vẫn cần kết nối mạng. Bài 5.5.3 có ma trận xác thực đầy đủ.

> **Ảnh cần bổ sung LV-19**  
> Chụp thao tác cài PWA, biểu tượng trên màn hình chính và ứng dụng mở độc lập. Gợi ý tệp `5-5-pwa-install.png`.

## 6. Cập nhật phiên bản

Mỗi lần cập nhật UI hoặc backend, commit mã rồi chạy lại test, synth, diff và deploy vào stack đó. Xác minh asset mới trong Network, sau đó reload app khi service worker đã cập nhật. Lưu commit và thời điểm triển khai để truy lại phiên bản.

**Checkpoint** là production URL, ba Lambda đúng role/route, lookup có nguồn, speech theo cấu hình và kết quả kiểm tra PWA.

[Hướng dẫn production của repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
