# 📚 Library Management System (REST API)

A backend REST API for managing a library's books, built with **Java, Spring Boot and MySQL**. This is my first Spring Boot project, built as part of my learn-by-doing journey toward a Java backend developer role.

## 🛠️ Tech Stack

- Java
- Spring Boot
- Spring Data JPA (Hibernate)
- MySQL
- Maven

## 🏗️ Project Structure

```
com.library_management
├── LibraryManagementApplication.java
├── controller   → BookController   (REST endpoints)
├── service      → BookService      (business logic)
├── repository   → BookRepository   (database access)
└── entity       → Book             (maps to the books table)
```

**Request flow:** Client → Controller → Service → Repository → MySQL

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/books` | Get all books |
| GET | `/api/books/{id}` | Get a book by ID |
| POST | `/api/books` | Add a new book |
| DELETE | `/api/books/{id}` | Delete a book |

### Sample POST request body

```json
{
  "title": "Clean Code",
  "isbn": "9780132350884",
  "publisher": "Prentice Hall",
  "publicationYear": 2008,
  "totalCopies": 5,
  "availableCopies": 5,
  "categoryId": 1
}
```

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/ZS-zeeshan/library-management.git
   cd library-management
   ```

2. **Create the MySQL database**
   ```sql
   CREATE DATABASE [your_database_name];
   ```

3. **Configure `src/main/resources/application.properties`**
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/[your_database_name]
   spring.datasource.username=root
   spring.datasource.password=YOUR_PASSWORD
   spring.jpa.hibernate.ddl-auto=update
   ```

4. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```
   (On Windows PowerShell: `.\mvnw spring-boot:run`)

5. The API runs at `http://localhost:8080/api/books`

## 📖 What I Learned

- Layered architecture (Controller, Service, Repository)
- Spring Data JPA and entity mapping with MySQL
- Building REST APIs with Spring Boot
- Dependency Injection using constructor injection
- How Spring Boot auto-configuration works

## 🚧 Upcoming Improvements

- [ ] Global exception handling (proper 404 responses)
- [ ] Input validation
- [ ] DTOs instead of exposing entities
- [ ] Update (PUT) endpoint
- [ ] Category entity with a `@ManyToOne` relationship
- [ ] Member and borrowing features

## 📸 Screenshots

[Add your Postman screenshots here]

## 👤 Author

**Zeeshan**
- GitHub: [@ZS-zeeshan](https://github.com/ZS-zeeshan)
- LinkedIn: [add your profile link]