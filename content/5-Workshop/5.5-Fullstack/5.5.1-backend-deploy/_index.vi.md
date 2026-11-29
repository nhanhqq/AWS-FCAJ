---
title: "Triển khai AWS trial"
weight: 1
chapter: false
pre: " <b> 5.5.1 </b> "
---

## 1. Kiểm tra điều kiện đầu vào

Mở Git Bash trong thư mục gốc LabelVoice. Cài dependency CDK theo hướng dẫn bài 5.2, rồi chọn profile và region sẽ dùng cho trial.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
export LV_BUILD_TRIAL_STACK=true
export LV_BUILD_PRODUCTION_STACK=false
aws sts get-caller-identity --profile "$AWS_PROFILE"
node --version
jq --version
curl --version
```

Trong Windows, khai báo đường dẫn Git Bash đến trình duyệt dựa trên Chromium đã cài. Ví dụ dùng Edge nên cần thay bằng đúng vị trí cài trên máy.

```bash
export LV_BROWSER_BIN="$(cygpath -m '/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe')"
test -x "$LV_BROWSER_BIN" && echo "Browser path ready"
bash scripts/aws_trial.sh status
```

Nếu Git Bash không tìm thấy Node, đặt `LV_NODE_DIR` trỏ tới thư mục có `node.exe`. Trước lần chạy mới, dùng bài 5.6 để xác định trạng thái và nguồn gốc của `LabelVoiceTrial` đang có. Script không chạy tiếp khi stack trùng tên chưa được xử lý.

## 2. Chạy smoke tự động

```bash
bash scripts/aws_trial.sh trial
```

Trong lần chạy này, script lần lượt thực hiện các việc dưới đây.

1. Đọc account từ profile, tạo bucket S3 tạm và đóng gói mã.
2. Synth template trial và kiểm tra kích thước template.
3. Tạo change set kiểu CREATE, đối chiếu allowlist 18 resource.
4. Thực thi change set và đợi stack tạo xong.
5. Seed bản ghi fixture, gọi các endpoint và kiểm tra header.
6. Chạy Chromium smoke qua `scripts/smoke_browser.mjs`.
7. Dọn fixture, stack và bucket qua trap cleanup.

Trong thời gian tồn tại, các tài nguyên AWS này có thể phát sinh phí. Nếu smoke hoặc cleanup lỗi, script kết thúc với mã khác 0.

| Kiểm tra tự động | Kỳ vọng |
| --- | --- |
| `/`, `/styles.css`, `/app.js` | HTTP 200 và marker của đúng asset |
| `/v1/health` | `mode=aws-synthetic-trial` |
| `/v1/products/000000000000` | HTTP 200, `synthetic_fixture` |
| `/v1/products/123` | HTTP 400, `INVALID_GTIN` |
| `/v1/products/4006381333931` | HTTP 404, `LOCAL_DEMO_NOT_FOUND` |
| Trang chính | Có Content-Security-Policy mong đợi |
| Kết thúc | In xác nhận xóa stack và bucket tạm |

> **Ảnh cần bổ sung LV-16**  
> Chụp terminal có các dòng PASS và kết quả cleanup. Gợi ý tệp `5-5-trial-smoke.png`.

## 3. Giữ endpoint để thử trực tiếp

Chạy lệnh trong terminal tương tác để giữ phiên mở.

```bash
bash scripts/aws_trial.sh phone
```

Khi smoke hoàn tất, script hiện URL HTTPS rồi chờ thao tác tiếp. Mở URL trên điện thoại để xem fixture, quét camera, thử OCR và cài PWA. Trong lúc này cũng có thể chụp trạng thái S3, DynamoDB, Lambda, API Gateway và CloudFormation.

Phiên sẽ bắt đầu dọn dẹp khi nhấn Enter, Ctrl+C hoặc đạt giới hạn 30 phút. Không đóng terminal trong lúc kiểm tra. Trial dùng fixture giả lập và không bật OFF/Google TTS; hãy dùng nhãn hoặc ảnh mẫu cho camera/OCR.

> **Ảnh cần bổ sung LV-17**  
> Chụp CloudFormation `CREATE_COMPLETE`, tab Outputs có API URL và trang đang mở trên điện thoại. Gợi ý tệp `5-5-trial-outputs.png` và `5-5-phone-preview.png`.

## 4. Kiểm tra từ terminal thứ hai

Ở cửa sổ Git Bash thứ hai, đặt lại profile và region ở bước 1 rồi truy vấn endpoint.

```bash
LV_TRIAL_URL=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue | [0]" --output text)
curl -i "$LV_TRIAL_URL/v1/health"
curl -i "$LV_TRIAL_URL/v1/products/000000000000"
```

Kết thúc kiểm tra bằng cách quay lại terminal `phone`, nhấn Enter và xác nhận cả hai dòng thông báo xóa tài nguyên.

## 5. Chẩn đoán khi lỗi

| Hiện tượng | Bước kiểm tra |
| --- | --- |
| Thiếu Chromium, jq hoặc Node | Sửa PATH hoặc `LV_BROWSER_BIN`, chạy lại prerequisite |
| STS lỗi | Làm mới phiên đăng nhập của profile |
| Change set không khớp allowlist | So sánh commit/script/template, xem resource bị lệch trong output |
| Stack tạo thất bại | Xem Events và thông báo resource FAILED trước cleanup |
| Smoke thất bại | Đọc body HTTP, log Lambda và báo cáo browser in ở terminal |
| Không xác nhận được cleanup | Thực hiện bài 5.6 trước khi chạy tiếp |

**Checkpoint** gồm kết quả smoke, kết quả trên điện thoại nếu có và xác nhận các tài nguyên tạm đã được dọn.

[Script trial đang áp dụng](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
