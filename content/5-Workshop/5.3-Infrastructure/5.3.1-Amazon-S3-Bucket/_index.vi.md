---
title: "Đóng gói mã và S3 tạm"
weight: 1
chapter: false
pre: " <b> 5.3.1 </b> "
---

## 1. Vai trò của S3 trong trial

Mỗi lần chạy `scripts/aws_trial.sh`, script tạo bucket dạng `labelvoice-trial-ACCOUNT-SUFFIX` để riêng cho lượt đó. Trong bucket có object `labelvoice-trial-lambda.zip`, đóng gói package Python `labelvoice/` cùng các tài nguyên web, kể cả thư viện OCR.

Cấu trúc thư mục trong ZIP cần giúp Python nạp được handler `labelvoice.aws_web_handler.handler`. Script loại `__pycache__` và các file `.pyc` khỏi gói.

## 2. Theo dõi các bước script thực hiện

Theo dõi lần lượt các thao tác của hàm `deploy_trial` trong `scripts/aws_trial.sh`.

1. Xác định account bằng STS và tạo hậu tố ngẫu nhiên cho bucket.
2. Tạo bucket trong region đã chọn.
3. Bật đầy đủ bốn thiết lập Block Public Access và mã hóa AES256.
4. Đóng thư mục `backend/src/labelvoice` thành ZIP.
5. Upload object với server-side encryption.
6. Truyền tên bucket và key qua `LV_LAMBDA_ASSET_BUCKET`, `LV_LAMBDA_ASSET_KEY`.
7. Synth stack trial, tạo change set rồi triển khai Lambda dùng `Code.fromBucket`.

Ở bài 5.5.1, script sẽ thực hiện chuỗi bước trên. Giữ phiên `phone` đang mở trong lúc xem bucket bằng Console.

## 3. Kiểm tra bucket khi trial còn hoạt động

Trong S3 Console tại cùng region, tìm bucket theo tên terminal đã in. Kiểm tra **Permissions** cho Block Public Access, **Properties** cho encryption và **Objects** để xác nhận ZIP đã được tải lên.

Trong Git Bash thứ hai, điền tên bucket và profile đúng của lượt chạy.

```bash
read -r -p "Temporary bucket name: " LV_TRIAL_BUCKET
aws s3api get-public-access-block --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api get-bucket-encryption --bucket "$LV_TRIAL_BUCKET" --profile "$AWS_PROFILE"
aws s3api head-object --bucket "$LV_TRIAL_BUCKET" \
  --key labelvoice-trial-lambda.zip --profile "$AWS_PROFILE"
```

Xác nhận object có kích thước khác 0 và dùng `ServerSideEncryption=AES256`. Lưu lại nguyên tên bucket để có thể xử lý cleanup nếu phiên bị gián đoạn.

> **Ảnh cần bổ sung LV-05**  
> Chụp Objects có ZIP, cùng Permissions thể hiện Block Public Access. Có thể dùng hai ảnh `5-3-s3-package.png` và `5-3-s3-permissions.png`.

## 4. Vòng đời gói mã

Trong lần chạy hoàn tất bình thường, trap cleanup xóa stack, object ZIP rồi đến bucket tạm. Nếu script dừng bất thường, thực hiện bài 5.6 để rà cả stack lẫn bucket. Lệnh `destroy` chỉ xử lý stack; bucket staging còn lại phải được kiểm tra và dọn riêng.

Với production, CDK dùng `Code.fromAsset` để đóng gói mã và xuất bản asset qua tài nguyên bootstrap. Theo dõi các tài nguyên đó trong stack production tương ứng.

## Checkpoint và xử lý lỗi

| Hiện tượng | Kiểm tra |
| --- | --- |
| Thiếu biến asset bucket/key khi synth | Dùng script trial để có giá trị thật hoặc khối synth minh họa ở 5.3 |
| Lambda báo không import được module | ZIP phải chứa `labelvoice/` ngay ở cấp đầu và đúng tên handler |
| Upload thất bại | Danh tính STS, region bucket và quyền S3 của profile |
| Bucket vẫn còn sau thử nghiệm | Đọc kết quả cleanup, kiểm tra object còn lại và làm bài 5.6 |

[Script đóng gói và triển khai trial](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/scripts/aws_trial.sh)
