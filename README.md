# Order Management REST API

![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue)
![Docker](https://img.shields.io/badge/Docker-28.3-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Overview

A Spring Boot REST API for order management, covering users, products, orders, and order items. Built with Java 17, Spring Boot 3.2.5, and PostgreSQL 16, it follows a clean layered architecture (Controller-Service-Repository) with a focus on data integrity, validation, and clear error handling.

## Key Features

- **User Management**: CRUD operations with unique username/email checks and audit timestamps
- **Product Management**: Inventory tracking with validation on name, description, price, and stock
- **Order Processing**: Order creation with atomic stock deduction and subtotal calculation
- **Business Rules**: Duplicate order prevention, cancellation restrictions on delivered orders
- **Standardized Responses**: Consistent `ApiResponse<T>` wrapper across all endpoints
- **Validation**: DTOs with Jakarta Bean Validation (`@Valid`, field constraints)
- **Transactional Integrity**: `@Transactional` for write operations, `@Transactional(readOnly = true)` for reads
- **Error Handling**: Custom exceptions mapped to appropriate HTTP status codes
- **Logging**: SLF4J logging throughout
- **Database Integrity**: Foreign keys, unique constraints, and CHECK constraints at the SQL level
- **Pagination & Search**: Spring Data `Pageable` support with name/price filters
- **Containerized**: Docker and Docker Compose setup included

## Tech Stack

- **Backend**: Java 17, Spring Boot 3.2.5, Spring Data JPA
- **Database**: PostgreSQL 16
- **Validation**: Jakarta Bean Validation
- **Logging**: SLF4J with Logback
- **Build Tool**: Maven
- **Containerization**: Docker, Docker Compose

## Getting Started

### Prerequisites

- Java 17
- Maven
- PostgreSQL 16 (optional if using Docker)
- Docker (optional)

### Installation (Without Docker)

1. Clone the repository:
```bash
   git clone https://github.com/Xthaaa/Order-Management-API.git
   cd Order-Management-API
```

2. Create the database:
```sql
   CREATE DATABASE ordermgt;
```

3. Update `src/main/resources/application.properties`:
```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/ordermgt
   spring.datasource.username=postgres
   spring.datasource.password=your-password
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

4. Run the application:
```bash
   mvn clean install
   mvn spring-boot:run
```
   API available at `http://localhost:8080/api/v1/`.

5. Run `init.sql` to set up tables and seed data, if provided.

### Installation (With Docker)

1. Clone the repository:
```bash
   git clone https://github.com/Xthaaa/Order-Management-API.git
   cd Order-Management-API
```

2. Build and run:
```bash
   mvn clean install
   docker-compose up --build
```
   API available at `http://localhost:8080/api/v1/`, PostgreSQL at `localhost:5432`.

3. Stop containers:
```bash
   docker-compose down -v
```
   The `-v` flag also removes the database volume.

### API Usage Example

#### Create a User
- **Endpoint**: `POST /api/v1/users`
- **Request**:
```json
  {
      "username": "astha",
      "email": "astha@example.com",
      "fullName": "Astha Anjali",
      "status": "ACTIVE"
  }
```
- **Response** (201 Created):
```json
  {
      "success": true,
      "message": "User created successfully",
      "data": {
          "id": 1,
          "username": "astha",
          "email": "astha@example.com",
          "fullName": "Astha Anjali",
          "status": "ACTIVE",
          "createdAt": "2026-05-01T10:00:00",
          "updatedAt": "2026-05-01T10:00:00"
      },
      "metadata": {}
  }
```

### Running Tests

Manual testing was done via Postman for all endpoints.

## Project Structure
