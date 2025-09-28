# Token Auth API

## Giới thiệu
Đây là API xác thực người dùng sử dụng Node.js, Express, MongoDB và JWT. Bạn có thể kiểm thử các chức năng bằng Postman theo hướng dẫn dưới đây.

---
## Cài đặt
1. Clone hoặc tải về dự án.
2. Chạy lệnh cài đặt các package:
   ```powershell
   npm install
   ```
3. Đảm bảo MongoDB đang chạy ở địa chỉ `mongodb://127.0.0.1:27017/sessionAuth`.
4. Khởi động server:
   ```powershell
   node app.js
   ```

## 1. Đăng ký tài khoản
- **URL:** `POST http://localhost:3000/api/auth/register`
- **Body (JSON):**
  ```json
  {
    "username": "admin",
    "email": "abc@gmail.com",
    "password": "12345"
  }
  ```
- **Kết quả thành công:**
![User registered successfully!](img/1.png)
![MongoDB users](img/2.png)
  ```json
  { "message": "User registered successfully!" }
  ```
- **Lỗi:**
  - Email hoặc username đã tồn tại: trả về mã 500 và thông báo lỗi.
  ![username: \"admin\"](img/3.png)
  ![email: \"abc@gmail.com\"](img/4.png)

  - Thiếu trường dữ liệu: trả về mã 500 và thông báo lỗi.
  ![User validation failed : username, email](img/5.png)
---

## 2. Đăng nhập
- **URL:** `POST http://localhost:3000/api/auth/login`
- **Body (JSON):**
  ```json
  {
    "username": "admin",
    "email": "abc@gmail.com",
    "password": "12345"
  }
  ```
- **Kết quả thành công:**
![token](img/6.png)
  ```json
  { "token": "<jwt_token>" }
  ```
- **Lỗi:**
  - Email không tồn tại: `{ "error": "User not found" }`
![User not found](img/7.png)
  - Sai mật khẩu: `{ "error": "Invalid credentials" }`
![Invalid credentials](img/8.png)
---

## 3. Kiểm tra xác thực token
- **Thêm vào các request cần bảo vệ:** Header `Authorization: Bearer <jwt_token>`
![Authorization](img/9.png)
- **Lỗi:**
  - Chưa đăng nhập hoặc Không có token: `{ "error": "Access denied" }` (mã 401)
![Access denied](img/10.png)
  - Token tự tạo, token đã hết hạn hoặc token bị sửa `{ "error": "Invalid token" }`
![Invalid token](img/11.png)

---
## Tác Giả
Huỳnh Văn Quân