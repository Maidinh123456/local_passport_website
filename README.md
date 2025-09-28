## 3. local_passport_website
Run the server: node app.js
a. register
Bước 1: Mở 1 trình duyệt
Bước 2: gõ URL
`http://localhost:3000/register`
Bước 3: 
- Nhập: Username: `dinh`, Password: `12345`
- Nhấn Register
- Kết quả: Điều hướng sang trang login
- ![register test](./public/results/bai4_register.png)
Bước 4: open MongoDB Compass
Bước 5: select database passportAuth
Bước 5: select collection users
- Kết quả: Xuất hiện tài khoản mới đăng ký là dinh
- ![MongoDB register test](./public/results/bai4_users.png)

b. login
Bước 1: Nhập thông tin vào form đăng nhập
Username: `dinh`
Password: `12345`
Bước 2: Nhấn Login
- Kết quả: Điều hướng đến trang chủ với dòng thông báo Welcome dinh 
- ![login test](./public/results/bai4_login.png)
![login test](./public/results/bai4_giaodien.png)

c. logout
Bước 1: Nhấn Logout ở giao diện trang chủ
Kết quả: Điều hướng trở lại trang login
- ![logout test](./public/results/bai4_logout.png)


