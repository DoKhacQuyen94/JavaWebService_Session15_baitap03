### Phân tích: Tại sao ứng dụng chưa bảo mật bị lộ dữ liệu?
Khi thiếu `spring-boot-starter-security`:
1. **Thiếu Filter Chain:** Không có "người gác cổng" để ngăn chặn các request.
2. **Thiếu cơ chế xác thực:** Không có `UserDetailsService` để quản lý danh tính người dùng.
3. **Mô hình mở:** Spring Boot mặc định cho phép mọi request đi thẳng tới Controller.