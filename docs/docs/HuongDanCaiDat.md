# HƯỚNG DẪN CÀI ĐẶT HỆ THỐNG QUẢN LÝ KHO VẬT TƯ

## 1. Giới thiệu
Hệ thống quản lý kho vật tư hỗ trợ quản lý thông tin
vật tư, nhập kho, xuất kho và thống kê tồn kho.

## 2. Môi trường cài đặt
- Hệ điều hành: Windows 10 hoặc Windows 11.
- Docker Desktop.
- Git.
- Trình duyệt Chrome hoặc Cốc Cốc.

## 3. Tải mã nguồn
Mở Git Bash và thực hiện lệnh:

    git clone -b do-an-2-full https://github.com/LeeHong-debug/-n-2.git ERP-Management

Di chuyển vào thư mục dự án:

    cd ERP-Management

## 4. Cấu hình hệ thống
- Khởi động Docker Desktop.
- Tạo file .env từ file .env.example nếu chưa có.
- Cấu hình kết nối cơ sở dữ liệu theo dự án.

## 5. Khởi chạy hệ thống
Tại thư mục chứa file Docker Compose, thực hiện:

    docker compose up -d --build

Kiểm tra trạng thái các container:

    docker compose ps

## 6. Truy cập hệ thống
- Mở trình duyệt web.
- Truy cập localhost theo cổng web được ánh xạ
  trong Docker Desktop.
- Đăng nhập bằng tài khoản kiểm thử.
- Kiểm tra các chức năng của hệ thống.

## 7. Dừng hệ thống
Thực hiện lệnh:

    docker compose down
