Nguyên nhân là ứng dụng hiện tại chưa tích hợp Spring Security. Trong một ứng dụng Spring Boot thông thường, khi 
không có dependency:
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
thì Spring Boot sẽ:
1. Khởi tạo DispatcherServlet.
2. Mapping các request đến Controller tương ứng.
3. Trả dữ liệu trực tiếp cho client.
Nguyên nhân gốc rễ
Do project chưa thêm Spring Security nên:
1. Không có SecurityFilterChain.
2. Không có cơ chế Authentication.
3. Không có UserDetailsService.
4. Không có kiểm tra quyền truy cập.