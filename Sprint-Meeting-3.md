# Chương 2: Laravel Cơ Bản – Routing, Controllers, Views, Migration, Eloquent ORM  

## **User Story 4: Route**

---

## 2.1 Routes

### Khái niệm

**Routing** là quá trình ánh xạ **HTTP request** (ví dụ: GET, POST, PUT, DELETE) tới đoạn **code xử lý** tương ứng trong ứng dụng.

Laravel cung cấp cơ chế routing mạnh mẽ, giúp lập trình viên định nghĩa rõ ràng luồng xử lý request.

---

### Các file định nghĩa route

| File | Mục đích |
|------|-----------|
| `web.php` | Dành cho **giao diện web** (có session, CSRF protection) |
| `api.php` | Dành cho **API** (stateless, thường dùng cho mobile/app) |

---

### Ví dụ cơ bản

```php
// Route cơ bản
Route::get('/', function () {
    return "Xin chào Laravel!";
});

// Route trả về View
Route::get('/user', function () {
    return view('user');
});
```
Route trong ứng dụng Web

• thiết lập đường dẫn để bộ điều khiển (Controller) lấy, và
hoặc xử lý và hoặc gửi dữ liệu (Model) ra bộ hiển thị (View)

• thiết lập đường dẫn để thực hiện yêu cầu từ bộ hiển thị View (tương tác/dữ liệu người
dùng) để bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh
nghiệp.

Code
```
Route::get('/listMusic', 'App\Http\Controllers\MusicController@listMusic');
```

Demo

<img width="500" height="125" alt="{1EE5FBBE-64D3-4EFC-B5C0-78E0A39845E5}" src="https://github.com/user-attachments/assets/50aa8bde-2d31-47e7-8e24-fba8a1812944" />


---

## **User Story 5: Controllers**

### 2.2 Controllers

#### Định nghĩa & Vai trò

**Controller (Bộ điều khiển)** là lớp trung gian giữa **HTTP Request** và **Response**.  
Nó thực hiện các nhiệm vụ chính sau:

- Nhận dữ liệu từ **Router** (URL, tham số, form,…).  
- Gọi **Model/Service** để xử lý logic (truy vấn DB, nghiệp vụ, xác thực,…).  
- Trả về **Response**: có thể là *View (HTML)*, *JSON*, *Redirect*, hoặc *File*.

#### Nguyên tắc: Controller nên **mảnh mai (thin)**:
Không viết trực tiếp HTML trong Controller.  
Không chứa quá nhiều nghiệp vụ phức tạp (nên tách qua **Service** hoặc **Form Request**).

---

#### Ví dụ Controller

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;

class UserController extends Controller {
    public function getUser($id) {
        $user = User::find($id);
        return view('user.profile', ['user' => $user]);
    }
}
```
## **User Story 6: View**

### View (Giao diện hiển thị)

#### Khái niệm

**View** là tệp giao diện được viết bằng **Blade Template Engine** (`.blade.php`).  
Nó chứa **HTML** kết hợp với cú pháp **Blade** để hiển thị dữ liệu mà **Controller** truyền sang.

---

#### Nguyên tắc

- View **không truy vấn cơ sở dữ liệu (DB)**.  
- Chỉ **nhận dữ liệu và render giao diện**.  
- Không chứa logic nghiệp vụ phức tạp.

---

#### Luồng xử lý chuẩn: Browser → Router → Controller → (Model/Service) → View → HTML
trả về.


#### Ví dụ về View (resources/views/user/profile.blade.php):
```
<!DOCTYPE html>
<html>
<head><title>Thông tin người dùng</title></head>
<body>
 <h1>Xin chào {{ $user->name }}</h1>
</body>
</html>
```
---

### **2.3 Database Migration**

• Migration: quản lý cấu trúc CSDL bằng code (tạo bảng, thêm cột...).

• Seeder: sinh dữ liệu mẫu (user, product...).

• Các lệnh Artisan:

php artisan migrate # chạy tất cả migration

php artisan db:seed # thêm dữ liệu mẫu

php artisan migrate:refresh # reset lại DB và migrate

#### **Ví dụ Migration**
```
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
### **2.4 Eloquent ORM**

• Eloquent: ORM trong Laravel, ánh xạ mỗi bảng DB thành một Model.

• Tạo model bằng Artisan:

php artisan make:model Course

#### **Ví dụ thao tác Eloquent:**
```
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

#### **Tóm tắt**

• Routing: điều hướng request tới controller hoặc view.

• Controller: xử lý logic nghiệp vụ.

• View (Blade): hiển thị giao diện động.

• Migration: quản lý cấu trúc CSDL.

• Eloquent ORM: thao tác với CSDL bằng cú pháp PHP.

#### **Review**

<img width="500" height="155" alt="{7FCA0C48-7C91-4806-9814-16CE06B75578}" src="https://github.com/user-attachments/assets/aed77a48-5533-4cb6-90e9-ba1e7193c39a" />


