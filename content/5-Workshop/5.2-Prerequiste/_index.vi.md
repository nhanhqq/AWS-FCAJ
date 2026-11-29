---
title: "Chuẩn bị và chạy local"
weight: 2
chapter: false
pre: " <b> 5.2 </b> "
---

## 1. Chuẩn bị công cụ

| Công cụ | Mục đích | Lệnh kiểm tra |
| --- | --- | --- |
| Git và Git Bash trên Windows | Clone repo và chạy script Bash | `git --version` |
| Python 3 | Server và kiểm thử backend | `py -3 --version` hoặc `python3 --version` |
| Node.js 22 trở lên và npm | CDK và smoke test trình duyệt | `node --version`, `npm --version` |
| AWS CLI v2 | Làm việc với tài khoản đích | `aws --version` |
| jq và curl trong Git Bash | Script trial đọc JSON và gọi HTTPS | `jq --version`, `curl --version` |
| Chromium, Chrome hoặc Edge | Thử giao diện và headless smoke | Ghi lại phiên bản trình duyệt |

Tải các công cụ từ website chính thức. Repo khóa phiên bản CDK tại `infra/cdk/package-lock.json`; Lambda được cấu hình Python 3.14 trên ARM64. Khi ghi kết quả, nêu phiên bản Python đã dùng ở máy local.

## 2. Clone và kiểm tra cấu trúc

Mở PowerShell tại vị trí dự kiến lưu thư mục mã nguồn.

```powershell
git clone https://github.com/nhanhqq/LabelVoice.git
Set-Location LabelVoice
git rev-parse HEAD
Get-ChildItem
```

| Đường dẫn | Nội dung |
| --- | --- |
| `backend/src/labelvoice/` | API, xử lý nguồn và các Lambda handler |
| `backend/src/labelvoice/web/` | HTML, CSS, JavaScript và thư viện OCR đã đóng gói |
| `backend/tests/` | Kiểm thử backend và các kịch bản trình duyệt |
| `infra/cdk/` | Production/trial stack và kiểm thử template |
| `scripts/aws_trial.sh` | Triển khai, smoke test và dọn trial |
| `docs/` | Sơ đồ, phạm vi chức năng và kế hoạch xác thực |

> **Ảnh cần bổ sung LV-02**  
> Chụp terminal hiển thị commit đang sử dụng và các thư mục `backend`, `infra`, `scripts`, `docs`. Gợi ý tệp `5-2-repository.png`.

## 3. Chạy website local

Ở thư mục gốc LabelVoice, chọn PowerShell hoặc Git Bash bên dưới. Lượt khởi chạy ban đầu tắt rõ các provider.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "false"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "false"
py -3 -m labelvoice.server
```

Hoặc trong Git Bash.

```bash
LABELVOICE_OFF_ENABLED=false LABELVOICE_GOOGLE_TTS_ENABLED=false \
PYTHONPATH=backend/src python3 -m labelvoice.server
```

Truy cập `http://127.0.0.1:8080/` và xác nhận terminal báo server đang chạy. Để cửa sổ này mở, dùng terminal khác cho phần kiểm tra. Nếu 8080 đã được dùng, đặt `LABELVOICE_PORT=8081`, khởi động lại và cập nhật các URL tương ứng.

## 4. Kiểm tra health và fixture

Trong cửa sổ PowerShell thứ hai tại gốc repo, gọi health endpoint và fixture bằng các lệnh sau.

```powershell
Invoke-RestMethod http://127.0.0.1:8080/v1/health
$product = Invoke-RestMethod http://127.0.0.1:8080/v1/products/000000000000
$product | ConvertTo-Json -Depth 10
curl.exe -i http://127.0.0.1:8080/v1/products/123
curl.exe -i http://127.0.0.1:8080/v1/products/4006381333931
```

Kiểm tra health trả `mode=local-fixtures`, fixture có `data_mode=synthetic_fixture`, mã `123` cho HTTP 400 và một mã hợp lệ không có trong catalogue cho HTTP 404. Khi OFF đang tắt, mã lỗi dự kiến là `LOCAL_DEMO_NOT_FOUND`.

Thử mã `000000000000` trên giao diện; tên bản ghi sẽ cho biết đây là fixture. Trong API, các trường thành phần, dị ứng và dinh dưỡng không có thông tin vẫn phải giữ nguyên trạng thái bằng chứng.

> **Ảnh cần bổ sung LV-03**  
> Chụp giao diện fixture kèm nhãn TEST ONLY và terminal health. Gợi ý tệp `5-2-local-home.png`.

## 5. Chạy các kiểm tra local

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -v
py -3 -m unittest discover -s scripts/finops -p "test_*.py" -v
py -3 scripts/smoke_local.py
```

Ghi lại số ca thành công cùng mọi lỗi phát sinh. Hướng dẫn ở phần 5.5 nêu các điều kiện bổ sung về OFF local và browser cho lượt browser review đầy đủ.

## 6. Chuẩn bị AWS cho những bài triển khai

Trong Git Bash, chọn profile dự án đã được cấp quyền, hoàn tất đăng nhập theo quy trình của account rồi xác minh danh tính.

```bash
export AWS_PROFILE=labelvoice-pilot
export LV_AWS_REGION=ap-southeast-1
aws sts get-caller-identity --profile "$AWS_PROFILE"
(cd infra/cdk && npm ci && npm test)
```

Nếu profile dựa trên IAM Identity Center, đăng nhập SSO xong rồi mới chạy STS. Thay profile mẫu bằng tên thực tế được cấp. Những bước triển khai AWS tiếp theo sẽ tạo tài nguyên có thể bị tính phí.

**Checkpoint** gồm website local đang chạy, ba tình huống API và các kiểm tra local đã hoàn thành, cùng profile/region xác định cho trial.

[Hướng dẫn chính thức của repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/README.md)
