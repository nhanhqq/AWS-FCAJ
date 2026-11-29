---
title: "Worklog Tuần 7"
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

*   Nghiên cứu kiến trúc và những khái niệm nền tảng của Kubernetes.
*   Thực hành đưa ứng dụng lên Amazon EKS và vận hành ứng dụng.
*   Hoàn thiện pipeline CI/CD để tự động triển khai lên EKS.

### Công việc đã thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | Cập nhật lại các chi tiết trong kiến trúc.<br>Đọc tài liệu lab 126:<br>- Tìm hiểu quá trình tạo cluster, worker node và mô hình quản lý.<br>- Ôn vai trò của Pod, Deployment, DaemonSet trong cách Kubernetes quản lý container.<br>- Nghiên cứu cách triển khai micro-services lên EKS. | 02/11/2026 | 03/11/2026 | <https://000126.awsfcaj.com/> |
| 4 | Cùng nhóm dự án:<br>- Chốt nguồn và định dạng dữ liệu.<br>- Kiểm tra hoạt động của tính năng, sửa các lỗi gặp phải.<br>- Phác thảo hành trình người dùng. | 04/11/2026 | 04/11/2026 | |
| 5 | Hoàn thành lab 62:<br>- Tạo Kubernetes cluster trên Amazon EKS.<br>- Dùng AWS CodePipeline + AWS CodeBuild + GitHub để thiết lập CI/CD: khi có commit mới, pipeline build container, push image và triển khai lên EKS.<br>- Cấu hình RBAC cho phép CodeBuild/CodePipeline deploy vào cluster. | 05/11/2026 | 05/11/2026 | <https://000062.awsfcaj.com/> |
| 6 | Tham dự buổi họp team hằng tuần và cập nhật tiến độ thực hiện. | 06/11/2026 | 06/11/2026 | |

### Kết quả đạt được trong tuần 7:

*   **Kiến thức chuyên sâu về Kubernetes:** Củng cố hiểu biết về nền tảng Kubernetes và kiến trúc Amazon EKS qua phần lý thuyết (Lab 126).
*   **Kỹ năng triển khai CI/CD trên EKS:** Xây dựng pipeline CI/CD tự động build, push image và deploy ứng dụng lên EKS, kết nối GitHub, CodePipeline và CodeBuild (Lab 62).
*   **Dự án:** Thống nhất các điểm chính về dữ liệu và luồng người dùng, đồng thời kiểm thử và khắc phục lỗi ở các tính năng đã xây dựng.
*   **Chuẩn bị cho Ôn tập:** Bắt đầu tổng hợp lại kiến thức và chuẩn bị cho bài thi giữa kỳ.
