---
title: "Triển khai và xác thực"
weight: 5
chapter: false
pre: " <b> 5.5 </b> "
---

## Chọn lượt triển khai

Trước hết chạy trial để xem HTTPS, API và các asset đã đóng gói hoạt động ra sao. Dùng chế độ `phone` để thao tác trên điện thoại và chụp AWS Console. Production có bước xác nhận account và nguồn dữ liệu riêng.

| Luồng | Lệnh chính | Vòng đời |
| --- | --- | --- |
| Smoke tự động | `bash scripts/aws_trial.sh trial` | Tạo, kiểm tra rồi tự xóa |
| Thử điện thoại | `bash scripts/aws_trial.sh phone` | Giữ URL đến Enter, Ctrl+C hoặc hết 30 phút |
| Production | `npx cdk deploy LabelVoiceProduction` | Duy trì trong tài khoản đích |

[5.5.1 Trial AWS và điện thoại](5.5.1-backend-deploy/) trình bày cách chạy một phiên trial. [5.5.2 Production và PWA](5.5.2-frontend-amplify/) bao gồm cấu hình nguồn và triển khai ba Lambda. [5.5.3 Kiểm thử PWA và người dùng](5.5.3-validation/) đưa ra tác vụ xác thực cùng mẫu ghi kết quả.

## Chuẩn bị kiểm thử giao diện

Các ca browser test nằm ở `backend/tests/browser/`. Runner PowerShell cần server local trên cổng 8080 và OFF được bật, vì một số bước truy xuất sản phẩm thật. Thiết lập endpoint theo bài 5.4.1 rồi chạy lệnh từ gốc repo.

```powershell
& ./backend/tests/browser/run_reviews.ps1
```

Runner cố định phiên bản `@playwright/cli@0.1.24`, mở browser riêng cho mỗi review, rồi tạo `.playwright-cli/review-report.json` và log từng ca. Xem prerequisite trong `FEATURE_TEST_AUDIT.md` trước khi chạy và giữ lại báo cáo mới nhất.

## Ma trận kiểm tra thủ công

| Nhóm | Thao tác | Bằng chứng cần ghi |
| --- | --- | --- |
| Nhập mã | Fixture, mã sai và mã thiếu | Phản hồi, nguồn và đường phục hồi |
| Camera | Cho phép, từ chối, đóng và rời trang | Camera bật/dừng đúng lúc |
| OCR | Ảnh rõ, ảnh khó, vùng chọn và hủy | Chữ nhận dạng, thời gian, phần phải sửa |
| Speech | Nghe, pause, resume, replay, tốc độ | Phát âm thực tế trên loa/thiết bị |
| Nguồn dữ liệu | Trường có, thiếu và mâu thuẫn | Nhãn nguồn và trạng thái theo mục |
| Công cụ bổ sung | So sánh, lịch sử tùy chọn, tìm từ và xuất TXT | Giữ nguồn trong kết quả, xóa dữ liệu cục bộ được |
| PWA | Cài, mở lại, dùng OCR đã cache và mất mạng | Hành vi online/offline rõ ràng |
| AWS | Route, bảng, quota và log | Tên môi trường và request tương ứng |

> **Ảnh cần bổ sung LV-15**  
> Chụp báo cáo test thực tế cùng commit, thời gian và kết quả. Gợi ý tệp `5-5-test-report.png`.

## Hồ sơ bàn giao

Ghi lại commit, profile, region, môi trường, mẫu máy và phiên bản trình duyệt để bàn giao. Mỗi tác vụ cần có kết quả, thời lượng cùng lỗi quan sát được; dùng kế hoạch phone và user validation trong repo để thêm dữ liệu thực tế.

[Kế hoạch xác thực điện thoại và sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
