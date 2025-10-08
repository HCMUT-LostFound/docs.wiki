05. User Flows
5.1 Flow 1 — Đăng ký / Đăng nhập (.hcmut.edu)
Flowchart
flowchart LR
  A["Mở ứng dụng"] --> B["Nhấn <b>Đăng ký / Đăng nhập</b>"]
  B --> C{".hcmut.edu email?"}
  C -- "Có" --> D["Nhập email + mật khẩu<br/>hoặc chọn SSO"]
  C -- "Không" --> E["Hiển thị lỗi<br/>'Chỉ cho phép .hcmut.edu'"] --> B

  D --> F{"Lần đầu đăng nhập?"}
  F -- "Có (Đăng ký)" --> G["Điền Tên + MSSV"]
  G --> H{"Xác thực email?"}
  H -- "SSO thành công" --> I["Tạo tài khoản"]
  H -- "Cần xác thực qua link" --> J["Gửi email xác thực"] --> I
  I --> K["Đi tới Trang chủ"]

  F -- "Không (Đăng nhập)" --> L["Xác thực thông tin"]
  L --> M{"Đăng nhập thành công?"}
  M -- "Có" --> K
  M -- "Không" --> N["Hiển thị lỗi + tùy chọn Reset mật khẩu"] --> B

Step-by-step (happy path)
Mở ứng dụng → nhấn Đăng ký / Đăng nhập.

Nhập email @hcmut.edu.vn → đăng ký lần đầu (điền tên, MSSV) hoặc đăng nhập.

Xác thực email qua SSO hoặc link xác thực.

Thành công → vào Trang chủ.

Acceptance Criteria
Chỉ cho phép email có domain .hcmut.edu.vn (hoặc domain trường có thể cấu hình).

Hỗ trợ đăng nhập một lần (SSO) nếu trường hỗ trợ, hoặc fallback về phương thức email + mật khẩu.

Có luồng xác thực email (người dùng ở trạng thái “chờ xác thực”).

Hiển thị thông báo lỗi rõ ràng và có chức năng đặt lại mật khẩu.

Chuyển hướng hợp lý sau khi đăng nhập (về Trang chủ hoặc trang trước đó).

5.2 Flow 2 — Đăng tin Mất/Nhặt (ảnh + mô tả + vị trí)
Flowchart
flowchart LR
  A["Trang chủ"] --> B["Nhấn <b>+ Bài đăng mới</b>"]
  B --> C["Chọn loại: <i>Mất</i> hoặc <i>Nhặt được</i>"]
  C --> D["Nhập tiêu đề + mô tả chi tiết"]
  D --> E["Thêm ảnh (1–5 ảnh)"]
  E --> F["Chọn vị trí (bản đồ / địa điểm có sẵn trong trường)"]
  F --> G["Gửi đi"]

  G --> H{"Dữ liệu hợp lệ?"}
  H -- "Không" --> H1["Hiển thị lỗi (thiếu ảnh/tiêu đề/vị trí)"] --> B
  H -- "Có" --> I["Tạo bài đăng"]
  I --> J["Hiển thị thông báo thành công"]
  J --> K["Đi tới trang chi tiết bài đăng"]
  K --> L["(Hệ thống) Bắt đầu khớp nối sơ bộ"]
  L --> L1["Tìm các bài đăng phù hợp theo từ khóa & vị trí"] --> M["Gợi ý liên hệ / các bài đăng liên quan"]

Step-by-step (happy path)
Từ Trang chủ → nhấn + Bài đăng mới.

Chọn Mất hoặc Nhặt được → nhập tiêu đề, mô tả, ảnh, và vị trí.

Nhấn Gửi đi → bài đăng được tạo → chuyển đến trang chi tiết.

Hệ thống chạy thuật toán khớp nối sơ bộ (dựa trên từ khóa + vị trí) → gợi ý kết nối với các tin đăng liên quan.

Acceptance Criteria
Các trường bắt buộc: tiêu đề, mô tả tối thiểu, ít nhất 1 ảnh, vị trí.

Vị trí hỗ trợ chọn trên bản đồ và các địa điểm có sẵn (VD: BK A4, A5, thư viện, bãi xe…).

Cho phép xem trước, xóa, và sắp xếp lại ảnh trước khi đăng.

Sau khi tạo: hiển thị thông báo “Tạo bài thành công” và chuyển hướng đến trang chi tiết của bài đăng.

Có hook để kích hoạt “gợi ý khớp nối” (có thể chỉ là log hoặc placeholder ở phiên bản MVP).

5.3 Flow 3 — Tìm kiếm & Bộ lọc (thực hiện song song trong Sprint 1)
Flowchart
flowchart LR
  A["Trang chủ"] --> B["Thanh <b>Tìm kiếm</b> / nút <b>Bộ lọc</b>"]
  B --> C{"Nhập từ khóa?"}
  C -- "Có" --> D["Truy vấn index (tiêu đề, mô tả, tags)"]
  C -- "Không" --> E["Chọn bộ lọc: loại (Mất/Nhặt), danh mục, thời gian, vị trí"]
  E --> D

  D --> F{"Có kết quả?"}
  F -- "Có" --> G["Hiển thị danh sách + ghim trên bản đồ"]
  G --> H["Nhấn vào một kết quả"]
  H --> I["Trang chi tiết bài đăng"]
  I --> J["Hành động: Trò chuyện, Lưu, Báo đã trao trả"]

  F -- "Không" --> K["Trạng thái trống: gợi ý từ khóa/bộ lọc khác"]

Step-by-step (happy path)
Từ Trang chủ, người dùng nhập từ khóa vào thanh tìm kiếm hoặc mở Bộ lọc.

Ứng dụng thực thi truy vấn → trả về danh sách kết quả và các ghim trên bản đồ.

Mở chi tiết một bài đăng → chọn Trò chuyện, Lưu, hoặc Báo cáo đã trao trả.

Acceptance Criteria
Tìm kiếm theo tiêu đề/mô tả/tags; lọc theo Loại, Danh mục, Thời gian, Vị trí.

Trang thái trống (không có kết quả) thân thiện và có gợi ý để thay đổi bộ lọc.

Kết quả hiển thị có nhãn Mất/Nhặt được, thời điểm đăng, và khoảng cách ước lượng.