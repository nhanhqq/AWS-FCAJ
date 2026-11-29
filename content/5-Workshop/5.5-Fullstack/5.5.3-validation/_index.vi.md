---
title: "Kiểm thử PWA và người dùng"
weight: 3
chapter: false
pre: " <b> 5.5.3 </b> "
---

## 1. Chuẩn bị phiên kiểm tra

Mở URL HTTPS của production hoặc dùng một phiên `phone` còn hoạt động. Trial chỉ nên dùng fixture và nhãn mẫu; khi kiểm tra production thì chọn sản phẩm thật để so sánh. Ghi lại mẫu điện thoại, OS, browser, mạng, trạng thái cài PWA và commit hiện tại.

Chuẩn bị ảnh chữ dễ đọc, ảnh trên bao bì cong hoặc phản sáng, cùng mã vạch chưa có trong nguồn hiện tại. Trước buổi thử với người dùng, thống nhất cách kết thúc phiên và những quan sát sẽ được ghi lại.

## 2. Kiểm tra camera và nhập tay

1. Mở app bằng URL HTTPS, nhấn quét và cấp quyền camera.
2. Quét mã mẫu, đối chiếu dãy số, rồi tra cứu.
3. Đóng camera, rời tab hoặc đưa app về nền và kiểm tra camera dừng.
4. Thu hồi quyền camera rồi thử lại để xem thông báo phục hồi.
5. Nhập mã thủ công và tiếp tục cùng luồng tra cứu.

Ghi nhận tình huống khó lấy nét, thời gian quét và các bước cần người hỗ trợ.

## 3. Kiểm tra ảnh và speech

Chạy OCR trên cả hai ảnh. Ghi vùng crop, thời gian xử lý, lỗi nhận dạng và nội dung được sửa; hỏi xem người tham gia có để ý nhãn chưa xác minh không.

Phát thử bằng loa điện thoại rồi kiểm tra tạm dừng, tiếp tục và phát lại. Đánh giá giọng Việt, cách đọc số, đơn vị dinh dưỡng và tên nguyên liệu. Thử các tùy chọn tốc độ cùng cỡ chữ lớn.

> **Ảnh cần bổ sung LV-20**  
> Chụp màn hình điện thoại có vùng chọn OCR và trạng thái xem lại, kèm bảng ghi thiết bị và thời gian thực tế. Gợi ý tệp `5-5-device-ocr.png`.

## 4. Kiểm tra PWA và offline

1. Mở website khi online, chạy OCR để tải các tài nguyên cần dùng.
2. Cài PWA, đóng rồi mở lại từ màn hình chính.
3. Bật chế độ máy bay, mở lại giao diện và chọn ảnh chữ đã chuẩn bị.
4. Kiểm tra OCR với tài nguyên đã cache và giọng có sẵn trên thiết bị.
5. Thử tra cứu sản phẩm để kiểm tra thông báo cần mạng.
6. Kết nối lại Internet rồi thực hiện lại tra cứu.

Trên desktop, dùng Developer Tools để kiểm tra **Application → Manifest**, **Service Workers** và **Cache Storage**. Tách riêng kết quả kiểm tra của từng mẫu điện thoại.

> **Ảnh cần bổ sung LV-21**  
> Chụp manifest/service worker và thông báo tra cứu khi mất mạng. Gợi ý tệp `5-5-pwa-offline.png`.

## 5. Kiểm tra các công cụ bổ sung

| Tính năng | Bước thực hiện | Điều cần đối chiếu |
| --- | --- | --- |
| So sánh | Chọn hai mã có dữ liệu trong môi trường hiện tại | Giá trị và nguồn của từng sản phẩm |
| Lịch sử gần đây | Bật tùy chọn, tra mã, tải lại rồi xóa | Lưu trên trình duyệt và xóa được |
| Từ cần chú ý | Thêm cụm từ có trong văn bản, tìm rồi xóa | Kết quả khớp văn bản và trạng thái thiếu chữ |
| Tóm tắt TXT | Tải kết quả sau một lượt tra cứu | Mục hiển thị, đơn vị, nguồn và trạng thái |
| Bàn phím | Tab, Shift+Tab, Enter trên desktop | Focus rõ và thao tác được nút chính |

> **Ảnh cần bổ sung LV-22**  
> Chụp so sánh hai bản ghi hoặc file TXT có nguồn/trạng thái. Gợi ý tệp `5-5-compare-export.png`.

## 6. Mẫu ghi nhận kết quả

Sau khi hoàn tất các bước, cập nhật kết quả quan sát thực tế vào bảng.

| Tác vụ | Thiết bị | Hoàn thành | Thời gian | Hỗ trợ cần thiết hoặc lỗi |
| --- | --- | --- | --- | --- |
| Quét và tra cứu mã | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền quan sát |
| Đọc nhãn khi tra cứu thiếu | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền chữ OCR sai |
| Nghe thành phần | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền chất lượng giọng |
| Nhận ra nguồn/chưa xác minh | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền phản hồi |
| Cài và mở lại PWA | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền lỗi |
| Thử offline và khôi phục mạng | Điền model | Điền đạt/chưa đạt | Điền số giây | Điền thông báo |

**Checkpoint** gồm kết quả gắn với từng thiết bị/tác vụ, ảnh minh chứng đã thêm và danh sách vấn đề cần xử lý trước khi xem xét vận hành.

[Kế hoạch kiểm tra và hướng dẫn phỏng vấn trong repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
