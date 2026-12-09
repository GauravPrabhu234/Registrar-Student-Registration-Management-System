# Registrar — Student Registration & Management System

A full-stack Student Registration and Management System built with **FastAPI, Python, PostgreSQL, SQLAlchemy, Pydantic, HTML, CSS, and JavaScript**.

Registrar provides a modern dashboard to register students, view student records, update information, delete records, filter by course, sort student data, and navigate through paginated results. The application uses a FastAPI backend connected to PostgreSQL for persistent data storage.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Architecture](#project-architecture)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [API Endpoints](#api-endpoints)
- [Student Validation Rules](#student-validation-rules)
- [Grading System](#grading-system)
- [Docker Setup](#docker-setup)
- [Error Handling](#error-handling)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Overview

Registrar is a web-based student management application designed to simplify student record management.

The application follows a frontend-backend architecture:

- The frontend provides an interactive dashboard for managing student records.
- The FastAPI backend handles HTTP requests, validation, and business logic.
- PostgreSQL stores student information permanently.
- SQLAlchemy manages database operations using ORM.
- Pydantic validates incoming data and structures API responses.

The application supports complete CRUD (Create, Read, Update, Delete) operations along with filtering, sorting, and pagination.

## Features

### 1. Student Management (CRUD)

- Register new students.
- Retrieve individual student records using Student ID.
- View all registered students.
- Update existing student information.
- Delete student records.
- Prevent duplicate Student IDs.
- Prevent duplicate email addresses.

### 2. Data Validation

Implemented using Pydantic v2.

- Student name validation.
- Email validation using `EmailStr`.
- Age validation.
- Marks validation.
- Required and optional fields.
- Custom field validators.
- Partial updates using optional fields.

### 3. Filtering, Sorting & Pagination

- Filter students by course.
- Sort students by name, age, or marks.
- Support ascending and descending sorting.
- Paginate student records.
- Control the number of records displayed per page.
- Validate sorting fields and pagination parameters.

### 4. Automatic Grade Calculation

The application automatically calculates a student's grade based on their marks using Pydantic's computed fields.

### 5. Interactive Dashboard

The frontend includes:

- Total student count.
- Average marks.
- Top-performing student.
- Number of courses.
- Student records table.
- Student search by ID.
- Course filtering.
- Sorting controls.
- Pagination controls.
- Add and edit student dialogs.
- Student details view.
- Delete confirmation dialog.
- API connection settings.
- Connection status indicator.
- Keyboard shortcuts.

### 6. Database Integration

- PostgreSQL for persistent storage.
- SQLAlchemy ORM for database operations.
- Session management using `sessionmaker`.
- Automatic database table creation.
- Database dependency injection using FastAPI's `Depends`.
- Transaction handling and rollback using SQLAlchemy.

### 7. Docker Support

- Dockerfile for containerizing the FastAPI application.
- Docker Compose for running the API and PostgreSQL database.
- PostgreSQL persistent volume.
- Database health checks.
- Service dependency management.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Backend programming |
| FastAPI | REST API development |
| Pydantic v2 | Request validation and response schemas |
| PostgreSQL | Relational database |
| SQLAlchemy | ORM and database operations |
| Psycopg 3 | PostgreSQL database driver |
| HTML5 | Frontend structure |
| CSS3 | Frontend styling |
| JavaScript | Frontend logic and API integration |
| Uvicorn | ASGI server |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| python-dotenv | Environment variable management |

---

## Project Architecture

The application follows a three-layer architecture:

```text
                 USER
                   |
                   v
        +----------------------+
        |    FRONTEND          |
        |                      |
        | HTML5                |
        | CSS3                 |
        | JavaScript           |
        +----------------------+
                   |
                   | HTTP Requests
                   | JSON Responses
                   v
        +----------------------+
        |    FASTAPI BACKEND   |
        |                      |
        | REST API Endpoints   |
        | Pydantic Validation  |
        | Business Logic       |
        | Dependency Injection |
        +----------------------+
                   |
                   v
        +----------------------+
        |    SQLALCHEMY ORM    |
        |                      |
        | Database Sessions    |
        | Queries              |
        | Transactions         |
        +----------------------+
                   |
                   v
        +----------------------+
        |    POSTGRESQL        |
        |                      |
        | student_records      |
        +----------------------+
```

### Application Workflow

1. The user performs an action through the frontend.
2. JavaScript sends an HTTP request to the FastAPI backend.
3. FastAPI receives the request and validates incoming data using Pydantic.
4. SQLAlchemy performs the required database operation.
5. PostgreSQL stores or retrieves the requested information.
6. FastAPI returns a JSON response.
7. JavaScript updates the dashboard dynamically.

---

## Project Structure

```text
Student---Register-/
│
├── main.py
│   └── FastAPI application, database configuration,
│       SQLAlchemy models, Pydantic schemas and API endpoints.
│
├── app.js
│   └── Frontend JavaScript, API integration,
│       dashboard functionality and application state.
│
├── index.html
│   └── Main frontend structure and UI components.
│
├── styles.css
│   └── Dashboard styling and responsive design.
│
├── requirements.txt
│   └── Python dependencies.
│
├── .env
│   └── Environment variables (should remain private).
│
├── .gitignore
│   └── Files excluded from Git tracking.
│
├── Dockerfile
│   └── Instructions for building the backend container.
│
├── docker-compose.yml
│   └── Configuration for running PostgreSQL and FastAPI.
│
├── .dockerignore
│   └── Files excluded from the Docker build context.
│
├── docker_guide.txt
│   └── Docker-related setup notes.
│
└── performance.py
    └── Performance-related Python script.
```

---

## Database Schema

The application uses PostgreSQL as its relational database.

### Table: `student_records`

| Column | Data Type | Constraints |
|---|---|---|
| id | VARCHAR | Primary Key |
| name | VARCHAR(50) | NOT NULL |
| age | INTEGER | NOT NULL |
| course | VARCHAR(50) | NOT NULL |
| marks | INTEGER | NOT NULL |
| email | VARCHAR | UNIQUE, NOT NULL |

### Database Design

- `id` uniquely identifies each student.
- `name` stores the student's full name.
- `age` stores the student's age.
- `course` stores the enrolled course.
- `marks` stores the student's marks.
- `email` stores a unique email address.

The database table is automatically created using SQLAlchemy's `Base.metadata.create_all()` when the backend starts.

---

## Installation and Setup

### Prerequisites

Make sure the following tools are installed:

- Python 3.12
- PostgreSQL 16 (if running without Docker)
- Git
- Docker Desktop (optional, for Docker setup)

### Step 1: Clone the Repository

```bash
git clone https://github.com/GauravPrabhu234/Student---Register-.git
```

Navigate into the project directory:

```bash
cd Student---Register-
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure PostgreSQL

Create a PostgreSQL database named:

```sql
CREATE DATABASE student_db;
```

Make sure PostgreSQL is running before starting the application.

---

## Environment Variables

Create a `.env` file in the root directory.

Add the following configuration:

```env
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/student_db
```

Replace `YOUR_PASSWORD` with your PostgreSQL password.

**Important:** Never upload your actual database credentials to GitHub. Keep `.env` in `.gitignore` and use environment variables for production deployments.

---

## Running the Application

### Step 1: Start the FastAPI Backend

Make sure your virtual environment is activated and PostgreSQL is running.

Execute:

```bash
uvicorn main:app --reload
```

The backend will start at:

```text
http://127.0.0.1:8000
```

### Step 2: Open the Frontend

Open `index.html` in your browser.

Alternatively, use the VS Code Live Server extension.

### Step 3: Configure the API Connection

In the frontend, open the connection settings and configure the API Base URL:

```text
http://127.0.0.1:8000
```

Save the configuration and test the connection.

The frontend also includes a configurable API URL, which is saved in browser local storage.

### Step 4: Access API Documentation

Open the following URL:

```text
http://127.0.0.1:8000/docs
```

FastAPI automatically generates interactive Swagger documentation.

You can test the API endpoints directly through Swagger UI.

---

## API Documentation

The application exposes RESTful API endpoints for managing student records.

### API Base URL

```text
http://127.0.0.1:8000
```

### API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/student/{student_id}` | Retrieve a student by ID |
| POST | `/CreateStudent` | Register a new student |
| PUT | `/UpdateStudent/{student_id}` | Update student information |
| DELETE | `/DeleteStudent/{student_id}` | Delete a student |
| GET | `/students` | Retrieve all students |

---

### 1. GET — Retrieve a Student

**Endpoint:**

```http
GET /student/{student_id}
```

**Example:**

```http
GET /student/S001
```

**Successful Response:**

```json
{
  "id": "S001",
  "name": "Ananya Iyer",
  "age": 21,
  "email": "ananya@example.com",
  "course": "Python",
  "marks": 92,
  "grade": "A+"
}
```

Returns HTTP `404` if the student does not exist.

---

### 2. POST — Create a Student

**Endpoint:**

```http
POST /CreateStudent
```

**Request Body:**

```json
{
  "id": "S001",
  "name": "Ananya Iyer",
  "age": 21,
  "email": "ananya@example.com",
  "course": "Python",
  "marks": 92
}
```

**Successful Response:**

```json
{
  "id": "S001",
  "name": "Ananya Iyer",
  "age": 21,
  "email": "ananya@example.com",
  "course": "Python",
  "marks": 92,
  "grade": "A+"
}
```

HTTP Status Code: `201 Created`

The backend checks for duplicate student IDs and email addresses before saving the record.

---

### 3. PUT — Update a Student

**Endpoint:**

```http
PUT /UpdateStudent/{student_id}
```

**Example:**

```http
PUT /UpdateStudent/S001
```

**Request Body:**

```json
{
  "course": "Machine Learning",
  "marks": 95
}
```

Only the supplied fields are updated. Other student information remains unchanged.

**Successful Response:**

Returns the updated student record.

The update operation uses Pydantic's `model_dump(exclude_unset=True)` to identify fields that were actually provided.

---

### 4. DELETE — Delete a Student

**Endpoint:**

```http
DELETE /DeleteStudent/{student_id}
```

**Example:**

```http
DELETE /DeleteStudent/S001
```

**Successful Response:**

```json
{
  "message": "Student 'S001' deleted successfully"
}
```

Returns HTTP `404` if the student does not exist.

---

### 5. GET — Retrieve All Students

**Endpoint:**

```http
GET /students
```

Supports filtering, sorting, and pagination through query parameters.

**Available Query Parameters:**

| Parameter | Description | Default |
|---|---|---|
| sort_by | Sort by name, age, or marks | None |
| course | Filter by course | None |
| order | Ascending or descending | asc |
| page | Page number | 1 |
| limit | Records per page | 2 |

**Example 1: Retrieve Students**

```http
GET /students
```

**Example 2: Filter by Course**

```http
GET /students?course=Python
```

**Example 3: Sort by Marks**

```http
GET /students?sort_by=marks&order=desc
```

**Example 4: Sort by Age**

```http
GET /students?sort_by=age&order=asc
```

**Example 5: Pagination**

```http
GET /students?page=2&limit=5
```

**Example 6: Combine Filtering, Sorting and Pagination**

```http
GET /students?course=Python&sort_by=marks&order=desc&page=1&limit=5
```

**Sample Response:**

```json
{
  "page": 1,
  "limit": 5,
  "total_students": 10,
  "students": [
    {
      "id": "S001",
      "name": "Ananya Iyer",
      "age": 21,
      "email": "ananya@example.com",
      "course": "Python",
      "marks": 92,
      "grade": "A+"
    }
  ]
}
```

The `total_students` field represents the total number of records matching the applied course filter, before pagination.

---

## Student Validation Rules

Pydantic is used to enforce data validation at the backend level.

| Field | Validation |
|---|---|
| Student ID | Required |
| Name | 2–50 characters; letters and spaces only |
| Age | Greater than 0 and maximum 100 |
| Email | Must be a valid email address |
| Course | Required, maximum 50 characters |
| Marks | Between 0 and 100 |

### Custom Name Validation

A custom Pydantic `field_validator` is implemented to ensure that student names contain only alphabetic characters and spaces.

The name is also automatically converted into title case.

### Email Validation

The `EmailStr` type is used to validate email addresses.

Duplicate email addresses are prevented using a unique database constraint.

### Partial Update Validation

The `StudentUpdate` schema allows optional fields.

This makes it possible to update individual student attributes without sending the entire student object.

---

## Grading System

The application automatically calculates grades based on student marks.

| Marks | Grade |
|---|---|
| 90–100 | A+ |
| 80–89 | A |
| 70–79 | B |
| 60–69 | C |
| Below 60 | F |

The grade is generated using Pydantic's `@computed_field` and is not stored as a separate database column.

This ensures that the grade is calculated from the student's current marks.

---

## Docker Setup

The project supports Docker-based deployment using Docker Compose.

Docker Compose runs two services:

1. PostgreSQL database.
2. FastAPI backend.

### Step 1: Install Docker

Install and start Docker Desktop.

### Step 2: Build and Run Containers

From the project root directory, execute:

```bash
docker compose up --build
```

Docker Compose will:

- Build the FastAPI backend image.
- Pull the PostgreSQL 16 image.
- Create the PostgreSQL database.
- Wait for the database health check.
- Start the FastAPI application.
- Create a persistent database volume.

### Step 3: Access the Backend

```text
http://localhost:8000
```

Swagger documentation:

```text
http://localhost:8000/docs
```

### Step 4: Configure the Frontend

Open `index.html` and set the API Base URL to:

```text
http://localhost:8000
```

### Step 5: Stop the Containers

```bash
docker compose down
```

To stop containers and remove the persistent database volume:

```bash
docker compose down -v
```

**Warning:** Removing the volume permanently deletes the PostgreSQL data stored in it.

**Security note:** The current Compose configuration contains development database credentials. Change these credentials and use environment variables or Docker secrets before production deployment.

---

## Error Handling

The backend uses FastAPI's `HTTPException` to handle common API errors.

| Status Code | Description |
|---|---|
| 200 | Successful request |
| 201 | Student successfully created |
| 400 | Duplicate ID, duplicate email, or invalid sorting parameter |
| 404 | Student record not found |
| 422 | Request validation error |
| 500 | Internal server error |

Database integrity errors are handled using SQLAlchemy's `IntegrityError`.

When a database transaction fails, `db.rollback()` is used to undo the failed transaction.

---

## Future Improvements

Potential enhancements for future versions:

- User authentication and authorization.
- Admin and student roles.
- Password hashing and secure login.
- Export student records to CSV and Excel.
- Advanced search and filtering.
- Student attendance management.
- Database migrations using Alembic.
- Automated backend testing using Pytest.
- CI/CD pipeline using GitHub Actions.
- Production deployment with environment-specific configuration.

---

## Author

**Gaurav Prabhu**

GitHub: [@GauravPrabhu234](https://github.com/GauravPrabhu234)

Project Repository: [Student Registration & Management System](https://github.com/GauravPrabhu234/Student---Register-)

---

## License

No license has currently been specified for this repository.

