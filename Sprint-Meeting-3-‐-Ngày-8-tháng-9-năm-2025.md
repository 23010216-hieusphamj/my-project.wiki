# Chương 2: Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM

## Product Backlog

---

### User Story 4: Route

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
---

##### 2.2 Controllers & Views

- **Controller**: Là nơi xử lý logic nghiệp vụ (lấy dữ liệu từ model, xác thực dữ liệu, thao tác với CSDL...). Tách biệt logic khỏi file route giúp code dễ bảo trì hơn.
- **View**: Là file giao diện hiển thị cho người dùng, được viết bằng HTML và Blade templating engine.

**Ví dụ về Controller:**
```php
class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}
```
**Ví dụ về View (tệp `resources/views/user/profile.blade.php`):**
```php
<!DOCTYPE html>
<html>
<head><title>Thông tin người dùng</title></head>
<body>
   <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
```
---
### 2.3 Database Migration
**Migration:** quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).
**Seeder:** sinh dữ liệu mẫu (user, product...).

**Một số lệnh Artisan hữu ích:**
```php
-   `php artisan migrate`: Chạy tất cả các migration chưa được thực thi.
-   `php artisan db:seed`: Thêm dữ liệu mẫu vào cơ sở dữ liệu.
-   `php artisan migrate:refresh`: Xóa toàn bộ cấu trúc DB hiện tại và chạy lại tất cả các migration.
```
**Ví dụ về Migration:**
```php
public function up() {
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamps();
    });
}

public function down() {
    Schema::dropIfExists('users');
}
```
---
### 2.4 Eloquent ORM
**Eloquent ORM:** ORM trong Laravel, ánh xạ mỗi bảng DB thành một Model.
**Để tạo một model, sử dụng lệnh Artisan:**
```bash
php artisan make:model Course
```
**Ví dụ về thao tác với Eloquent:**
```php
// Lấy tất cả bản ghi
$courses = Course::all();

// Tìm theo ID
$course = Course::find(1);

// Thêm bản ghi
Course::create(['name' => 'Laravel cơ bản']);

// Cập nhật
$course->update(['name' => 'Laravel nâng cao']);

// Xóa
$course->delete();
```
---
## Tóm tắt
-   **Routing:** Điều hướng các yêu cầu HTTP đến các Controller hoặc View tương ứng.
-   **Controller:** Xử lý logic nghiệp vụ, kết nối giữa View và Model.
-   **View (Blade):** Hiển thị giao diện động cho người dùng.
-   **Migration:** Quản lý cấu trúc cơ sở dữ liệu một cách có hệ thống.
-   **Eloquent ORM:** Thao tác với cơ sở dữ liệu bằng cú pháp PHP, giúp code dễ đọc và bảo trì hơn.