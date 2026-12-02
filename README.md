# WorkBoard API

A portfolio project for managing personal tasks through a REST API. Built with Python, FastAPI, SQLAlchemy and PostgreSQL.

## What it demonstrates

- User registration and OAuth2 password-flow authentication with JWT bearer tokens.
- Task creation, retrieval, updates and deletion, scoped to the authenticated user.
- Filtering by status and priority, plus sorting and pagination.
- FastAPI dependency injection for database sessions and authorization, with pytest coverage for key API behaviors.

## Run locally

Create and activate a Python virtual environment, then install dependencies:

```sh
python -m pip install -r requirements.txt
```

Create a local PostgreSQL database and a **separate, disposable test database**. Copy `.env.example` to `.env`. Set `DATABASE_URL` and `TEST_DATABASE_URL` to the respective connection strings in the form `postgresql+psycopg://USER:PASSWORD@localhost:5432/DBNAME`. Replace the sample `SECRET_KEY` with a random value. Do not commit your `.env`.

Initialize the application tables explicitly, then start the API:

```sh
python -c "from models import Base; from database import engine; Base.metadata.create_all(engine)"
python -m uvicorn main:app --reload
```

Open [Swagger UI](http://127.0.0.1:8000/docs). Register a local demo user with `POST /register`, authorize in Swagger with that username and password, then create a task with `POST /tasks`. Try listing it with `GET /tasks?priority=medium&page=1&page_size=10`.

| Route | Purpose |
| --- | --- |
| `GET /health` | Basic application health |
| `POST /register` | Create a user |
| `POST /token` | Obtain a bearer token |
| `GET /tasks`, `POST /tasks` | List or create tasks |
| `GET /tasks/{task_id}`, `PATCH /tasks/{task_id}`, `DELETE /tasks/{task_id}` | Read, update or delete a task |

## Tests

Run against the disposable test database, never against shared or production data:

```sh
python -m pytest
```

The tests cover health, registration, login, authentication requirements, validation and task operations.
