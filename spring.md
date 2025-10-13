Chương 1 : Giới thiệu về PHP và Laravel – Khóa Coursera (Khóa 1)
KHÓA HỌC: [Laravel Framework and PHP – Coursera](https://www.coursera.org/learn/laravel-framework-and-php)
MODULE 1
1.1 Giới thiệu PHP
PHP (Hypertext Preprocessor) là ngôn ngữ lập trình server-side:
•	Dùng để tạo web động: hiển thị nội dung, kết nối dữ liệu.
•	Dễ học, có cộng đồng hỗ trợ lớn.
•	Là xương sống của nhiều ứng dụng web.
1.2 Cú pháp PHP
•	Đóng/mở thẻ:
<?php
   // code
?>
•	In ra màn hình:
<?php
echo "Hello World";
?>
•	Comment:
// comment 1 dòng
# comment 1 dòng
/* comment nhiều dòng */
•	Kiểu dữ liệu cơ bản:
o	Integer: 42
o	Float: 3.14
o	String: "Hello"
o	Boolean: true/false
o	Array:
$colors = array("red", "blue", "green");
1.3 Cấu trúc điều khiển
•	Toán tử logic: &&, ||, !, ...
•	Câu điều kiện:
$t = 14;

if ($t == 14) {
   echo "Have a good day!";
} elseif ($t < 20) {
   echo "Have a good day!";
} else {
   echo "Have a good night!";
}
•	Vòng lặp:
// For
for ($i = 0; $i < 5; $i++) {
    echo $i;
}

// While
$i = 0;
while ($i < 5) {
    echo $i;
    $i++;
}

// Do...While
$i = 0;
do {
    echo $i;
    $i++;
} while ($i < 5);

// Foreach
$colors = array("red", "green", "blue");
foreach ($colors as $c) {
    echo $c;
}
•	Switch...Case:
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
1.4 Hàm trong PHP
Hàm giúp tái sử dụng code và chia nhỏ chương trình.
function sayHello($name) {
   return "Xin chào, " . $name;
}

echo sayHello("Thái");
echo sayHello("Huy");
1.5 Vai trò của PHP
•	Xử lý nghiệp vụ phía server.
•	Sinh nội dung động.
•	Xác thực và phân quyền người dùng (login, register, CRUD).
•	Kết nối và thao tác với cơ sở dữ liệu.
•	Tích hợp với HTML, CSS, JavaScript, framework frontend.``