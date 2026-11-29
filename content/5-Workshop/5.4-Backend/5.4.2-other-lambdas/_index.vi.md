---
title: "Đọc ảnh nhãn và phát giọng nói"
weight: 2
chapter: false
pre: " <b> 5.4.2 </b> "
---

## 1. Đọc ảnh trên thiết bị

Trên website local, mở luồng đọc thông tin từ ảnh nhãn.

1. Chọn ảnh nhãn có vùng chữ tiếng Việt rõ. App kiểm tra định dạng và kích thước file, với giới hạn ảnh 12 MiB trong phiên bản hiện tại.
2. Nếu ảnh có mã vạch đọc được, đối chiếu mã trước khi tra cứu.
3. Chuyển sang đọc chữ và khoanh vùng thành phần hoặc dinh dưỡng.
4. Bắt đầu OCR, chờ tài nguyên Tesseract.js và mô hình tiếng Việt tải xong.
5. So sánh chữ nhận dạng với ảnh, sửa nội dung trong ô xem lại rồi mới sử dụng.
6. Thử hủy khi đang nhận dạng và chọn ảnh khác để kiểm tra kết quả cũ đã được bỏ.

Lần chạy đầu phải tải thư viện cùng model OCR; các lượt kế tiếp có thể tái sử dụng tài nguyên đã lưu cache. Thiết bị, vùng chọn và chất lượng ảnh đều ảnh hưởng thời gian xử lý.

> **Ảnh cần bổ sung LV-10**  
> Chụp ảnh gốc, vùng khoanh đọc và ô xem lại OCR có nhãn chưa xác minh. Gợi ý tệp `5-4-ocr-review.png`.

## 2. Kiểm tra kết quả chưa chắc chắn

Theo cách xử lý hiện tại, kết quả confidence từ 70 được đưa vào ô biên tập. Điểm 35–69 chỉ hiện dưới dạng bản nháp không chắc chắn nếu người dùng yêu cầu; điểm thấp hơn nên thử ảnh hoặc vùng khác. Confidence chỉ là ước lượng từ OCR, vì vậy người dùng vẫn cần so chữ với bao bì.

Hãy thử ảnh rõ và ảnh bị cong hay phản quang, rồi ghi thời lượng, lỗi nhận dạng cùng phần đã chỉnh. Nếu tạo nội dung xem trên thiết bị từ bản chép, vẫn phải giữ nhãn OCR chưa xác minh.

## 3. Nghe bằng giọng thiết bị

Để `LABELVOICE_GOOGLE_TTS_ENABLED=false` khi chạy server local. Chọn đọc bản tóm tắt hoặc một mục có dữ liệu, sau đó thử phát, tạm dừng, tiếp tục, đọc lại, chỉnh tốc độ và dừng.

Khi nghe bằng thiết bị, trình duyệt gọi Web Speech API; nút phát bản chép ảnh cũng dùng cách này. Nếu không tìm thấy giọng tiếng Việt, xem cài đặt voice của hệ điều hành hoặc chuyển sang thiết bị khác.

> **Ảnh cần bổ sung LV-11**  
> Chụp nút điều khiển âm thanh, tốc độ đọc và một mục đang nghe. Gợi ý tệp `5-4-speech-controls.png`.

## 4. Google TTS local tùy chọn

Tùy chọn Google TTS ở local xác thực bằng Application Default Credentials. Trước tiên, chuẩn bị Google Cloud project có API Text-to-Speech và billing được bật.

Từ thư mục gốc LabelVoice trong PowerShell.

```powershell
py -3 -m pip install -r backend/requirements-tts.txt
gcloud init
gcloud auth application-default login
$env:PYTHONPATH = "$PWD/backend/src"
$env:LABELVOICE_GOOGLE_TTS_ENABLED = "true"
py -3 -m labelvoice.server
```

Hãy dừng server hiện tại rồi mới khởi chạy lại. Thao tác phát có thể tạo request `POST /v1/speech` với phản hồi `audio/mpeg`; nếu cloud speech gặp sự cố, giao diện có thể chuyển sang giọng đọc của thiết bị.

Trong AWS production, Lambda speech lấy API key ở Secrets Manager như mô tả trong bài 5.4.3. Hạn mức là 4.500 byte UTF-8 mỗi đoạn, 5 lượt/phút và 100 lượt/ngày; request tới Google có thể bị tính phí.

## 5. Xác minh ảnh ở trên thiết bị

Xóa log trong tab Network, chọn ảnh rồi chạy OCR để xác nhận không có request tải ảnh lên. Request tra cứu chỉ gửi GTIN; khi dùng cloud speech, phần văn bản cần đọc sẽ được gửi đi.

## Checkpoint

Lưu kết quả nhận dạng của hai ảnh và lượt phát bằng giọng thiết bị; thêm kết quả Google TTS nếu có thử. Với ảnh khó, ghi cả thông báo lỗi và cách tiếp tục để phản ánh đầy đủ quá trình.

[Luồng OCR và giọng đọc trong repo](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/backend/README.md)
