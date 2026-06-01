1. Sự khác biệt giữa CSRF trong Web truyền thống và REST API
#### Web Application (Session-Based)
Trong ứng dụng web truyền thống:
- Người dùng đăng nhập thông qua form login.
- Server tạo Session và lưu thông tin xác thực.
- Trình duyệt tự động gửi Cookie Session trong mọi request.
- Hacker có thể lợi dụng việc trình duyệt tự động gửi Cookie để thực hiện các yêu cầu trái phép thay mặt người dùng.

2. Tại sao không nên vô hiệu hóa CSRF một cách mù quáng?
Việc tắt CSRF trên toàn bộ ứng dụng web truyền thống có thể gây ra lỗ hổng nghiêm trọng.
Ví dụ: http.csrf(csrf -> csrf.disable());
Nếu ứng dụng:
* Dùng Session Authentication
* Dùng Cookie Authentication
* Có Form Login
thì kẻ tấn công có thể:
1. Dụ người dùng truy cập website độc hại.
2. Website gửi request POST/PUT/DELETE đến ứng dụng.
3. Trình duyệt tự động gửi Session Cookie.
4. Server chấp nhận request vì không còn CSRF Protection.
Hậu quả:
* Chuyển tiền trái phép.
* Đổi mật khẩu tài khoản.
* Xóa dữ liệu.
* Thay đổi thông tin cá nhân.