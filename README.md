# Todo Spring Boot API

A RESTful Todo List backend application built using Spring Boot.

## Technologies Used
- Java
- Spring Boot
- MySQL
- Spring Data JPA
- Postman

## API Endpoints

GET /todo  
POST /todo  
PUT /todo/{id}  
DELETE /todo/{id}

## Sample Request

POST /todo

{
 "title": "Day 1",
 "description": "Todo Project Completed",
 "completed": false
}

## How to Run

1. Clone the repository
2. Open the project in IntelliJ or VS Code
3. Configure MySQL in application.properties
4. Run the Spring Boot application
5. Test APIs using Postman
