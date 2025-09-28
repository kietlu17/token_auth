# Token Auth API

## Giới thiệu
Ứng dụng này minh họa xác thực người dùng bằng JWT (JSON Web Token) với ExpressJS và MongoDB.

## Cách sử dụng và test API

### 1. Khởi động server
```bash
npm install
node app.js
```
Server mặc định chạy ở cổng 3000.

### 2. Các endpoint chính
- **POST /auth/register**: Đăng ký tài khoản mới.
- **POST /auth/login**: Đăng nhập tài khoản, nhận về token.
- **GET /auth/profile**: Xem thông tin cá nhân (cần gửi token qua header Authorization).

### 3. Test API bằng Postman hoặc trình duyệt
- Đăng ký: Gửi POST tới `/auth/register` với `{ username, email, password }`.
- Đăng nhập: Gửi POST tới `/auth/login` với `{ email, password }` để nhận token.
- Xem profile: Gửi GET tới `/auth/profile` với header `Authorization: Bearer <token>`.

### 4. Hình ảnh minh họa
Các hình ảnh minh họa kết quả test API nằm trong thư mục `public/results`:

#### Đăng ký tài khoản
![register](public/results/register.png)

#### Đăng nhập
![login](public/results/login.png)

#### Xem profile
![profile](public/results/profile.png)
![user](public/results/user.png)
![session](public/results/session.png)

