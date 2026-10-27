## 1. Kiến thức nền

`Postman / Vue.js (người dùng)` --> `Spring Boot (Java) (API đã viết)` --> `PostgreSQL (lưu dữ liệu)`

| Thao tác | Lệnh HTTP | Ghi chú | 
| :--- | :--- | :--- | 
| **C**reate (thêm) | `POST` | |
| **R**ead (xem) | `GET` | |
| **U**pdate (sửa) | `PUT` | | 
| **D**elete (xóa) | `DELETE` | | 

## 2. Công cụ đã cài

| Công cụ | Ghi chú | 
| :--- | :--- | 
| **JDK 17** (Eclipse Temurin) | |
| **IntelliJ IDEA** | | 
| **Git** | | 
| **PostgreSQL + pgAdmin** | | 
| **Postman** | | 

## 3. Các bước đã làm

### Bước 1: Cài PostgreSQL và tạo database

1. Port mặc định `5432`.
2. Mật khẩu cho user postgres: `123456`.
3. **Databases** > **Create** > **Database**, `demo_db`.

### Bước 2: Nối project với database

`src/main/resources/application.properties`:

```properties
spring.application.name=phoneshop
server.port=8080
spring.datasource.url=jdbc:postgresql://localhost:5432/demo_db
spring.datasource.username=postgres
spring.datasource.password=123456
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

```

### Bước 3: Chạy và test bằng Postman

1. Mở `PhoneshopApplication.java`, bấm nút **Run**, chờ log `Started PhoneshopApplication`.
2. Mở trình duyệt vào `http://localhost:8080/api/phones`, thấy `[]` là chạy thành công.
3. Trong **Postman**:
* `POST` http://localhost:8080/api/phones, phần **Body** chọn `raw`, định dạng `JSON`:
```json
{
  "name": "iPhone 15",
  "brand": "Apple",
  "price": 20000000,
  "stock": 10
}

```


* `GET` http://localhost:8080/api/phones để xem danh sách.
* `PUT` http://localhost:8080/api/phones/1 kèm Body mới để sửa.
* `DELETE` http://localhost:8080/api/phones/1 để xóa.



```

```