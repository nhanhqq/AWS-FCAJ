---
title: "Tra cứu, OCR và giọng đọc"
weight: 4
chapter: false
pre: " <b> 5.4 </b> "
---

## Mục tiêu

Ở phần này, lần theo từng thao tác trên giao diện đến file xử lý tương ứng. Server chạy handler Python, trình duyệt chạy JavaScript, còn API Gateway đưa request đến ba Lambda riêng trong production.

| Hàm production | Python handler | Công việc |
| --- | --- | --- |
| `LabelVoiceSiteHandler` | `labelvoice.aws_site_handler.handler` | Tệp web, thư viện OCR và health |
| `LabelVoiceProductionHandler` | `labelvoice.aws_product_handler.handler` | Lookup và xử lý cache/quota |
| `LabelVoiceSpeechHandler` | `labelvoice.aws_speech_handler.handler` | Google TTS khi cấu hình được bật |

## Thứ tự thực hành

1. [Tra cứu và trạng thái dữ liệu](5.4.1-ragsearch/) giúp kiểm tra mã vạch, nguồn OFF, kết quả thiếu và xung đột.
2. [OCR và giọng đọc](5.4.2-other-lambdas/) hướng dẫn chọn ảnh, sửa bản chép và kiểm tra các nút âm thanh.
3. [API, IAM và cấu hình secret](5.4.3-api-secrets/) đối chiếu route, quyền và log.

## Các file liên quan

| File | Nội dung cần đọc |
| --- | --- |
| `gtin.py` | Định dạng và check digit mã vạch |
| `off.py`, `evidence.py` | Adapter nguồn và trạng thái từng trường |
| `aws_web_handler.py` | Logic dùng chung cho cache, quota và trial |
| `web/app.js`, `web/features.js` | Giao diện, camera, OCR, so sánh và xuất tóm tắt |
| `web/speech.js` | Thiết bị, cloud speech và phục hồi lỗi |
| `google_tts.py` | Gọi nhà cung cấp giọng đọc |
| `web/sw.js` | Cache giao diện và tài nguyên OCR của PWA |

## Dữ liệu thực hành

Luồng mặc định và trial sử dụng fixture `000000000000`. Muốn lấy dữ liệu OFF thật ở local, làm theo bài 5.4.1 và khai báo email liên hệ của dự án. Mỗi kết quả chụp lại cần ghi môi trường cùng nguồn dữ liệu.

> **Ảnh cần bổ sung LV-07**  
> Chụp ba hàm production trong Lambda Console khi đã triển khai production. Nếu chỉ làm trial, chụp `LabelVoiceTrialHandler` và ghi rõ môi trường trial. Gợi ý tệp `5-4-lambda-functions.png`.

## Tiêu chí hoàn thành

Hoàn thành thao tác tra mã, đọc ảnh và phát giọng; giải thích nguồn cũng như trạng thái dữ liệu của kết quả. Sau đó thử mã sai, từ chối camera và dùng thiết bị không có giọng Việt để xem giao diện hỗ trợ tiếp tục ra sao.

[Danh mục handler trong repo](https://github.com/nhanhqq/LabelVoice/tree/ac13457658214a346d6437fe648685a0287fbfbb/backend/src/labelvoice)
