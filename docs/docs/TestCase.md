# TÀI LIỆU KIỂM THỬ HỆ THỐNG QUẢN LÝ KHO VẬT TƯ

## 1. Thông tin chung
- Dự án: Hệ thống quản lý kho vật tư
- Người thực hiện: Lê Thị Hồng
- Phương pháp: Kiểm thử thủ công
- Kỹ thuật: Kiểm thử hộp đen

## 2. Mục tiêu
Kiểm tra tính đúng đắn của các chức năng và phát hiện
các lỗi trong quá trình sử dụng hệ thống.

## 3. Danh sách Test Case

| Mã TC | Chức năng | Bước thực hiện | Dữ liệu | Kết quả mong đợi |
|---|---|---|---|---|
| TC01 | Đăng nhập | Nhập tài khoản và nhấn đăng nhập | Tài khoản hợp lệ | Đăng nhập thành công |
| TC02 | Đăng nhập | Nhập sai mật khẩu | Mật khẩu sai | Hiển thị thông báo lỗi |
| TC03 | Quản lý vật tư | Thêm vật tư mới và lưu | VT001 chưa tồn tại | Thêm thành công |
| TC04 | Quản lý vật tư | Thêm vật tư trùng mã | VT001 đã tồn tại | Không cho phép thêm |
| TC05 | Nhập kho | Lập và xác nhận phiếu nhập | Số lượng 10 | Tồn kho tăng 10 |
| TC06 | Nhập kho | Nhập số lượng âm và lưu | -5 | Từ chối lưu |
| TC07 | Xuất kho | Lập và xác nhận phiếu xuất | Tồn 20, xuất 5 | Tồn kho còn 15 |
| TC08 | Xuất kho | Xuất vượt số lượng tồn | Tồn 10, xuất 15 | Không cho phép xuất |
| TC09 | Thống kê tồn kho | Tra cứu vật tư | VT001 tồn 20 | Hiển thị tồn kho 20 |
| TC10 | Thống kê tồn kho | Tìm mã không tồn tại | VT999 chưa tồn tại | Không có kết quả |

## 4. Tiêu chí đánh giá
- Pass: Kết quả thực tế đúng với kết quả mong đợi.
- Fail: Kết quả thực tế khác kết quả mong đợi.
- Not Run: Chưa thực hiện kiểm thử.

## 5. Trạng thái
Các trường hợp kiểm thử đang chờ thực hiện và ghi nhận
kết quả thực tế.
