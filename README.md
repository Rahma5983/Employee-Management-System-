# Employee Management System (Spring Boot)

A RESTful backend service for managing employee records, built with **Spring Boot**, **Spring Data JPA**, **Maven**, and **MySQL**.

## Tech Stack
- **Java** (JDK 17+ / 21)
- **Spring Boot 3.x** (Spring Web, Spring Data JPA)
- **Hibernate ORM**
- **MySQL**
- **Maven** (Eclipse IDE / PowerShell)

## Project Structure
```text
src/main/java/com/rahma/ems/
├── EmsApplication.java
├── controller/EmployeeController.java
├── model/Employee.java
├── repository/EmployeeRepository.java
└── service/EmployeeService.java
Database SetupOpen MySQL and create the database:SQLCREATE DATABASE ems_db;
Update src/main/resources/application.properties:Propertiesspring.datasource.url=jdbc:mysql://localhost:3306/ems_db
spring.datasource.username=rahma
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
Running the ApplicationEclipse: Run EmsApplication.java as a Java Application.PowerShell:PowerShellmvn spring-boot:run
The server starts on http://localhost:8080.API EndpointsMethodEndpointDescriptionGET/api/employeesFetch all employeesGET/api/employees/{id}Fetch a single employee by IDPOST/api/employeesCreate a new employeePUT/api/employees/{id}Update an existing employeeDELETE/api/employees/{id}Delete an employee by IDSample POST /api/employees Request{
  "name": "Aarav Sharma",
  "email": "aarav@example.com",
  "department": "Engineering",
  "salary": 65000
}
AuthorRahma Naqui — @rahma5983
