# Chương 1: Giới thiệu về PHP và Laravel

## 1.1 Giới thiệu PHP
- **PHP (Hypertext Preprocessor)** là ngôn ngữ lập trình server-side.
- **Công dụng**: Tạo web động, hiển thị nội dung, kết nối dữ liệu.
- **Đặc điểm**: Dễ học, có cộng đồng hỗ trợ lớn, là nền tảng của nhiều ứng dụng web.

## 1.2 Cú pháp PHP
- **Đóng/mở thẻ**:
```php 
`<?php // code ?>`
```
- **In ra màn hình**:
```php
`<?php echo "Hello World"; ?>`
```
- **Comment**:
```php
`//` hoặc `#` cho comment 1 dòng.
`/* */` cho comment nhiều dòng.
```
- **Kiểu dữ liệu cơ bản**:
    - `Integer`: `42`
    - `Float`: `3.14`
    - `String`: `"Hello"`
    - `Boolean`: `true`/`false`
    - `Array`:
```php
`$colors = array("red", "blue", "green");`
```

## 1.3 Cấu trúc điều khiển
- **Toán tử logic**: `&&`, `||`, `!`, ...
- **Câu điều kiện**:
    ```php
    $t = 14;
    if ($t == 14) {
        echo "Have a good day!";
    } elseif ($t < 20) {
        echo "Have a good day!";
    } else {
        echo "Have a good night!";
    }
    ```
- **Vòng lặp**:
    - `for`:
        ```php
        for ($i = 0; $i < 5; $i++) {
            echo $i;
        }
        ```
    - `while`:
        ```php
        $i = 0;
        while ($i < 5) {
            echo $i;
            $i++;
        }
        ```
    - `do...while`:
        ```php
        $i = 0;
        do {
            echo $i;
            $i++;
        } while ($i < 5);
        ```
    - `foreach`:
        ```php
        $colors = array("red", "green", "blue");
        foreach ($colors as $c) {
            echo $c;
        }
        ```
- **Switch...Case**:
    ```php
    $day = "thu hai";
    switch ($day) {
        case "thu hai":
            echo "Hôm nay là đầu tuần.";
            break;
        case "thu ba":
            echo "Hôm nay là thứ 3.";
            break;
        default:
            echo "Không rõ ngày.";
    }
    ```

## 1.4 Hàm trong PHP
- Hàm giúp tái sử dụng code và chia nhỏ chương trình.
    ```php
    function sayHello($name) {
        return "Xin chào, " . $name;
    }
    echo sayHello("Thái");
    echo sayHello("Huy");
    ```

## 1.5 Vai trò của PHP
- Xử lý nghiệp vụ phía server.
- Sinh nội dung động.
- Xác thực và phân quyền người dùng (login, register, CRUD).
- Kết nối và thao tác với cơ sở dữ liệu.
- Tích hợp với HTML, CSS, JavaScript, framework frontend.

## 1.6 Laravel
- **Laravel** là framework mã nguồn mở hoạt động theo mô hình **MVC (Model – View – Controller)**.
- **Tính năng nổi bật**:
    - Eloquent ORM: làm việc với CSDL trực quan.
    - Blade Template: tạo giao diện động.
    - Artisan CLI: công cụ dòng lệnh hỗ trợ phát triển.
    - Routing: quản lý URL.
    - Middleware: xử lý request/response trung gian.
    - Authentication & Authorization tích hợp sẵn.
    - Migration: quản lý thay đổi cấu trúc CSDL.
    - Bảo mật: chống XSS, CSRF...

## 1.7 Cài đặt môi trường phát triển Laravel
1. **Cài đặt PHP (>= 8.0)**:
    - Link tải: [https://windows.php.net/download/](https://windows.php.net/download/)
    - Thêm `C:\php` vào PATH.
    - Kiểm tra: `php -v`
2. **Cài đặt Composer**:
    - Link tải: [https://getcomposer.org/download/](https://getcomposer.org/download/)
    - Thêm vào PATH.
    - Kiểm tra: `composer --version`

## 1.8 Cấu trúc dự án Laravel
- **App**: chứa logic chính (Http, Models, Providers).
- **Bootstrap**: khởi động & tối ưu hiệu năng.
- **Config**: cấu hình ứng dụng.
- **Database**: migrations, seeders, factories.
- **Public**: index.php, assets (CSS, JS, hình ảnh).
- **Resources**: Blade template, CSS, JS.
- **Routes**: định nghĩa route (web, api, console).
- **Storage**: chứa logs, cache, file upload.
- **Tests**: chứa test case (`php artisan test`).
- **Vendor**: thư viện từ Composer.

## Phân tích Project Framework
- **PHP**: xử lý nghiệp vụ phía server.
- **Laravel**: mang lại bộ công cụ tổ chức code khoa học.
- **Hoạt động theo mô hình MVC**:
    - **Model**: quản lý & tương tác với CSDL.
    - **View**: giao diện người dùng (Blade).
    - **Controller**: điều phối dữ liệu giữa Model & View.
- **Lợi ích**:
    - Cấu trúc rõ ràng, dễ bảo trì và mở rộng.
    - Bảo mật cao.
    - Tăng tốc độ phát triển nhờ công cụ tích hợp sẵn.