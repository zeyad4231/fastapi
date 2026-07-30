# FastAPI TodoApp

A full-stack Todo application built while completing **FastAPI – The Complete Course 2026** (Eric Roby & Chad Darby, Udemy). This project demonstrates core backend API development patterns using FastAPI, including authentication, database modeling, and testing.

## Features

- **User authentication** — JWT-based login/registration with hashed passwords (bcrypt)
- **Role-based access** — separate permissions for regular users vs. admin users
- **CRUD operations for todos** — create, read, update, and delete personal todo items
- **Database persistence** — SQLAlchemy ORM models with a relational schema (Users ↔ Todos)
- **Schema migrations** — Alembic used to manage database schema changes (e.g., adding new columns) without losing existing data
- **Automated testing** — unit and integration tests covering auth, todos, users, and admin routes (pytest)
- **Server-rendered frontend** — basic HTML templates (Jinja2) for login, registration, and managing todos through the browser, in addition to the API endpoints

## Tech Stack

- **FastAPI** — web framework for building the API
- **SQLAlchemy** — ORM for database models and queries
- **Alembic** — database migration management
- **Pydantic** — request/response data validation
- **Passlib (bcrypt)** — password hashing
- **python-jose** — JWT token creation and verification
- **SQLite** — database (local development)
- **pytest** — automated testing
- **Jinja2** — HTML templating for the frontend views

## Project Structure

TodoApp/
├── main.py # App entry point, router registration
├── models.py # SQLAlchemy database models (Users, Todos)
├── database.py # Database connection/session setup
├── alembic/ # Database migration scripts
├── routers/
│ ├── auth.py # Registration, login, JWT token generation
│ ├── todos.py # Todo CRUD endpoints
│ ├── users.py # User account endpoints
│ └── admin.py # Admin-only endpoints
├── templates/ # HTML templates (Jinja2)
├── static/ # CSS/JS assets for the frontend
└── test/ # Automated tests

## What This Project Demonstrates

This project was built as a learning exercise to develop practical skills in:
- Designing and securing REST API endpoints
- Structuring a FastAPI application across multiple files/routers as it grows
- Implementing authentication and authorization from scratch (JWT, password hashing)
- Working with a relational database through an ORM, including handling schema changes via migrations
- Writing automated tests for API endpoints

## Running Locally

```bash
# Clone the repo
git clone https://github.com/zeyad4231/fastapi.git
cd fastapi/Project\ 5/TodoApp

# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt

# Run the app
uvicorn main:app --reload
```

Visit `http://127.0.0.1:8000/docs` for the interactive API documentation (Swagger UI).

---
*Part of a broader self-study path toward AI/ML engineering roles, covering FastAPI, Docker, and LLM application development.*
