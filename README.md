# Fruit Stock Management API (H2)

A lightweight RESTful API built with **Spring Boot** and **Spring Data JPA** to manage fruit inventory in a greengrocer store. It uses an in-memory **H2 database** for rapid development and testing, implements input validation, centralized error handling, automated endpoint tests, and includes a multi-stage **Dockerfile** for containerized deployment.

---

## Features

- **Full CRUD Operations**: Create, read, update, and delete fruit inventory records.
- **Layered MVC Architecture**: Clear separation of concerns across controllers, services, repositories, and data models.
- **DTO Pattern**: Keeps database entities isolated from API consumers using Java Records (`FruitRequestDto` and `FruitResponseDto`).
- **Bean Validation**: Ensures incoming data integrity with annotations like `@NotBlank`, `@NotNull`, and `@Positive`.
- **Global Exception Handling**: Centralized controller advice returning consistent, meaningful HTTP error responses (e.g., `400 Bad Request`, `404 Not Found`).
- **Automated Testing**: Integration tests powered by `MockMvc` to verify endpoint contracts, status codes, and validation behavior.
- **Production-Ready Docker Image**: Optimized multi-stage build keeping the final runtime image lightweight and secure.

---

## Tech Stack

- **Language:** Java 21 (LTS)
- **Framework:** Spring Boot 3.x
- **Persistence:** Spring Data JPA / Hibernate
- **Database:** H2 Database (in-memory)
- **Validation:** Jakarta Bean Validation (`spring-boot-starter-validation`)
- **Testing:** JUnit 5, Spring Boot Test, MockMvc
- **Build Tool:** Maven (with Maven Wrapper)
- **Containerization:** Docker (Multi-stage build)

---

## Project Structure

```text
src/main/java/cat/itacademy/s04/t01/fruitapih2/
├── controllers/       # Exposes REST endpoints (FruitController)
├── dto/               # Input/Output DTO records (FruitRequestDto, FruitResponseDto)
├── exception/         # Custom exceptions & GlobalExceptionHandler
├── model/             # JPA entity (Fruit)
├── repository/        # Spring Data JPA repository interface (FruitRepository)
└── services/          # Business logic (FruitService, FruitServiceImpl)
```

---

## API Endpoints & Examples

Base URL: `http://localhost:8080/fruits`

| Method | Endpoint | Description | Success Code |
| :--- | :--- | :--- | :--- |
| **POST** | `/fruits` | Register a new fruit | `201 Created` |
| **GET** | `/fruits` | Retrieve all registered fruits | `200 OK` |
| **GET** | `/fruits/{id}` | Retrieve details of a specific fruit | `200 OK` |
| **PUT** | `/fruits/{id}` | Update an existing fruit's name or weight | `200 OK` |
| **DELETE** | `/fruits/{id}` | Remove a fruit by ID | `204 No Content` |

---

### Request & Response Samples

#### 1. Register a new fruit
**Request:**
`POST /fruits`
```json
{
  "name": "Banana",
  "weightInKg": 12
}
```

**Response (`201 Created`):**
```json
{
  "id": 1,
  "name": "Banana",
  "weightInKg": 12
}
```

#### 2. Get all fruits
**Request:**
`GET /fruits`

**Response (`200 OK`):**
```json
[
  {
    "id": 1,
    "name": "Banana",
    "weightInKg": 12
  },
  {
    "id": 2,
    "name": "Green Apple",
    "weightInKg": 25
  }
]
```

#### 3. Validation Error Handling
If mandatory fields are missing or invalid (e.g., negative weight or empty name):

**Request:**
`POST /fruits`
```json
{
  "name": "",
  "weightInKg": -3
}
```

**Response (`400 Bad Request`):**
```json
{
  "status": 400,
  "message": "Validation failed",
  "details": {
    "name": "name is required",
    "weightInKg": "weight in kg must be positive"
  }
}
```

#### 4. Resource Not Found
When querying, updating, or deleting a non-existent ID (e.g., `GET /fruits/99`):

**Response (`404 Not Found`):**
```json
{
  "status": 404,
  "message": "Fruit with id 99 not found"
}
```

---

## Automated Tests

The application includes automated endpoint tests using **Spring Boot Test** and **MockMvc**. These tests simulate real HTTP requests to verify:

- Correct HTTP response statuses (`201`, `200`, `204`, `400`, `404`).
- Payload validation constraints on creation and updates.
- Centralized exception handler responses for missing resources and malformed bodies.
- Database consistency across create, update, and delete actions.

To run the test suite:

```bash
# On Linux/macOS
./mvnw test

# On Windows
.\mvnw.cmd test
```

---

## Docker Deployment

The project features a **multi-stage Dockerfile** designed to keep image sizes minimal and build processes repeatable:

1. **Build Stage (`maven:3.9-eclipse-temurin-21`):** Copies project definitions and source code, caches Maven dependencies, and compiles the executable `.jar`.
2. **Runtime Stage (`eclipse-temurin:21-jre-alpine`):** Copies only the compiled `.jar` artifact into a slim Alpine-based JRE environment, leaving build tools and temporary files behind.

### Build and Run with Docker

1. **Build the container image:**
   ```bash
   docker build -t fruit-api-h2 .
   ```

2. **Run the container:**
   ```bash
   docker run -p 8080:8080 fruit-api-h2
   ```

The application will be accessible at `http://localhost:8080/fruits`.

---

## Running the Application Locally

### Prerequisites
- **Java 21** or later installed
- Git (optional)

### Steps

1. Clone or open the project directory:
   ```bash
   cd fruit-api-h2
   ```

2. Start the application with Maven:
   ```bash
   # On Linux / macOS
   ./mvnw spring-boot:run

   # On Windows
   .\mvnw.cmd spring-boot:run
   ```

3. The server starts on port `8080`.
