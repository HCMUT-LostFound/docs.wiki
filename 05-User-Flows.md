# 05. User Flows

---

## 5.1 Flow 1 — Đăng ký / Đăng nhập (.hcmut.edu)

```mermaid
flowchart LR
  A["Open app"] --> B["Tap <b>Sign up / Login</b>"]
  B --> C{".hcmut.edu email?"}
  C -- "Yes" --> D["Nhập email + password<br/>hoặc chọn SSO"]
  C -- "No" --> E["Hiển thị lỗi<br/>Chỉ cho phép .hcmut.edu"] --> B

  D --> F{"Lần đầu đăng nhập?"}
  F -- "Yes (Sign up)" --> G["Điền tên + MSSV"]
  G --> H{"Xác thực email?"}
  H -- "SSO thành công" --> I["Tạo tài khoản"]
  H -- "Cần verify link" --> J["Gửi email xác thực"] --> I
  I --> K["Đi tới Home"]

  F -- "No (Login)" --> L["Xác thực thông tin"]
  L --> M{"Đăng nhập thành công?"}
  M -- "Yes" --> K
  M -- "No" --> N["Hiển thị lỗi + Reset password"] --> B
```mermaid
Step-by-step (happy path)
Mở app → nhấn Sign up / Login.

Nhập email @hcmut.edu.vn → đăng ký lần đầu (điền tên, MSSV) hoặc đăng nhập.

Xác thực email qua SSO hoặc verify link.

Thành công → chuyển đến Home.

Acceptance Criteria
✅ Chỉ cho phép email domain .hcmut.edu.vn (hoặc cấu hình domain trường).

✅ Có SSO (nếu trường hỗ trợ) hoặc fallback email + password.

✅ Có luồng verify email (trạng thái “pending verify”).

✅ Thông báo lỗi rõ ràng + tùy chọn reset password.

✅ Redirect hợp lý sau login (Home hoặc trang trước đó).

5.2 Flow 2 — Đăng tin Mất/Nhặt (ảnh + mô tả + vị trí)
mermaid
Copy code
flowchart LR
  A["Home"] --> B["Tap <b>+ New Post</b>"]
  B --> C["Chọn loại: <i>Lost</i> hoặc <i>Found</i>"]
  C --> D["Nhập tiêu đề + mô tả chi tiết"]
  D --> E["Thêm ảnh (1–5)"]
  E --> F["Chọn vị trí (map / preset khu BK)"]
  F --> G["Submit"]

  G --> H{"Dữ liệu hợp lệ?"}
  H -- "No" --> H1["Hiển thị lỗi field (thiếu ảnh/tiêu đề/vị trí)"] --> B
  H -- "Yes" --> I["Tạo bài đăng"]
  I --> J["Hiển thị toast thành công"]
  J --> K["Đi tới trang chi tiết bài đăng"]
  K --> L["(Hệ thống) Matching sơ bộ"]
  L --> L1["Tìm bài phù hợp theo từ khóa & vị trí"] --> M["Gợi ý liên hệ / bài liên quan"]
Step-by-step (happy path)
Từ Home, chọn + New Post.

Chọn loại Lost hoặc Found → nhập tiêu đề, mô tả, ảnh, vị trí.

Nhấn Submit → bài được tạo thành công → chuyển đến Detail.

Hệ thống chạy matching sơ bộ (theo từ khóa + vị trí) → gợi ý bài liên quan.

Acceptance Criteria
✅ Trường bắt buộc: tiêu đề, mô tả tối thiểu, ≥1 ảnh, vị trí.

✅ Vị trí hỗ trợ map + preset khu vực BK (A4, A5, thư viện, bãi xe…).

✅ Có preview ảnh, xóa/sắp xếp lại ảnh trước khi đăng.

✅ Sau khi tạo: toast “Tạo bài thành công” + deep-link đến trang chi tiết.

✅ Có hook “matching gợi ý” (ở MVP có thể chỉ log/placeholder).

5.3 Flow 3 — Tìm kiếm & Bộ lọc (song song Sprint 1)
mermaid
Copy code
flowchart LR
  A["Home"] --> B["Thanh <b>Search</b> / nút <b>Filters</b>"]
  B --> C{"Nhập từ khóa?"}
  C -- "Yes" --> D["Query index (title, mô tả, tags)"]
  C -- "No" --> E["Chọn bộ lọc: loại (Lost/Found), danh mục, thời gian, vị trí"]
  E --> D

  D --> F{"Có kết quả?"}
  F -- "Yes" --> G["Hiển thị danh sách + map pins"]
  G --> H["Tap 1 kết quả"]
  H --> I["Trang chi tiết bài đăng"]
  I --> J["Hành động: Chat, Lưu, Báo đã trao trả"]

  F -- "No" --> K["Empty state: gợi ý từ khóa/bộ lọc khác"]
Step-by-step (happy path)
Từ Home, người dùng nhập từ khóa hoặc mở Filters.

Ứng dụng thực thi query → trả về danh sách bài đăng + map pins.

Mở chi tiết bài đăng → chọn Chat, Save, hoặc Report claimed.

Acceptance Criteria
✅ Search theo tiêu đề / mô tả / tags; Filter theo Loại, Danh mục, Thời gian, Vị trí.

✅ Empty state thân thiện + gợi ý điều chỉnh filter.

✅ Kết quả hiển thị badge Lost/Found, thời điểm đăng, khoảng cách ước lượng.