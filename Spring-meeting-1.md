# Chương 1: Giới thiệu về PHP và Laravel – Khóa Coursera (Khóa 1)

## KHÓA HỌC: Laravel Framework and PHP – Coursera
### MODULE 1

---

## 1.1 Giới thiệu PHP

**PHP** (Hypertext Preprocessor) là **ngôn ngữ lập trình server-side**:
* Dùng để tạo **web động**: hiển thị nội dung, kết nối dữ liệu.
* **Dễ học**, có cộng đồng hỗ trợ lớn.
* Là **xương sống** của nhiều ứng dụng web.

---

## 1.2 Cú pháp PHP

* **Đóng/mở thẻ**:
    ```php
    <?php
       // code PHP
    ?>
    ```
* **In ra màn hình**:
    ```php
    <?php
    echo "Hello World";
    ?>
    ```
* **Comment**:
    ```php
    <?php
    // comment 1 dòng
    # comment 1 dòng
    /* * comment 
     * nhiều dòng 
     */
    ?>
    ```
* **Kiểu dữ liệu cơ bản**:
    * **Integer**: `42`
    * **Float**: `3.14`
    * **String**: `"Hello"`
    * **Boolean**: `true`/`false`
    * **Array**:
        ```php
        $colors = array("red", "blue", "green");
        // hoặc cú pháp ngắn
        $colors = ["red", "blue", "green"]; 
        ```

---

## 1.3 Cấu trúc điều khiển

* **Toán tử logic**: `&&` (AND), `||` (OR), `!` (NOT), ...

* **Câu điều kiện (`if...elseif...else`)**:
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

* **Vòng lặp**:
    * **For**:
        ```php
        for ($i = 0; $i < 5; $i++) {
            echo $i;
        }
        ```
    * **While**:
        ```php
        $i = 0;
        while ($i < 5) {
            echo $i;
            $i++;
        }
        ```
    * **Do...While**:
        ```php
        $i = 0;
        do {
            echo $i;
            $i++;
        } while ($i < 5);
        ```
    * **Foreach** (dùng cho mảng):
        ```php
        $colors = array("red", "green", "blue");
        foreach ($colors as $c) {
            echo $c . "\n"; // In từng phần tử trên dòng mới
        }
        ```

* **Switch...Case**:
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

---

## 1.4 Hàm trong PHP

Hàm giúp **tái sử dụng code** và **chia nhỏ chương trình**.
```php
function sayHello($name) {
   return "Xin chào, " . $name;
}

echo sayHello("Thái") . "\n";
echo sayHello("Huy") . "\n";
```
## 1.5 Vai trò của PHP

* Xử lý **nghiệp vụ phía server**.
* Sinh **nội dung động**.
* **Xác thực và phân quyền** người dùng (login, register, CRUD).
* **Kết nối và thao tác với cơ sở dữ liệu**.
* **Tích hợp** với HTML, CSS, JavaScript, framework frontend.