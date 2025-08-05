# Hệ thống Quản lý Chung cư BlueMoon

## Tổng quan dự án

Hệ thống Quản lý Chung cư BlueMoon là một ứng dụng web full-stack được phát triển để quản lý toàn diện các hoạt động của một tòa chung cư, bao gồm quản lý nhân khẩu, hộ khẩu, thu phí và các khoản thu.

## Kiến trúc hệ thống

### Backend (Spring Boot)
- **Framework**: Spring Boot 3.4.5
- **Java Version**: 21
- **Database**: H2 Database (in-memory)
- **ORM**: Spring Data JPA với Hibernate
- **API Documentation**: SpringDoc OpenAPI
- **Build Tool**: Maven

### Frontend (React)
- **Framework**: React 19.1.0
- **UI Library**: Ant Design 5.25.2
- **Styling**: Tailwind CSS 3.4.17
- **Routing**: React Router DOM 7.6.0
- **HTTP Client**: Axios 1.9.0
- **Icons**: Lucide React, React Icons
- **Charts**: Recharts 2.15.3

## Cấu trúc cơ sở dữ liệu

### Các entity chính:

#### 1. HoKhau (Hộ khẩu)
- `maHoKhau`: ID hộ khẩu
- `tenChuHo`: Tên chủ hộ
- `diaChi`: Địa chỉ
- `soNhanKhau`: Số nhân khẩu
- `soDienThoai`: Số điện thoại
- Quan hệ 1-n với `NhanKhau`, `PhuongTien`, `HoaDon`

#### 2. NhanKhau (Nhân khẩu)
- `maNhanKhau`: ID nhân khẩu
- `hoTen`: Họ tên
- `ngaySinh`: Ngày sinh
- `gioiTinh`: Giới tính
- `soCMND`: Số CMND
- `quanHeVoiChuHo`: Quan hệ với chủ hộ
- `trangThai`: Trạng thái (thường trú, tạm trú, tạm vắng)
- `ngayBatDauTamTruTamVang`: Ngày bắt đầu tạm trú/tạm vắng
- `ngayKetThucTamTruTamVang`: Ngày kết thúc tạm trú/tạm vắng
- Quan hệ n-1 với `HoKhau`

#### 3. KhoanThu (Khoản thu)
- `maKhoanThu`: ID khoản thu
- `tenKhoanThu`: Tên khoản thu
- `loaiKhoanThu`: Loại khoản thu
- `ngayBatDau`: Ngày bắt đầu
- `ngayKetThuc`: Ngày kết thúc
- `batBuoc`: Có bắt buộc hay không
- `donGia`: Đơn giá
- Quan hệ 1-n với `HoaDon`

#### 4. HoaDon (Hóa đơn)
- `maHoaDon`: ID hóa đơn
- `ngayThu`: Ngày thu
- `soTien`: Số tiền
- `trangThai`: Trạng thái (Chưa thanh toán, Đã thanh toán, Đã hủy)
- Quan hệ n-1 với `HoKhau` và `KhoanThu`

#### 5. PhuongTien (Phương tiện)
- Quan hệ n-1 với `HoKhau`

#### 6. User (Người dùng)
- Quản lý thông tin đăng nhập và phân quyền

## Chức năng hệ thống

### 1. Quản lý người dùng và phân quyền
- **Vai trò**:
  - `ADMIN`: Quản trị viên (Tổ trưởng/Tổ phó)
  - `ACCOUNTANT`: Kế toán
- **Xác thực**: JWT-based authentication
- **Phân quyền**: Role-based access control

### 2. Quản lý nhân khẩu (Admin)
- Thêm, sửa, xóa thông tin nhân khẩu
- Quản lý trạng thái (thường trú, tạm trú, tạm vắng)
- Tìm kiếm và lọc nhân khẩu
- Xem danh sách nhân khẩu

### 3. Quản lý hộ khẩu (Admin)
- Thêm, sửa, xóa thông tin hộ khẩu
- Quản lý mối quan hệ giữa hộ khẩu và nhân khẩu
- Xem danh sách hộ khẩu
- Quản lý phương tiện của từng hộ

### 4. Quản lý khoản thu (Kế toán)
- Tạo và quản lý các khoản thu
- Thiết lập loại khoản thu (bắt buộc/tùy chọn)
- Quản lý thời gian thu và đơn giá
- Phân loại khoản thu

### 5. Quản lý thu phí (Kế toán)
- Tạo hóa đơn thu phí
- Theo dõi trạng thái thanh toán
- Quản lý lịch sử thu phí
- Báo cáo thu chi

### 6. Thống kê và báo cáo
- Thống kê nhân khẩu theo độ tuổi, giới tính
- Báo cáo thu phí theo thời gian
- Thống kê tình trạng thanh toán
- Biểu đồ và đồ thị trực quan

## API Endpoints

### Controllers chính:
- `HoKhauController`: Quản lý hộ khẩu
- `NhanKhauController`: Quản lý nhân khẩu
- `KhoanThuController`: Quản lý khoản thu
- `HoaDonController`: Quản lý hóa đơn
- `ThongKeController`: Thống kê và báo cáo
- `UserController`: Quản lý người dùng

## Giao diện người dùng

### Thiết kế UI/UX:
- **Theme**: BlueMoon với gradient xanh dương
- **Layout**: Sidebar navigation với responsive design
- **Components**: Sử dụng Ant Design và Tailwind CSS
- **Icons**: Lucide React icons
- **Charts**: Recharts cho biểu đồ thống kê

### Các trang chính:
1. **Login**: Đăng nhập hệ thống
2. **Quản lý Nhân khẩu**: CRUD nhân khẩu
3. **Danh sách hộ khẩu**: Xem và quản lý hộ khẩu
4. **Danh sách nhân khẩu**: Xem danh sách nhân khẩu
5. **Quản lý thu phí**: Tạo và quản lý hóa đơn
6. **Quản lý khoản thu**: Thiết lập các khoản thu

## Cài đặt và chạy dự án

### Backend
```bash
cd back-end/src/backend
mvn spring-boot:run
```

### Frontend
```bash
cd front-end
npm install
npm start
```

## Cấu hình

### Database
- **Type**: H2 In-memory Database
- **Username**: thanhdat
- **Password**: 1234
- **URL**: jdbc:h2:mem:thanhdat

### Security
- **Admin**: admin/123456
- **JWT**: Được cấu hình trong SecurityConfig

## Tính năng nổi bật

1. **Phân quyền chi tiết**: Phân chia rõ ràng chức năng theo vai trò
2. **Giao diện hiện đại**: UI/UX đẹp mắt với gradient và animations
3. **Quản lý toàn diện**: Bao phủ tất cả khía cạnh quản lý chung cư
4. **Báo cáo thống kê**: Hệ thống báo cáo trực quan
5. **Responsive**: Tương thích với nhiều thiết bị
6. **API Documentation**: Tự động tạo tài liệu API với OpenAPI

## Công nghệ sử dụng

### Backend Stack:
- Spring Boot 3.4.5
- Spring Data JPA
- H2 Database
- Lombok
- ModelMapper
- SpringDoc OpenAPI

### Frontend Stack:
- React 19.1.0
- Ant Design 5.25.2
- Tailwind CSS 3.4.17
- React Router DOM 7.6.0
- Axios 1.9.0
- Recharts 2.15.3

## Phát triển tương lai

1. **Tích hợp thanh toán**: Kết nối với các cổng thanh toán
2. **Mobile App**: Phát triển ứng dụng di động
3. **Real-time notifications**: Thông báo real-time
4. **Advanced reporting**: Báo cáo nâng cao với AI
5. **Multi-tenant**: Hỗ trợ nhiều tòa chung cư
6. **Integration**: Tích hợp với các hệ thống khác

## Đóng góp

Dự án được phát triển bởi nhóm sinh viên KTPM với mục tiêu học tập và nghiên cứu về phát triển phần mềm full-stack.

## License

Dự án này được phát triển cho mục đích học tập và nghiên cứu.