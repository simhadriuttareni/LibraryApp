
# 📚 LibraryApp

A Spring Boot REST API for managing a Library System.  
This project demonstrates **Controller-Service-Repository architecture**, CRUD operations, and integration with tools like **Swagger** and **Postman** for testing.

---

## 🚀 Features
- Add new books 📖
- Get all books / get book by ID 🔍
- Update book details ✏️
- Delete books ❌
- RESTful API design
- Swagger UI for API testing
- Maven-based project structure

---

## 🛠 Tech Stack
- **Java 17+**
- **Spring Boot 3**
- **Spring Web**
- **Spring Data JPA**
- **H2 Database / PostgreSQL (configurable)**
- **Swagger (springdoc-openapi)**

---

## 📂 Project Structure
```

LibraryApp/
├── src/main/java/com/simhadri/libraryapp
│   ├── Controller/BookController.java
│   ├── Service/BookService.java
│   ├── Repository/BookRepository.java
│   ├── Model/Book.java
│   └── LibraryappApplication.java
├── src/main/resources
│   └── application.properties
├── pom.xml
└── README.md

```

---

## ⚡ API Endpoints

### Base URL
```

[http://localhost:8080/api/books](http://localhost:8080/api/books)

````

### Endpoints
| Method | Endpoint        | Description          |
|--------|----------------|----------------------|
| GET    | `/`            | Get all books        |
| GET    | `/{id}`        | Get book by ID       |
| POST   | `/`            | Add a new book       |
| PUT    | `/{id}`        | Update book by ID    |
| DELETE | `/{id}`        | Delete book by ID    |

---

## 🔗 Example JSON
```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "publishedYear": 2008
}
````

---

## 🧪 Testing

* **Swagger UI**:
  Run the app and open
  [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

* **Postman**:
  Import endpoints and test with JSON requests.

---

## 📦 Setup & Run

1. Clone repo:

   ```bash
   git clone https://github.com/simhadriuttareni/LibraryApp.git
   cd LibraryApp
   ```

2. Run app:

   ```bash
   mvn spring-boot:run
   ```

3. Open API in browser:

   ```
   http://localhost:8080/swagger-ui.html
   ```

---

## 👨‍💻 Author

**Simhadri Uttareni**
Java Backend Developer | Spring Boot | REST APIs | SQL
