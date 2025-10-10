# MVP Features & Ưu tiên (Impact–Effort)

## Danh sách tính năng MVP

| **Tính năng** | **Mô tả** | **Ghi chú** |
|------------------|--------------|----------------|
| **Đăng ký / Đăng nhập** | Hỗ trợ người dùng tạo tài khoản hoặc đăng nhập bằng **email .hcmut.edu**. | Đảm bảo tính xác thực trong phạm vi sinh viên. |
| **Đăng tin Mất/Nhặt** | Người dùng có thể đăng bài mô tả món đồ bị mất hoặc nhặt được, kèm **hình ảnh**, **mô tả chi tiết** và **vị trí**. | Tính năng cốt lõi – nền tảng của hệ thống. |
| **Tìm kiếm / Bộ lọc** | Cho phép tìm kiếm bài đăng theo **từ khóa**, **loại đồ**, **khu vực** hoặc **thời gian đăng**. | Giúp người dùng nhanh chóng tìm đúng thông tin cần. |

## Danh sách tính năng Post - MVP

| **Tính năng** | **Mô tả** | **Ghi chú** |
|------------------|--------------|----------------|
| **Liên hệ 1–1 (Chat/Inbox)** | Cho phép người đăng và người quan tâm nhắn tin trực tiếp trong ứng dụng. | Tăng bảo mật, không cần chia sẻ số điện thoại. |
| **Xác thực chủ đồ nâng cao** | Cung cấp cơ chế xác minh người nhận (ví dụ: mô tả đặc điểm hoặc xác nhận qua quản lý). | Dự kiến triển khai giai đoạn sau MVP. |
| **Điểm uy tín người dùng** | Hệ thống tính **điểm uy tín** dựa trên lịch sử đăng bài và trao trả thành công. | Nâng cao độ tin cậy, bổ sung sau khi có dữ liệu. |

---

## Impact–Effort Matrix

| **Tính năng** | **Tác động (Impact)** | **Nỗ lực (Effort)** | **Ưu tiên** | **Ghi chú** |
|------------------|---------------------------|--------------------------|----------------|----------------|
| **Đăng nhập cơ bản** | Trung bình | Thấp | **Sprint 1** | Cần sớm để quản lý người dùng và dữ liệu. |
| **Đăng tin Mất/Nhặt** | Cao | Trung bình | **Sprint 2** | Tính năng chính, cần hoàn thiện đầu tiên. |
| **Tìm kiếm / Bộ lọc** | Cao | Trung bình | **Sprint 3** | Cần song song với đăng tin để người dùng tra cứu. |
| **Xác thực chủ đồ nâng cao** | Rất cao | Cao | **Sprint 4** | Bổ sung sau khi có dữ liệu và user base. |
| **Điểm uy tín người dùng** | Trung bình | Trung bình | **Sprint 5** | Cần hệ thống hoạt động ổn định trước khi thêm. |
| **Chat 1–1** | Cao | TB–Cao | **Roadmap** | Ưu tiên cao, triển khai sau nền tảng ổn định. |

---


# Lộ trình triển khai (Roadmap)
## Milestone 1: MVP Release
### **Sprint 1**
- **Thiết lập hệ thống & Xác thực người dùng**  
  Thiết lập hệ thống ban đầu và cho phép đăng ký / đăng nhập bằng email `.hcmut.edu`.

---

### **Sprint 2**
- **Đăng tin mất đồ / nhặt được đồ**  
  Cho phép người dùng có thể tạo một bài đăng tìm đồ hoặc nhặt được đồ một cách hoàn chỉnh.

---

### **Sprint 3**
- **Tìm kiếm & Hoàn thiện MVP**  
  Cung cấp cho người dùng khả năng tìm kiếm và lọc các bài đăng, đồng thời hoàn thiện sản phẩm để sẵn sàng ra mắt.

---

## **Milestone 2: Beta Release**
### **Sprint 4**
- **Xác thực chủ đồ nâng cao**  
  Cơ chế xác minh người nhận (trả lời mô tả chi tiết hoặc xác thực qua quản lý).

---

### **Sprint 5**
- **Hệ thống điểm uy tín**  
  Gán điểm uy tín cho người dùng dựa trên lịch sử đăng bài và trao trả thành công.

---

# Project Mapping 

Bảng sau thể hiện mối liên hệ giữa **tính năng MVP**, **Sprint**, **Stage** và **Issue trong Project Board**.

| **Tính năng** | **Sprint** | **Stage** | **Issue(s)** | **Repo** |
|----------------|------------|------------|---------------|-----------|
| **Đăng ký / Đăng nhập (.hcmut.edu)** | **Sprint1** | MVP | [#3 [BE] Auth .hcmut.edu (email/password + JWT)](https://github.com/HCMUT-LostFound/backend/issues/3), [#4 [FE] Màn hình Đăng ký/Đăng nhập + Guard route](https://github.com/HCMUT-LostFound/frontend/issues/4) | backend / frontend |
| **Đăng tin Mất/Nhặt** | **Sprint2** | MVP | [#1 [BE] API tạo bài đăng + lưu ảnh](https://github.com/HCMUT-LostFound/backend/issues/1), [#1 [FE] Form tạo bài đăng (ảnh + mô tả + vị trí)](https://github.com/HCMUT-LostFound/frontend/issues/1) | backend / frontend |
| **Tìm kiếm / Bộ lọc** | **Sprint3** | MVP | [#2 [BE] API tìm kiếm & lọc](https://github.com/HCMUT-LostFound/backend/issues/2), [#3 [FE] UI tìm kiếm + bộ lọc](https://github.com/HCMUT-LostFound/frontend/issues/3) | backend / frontend |
| **Trang chi tiết bài đăng** | **Sprint3** | MVP | [#2 [FE] Trang chi tiết bài đăng](https://github.com/HCMUT-LostFound/frontend/issues/2) | frontend | 
| **CI / Hạ tầng kiểm thử** | **Sprint1** | MVP | [#4 [BE] CI Backend (lint + test trên PR)](https://github.com/HCMUT-LostFound/backend/issues/4), [#5 [FE] CI Frontend (build + lint)](https://github.com/HCMUT-LostFound/frontend/issues/5) | backend / frontend |
| **Chat 1–1 (Inbox)** | **Sprint3** | Beta | [#5 [BE] Thiết kế mô hình Chat + API/Socket](https://github.com/HCMUT-LostFound/backend/issues/5), [#6 [FE] UI Chat 1–1 (list + khung chat + realtime)](https://github.com/HCMUT-LostFound/frontend/issues/6) | backend / frontend | 
| **Notification tin nhắn (Realtime)** | **Sprint3** | Beta | [#7 [FE] Notification tin nhắn](https://github.com/HCMUT-LostFound/frontend/issues/7) | frontend |
| **Xác thực chủ đồ nâng cao** | **Sprint4** | Beta | *(Dự kiến – Roadmap)* | — | 
| **Điểm uy tín người dùng** | **Sprint5** | Beta | *(Dự kiến – Roadmap)* | — | 

---

### Truy cập nhanh Project Board
[**LostFound – Scrum Board**](https://github.com/orgs/HCMUT-LostFound/projects)

---

### Ghi chú:
- **Milestone 1 (MVP Release)**: Tập trung vào việc xây dựng và hoàn thiện các tính năng nền tảng trong 3 sprint đầu tiên. Mục tiêu là ra mắt một sản phẩm hoàn chỉnh cho phép người dùng đăng nhập, đăng tin và tìm kiếm.
- **Milestone 2 (Beta Release)**: Sau khi có sản phẩm cốt lõi, giai đoạn này tập trung vào việc xây dựng lòng tin và độ tin cậy cho cộng đồng thông qua các tính năng xác thực chủ đồ nâng cao và hệ thống điểm uy tín.

---
