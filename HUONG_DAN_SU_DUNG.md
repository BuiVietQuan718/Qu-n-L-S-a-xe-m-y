# Hướng Dẫn Sử Dụng Hệ Thống Quản Lý Kho Phụ Tùng & Dịch Vụ Xe Máy - Tâm Auto

**Đường dẫn truy cập trực tuyến:** https://buivietquan718.github.io/Qu-n-L-S-a-xe-m-y/

---

## 1. Đăng Nhập & Bảo Mật Tài Khoản

- **Trên máy mới (chưa từng đăng nhập):**
  - Khi mở trang web, hệ thống luôn yêu cầu nhập **Tên đăng nhập (Username)** và **Mật khẩu (Password)** để bảo mật.
  - Các máy khác nhau **không nhìn thấy** danh sách tài khoản và mật khẩu của nhau.
- **Tài khoản quản trị mặc định ban đầu:**
  - Tên đăng nhập: `admin`
  - Mật khẩu: `123456`
  - *Khuyến nghị:* Sau khi đăng nhập lần đầu, vào mục **Nhân viên & Tài khoản** để đổi mật khẩu của `admin`.
- **Trên máy đã từng đăng nhập:**
  - Khung bên trái màn hình đăng nhập sẽ liệt kê tên và `@username` của các tài khoản từng đăng nhập thành công trên **chính máy đó** (không hiển thị mật khẩu). Bạn có thể bấm **Chọn** để điền nhanh tên đăng nhập rồi nhập mật khẩu.
- **Đăng xuất / Đổi tài khoản:**
  - Bấm nút **Đăng xuất / Đổi TK** ở góc trên bên phải hoặc ở cuối thanh menu bên trái.

---

## 2. Đồng Bộ Dữ Liệu Nhiều Máy (Supabase Cloud)

- Hệ thống đã được cấu hình sẵn để **tự động kết nối Supabase** trên mọi máy truy cập link web.
- Ở góc trên bên phải có biểu tượng trạng thái đồng bộ:
  - **Đã đồng bộ Cloud / Đã khởi tạo Cloud** (màu xanh lá): Dữ liệu đã được lưu và đồng bộ.
  - **Đang đồng bộ...** (màu xanh dương): Đang tải hoặc lưu dữ liệu lên Cloud.
  - **Lỗi kết nối Cloud** (màu đỏ): Mất mạng hoặc lỗi kết nối; dữ liệu tạm thời vẫn được lưu trên trình duyệt và có thể bấm trực tiếp vào biểu tượng này để đồng bộ lại.
- Khi một máy thêm/sửa/xóa dữ liệu (phiếu dịch vụ, phụ tùng, nhập xuất kho, nhân viên...), các máy khác đang mở web sẽ tự động cập nhật theo thời gian thực.

---

## 3. Tổng Quan (Dashboard)

- Hiển thị 4 chỉ số chính:
  1. **Doanh Thu Hoàn Thành:** Tổng tiền từ các phiếu dịch vụ có trạng thái `Hoàn thành`.
  2. **Giá Trị Tồn Kho:** Tổng giá trị tính theo `Giá nhập × Số lượng tồn` của toàn bộ phụ tùng.
  3. **Phiếu Đang Xử Lý:** Số xe đang sửa tại xưởng (`Đang xử lý`).
  4. **Cảnh Báo Tồn Thấp:** Số mặt hàng có `Tồn kho <= Định mức tối thiểu`.
- **Biểu đồ:** Doanh thu 7 ngày gần nhất và Cơ cấu doanh thu (Phụ tùng thay thế vs Tiền công dịch vụ).
- **Bảng theo dõi nhanh:**
  - *Phụ Tùng Sắp Hết / Hết Hàng:* Bấm **Nhập thêm** để mở nhanh phiếu nhập kho cho mặt hàng đó.
  - *Phiếu Dịch Vụ Gần Đây:* Xem nhanh các phiếu mới nhất.

---

## 4. Kho Phụ Tùng & Danh Mục

### 4.1. Quản lý Danh mục phụ tùng
- **Thêm danh mục mới:** Nhập Tên danh mục, Dòng xe tương thích, Mô tả ngắn.
- **Sửa danh mục:** Bấm biểu tượng cây bút ở góc thẻ danh mục. Khi đổi tên danh mục, toàn bộ phụ tùng thuộc danh mục đó sẽ tự động cập nhật theo.
- **Xóa danh mục:** Bấm biểu tượng thùng rác. Nếu danh mục đang có phụ tùng, các phụ tùng đó sẽ tự động chuyển sang nhóm `"Chưa phân loại"`.
- **Import Excel / CSV danh mục:**
  1. Bấm **Import Excel / CSV** ở khung *Quản Lý Danh Mục Phụ Tùng*.
  2. Bấm **Tải Template (.csv)** để tải file mẫu (`Template_DanhMuc_TamAuto.csv`) gồm 3 cột: `Tên Danh Mục`, `Dòng Xe Tương Thích`, `Mô Tả Ngắn`.
  3. Chọn file `.xlsx`, `.xls` hoặc `.csv`, kiểm tra bảng xem trước rồi bấm **Xác Nhận Import Danh Mục**.
  4. Nếu tên danh mục đã tồn tại, hệ thống sẽ cập nhật lại thông tin; nếu chưa có sẽ thêm mới.

### 4.2. Quản lý Danh sách phụ tùng
- **Tìm kiếm & Lọc:** Tìm theo mã SKU, tên phụ tùng, vị trí kệ; lọc theo danh mục hoặc trạng thái tồn (`Sắp hết / Hết hàng`, `Tồn kho ổn định`).
- **Thêm / Sửa / Xóa:** Nhập đầy đủ Mã SKU, Danh mục, Tên phụ tùng, Vị trí kệ, Giá nhập, Giá bán, Số lượng tồn, Định mức tối thiểu.
- **Import Excel / CSV phụ tùng:**
  1. Bấm **Import Excel / CSV** ở khung *Danh Sách Phụ Tùng Trong Kho*.
  2. Bấm **Tải Template (.csv)** (`Template_PhuTung_TamAuto.csv`) gồm các cột: `SKU`, `Tên Phụ Tùng`, `Danh Mục`, `Vị Trí Kệ`, `Giá Nhập`, `Giá Bán`, `Tồn Kho`, `Định Mức`.
  3. Chọn file, xem trước dữ liệu và bấm **Xác Nhận Import Vào Kho** (nếu trùng SKU sẽ cộng dồn tồn kho và cập nhật giá/vị trí).

---

## 5. Quản Lý Dịch Vụ & Sửa Chữa

- **Tạo phiếu dịch vụ mới:**
  1. Bấm **Tạo Phiếu Dịch Vụ** (trên thanh tiêu đề hoặc trong mục *Quản lý Dịch vụ & Sửa chữa*).
  2. Nhập tên khách hàng, số điện thoại, biển số xe, dòng xe, chọn kỹ thuật viên phụ trách và tiền công sửa chữa.
  3. Bấm **Thêm phụ tùng** để chọn các phụ tùng thay thế và số lượng. Hệ thống tự tính tổng thanh toán.
  4. Bấm **Lưu Phiếu Dịch Vụ**. Tồn kho phụ tùng sẽ tự động trừ và hệ thống tự tạo một phiếu **Xuất dịch vụ** trong mục *Nhập - Xuất Kho*.
- **Chỉnh sửa phiếu (`Đang xử lý`):** Bấm **Sửa** để thay đổi thông tin, tiền công hoặc phụ tùng; tồn kho sẽ được hoàn lại và trừ mới chính xác.
- **Hoàn thành & Thanh toán:** Bấm **Xong** để chuyển phiếu sang trạng thái `Hoàn thành` và ghi nhận doanh thu lên Dashboard.
- **In hóa đơn & Xuất PDF:** Bấm **In / PDF** để xem trước phiếu dịch vụ, sau đó chọn **In Phiếu** hoặc **Tải File PDF**.
- **Xóa phiếu dịch vụ:** Bấm **Xóa** và xác nhận. Hệ thống sẽ tự động **hoàn lại số lượng phụ tùng** của phiếu đó về kho, xóa giao dịch xuất kho liên quan và cập nhật lại doanh thu.

---

## 6. Nhập - Xuất Kho

- **Tạo phiếu nhập kho:** Bấm **Tạo Phiếu Nhập Kho** (hoặc **Nhập Kho** trên thanh tiêu đề), chọn phụ tùng, nhập số lượng, đơn giá nhập và tên nhà cung cấp. Hệ thống sẽ cộng tồn kho và cập nhật giá nhập mới.
- **Sửa / Xóa giao dịch kho:** Có thể bấm **Sửa** hoặc **Xóa** ở từng dòng lịch sử; hệ thống sẽ tự động tính toán lại số lượng tồn kho tương ứng (và chặn nếu việc sửa/xóa làm tồn kho bị âm).

---

## 7. Nhân Viên, Tài Khoản & Phân Quyền

*(Chỉ tài khoản có quyền **Quản lý Nhân sự, Tài khoản & Cấu hình cửa hàng** mới truy cập được mục này.)*

- **Thêm nhân viên & Tạo tài khoản:**
  - Nhập họ tên, SĐT, chọn Chức vụ (`Chủ cửa hàng`, `Quản lý kho`, `Kỹ thuật viên`, `Thu ngân`), Trạng thái (`Đang làm việc` hoặc `Tạm khóa`), Tên đăng nhập (không dấu, không khoảng trắng) và Mật khẩu (tối thiểu 6 ký tự).
- **Phân quyền chi tiết theo phân hệ:**
  - Chọn chức vụ sẽ tự gợi ý quyền mặc định, có thể tick tùy chỉnh từng quyền:
    - *Xem Báo cáo Doanh thu*
    - *Quản lý Kho & Danh mục*
    - *Nhập / Xuất kho*
    - *Tạo / Sửa Phiếu dịch vụ*
    - *Quản lý Nhân sự, Tài khoản & Cấu hình cửa hàng*
- **Sửa / Tạm khóa / Xóa:** Không thể tự khóa hoặc tự xóa tài khoản đang đăng nhập, và hệ thống luôn giữ ít nhất 1 tài khoản `Chủ cửa hàng` đang hoạt động.

---

## 8. Cấu Hình Cửa Hàng

- **Thông tin cửa hàng:** Chỉnh sửa Tên cửa hàng, Hotline, Địa chỉ, Email, Mã số thuế, Lời chào cuối hóa đơn. Thông tin này được đồng bộ trực tiếp lên thanh tiêu đề và mẫu In / Xuất PDF hóa đơn.
- **Đồng bộ đám mây (Supabase Cloud):** Có thể bấm **Tải từ Cloud** hoặc **Đẩy lên Cloud** thủ công khi cần kiểm tra hoặc đồng bộ lại dữ liệu.
