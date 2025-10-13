---

## 1.6 Laravel

**Laravel** là **framework mã nguồn mở** hoạt động theo mô hình **MVC (Model – View – Controller)**.

### Tính năng nổi bật:

* **Eloquent ORM**: làm việc với CSDL trực quan (Object-Relational Mapping).
* **Blade Template**: tạo giao diện động và dễ dàng.
* **Artisan CLI**: công cụ dòng lệnh hỗ trợ phát triển nhanh chóng.
* **Routing**: quản lý định tuyến URL (URL management).
* **Middleware**: xử lý request/response trung gian (ví dụ: kiểm tra xác thực).
* **Authentication & Authorization** tích hợp sẵn.
* **Migration**: quản lý thay đổi cấu trúc CSDL theo thời gian.
* **Bảo mật**: chống XSS, CSRF và nhiều lỗ hổng khác.

---

## 1.7 Cài đặt môi trường phát triển Laravel

Để phát triển với Laravel, bạn cần cài đặt **PHP** và **Composer**.

1.  **Cài đặt PHP (>= 8.0)**:
    * Link tải: `https://windows.php.net/download/`
    * Thêm `C:\php` (hoặc thư mục cài đặt) vào **PATH**.
    * Kiểm tra:
        ```bash
        php -v
        ```

2.  **Cài đặt Composer**:
    * Link tải: `https://getcomposer.org/download/`
    * Thêm vào **PATH** (thường trình cài đặt sẽ tự động làm).
    * Kiểm tra:
        ```bash
        composer --version
        ```

---

## 1.8 Cấu trúc dự án Laravel

### Phân tích Project Framework

Trong dự án thực tế:
* **PHP**: xử lý nghiệp vụ phía server.
* **Laravel**: cung cấp bộ công cụ tổ chức code khoa học.

### Hoạt động theo mô hình MVC:

* **Model**: Quản lý & tương tác với CSDL (**Eloquent Models**).
* **View**: Giao diện người dùng (**Blade Template**).
* **Controller**: Điều phối request, xử lý nghiệp vụ, truyền dữ liệu giữa Model & View.

### Lợi ích của Laravel:

* Cấu trúc rõ ràng, dễ **bảo trì** và **mở rộng**.
* **Bảo mật** cao.
* Tăng tốc độ phát triển nhờ công cụ tích hợp sẵn.

---

## 1.8 (Chi tiết) Cấu trúc code Laravel

* `app/`: Chứa mã nguồn chính của ứng dụng.
    * `Http/`: Chứa các **controller**, **middleware** và các lớp liên quan đến HTTP request.
    * `Models/`: Chứa các mô hình dữ liệu **Eloquent**.
    * `Console/`: Chứa các lệnh **Artisan** tuỳ chỉnh.
* `bootstrap/`: Chứa các tệp cần thiết để khởi động ứng dụng (ví dụ: `app.php`).
* `config/`: Chứa các tệp cấu hình của ứng dụng (CSDL, email, session...).
* `database/`: Chứa các tài nguyên CSDL.
    * `migrations/`: Quản lý thay đổi cấu trúc CSDL (tạo, sửa bảng).
    * `factories/`: Chứa các factory để tạo dữ liệu giả lập.
    * `seeders/`: Quản lý việc tạo dữ liệu mẫu cho CSDL.
* `public/`: **Thư mục công khai**. Tệp **`index.php`** là điểm vào của ứng dụng.
* `resources/`: Chứa các tệp tài nguyên front-end.
    * `views/`: Chứa các tệp **Blade template**.
    * `lang/`: Chứa các tệp ngôn ngữ cho ứng dụng.
    * `sass/`, `js/`: Chứa các tệp nguồn cho CSS (Sass) và JavaScript.
* `routes/`: Chứa các tệp định nghĩa routes (định tuyến URL) (`web.php`, `api.php`).
* `storage/`: Chứa các tệp tạm thời như logs, cache, và tệp tải lên của người dùng.
* `tests/`: Chứa các tệp kiểm thử ứng dụng.
* `vendor/`: Thư mục này chứa tất cả các thư viện được cài đặt qua **Composer**.