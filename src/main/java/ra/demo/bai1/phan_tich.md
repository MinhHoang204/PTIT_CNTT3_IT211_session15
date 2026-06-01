Nguyên nhân tài khoản `user` vẫn truy cập được `/admin/orders` là do cấu hình hiện tại chỉ kiểm tra người dùng đã
đăng nhập hay chưa, chứ không kiểm tra vai trò (role).
### Cấu hình hiện tại
```java
.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)

Nguyên nhân gốc rễ: Hệ thống chỉ thực hiện Authentication (xác thực) mà chưa thực hiện Authorization (phân quyền) đối với nhóm URL /admin/**.