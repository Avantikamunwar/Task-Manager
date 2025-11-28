**Task Manager API**

A FastAPI backend for managing tasks with user authentication, JWT-based login, and CRUD operations.

**Features**

User registration & login with hashed passwords

JWT authentication for secure access

Create, read, update, and delete tasks

Role-based access support (user / admin)

SQLite database for persistence

CORS configured for frontend integration (React)

**Tech Stack**

Backend: FastAPI, SQLAlchemy, Pydantic

Authentication: JWT, Passlib (bcrypt)

Database: SQLite

**Endpoints**

POST /auth/register – Register a new user

POST /auth/login – Login and get JWT token

GET /tasks – List all tasks for logged-in user

POST /tasks – Create a new task

PUT /tasks/{task_id} – Update a task

DELETE /tasks/{task_id} – Delete a task
