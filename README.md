Student Management System

A simple and user-friendly Student Management System developed using Angular. This application helps manage student records with features to add, view, search, edit, and delete student details.

Project Overview

The Student Management System provides a dashboard to display the total number of registered students and a student management page to perform CRUD operations.
                  
Technologies Used

Angular

TypeScript

HTML5

CSS3

Node.js

Angular CLI

  Features

Dashboard: Displays the total number of registered students.

Add Student: Register new students with their details.

View Students: Display student records in a table.

Search Student: Search by name, email, or course.

Edit Student: Update existing student information.

Delete Student: Remove student records with confirmation.

Form Validation: Validates name, email, and age.

Empty State: Displays a message when no matching students are found.

 Student Details

Each student record contains:

Student ID

Full Name

Email

Course

Age

   Installation and Setup

1. Clone the repository

git clone https://github.com/thatisaikiran41-lgtm/Student-Management-System.git

2. Navigate to the project folder

cd Student-Management-System

3. Install dependencies

npm install

4. Run the application

ng serve -o

5. Open in browser

http://localhost:4200

  Data Storage

Currently, student records are stored in an in-memory Angular service. Data will reset when the browser is refreshed.

  Future Enhancements

Integrate Spring Boot backend.

Connect to a database.

Implement user authentication.

Add permanent student data storage.

