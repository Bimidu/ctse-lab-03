# Product Service - Spring Boot Microservice

This is a RESTful microservice built with Spring Boot for DevOps Lab 3. It provides CRUD operations for Product management using an in-memory H2 database and Swagger/OpenAPI documentation.

## Project Details

- **Group**: com.sliit
- **Artifact**: product-service
- **Packaging**: Jar
- **Java Version**: 17
- **Spring Boot Version**: 3.2.0

## Dependencies

- Spring Web
- Spring Data JPA
- H2 Database (In-Memory)
- Springdoc OpenAPI UI

## Features

- RESTful API endpoints for Product CRUD operations
- In-memory H2 database for data persistence
- Swagger UI for API documentation and testing
- H2 Console for database inspection

## API Endpoints

### Create Product
- **POST** `/api/products`
- **Request Body**: 
  ```json
  {
    "name": "Product Name",
    "price": 99.99
  }
  ```

### Get All Products
- **GET** `/api/products`
- **Response**: List of all products

### Get Product by ID
- **GET** `/api/products/{id}`
- **Response**: Product with the specified ID

### Delete Product
- **DELETE** `/api/products/{id}`
- **Response**: 204 No Content on success

## Running the Application

1. **Prerequisites**:
   - Java 17 or higher
   - Maven 3.6+

2. **Build the project**:
   ```bash
   mvn clean install
   ```

3. **Run the application**:
   ```bash
   mvn spring-boot:run
   ```

   Or run the main class `ProductServiceApplication` from your IDE.

4. **Access the application**:
   - Application runs on: `http://localhost:8080`
   - Swagger UI: `http://localhost:8080/swagger-ui.html`
   - H2 Console: `http://localhost:8080/h2-console`
   - API Docs (JSON): `http://localhost:8080/api-docs`

## H2 Console Access

1. Navigate to `http://localhost:8080/h2-console`
2. Use the following connection details:
   - **JDBC URL**: `jdbc:h2:mem:testdb`
   - **Username**: `sa`
   - **Password**: (leave empty)
3. Click "Connect" to access the database
4. You can verify table creation by running: `SELECT * FROM products;`

## Testing with Swagger UI

1. Start the application
2. Navigate to `http://localhost:8080/swagger-ui.html`
3. You can test all API endpoints directly from the Swagger UI interface
4. Use "Try it out" button on each endpoint to test the APIs

## Project Structure

```
product-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/sliit/productservice/
│   │   │       ├── ProductServiceApplication.java
│   │   │       ├── controller/
│   │   │       │   └── ProductController.java
│   │   │       ├── entity/
│   │   │       │   └── Product.java
│   │   │       └── repository/
│   │   │           └── ProductRepository.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
└── README.md
```

## Example API Usage

### Create a Product
```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Laptop", "price": 999.99}'
```

### Get All Products
```bash
curl http://localhost:8080/api/products
```

### Get Product by ID
```bash
curl http://localhost:8080/api/products/1
```

### Delete Product
```bash
curl -X DELETE http://localhost:8080/api/products/1
```

## Notes

- The H2 database is in-memory, so data will be lost when the application stops
- The database schema is automatically created on application startup
- SQL queries are logged to the console for debugging purposes
