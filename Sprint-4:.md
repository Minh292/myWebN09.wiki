# ORM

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
    __tablename__ = 'patients'  # Tên bảng trong cơ sở dữ liệu
    
    # Các cột trong bảng patients
    patient_id = db.Column(db.Integer, primary_key=True)  # Khoá chính
    name = db.Column(db.String(100), nullable=False)  # Tên bệnh nhân
    birth_date = db.Column(db.Date, nullable=False)  # Ngày sinh
    medical_history = db.Column(db.Text, nullable=True)  # Tiền sử bệnh lý (có thể null)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)  # Thời gian tạo bản ghi
    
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

