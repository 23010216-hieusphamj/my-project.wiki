# Chương 2: Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM

## Product Backlog

---

### User Story 1: Route

#### What it is

##### 2.1 Routes

- **Routing**: Là quá trình ánh xạ một HTTP request (GET, POST, etc.) tới một đoạn code xử lý cụ thể trong ứng dụng.
- **Các file định nghĩa route** trong Laravel:
    - `routes/web.php`: Dành cho các route giao diện web (có hỗ trợ session, CSRF protection).
    - `routes/api.php`: Dành cho các API endpoint (stateless, thường dùng cho mobile/app).
- **Vai trò của Route trong ứng dụng Web**:
    - Thiết lập đường dẫn (VD: `https://example.com/home`) để điều hướển request tới Controller. Controller sẽ xử lý và/hoặc lấy dữ liệu từ Model và gửi nó tới View để hiển thị.
    - Thiết lập đường dẫn để nhận các yêu cầu từ phía người dùng trên View (như form submit). Controller sẽ nhận, xử lý dữ liệu và thực hiện các logic nghiệp vụ.

**Ví dụ:**

```php
// Route cơ bản, trả về trực tiếp một chuỗi
Route::get('/', function () {
    return "Xin chào Laravel!";
});

// Route trả về một View (trang giao diện)
Route::get('/user', function () {
    return view('user');
});
```