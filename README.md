r managing personal expenses, built with Java Spring Boot and protected using JWT Authentication.

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Java 21 | Core language |
| Spring Boot 3.5 | Backend framework |
| Spring Security | Authentication and Authorization |
| Spring Data JPA | Database ORM |
| MySQL | Relational database |
| JWT | Stateless authentication |
| Maven | Build tool |
| Postman | API testing |

---

## Features

- User Registration and Login
- JWT-based Authentication
- Add, View and Delete Expenses
- Each user sees only their own expenses
- CORS enabled for frontend integration

---

## Project Structure
src/
├── controller/
│   ├── AuthController.java
│   └── ExpenseController.java
├── service/
│   ├── AuthService.java
│   └── ExpenseService.java
├── entity/
│   ├── User.java
│   └── Expense.java
├── repository/
│   ├── UserRepository.java
│   └── ExpenseRepository.java
├── config/
│   └── SecurityConfig.java
└── util/
└── JwtUtil.java

---

## Setup and Run Locally

### Prerequisites
- Java 21
- MySQL 8.0
- Maven

### Steps

1. Clone the repository
git clone https://github.com/Sewag-Antro-joe/expense-tracker.git
cd expense-tracker

2. Create MySQL database
CREATE DATABASE expense_tracker;

3. Configure application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false
spring.application.name=expense-tracker

4. Run the application
mvn spring-boot:run

Server starts at http://localhost:8080

---

## API Endpoints

### Auth

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | /auth/register | Register new user | No |
| POST | /auth/login | Login and get JWT token | No |

### Expenses

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /expenses | Get all expenses | Yes |
| POST | /expenses | Add new expense | Yes |
| DELETE | /expenses/{id} | Delete expense | Yes |

---

## Sample API Requests

### Register
POST /auth/register
Content-Type: application/json
{
"name": "John Doe",
"email": "john@example.com",
"password": "123456"
}

### Login
POST /auth/login
Content-Type: application/json
{
"email": "john@example.com",
"password": "123456"
}
Response:
{
"token": "eyJhbGci..."
}

### Add Expense
POST /expenses
Authorization: Bearer your_token_here
Content-Type: application/json
{
"title": "Lunch",
"category": "Food",
"amount": 250.00,
"date": "2026-05-30"
}

### Get All Expenses
GET /expenses
Authorization: Bearer your_token_here

### Delete Expense
DELETE /expenses/{id}
Authorization: Bearer your_token_here

---

## Future Improvements

- Password encryption with BCrypt
- Edit expense with PUT endpoint
- Filter expenses by category and date
- Pagination for expense list
- React frontend integration
- Deploy to AWS or Render

---

