1. UserDetailsService là thành phần chịu trách nhiệm tải thông tin người dùng từ nguồn dữ liệu (Database, LDAP, API, v.v.) để 
phục vụ quá trình xác thực.

2. Vai trò của PasswordEncoder
PasswordEncoder chịu trách nhiệm: Mã hóa mật khẩu
Khi đăng ký: String encodedPassword =
passwordEncoder.encode("password123");

3. Tại sao lưu Plain Text Password cực kỳ nguy hiểm?
Ví dụ database:
username      password
admin         admin123
librarian01   123456
user01        password

Nếu database bị lộ: Hacker đọc được ngay toàn bộ mật khẩu.
Hậu quả:
1. Chiếm tài khoản.
2. Truy cập trái phép hệ thống.
3. Đánh cắp dữ liệu.
4. Người dùng thường tái sử dụng mật khẩu cho email, ngân hàng, mạng xã hội.
Một vụ rò rỉ duy nhất có thể gây thiệt hại trên nhiều hệ thống.