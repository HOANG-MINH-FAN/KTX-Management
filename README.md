# 🏠 QUẢN LÝ KÝ TÚC XÁ

Website quản lý ký túc xá sinh viên.

## 1. Công nghệ sử dụng

- Java
- Spring Boot
- MySQL
- Thymeleaf
- Maven

---

## 2. Lấy code về máy lần đầu

Mở Terminal tại thư mục muốn lưu project:

```bash
git clone https://github.com/USERNAME/KTX-Management.git
```

Sau đó mở thư mục project:

```bash
cd KTX-Management
```

---

## 3. Cài Database

### Bước 1
Mở **MySQL Workbench** và đăng nhập vào MySQL.

### Bước 2
Mở file:

```text
dormitory_db.sql
```

Sau đó chạy toàn bộ file để tạo Database.

### Bước 3
Mở file:

```text
src/main/resources/application.properties
```

Kiểm tra thông tin MySQL:

```properties
spring.datasource.username=root
spring.datasource.password=
```

- `username` thường là `root`.
- `password` phải nhập **mật khẩu MySQL của máy mình**.
- Mỗi thành viên có thể có mật khẩu MySQL khác nhau.


> ⚠️ Chỉ sửa mật khẩu trên máy của mình. Không push mật khẩu cá nhân lên GitHub.

---

## 4. Chạy Website

Mở Terminal trong thư mục project và chạy:

```bash
.\mvnw.cmd spring-boot:run
```

Nếu chạy thành công, mở trình duyệt:

```text
http://localhost:2026
```

---

## 5. Khi bắt đầu code

**Luôn lấy code mới nhất trước:**

```bash
git pull origin main
```

Sau đó mới bắt đầu code.

---

## 6. Khi code xong

### Bước 1: Kiểm tra code

Chạy thử website và đảm bảo không bị lỗi.

### Bước 2: Đưa code lên GitHub

```bash
git add .
```

```bash
git commit -m "Mô tả nội dung đã thay đổi"
```
```bash
git pull origin main --rebase
```

```bash
git push origin main
```

---

## 7. Lưu ý
- ⚠️ Không tự ý sửa file `dormitory_db.sql`. Nếu cần thay đổi Database, phải thống nhất với cả nhóm trước.
- Không code khi chưa `git pull`.
- Không tự ý xóa hoặc sửa code của thành viên khác.
- Code xong phải chạy thử trước khi `git push`.
- Nếu Git báo **conflict**, không tự ý xóa phần code của người khác.
- Không push mật khẩu MySQL cá nhân lên GitHub.
- Khi commit nên ghi rõ nội dung đã thay đổi.

---


## 8. Các thư mục chính

```text
src/main/java/com/dormitory/
│
├── config/                 → Cấu hình ứng dụng
├── controller/             → Xử lý yêu cầu từ người dùng
├── entity/                 → Các lớp đối tượng dữ liệu
│   └── enums/              → Các kiểu dữ liệu liệt kê
├── repository/             → Truy vấn và làm việc với Database
├── security/               → Xác thực, đăng nhập và phân quyền
├── service/                → Xử lý nghiệp vụ hệ thống
│   └── impl/                → Triển khai các nghiệp vụ
├── fee/                    → Xử lý các chức năng liên quan đến phí
│
└── exchange/               → Chức năng trao đổi đồ
    ├── controller/         → Xử lý yêu cầu trao đổi
    ├── dto/                → Đối tượng truyền dữ liệu
    ├── entity/             → Các đối tượng dữ liệu trao đổi
    ├── repository/         → Truy vấn dữ liệu trao đổi
    └── service/            → Xử lý nghiệp vụ trao đổi
        └── impl/            → Triển khai nghiệp vụ trao đổi


src/main/resources/
│
├── templates/              → Các trang giao diện HTML
│   ├── admin/              → Giao diện quản trị viên
│   ├── student/            → Giao diện sinh viên
│   ├── exchange/           → Giao diện trao đổi đồ
│   ├── maintenance/        → Giao diện bảo trì
│   ├── notifications/      → Giao diện thông báo
│   └── layout/             → Bố cục giao diện dùng chung
│
└── static/
    ├── css/                → Các tệp định dạng giao diện
    ├── js/                 → Các tệp JavaScript
    └── images/             → Hình ảnh và tài nguyên


Các tệp quan trọng:
│
├── dormitory_db.sql        → Cơ sở dữ liệu quản lý ký túc xá
├── exchangedata.sql        → Dữ liệu chức năng trao đổi đồ
└── pom.xml                 → Cấu hình Maven và thư viện dự án
```


## ⭐ Quy tắc đơn giản

**Pull → Code → Test → Commit → Pull → Push**
