---
title: "DynamoDB, cache và hạn mức"
weight: 2
chapter: false
pre: " <b> 5.3.2 </b> "
---

## 1. Cấu trúc bảng

Hai stack đều khai báo khóa phân vùng kiểu String là `pk`, chế độ tính phí `PAY_PER_REQUEST`, mã hóa do AWS quản lý và trường TTL `expiresAt`. Trial và production dùng hai bảng tách biệt; output `DataTableName` và `ProductionCacheTableName` lần lượt cho biết tên bảng thực tế.

| Nhóm bản ghi | Dạng khóa | Ý nghĩa |
| --- | --- | --- |
| Sản phẩm | `product#GTIN` | Payload sản phẩm hoặc kết quả không tìm thấy |
| Quota tra cứu | `quota#lookup#day#YYYYMMDD` | Tổng lượt tra cứu hợp lệ theo ngày UTC |
| Quota OFF | `quota#off#minute#...`, `quota#off#day#...` | Hạn mức gọi nguồn bên ngoài |
| Khóa xử lý | `lock#off#GTIN` | Hạn chế nhiều Lambda đồng thời gọi cùng sản phẩm |
| Quota speech | `quota#speech#minute#...`, `quota#speech#day#...` | Theo dõi yêu cầu Google TTS |

DynamoDB cập nhật counter theo điều kiện, nhờ đó các Lambda instance cùng nhìn thấy một hạn mức chung.

## 2. Giá trị mặc định production

| Cấu hình | Giá trị trong repo |
| --- | --- |
| Lookup hợp lệ | 100 lượt/ngày, chỉnh qua `LABELVOICE_DAILY_LOOKUP_LIMIT` |
| Đọc OFF chưa có cache | 10 lượt/phút và 25 lượt/ngày |
| Cache tìm thấy | 7 ngày |
| Cache OFF xác nhận không tìm thấy | 6 giờ |
| Lease khóa GTIN | 8 giây |
| Google speech | 5 lượt/phút và 100 lượt/ngày |
| Độ dài văn bản speech | Tối đa 4.500 byte UTF-8 |

Một lookup hợp lệ vẫn có thể tính vào quota trong ngày dù kết quả đã nằm trong cache. Cache giảm lượt gọi OFF, còn quota ngày được tính theo UTC.

TTL cho DynamoDB biết bản ghi nào đã đến hạn dọn, nhưng thao tác xóa diễn ra bất đồng bộ. Handler cũng tự kiểm tra ngày hết hạn khi đọc để không dùng cache cũ. [Tài liệu DynamoDB TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)

## 3. Xem dữ liệu trial

Khi phiên `phone` của bài 5.5.1 còn hoạt động, truy vấn tên bảng bằng các lệnh sau.

```bash
LV_TRIAL_TABLE=$(aws cloudformation describe-stacks \
  --stack-name LabelVoiceTrial --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query "Stacks[0].Outputs[?OutputKey=='DataTableName'].OutputValue | [0]" --output text)
aws dynamodb describe-table --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION" \
  --query 'Table.{Name:TableName,Keys:KeySchema,Billing:BillingModeSummary.BillingMode}'
aws dynamodb describe-time-to-live --table-name "$LV_TRIAL_TABLE" \
  --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Trong DynamoDB Console, mở bảng và chọn **Explore table items**, rồi tìm `product#000000000000`. Fixture được script seed trước smoke test. Sau một lượt tra cứu, kiểm tra counter quota của ngày hiện tại. Vì OFF bị tắt trong trial, phiên này không thể tạo dữ liệu cache OFF thực.

> **Ảnh cần bổ sung LV-06**  
> Chụp khóa `pk`, cấu hình TTL `expiresAt` và item fixture/quota trong bảng trial. Gợi ý tệp `5-3-dynamodb-items.png`.

## 4. Kiểm tra hành vi bằng test

Mở PowerShell ở thư mục gốc repo rồi chạy các lệnh kiểm tra.

```powershell
$env:PYTHONPATH = "$PWD/backend/src"
py -3 -m unittest discover -s backend/tests -p "test_aws_web_handler.py" -v
py -3 -m unittest discover -s backend/tests -p "test_split_handlers.py" -v
```

Xem các ca kiểm tra cache hit/miss, quota và xử lý đồng thời. Trên môi trường thật, không gửi lặp request chỉ để chạm hạn mức. Ghi HTTP status và `Retry-After` nếu phản hồi có giá trị này.

**Checkpoint** là giải thích được cache hit, cache miss, 202 chờ xử lý và 429 giới hạn yêu cầu, đồng thời xác định đúng bảng của môi trường.
