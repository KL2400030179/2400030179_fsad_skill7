# Course API

A Spring Boot REST API for managing courses.

## Features

- CRUD operations for courses
- Search courses by title
- H2 in-memory database
- RESTful endpoints

## Endpoints

### Get All Courses
- **GET** `/courses`
- Returns: List of all courses

### Get Course by ID
- **GET** `/courses/{id}`
- Returns: Course object or 404 if not found

### Create Course
- **POST** `/courses`
- Body: JSON with title, duration, fee
- Returns: Success message or 400 on error

### Update Course
- **PUT** `/courses/{id}`
- Body: JSON with updated fields
- Returns: Success message or 404 if not found

### Delete Course
- **DELETE** `/courses/{id}`
- Returns: Success message or 404 if not found

### Search Courses by Title
- **GET** `/courses/search/{title}`
- Returns: List of courses matching the title

## Running the Application

1. Ensure Java 17 and Maven are installed.
2. Run `mvn spring-boot:run`
3. The app starts on http://localhost:8080

## Testing with Postman

### Valid Cases

1. **Create Course**
   - Method: POST
   - URL: http://localhost:8080/courses
   - Body (JSON):
     ```json
     {
       "title": "Java Programming",
       "duration": 40,
       "fee": 500.0
     }
     ```
   - Expected: 201 Created, "Course created successfully: Java Programming"

2. **Get All Courses**
   - Method: GET
   - URL: http://localhost:8080/courses
   - Expected: 200 OK, List with the created course

3. **Get Course by ID** (use ID from create)
   - Method: GET
   - URL: http://localhost:8080/courses/1
   - Expected: 200 OK, Course object

4. **Update Course**
   - Method: PUT
   - URL: http://localhost:8080/courses/1
   - Body:
     ```json
     {
       "title": "Advanced Java",
       "duration": 50,
       "fee": 600.0
     }
     ```
   - Expected: 200 OK, "Course updated successfully: Advanced Java"

5. **Search Courses**
   - Method: GET
   - URL: http://localhost:8080/courses/search/Java
   - Expected: 200 OK, List with matching courses

6. **Delete Course**
   - Method: DELETE
   - URL: http://localhost:8080/courses/1
   - Expected: 200 OK, "Course deleted successfully"

### Invalid Cases

1. **Get Non-existent Course**
   - Method: GET
   - URL: http://localhost:8080/courses/999
   - Expected: 404 Not Found, "Course not found"

2. **Update Non-existent Course**
   - Method: PUT
   - URL: http://localhost:8080/courses/999
   - Body: Valid JSON
   - Expected: 404 Not Found, "Course not found"

3. **Delete Non-existent Course**
   - Method: DELETE
   - URL: http://localhost:8080/courses/999
   - Expected: 404 Not Found, "Course not found"

4. **Create Course with Invalid Data** (e.g., missing title)
   - Method: POST
   - URL: http://localhost:8080/courses
   - Body:
     ```json
     {
       "duration": 40,
       "fee": 500.0
     }
     ```
   - Expected: 400 Bad Request, Error message

## Database

H2 console available at http://localhost:8080/h2-console

- JDBC URL: jdbc:h2:mem:testdb
- Username: sa
- Password: password