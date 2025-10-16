# Sprint Review

+ Review user stories of Sprint on 22 August 2025

OK

# The 2nd Sprint Tasks:
## User Story 1: 
Mục tiêu là hiểu cú pháp cơ bản của PHP và cách sử dụng nó trong việc viết mã PHP động và hiệu quả.
+ Các điểm chính được đề cập:

- Thẻ PHP: Mã PHP được đặt trong thẻ <?php ?> và <?= ?> cho cú pháp echo ngắn.

- Biến: Biến trong PHP bắt đầu bằng ký hiệu $, theo sau là tên biến.

- Câu lệnh & Dấu chấm phẩy: Câu lệnh PHP kết thúc bằng dấu chấm phẩy (;), báo hiệu kết thúc một lệnh.

- Kiểu dữ liệu: PHP hỗ trợ nhiều kiểu dữ liệu, bao gồm chuỗi, số nguyên, boolean, mảng và đối tượng.

- Cấu trúc điều khiển: Câu lệnh if-else, vòng lặp (for, while, foreach) và câu lệnh switch cũng đã được thảo luận.

- Hàm: Hàm được định nghĩa bằng từ khóa function, theo sau là tên và dấu ngoặc đơn cho tham số.

```
<?php
$say = "hello";

```

Example:

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class testController extends Controller
{
    public function index(){

        $nguyet = "Nguyen say Hello";
        echo $nguyet;
    return view('testView');
    }
    
}
```

+ Kết quả đánh giá: Câu chuyện người dùng đã được hoàn thành thành công. Tất cả các yếu tố chính của cú pháp PHP đều được hiểu rõ ràng, bao gồm biến, toán tử, vòng lặp và cấu trúc điều khiển.
Cú pháp php


## User Story 2:
php programming control
Mục tiêu của câu chuyện người dùng này là khám phá cách PHP quản lý luồng chương trình, bao gồm các vòng lặp, câu lệnh điều kiện và điều khiển hàm.
+ Các điểm chính được đề cập:

- Câu lệnh If: Được sử dụng để thực thi mã dựa trên điều kiện.

- Câu lệnh Switch Case: Một cấu trúc điều khiển cho phép phân nhánh nhiều hướng.

- Vòng lặp: Các vòng lặp như for, while và foreach được khám phá để thực hiện các tác vụ lặp lại.

- Break & Continue: Các từ khóa này cho phép kiểm soát luồng vòng lặp, với break thoát khỏi vòng lặp và continue chuyển sang lần lặp tiếp theo.

- Lệnh gọi hàm: Các hàm được thảo luận như một phương pháp chia nhỏ mã thành các phần có thể sử dụng lại, với câu lệnh return được sử dụng để xuất giá trị.

+ Kết quả đánh giá: Bài tập đã hoàn thành thành công. Tất cả các khái niệm liên quan đến cấu trúc điều khiển trong PHP đã được đề cập một cách hiệu quả và hiểu biết về cách quản lý luồng điều khiển trong PHP đã được chứng minh.

```
<?php

$age = 20;

if ($age >= 18) {
    echo "Bạn đủ tuổi trưởng thành!";
} else {
    echo "Bạn chưa đủ tuổi trưởng thành.";
}
?>
```


## User Story 3:

Methods
Bài viết này tập trung vào việc tìm hiểu các phương thức PHP, vốn rất cần thiết cho việc cấu trúc và tổ chức mã, đặc biệt là trong lập trình hướng đối tượng.

+ Các điểm chính được đề cập:

- Định nghĩa phương thức: Phương thức là các hàm được định nghĩa bên trong các lớp trong PHP và được sử dụng để định nghĩa hành vi cho các đối tượng.

- Phương thức công khai, riêng tư và được bảo vệ: PHP hỗ trợ các bộ điều chỉnh truy cập khác nhau cho các phương thức, cho phép hạn chế hoặc công khai chức năng.

- Phương thức tĩnh: Các phương thức thuộc về chính lớp đó, chứ không phải thuộc về các thể hiện của lớp.

- Hàm xây dựng và Hàm hủy: Các phương thức đặc biệt để khởi tạo và dọn dẹp các đối tượng (__construct, __destruct).

_ Gọi phương thức: Các phương thức được gọi bằng cách sử dụng tên đối tượng hoặc tên lớp, tùy thuộc vào việc chúng là thể hiện hay phương thức tĩnh.

+ Kết quả đánh giá: Bài viết này đã hoàn thành thành công. Khái niệm về phương thức, bao gồm bộ điều chỉnh truy cập và phương thức tĩnh, đã được hiểu rõ.

```
<?php
class Calculator {
    
    public function add($a, $b) {
        return $a + $b;
    }

    public function subtract($a, $b) {
        return $a - $b;
    }
}

$calc = new Calculator();

// Gọi phương thức add
echo "Kết quả cộng: " . $calc->add(5, 3) . "<br>";  

// Gọi phương thức subtract
echo "Kết quả trừ: " . $calc->subtract(5, 3);  // 
?>
```

## User Story 4: 

Php in Web App Development
Câu chuyện người dùng này nhấn mạnh vai trò của PHP trong bối cảnh rộng hơn của việc phát triển ứng dụng web.

+ Các điểm chính được đề cập:

- Tạo nội dung động: PHP được sử dụng rộng rãi để tạo các trang web động bằng cách nhúng mã PHP vào HTML.

- Tương tác cơ sở dữ liệu: PHP hoạt động liền mạch với MySQL (hoặc các cơ sở dữ liệu khác) cho các hoạt động CRUD (Tạo, Đọc, Cập nhật, Xóa).

- Phiên và Cookie: PHP xử lý các phiên và cookie của người dùng, những yếu tố cần thiết để duy trì trạng thái trên các yêu cầu trang.

- Xử lý biểu mẫu: PHP được sử dụng để xử lý dữ liệu biểu mẫu được gửi qua phương thức GET hoặc POST, bao gồm xác thực và lưu vào cơ sở dữ liệu.

- Bảo mật: PHP bao gồm các hàm tích hợp cho bảo mật, chẳng hạn như lọc đầu vào, bảo vệ chống lại tấn công SQL injection và sử dụng các câu lệnh đã chuẩn bị.

- Các framework: Các công cụ như Laravel giúp việc phát triển PHP hiệu quả hơn nữa bằng cách cung cấp các tính năng như định tuyến, phần mềm trung gian và ORM (Eloquent).

+ Kết quả đánh giá: Câu chuyện người dùng này đã hoàn thành thành công. Vai trò của PHP trong phát triển web đã được hiểu rõ, bao gồm khả năng tạo các trang động, tương tác với cơ sở dữ liệu và quản lý phiên.
```
<?php

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    $email = $_POST['email'];

    if (empty($name) || empty($email)) {
        echo "Tên và email là bắt buộc!";
    } else {
        echo "Chào " . $name . "! Email của bạn là: " . $email;
    }
}
?>

<!-- Form HTML -->
<form method="post" action="<?php echo $_SERVER['PHP_SELF'];?>">
    Tên: <input type="text" name="name"><br>
    Email: <input type="text" name="email"><br>
    <input type="submit">
</form>

```


# Test Environment
![alt](https://github.com/Minh292/myWebN09/blob/main/images/IMG_9991.png)

![alt](https://github.com/Minh292/myWebN09/blob/main/images/IMG_9992.png)

![alt](https://github.com/Minh292/myWebN09/blob/main/images/IMG_9993.png)


![alt](https://github.com/Minh292/myWebN09/blob/main/images/IMG_9994.png)


# Shrint Meeting 3: ‹ Module & Revien>

Hệ thống quản lý cá nhân
- đối tượng: bệnh nhân
             Bác sĩ
             Hệ thống blockchain
             Quản trị viên

##  User Strong 5: Route
+Route Introduction
Điều khiển / định tuyến bộ điều khiển (Contreller) thực hiện gửi dữ liệu ( Model) ra bộ hiển thị (view)

+ Khái niệm:
- Controller là nơi xử lý logic giữa Route và View (hoặc Model).
- Nhận request từ người dùng → xử lý → trả về response (HTML, JSON…).
- Theo chuẩn OOP, Controller nên gọn, chia nhỏ logic ra các lớp Service nếu cần.

+ Luồng cơ bản:
Route → Controller → Model → View

+Minh họa controller đặc sắc:

Chức năng: Bệnh nhân cấp quyền truy cập hồ sơ y tế cho bác sĩ

```

namespace App\Http\Controllers;

use App\Models\MedicalRecord;
use App\Models\Permission;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class PermissionController extends Controller
{
    public function grantAccess(Request $request)
    {
        $request->validate([
            'record_id' => 'required|exists:medical_records,id',
            'doctor_id' => 'required|exists:users,id',
        ]);

        // Kiểm tra xem hồ sơ này có thuộc về bệnh nhân đang đăng nhập không
        $record = MedicalRecord::where('id', $request->record_id)
                               ->where('user_id', Auth::id())
                               ->firstOrFail();

        // Tạo quyền truy cập mới
        Permission::create([
            'medical_record_id' => $record->id,
            'user_id'           => $request->doctor_id,
            'permission_level'  => 'read', // có thể mở rộng thành 'write', 'full',...
            'granted_at'        => now(),
        ]);

        return redirect()->back()->with('success', 'Đã cấp quyền cho bác sĩ.');
    }
}

```


## User Story 6 : View
+ Khái niệm

View là phần giao diện người dùng — nơi hiển thị dữ liệu đã xử lý từ controller.

Trong Laravel, view được viết bằng Blade Template (có cú pháp mở rộng từ HTML + PHP).

+ Cấu trúc thư mục

/resources/views/
Ví dụ: resources/views/medical/index.blade.php

+ Hiển thị dữ liệu từ controller

Ví dụ controller:

```

return view('medical.index', ['records' => $records]);

```

View nhận được biến $records và hiển thị:

```

<h1>Hồ sơ y tế của bạn</h1>

@foreach($records as $record)
    <div>
        <p>Ngày tạo: {{ $record->created_at }}</p>
        <p>Hash IPFS: {{ $record->ipfs_hash }}</p>
    </div>
@endforeach

```

+ Tái sử dụng layout

Laravel hỗ trợ layout (master page):

```

<!-- layout.blade.php -->
<html>
  <body>
    <header>@yield('header')</header>
    <main>@yield('content')</main>
  </body>
</html>
<!-- index.blade.php -->
@extends('layout')

@section('header')
    <h2>Xin chào, {{ Auth::user()->name }}</h2>
@endsection

@section('content')
    <p>Danh sách hồ sơ y tế</p>
    <!-- Hiển thị hồ sơ -->
@endsection

```

+Giao tiếp Ajax (nâng cao)

Kết hợp Vue.js hoặc jQuery để làm view động hơn (hiện đại hơn):

```

<button onclick="loadData()">Xem hồ sơ</button>
<div id="result"></div>

<script>
function loadData() {
    fetch('/api/medical-records')
        .then(res => res.json())
        .then(data => {
            document.getElementById('result').innerText = JSON.stringify(data);
        });
}
</script>

```

+ Form gửi dữ liệu (POST)

```

<form method="POST" action="{{ route('medical.store') }}">
    @csrf
    <label>IPFS Hash:</label>
    <input name="ipfs_hash" />
    <button type="submit">Lưu</button>
</form>
```

## User Story 8: Model ( database ) 
In software design, a Model refers to the data structure that represents the data you are working with in your application. It's a blueprint of the data entities that your application will interact with, and it usually maps to a table in a database (in a relational database). The Model encapsulates the business logic and data validation associated with the data.

 + Example for your health system: A Patient model could represent a person who has health data, with attributes such as patient_id, name, birth_date, medical_history, etc.

Model (Patient Model)

```
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime

# Khởi tạo đối tượng SQLAlchemy
db = SQLAlchemy()

class Patient(db.Model):
    __tablename__ = 'patients'  # Tên bảng trong cơ sở dữ liệu
    
    # Các cột trong bảng patients
    patient_id = db.Column(db.Integer, primary_key=True)  # Khoá chính
    name = db.Column(db.String(100), nullable=False)  # Tên bệnh nhân
    birth_date = db.Column(db.Date, nullable=False)  # Ngày sinh
    medical_history = db.Column(db.Text, nullable=True)  # Tiền sử bệnh lý (có thể null)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)  # Thời gian tạo bản ghi
    
    # Phương thức hiển thị chuỗi đại diện
    def __repr__(self):
        return f"<Patient {[self.name](http://self.name/)}>"
    
    # Phương thức khởi tạo (Constructor)
    def __init__(self, name, birth_date, medical_history=None):
        [self.name](http://self.name/) = name
        self.birth_date = birth_date
        self.medical_history = medical_history

```
![alt](https://github.com/Minh292/myWebN09/blob/main/images/1209.png)



## User Story 9: ORM 
ORM is a programming technique that allows developers to interact with a relational database using object-oriented programming (OOP) principles. Instead of writing raw SQL queries, developers can work with Python classes and objects, and the ORM library will handle the conversion to SQL under the hood.

Popular ORM libraries: In Python, SQLAlchemy is a commonly used ORM tool for managing database interactions.

 + Example for your system: When working with a Patient model, instead of writing SQL queries like SELECT * FROM patients, you can use the ORM to work with objects like patient.query.all().

class ( Model)- Table (Database) Mapping
### code 
```
php artisan key : generate
php artisan migrate
php artisan db: seed 
```
1. Patient Model
```
php artisan key: generate
```
2. patient_table
+ up
+ down
```
php artisan make:migration create_patients_table
```
3. cho dữ liệu vào trong DatabaseSeeder
tiếp đến
```
php artisan db:seed
```

![alt](https://github.com/Minh292/myWebN09/blob/main/images/129.png)

## User Story 10: CRUD 
CRUD operations are the basic functions for interacting with data in a database:

 + Create: Insert new records into the database.

 + Read: Retrieve records from the database.

 + Update: Modify existing records in the database.

 + Delete: Remove records from the database.

In the context of your health management system, CRUD operations would handle tasks like adding new patients, viewing patient data, updating records, and deleting old data (e.g., when a patient's record is no longer needed).

 + Example Code for a Health Management System using ORM (SQLAlchemy)
Let’s say you’re using Flask for the backend and SQLAlchemy as the ORM. Here's an example of how you might structure the code for the Patient model and CRUD operations.
CRUD Operations (Using ORM)

Create
```
def create_patient(name, birth_date, medical_history=None):
    new_patient = Patient(name=name, birth_date=birth_date, medical_history=medical_history)
    db.session.add(new_patient)
    db.session.commit()
    return new_patient
```
Read (Retrieve All Patients)
```
def get_all_patients():
    return Patient.query.all()
Read (Retrieve a Single Patient by ID)
def get_patient_by_id(patient_id):
    return Patient.query.get(patient_id)
```
Update (Modify Patient Data)
```
def update_patient(patient_id, name=None, birth_date=None, medical_history=None):
    patient = Patient.query.get(patient_id)
    if patient:
        if name:
            [patient.name](http://patient.name/) = name
        if birth_date:
            patient.birth_date = birth_date
        if medical_history:
            patient.medical_history = medical_history
        db.session.commit()
    return patient
```
Delete (Remove a Patient)
```
def delete_patient(patient_id):
    patient = Patient.query.get(patient_id)
    if patient:
        db.session.delete(patient)
        db.session.commit()
    return patient
```



## User Story 14:
1. Khái niệm
API GET được dùng để lấy dữ liệu từ server mà không làm thay đổi dữ liệu gốc. Trong Laravel, GET thường được sử dụng để hiển thị danh sách, chi tiết bản ghi hoặc gọi dữ liệu từ dịch vụ ngoài như Aiven API.

```
use Illuminate\Support\Facades\Http;

class AivenController extends Controller
{
    public function getServices()
    {
        $response = Http::withToken(env('AIVEN_API_TOKEN'))
            ->get('https://api.aiven.io/v1/project/' . env('AIVEN_DEFAULT_PROJECT') . '/services');

        $data = $response->json();
        return response()->json($data);
    }
}
```
Route:
```
Route::get('/aiven/services', [AivenController::class, 'getServices']);
```

2.Test API
Mục đích:

Kiểm tra và xác nhận các API hoạt động đúng, trả về dữ liệu chính xác, và đảm bảo tính ổn định của hệ thống.
Việc test API giúp phát hiện lỗi sớm trước khi tích hợp vào frontend hoặc deploy.

+ Thunder Client (Visual Studio Code)

Là extension gọn nhẹ tích hợp ngay trong VS Code.

Cho phép gửi yêu cầu GET, POST, PUT, DELETE trực tiếp trong môi trường code.

Thuận tiện cho lập trình viên khi phát triển Laravel API mà không cần mở phần mềm ngoài.


+ Postman

Là công cụ chuyên nghiệp, mạnh mẽ hơn để quản lý, test và tự động hóa API.

Hỗ trợ lưu collections, chạy nhiều request cùng lúc và tạo test script.


+Talend API Tester

Là tiện ích mở rộng của Chrome (hoặc ứng dụng desktop).

Dễ sử dụng, trực quan, phù hợp khi chỉ cần kiểm tra nhanh phản hồi API.


# ORM
