---
title: "Tra cứu mã vạch và nguồn dữ liệu"
weight: 1
chapter: false
pre: " <b> 5.4.1 </b> "
---

## 1. Kiểm tra mã đầu vào

Truy cập website local, lần lượt thử các mã dưới đây và ghi nhận kết quả.

| Mã | Mục đích | Kết quả local khi OFF tắt |
| --- | --- | --- |
| `000000000000` | Fixture tổng hợp | Hiển thị sản phẩm minh họa |
| `123` | Sai độ dài | Giao diện báo mã không hợp lệ, API trả 400 |
| `4006381333931` | Mã có check digit hợp lệ, ngoài fixture | API trả 404 `LOCAL_DEMO_NOT_FOUND` |

GTIN luôn được xử lý như chuỗi để không mất số 0 đầu mã. Ô nhập số hỗ trợ EAN-8, UPC-A và EAN-13; chuyển UPC-E sang UPC-A cần metadata symbology. Khi quét camera, app thử BarcodeDetector trước và có ZXing đóng gói làm phương án thay thế.

Từ chối quyền camera rồi dùng ô nhập tay để tiếp tục. Sau đó đóng khung quét hoặc chuyển trang, xác nhận camera không còn hoạt động.

> **Ảnh cần bổ sung LV-08**  
> Chụp mã hợp lệ có kết quả và mã sai có thông báo hướng dẫn nhập lại. Gợi ý tệp `5-4-lookup-validation.png`.

## 2. Bật Open Food Facts ở local

Dừng server bằng Ctrl+C. Mở PowerShell tại thư mục gốc repo và điền email liên hệ đang sử dụng của dự án.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_OFF_ENABLED = "true"
$env:LABELVOICE_OFF_CONTACT_EMAIL = Read-Host "Email lien he cua du an"
$env:LABELVOICE_OFF_BASE_URL = "https://world.openfoodfacts.net"
py -3 -m labelvoice.server
```

Adapter mặc định gọi host staging `.net` để kiểm tra tích hợp. Nếu cần chủ động thử catalogue production trên local, hãy rà soát quy định sử dụng và attribution trước, đổi `LABELVOICE_OFF_BASE_URL` thành `https://world.openfoodfacts.org`, rồi bật lại server. Email dự án sẽ xuất hiện trong User-Agent.

Lấy mã trên một sản phẩm thật, nhập đầy đủ vào app rồi đối chiếu tên và biến thể với bao bì. Khi sản phẩm hoặc thông tin cần thiết không có trong nguồn, chuyển sang chức năng đọc ảnh.

Ở local, cache và quota chỉ được giữ trong RAM. Tra cùng một mã lần nữa để quan sát cache; trạng thái sẽ mất khi server khởi động lại. Môi trường production lưu trạng thái dùng chung trong DynamoDB.

## 3. Đọc nguồn và trạng thái từng mục

Trong Developer Tools, chuyển sang **Network**, chọn request `/v1/products/...` rồi mở **Response**. Kiểm tra các thuộc tính `value`, `evidence_state`, `source_refs`, `observed_at` (nếu có) và `warnings` của từng phần tử `fields`.

| Trạng thái hoặc nhãn | Cách hiểu khi đọc kết quả |
| --- | --- |
| `PRESENT` | Có giá trị được nguồn ghi nhận, cần xem nguồn đi kèm |
| `MAY_CONTAIN` | Nguồn ghi cảnh báo có thể chứa |
| `UNKNOWN` | Thiếu bằng chứng cho trường đó |
| `CONFLICT` | Các nguồn có khác biệt hoặc biến thể bao bì không khớp |
| `OCR_UNVERIFIED` | Chữ được nhận dạng từ ảnh trên thiết bị, cần xem lại |

Phân biệt dị nguyên được khai báo với cảnh báo “có thể chứa”. Trường không có dữ liệu vẫn mang trạng thái thiếu; nếu các nguồn bất đồng, xem các phương án và so lại trên bao bì.

> **Ảnh cần bổ sung LV-09**  
> Chụp một kết quả có nguồn OFF cùng một trường thiếu dữ liệu, và Response JSON tương ứng. Nếu có nguồn mâu thuẫn trong bộ test, chụp trạng thái đó và ghi rõ dữ liệu kiểm thử. Gợi ý tệp `5-4-source-evidence.png`.

## 4. Theo dõi mã HTTP trên AWS

| HTTP | Ý nghĩa | Xử lý trên giao diện |
| --- | --- | --- |
| 200 | Có bản ghi | Hiển thị các mục và nguồn |
| 202 `LOOKUP_PENDING` | Một lượt khác đang xử lý cùng GTIN | Chờ và thử lại theo `Retry-After` |
| 400 `INVALID_GTIN` | Mã sai | Sửa dãy số |
| 404 | Chưa có bản ghi theo môi trường hiện tại | Chọn đọc chữ trên bao bì |
| 429 | Hết hạn mức | Hiển thị thời gian chờ, tiếp tục với OCR |
| 503 | Nguồn hoặc dịch vụ chưa khả dụng | Thử lại sau hoặc dùng ảnh |

## 5. Kiểm tra bằng test

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_off_adapter.py" -v
py -3 -m unittest discover -s backend/tests -p "test_local_service.py" -v
```

Xem các trường hợp xử lý nguồn, sản phẩm không có và dị nguyên trong bộ test. Ghi kết quả kèm commit đã dùng để chạy.

[Adapter OFF và xử lý nguồn](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
