<div align="center">

# ✅ FastAPI TodoApp

**A full-stack task manager with JWT authentication, role-based access, database migrations and a tested REST API.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?logo=sqlalchemy&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-migrations-6BA81E)
![Pydantic](https://img.shields.io/badge/Pydantic-validation-E92063?logo=pydantic&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/tests-27_passing-0A9EDC?logo=pytest&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-UI-7952B3?logo=bootstrap&logoColor=white)

</div>

---

## 📌 Overview

TodoApp lets users register, log in and manage their own prioritized to-do list, either through the REST API or through a server-rendered web interface. Admins can view and remove any user's todos. The project covers the full backend lifecycle: API design, authentication, authorization, ORM modeling, schema migrations and automated testing.

> Built while completing **FastAPI – The Complete Course** (Eric Roby & Chad Darby, Udemy).

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🔐 | **JWT authentication** | OAuth2 password flow; passwords hashed with bcrypt; signed tokens via `python-jose` |
| 👮 | **Role-based access** | Regular users manage only their own todos; `admin` role can see and delete all |
| 📝 | **Todo CRUD** | Create, read, update, delete todos with title, description, priority (1–5) and completion status |
| 🗄️ | **Relational database** | SQLAlchemy ORM with a one-to-many `Users → Todos` schema |
| 🔄 | **Schema migrations** | Alembic migration adds a `phone_number` column without losing existing data |
| ✅ | **Automated tests** | 27 pytest tests across auth, todos, users, admin and app routes, using an isolated test database |
| 🖥️ | **Web interface** | Jinja2 templates + Bootstrap for login, registration and managing todos in the browser |
| 📖 | **Interactive docs** | Auto-generated Swagger UI at `/docs` |

## 🏗️ Architecture

```mermaid
flowchart LR
    B["🌐 Browser<br/>(Jinja2 + Bootstrap)"] --> M
    C["🧑‍💻 API client<br/>(Swagger / curl)"] --> M
    M["⚡ FastAPI app<br/>main.py"] --> A["🔐 /auth"]
    M --> T["📝 /todos"]
    M --> U["👤 /user"]
    M --> AD["👮 /admin"]
    A & T & U & AD --> V["✔️ Pydantic<br/>validation"]
    V --> O["🗄️ SQLAlchemy ORM"]
    O --> D[("SQLite")]
    MI["🔄 Alembic"] -. migrations .-> D
```

## 🔑 Authentication flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as /auth
    participant DB as Database
    participant T as /todos
    C->>A: POST /auth/token (username, password)
    A->>DB: Look up user
    A->>A: Verify bcrypt hash
    A-->>C: JWT access token
    C->>T: GET /todos (Authorization: Bearer <token>)
    T->>T: Decode JWT → user id + role
    T->>DB: Query todos owned by user
    T-->>C: 200 OK + todos
```

## 🗃️ Data model

```mermaid
erDiagram
    USERS ||--o{ TODOS : owns
    USERS {
        int id PK
        string email UK
        string username UK
        string first_name
        string last_name
        string hashed_password
        bool is_active
        string role
        string phone_number
    }
    TODOS {
        int id PK
        string title
        string description
        int priority
        bool complete
        int owner_id FK
    }
```

## 🌐 API endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/auth/` | Public | Register a new user |
| `POST` | `/auth/token` | Public | Log in and receive a JWT |
| `GET` | `/todos/` | 🔐 User | List your todos |
| `GET` | `/todos/todo/{id}` | 🔐 User | Get one of your todos |
| `POST` | `/todos/todo` | 🔐 User | Create a todo |
| `PUT` | `/todos/todo/{id}` | 🔐 User | Update a todo |
| `DELETE` | `/todos/todo/{id}` | 🔐 User | Delete a todo |
| `GET` | `/user/` | 🔐 User | Get your profile |
| `PUT` | `/user/password` | 🔐 User | Change your password |
| `PUT` | `/user/phonenumber/{phone}` | 🔐 User | Update your phone number |
| `GET` | `/admin/todo` | 👮 Admin | List all users' todos |
| `DELETE` | `/admin/todo/{id}` | 👮 Admin | Delete any todo |
| `GET` | `/healthy` | Public | Health check |

## 📁 Project structure

```
fastapi/
├── requirements.txt
└── TodoApp/
    ├── main.py              # App entry point, router registration, static files
    ├── models.py            # SQLAlchemy models (Users, Todos)
    ├── database.py          # Engine and session setup (SQLite)
    ├── alembic.ini
    ├── alembic/             # Migration environment + versions/
    ├── routers/
    │   ├── auth.py          # Registration, login, JWT creation and decoding
    │   ├── todos.py         # Todo CRUD + web pages
    │   ├── users.py         # Profile, password, phone number
    │   └── admin.py         # Admin-only endpoints
    ├── templates/           # Jinja2 HTML pages
    ├── static/              # CSS / JS (Bootstrap)
    └── test/                # pytest suite with an isolated test database
```

## 🚀 Getting started

```bash
# 1. Clone
git clone https://github.com/zeyad4231/fastapi.git
cd fastapi

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run (from the repository root)
uvicorn TodoApp.main:app --reload
```

Then open:
- 🖥️ **Web app:** http://127.0.0.1:8000
- 📖 **API docs (Swagger UI):** http://127.0.0.1:8000/docs

## 🧪 Running the tests

```bash
pytest TodoApp/test
```

```
27 passed
```

Tests run against a separate SQLite database and override the authentication dependency, so they never touch your real data.

## 🧠 What I learned

- Structuring a growing FastAPI app into routers with shared dependencies
- Implementing authentication and authorization from scratch (OAuth2 password flow, JWT, bcrypt)
- Modeling relational data with an ORM and evolving the schema safely with migrations
- Writing isolated, repeatable API tests with dependency overrides and fixtures

---

<div align="center">
<sub>Part of my self-study path in AI/ML engineering, alongside LLM application development. More on my <a href="https://github.com/zeyad4231">GitHub profile</a>.</sub>
</div>
