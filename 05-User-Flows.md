## Luồng người dùng (User Flows)

Dưới đây là sơ đồ luồng người dùng cho hai tính năng MVP quan trọng nhất, mô tả từng bước cách người dùng tương tác với hệ thống.

### Luồng 1: Đăng tin đồ thất lạc / nhặt được (Posting a Lost/Found Item)

Đây là luồng hành động cốt lõi, cho phép người dùng đóng góp thông tin vào hệ thống. Luồng này bắt đầu khi người dùng có nhu cầu đăng một món đồ họ bị mất hoặc nhặt được.

**Đối tượng:** Sinh viên bị mất đồ hoặc nhặt được đồ của người khác.

**Mục tiêu:** Đăng một bài tin mới lên hệ thống một cách nhanh chóng và đầy đủ thông tin.

**Các bước thực hiện:**

1.  **Bắt đầu:** Người dùng truy cập vào ứng dụng/website và chọn nút **"Đăng tin mới"**.
2.  **Kiểm tra đăng nhập:** Hệ thống kiểm tra người dùng đã đăng nhập hay chưa.
    * **Nếu chưa:** Chuyển hướng đến trang **Đăng nhập / Đăng ký**. Người dùng nhập email `.hcmut.edu` và mật khẩu để tiếp tục. Sau khi thành công, hệ thống tự động chuyển về form đăng tin.
    * **Nếu đã đăng nhập:** Chuyển thẳng đến bước 3.
3.  **Điền thông tin:** Người dùng được đưa đến form đăng tin và điền các thông tin bắt buộc:
    * Chọn loại tin: **"Tôi làm mất"** hoặc **"Tôi nhặt được"**.
    * Tải lên **hình ảnh** của món đồ (nếu có).
    * Nhập **tiêu đề** và **mô tả chi tiết** (đặc điểm, tình trạng...).
    * Chọn **loại đồ** (ví dụ: thẻ sinh viên, chìa khóa, điện thoại...).
    * Chọn **vị trí** bị mất/nhặt được (có thể là danh sách các địa điểm trong trường hoặc chọn trên bản đồ).
4.  **Xác nhận và Đăng bài:** Người dùng nhấn nút **"Đăng tin"**.
5.  **Kết thúc:** Hệ thống xử lý, lưu bài đăng và hiển thị thông báo **"Đăng tin thành công"**. Người dùng được chuyển hướng đến trang chi tiết bài đăng vừa tạo hoặc trang quản lý các tin đã đăng của mình.

**Sơ đồ luồng (dạng văn bản):**

`Bắt đầu` -> `Nhấn "Đăng tin"` -> `Hệ thống kiểm tra đăng nhập`
    - `[Chưa đăng nhập]` -> `Trang Đăng nhập/Đăng ký` -> `Nhập email & mật khẩu` -> `Đăng nhập thành công` -> `Form Đăng tin`
    - `[Đã đăng nhập]` -> `Form Đăng tin`
-> `Điền thông tin (Ảnh, Mô tả, Vị trí)` -> `Nhấn "Đăng tin"` -> `Hệ thống xử lý` -> `Thông báo thành công` -> `Kết thúc`

---

### Luồng 2: Tìm kiếm đồ và liên hệ người đăng (Searching for an Item and Contacting)

Đây là luồng hành động quan trọng thứ hai, giúp người dùng tìm thấy món đồ mình cần và kết nối với người đăng tin.

**Đối tượng:** Sinh viên bị mất đồ và đang tìm kiếm thông tin trên hệ thống.

**Mục tiêu:** Tìm thấy bài đăng phù hợp với món đồ bị mất và liên hệ trực tiếp với người nhặt được.

**Các bước thực hiện:**

1.  **Bắt đầu:** Người dùng truy cập trang chủ của ứng dụng/website.
2.  **Sử dụng chức năng tìm kiếm:** Người dùng tương tác với thanh tìm kiếm và bộ lọc:
    * Nhập **từ khóa** liên quan đến món đồ (ví dụ: "Thẻ sinh viên Nguyễn Văn A", "chìa khóa xe máy", "tai nghe airpods").
    * (Tùy chọn) Áp dụng **bộ lọc** để thu hẹp kết quả: lọc theo **loại đồ**, **khu vực** (Tòa nhà H1, Thư viện,...) hoặc **thời gian đăng**.
3.  **Xem kết quả:** Người dùng nhấn nút **"Tìm kiếm"**. Hệ thống trả về một danh sách các bài đăng phù hợp với tiêu chí.
4.  **Chọn và xem chi tiết:** Người dùng lướt qua danh sách, thấy một bài đăng có khả năng là của mình và nhấp vào để xem chi tiết. Trang chi tiết sẽ hiển thị đầy đủ hình ảnh, mô tả, vị trí và thời gian.
5.  **Bắt đầu liên hệ:** Sau khi xác định đây có thể là món đồ của mình, người dùng nhấn nút **"Nhắn tin cho người đăng"** hoặc **"Liên hệ"**.
6.  **Chuyển đến khung Chat 1-1:** Hệ thống mở ra một giao diện trò chuyện riêng tư giữa người tìm và người đăng.
    * *Lưu ý: Tương tự luồng 1, nếu người dùng chưa đăng nhập, hệ thống sẽ yêu cầu đăng nhập trước khi cho phép gửi tin nhắn.*
7.  **Trao đổi thông tin:** Người dùng bắt đầu cuộc hội thoại, gửi tin nhắn để mô tả thêm các đặc điểm xác nhận quyền sở hữu và hẹn thời gian, địa điểm để nhận lại đồ.
8.  **Kết thúc:** Cuộc trò chuyện tiếp diễn cho đến khi hai bên sắp xếp được việc trao trả thành công.

**Sơ đồ luồng (dạng văn bản):**

`Bắt đầu` -> `Truy cập Trang chủ/Tìm kiếm` -> `Nhập từ khóa & sử dụng bộ lọc` -> `Nhấn "Tìm kiếm"` -> `Hệ thống hiển thị danh sách kết quả` -> `Người dùng chọn một bài đăng` -> `Xem chi tiết bài đăng` -> `Nhấn "Nhắn tin/Liên hệ"` -> `Hệ thống kiểm tra đăng nhập` -> `Mở giao diện Chat 1-1` -> `Người dùng gửi tin nhắn để xác thực` -> `Kết thúc`
