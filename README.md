Student Marks Management System

This project is a Spring Boot application developed in Java with MySQL as the database. It provides a backend system to manage student details and their subject-wise marks. The project follows a layered architecture with Controllers, DAO (service layer), Repositories, and Entities to ensure clean separation of responsibilities. The application is configured in application.properties to run on port 8081 and uses Hibernate (JPA) for database interactions.

🔹 Key Features

Add, update, fetch, and delete student details.

Add, update, fetch, and delete student marks.

RESTful API endpoints for easy integration with frontend or other services.

🔹 Tech Stack

Java – Core programming language.

Spring Boot – Framework for building and running the application.

Spring Data JPA / Hibernate – ORM for database management.

MySQL – Relational database to store students and marks.

Maven – Dependency management and build tool.

🔹 Main Components

Entities:

Marks.java – stores marks for subjects like English, Hindi, Telugu, Maths, Science, and Social.

Students.java – represents student details such as name, class, section, email, password, and parents’ names.

Repositories:

MarksRepository and StudentRepository extend JpaRepository to provide database operations without boilerplate code.

DAO Layer:

MarksDao manages operations related to marks.

StudentDao manages operations related to students.

Controllers:

MarksController provides endpoints for marks management: /addmarks, /getbymark/{id}, /allmarks, /marksdelete/{id}, and /updatemark.

StudentController provides endpoints for student management: /insert, /getbyid/{id}, /getall, /delete/{id}, and /update.

This project delivers a Student Marks Management backend system using modern Java technologies. It can serve as a foundation for larger applications by adding features like authentication, reporting, or frontend integration.
