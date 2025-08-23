📝 Todo App (Spring Boot + MySQL + Thymeleaf + Bootstrap)

A simple Task Management Application built with Spring Boot, Spring Data JPA, Thymeleaf, and Bootstrap.
This app lets users create, toggle (mark completed), and delete tasks.

🚀 Features

✅ Create a new task

✅ View all tasks

✅ Mark tasks as completed/incomplete

✅ Delete tasks

✅ Persistent storage with MySQL

🛠️ Tech Stack

Backend: Spring Boot (MVC, JPA, Hibernate)

Frontend: Thymeleaf + Bootstrap 5

Database: MySQL

Build Tool: Maven

Java Version: 17+
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------
Application.properties 
spring.application.name=todoapp

spring.datasource.url=jdbc:mysql://localhost:3306/todoapp
spring.datasource.username=root
spring.datasource.password=1234
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

Project structure

src/main/java/com/app/todoapp
│── controller/TaskController.java   # Handles HTTP requests
│── model/Task.java                  # Entity class
│── repository/TaskRepository.java   # JPA repository
│── service/TaskService.java         # Business logic
│
src/main/resources
│── templates/tasks.html             # Thymeleaf template
│── application.properties           # Configuration
