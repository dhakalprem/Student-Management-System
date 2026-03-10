## 🎓💻 Student Management System – Windows Forms Desktop Application with C# 

A Student Management System is a desktop application used to manage student records, courses, and academic data in schools or colleges.

It is developed using:

C#

Windows Forms

.NET

SQL Server

The system allows administrators to add, update, delete, and view student information easily.

## 1️⃣ Purpose of Student Management System

The system helps manage:

Student records

Course information

Student enrollment

Attendance

Results and grades

Example student record:

Student ID: 101
Name: Rahul Sharma
Course: Computer Science
Semester: 3
Phone: 9876543210

## 2️⃣ Main Modules of the System

1. Student Management

Stores student information.

Fields:

Student ID
Name
Gender
Date of Birth
Phone
Address
Course

Example:

Name: Amit Kumar
Course: BCA
Phone: 9876543210

2. Course Management

Stores course details.

Fields:

Course ID
Course Name
Duration
Fees

Example:

Course: BCA
Duration: 3 Years
Fees: ₹50,000

3. Enrollment Module

Tracks which student is enrolled in which course.

Example:

Student: Rahul
Course: BCA
Semester: 2

4. Attendance Module

Tracks daily attendance.

Example:

Student: Amit
Date: 10-03-2026
Status: Present

5. Result Management

Stores exam marks and grades.

Example:

Student: Rahul
Subject: Programming
Marks: 85
Grade: A

## 3️⃣ System Architecture

The application follows 3-layer architecture.

Presentation Layer
(Windows Forms UI)

        ↓

Business Logic Layer
(C# Classes)

        ↓

Data Access Layer
(ADO.NET)

        ↓

Database
(SQL Server)

## 4️⃣ Project Folder Structure

Example project structure:

StudentManagementSystem
│
├── Forms
│   ├── LoginForm.cs
│   ├── StudentForm.cs
│   ├── CourseForm.cs
│   ├── EnrollmentForm.cs
│   └── ResultForm.cs
│
├── Models
│   ├── Student.cs
│   ├── Course.cs
│   ├── Enrollment.cs
│
├── Database
│   └── DbConnection.cs
│
└── Program.cs

## 5️⃣ Database Design

Students Table
Students
---------
StudentId
Name
Gender
DOB
Phone
Address
CourseId

Courses Table
Courses
---------
CourseId
CourseName
Duration
Fees

Enrollments Table

Enrollments
-------------
EnrollmentId
StudentId
CourseId
Semester

Results Table

Results
--------
ResultId
StudentId
Subject
Marks
Grade

## 6️⃣ ER Diagram

Courses
   |
   | (1)
   |
   |------< Students

Students
   |
   | (1)
   |
   |------< Enrollments

Students
   |
   | (1)
   |
   |------< Results

Meaning:

One course → many students

One student → many results

One student → many enrollments

## 7️⃣ Database Connection Example (C#)

Example using ADO.NET:

using System.Data.SqlClient;

string connectionString =
"Server=localhost;Database=StudentDB;Trusted_Connection=True;";

SqlConnection con = new SqlConnection(connectionString);

con.Open();

MessageBox.Show("Database Connected");

con.Close();

## 8️⃣ Insert Student Example

string query = "INSERT INTO Students(Name,Phone,Address) VALUES(@name,@phone,@address)";

SqlCommand cmd = new SqlCommand(query, con);

cmd.Parameters.AddWithValue("@name", txtName.Text);
cmd.Parameters.AddWithValue("@phone", txtPhone.Text);
cmd.Parameters.AddWithValue("@address", txtAddress.Text);

con.Open();
cmd.ExecuteNonQuery();
con.Close();

## 9️⃣ Display Student List

string query = "SELECT * FROM Students";

SqlCommand cmd = new SqlCommand(query, con);

con.Open();

SqlDataReader reader = cmd.ExecuteReader();

while(reader.Read())
{
    Console.WriteLine(reader["Name"]);
}

con.Close();

## 🔟 Example Workflow

Admin logs in
      ↓
Add course details
      ↓
Register students
      ↓
Enroll students in courses
      ↓
Record attendance and marks
      ↓
Generate student reports

## 1️⃣1️⃣ System Features

✔ Student registration
✔ Course management
✔ Enrollment tracking
✔ Attendance management
✔ Result management
✔ Student reports

## 1️⃣2️⃣ Real-World Usage

Student Management Systems are used in:

Schools

Colleges

Universities

Training institutes

## ✅ In simple terms

A Student Management System using C# Windows Forms is a desktop application used to manage student data, courses, attendance, and results using a SQL Server database.