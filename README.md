# Bookstore Application

## 1. Giới thiệu
Website Bookstore được xây dựng bằng PHP và MySQL.

## 2. Công nghệ sử dụng
- PHP
- MySQL
- HTML, CSS, JavaScript
- Apache
- Git và GitHub

## 3. Hướng dẫn chạy Local
1. Cài đặt WAMP hoặc XAMPP.
2. Khởi động Apache và MySQL.
3. Đặt thư mục bookstore vào thư mục www hoặc htdocs.
4. Truy cập phpMyAdmin.
5. Tạo database và import file SQL của dự án.
6. Cấu hình kết nối database trong source PHP.
7. Truy cập: http://localhost/bookstore

## 4. Git Workflow
- Repository: de03
- Main branch: main
- Feature branch: feature/add-users
- Sử dụng Pull Request để merge code vào main.

## 5. Deploy
1. Đăng ký hosting hỗ trợ PHP và MySQL.
2. Tạo database trên hosting.
3. Import dữ liệu SQL.
4. Upload source code lên hosting.
5. Cập nhật cấu hình kết nối database.
6. Truy cập website bằng tên miền hosting.

## 6. CI/CD
Sử dụng GitHub Actions để kiểm tra mã nguồn và tự động deploy khi có thay đổi trên nhánh main.