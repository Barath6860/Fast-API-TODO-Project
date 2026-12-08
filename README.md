# FastAPI TODO Project

A RESTful backend for managing TODO tasks, built with Python, FastAPI, SQLAlchemy and PostgreSQL. This learning project demonstrates database-backed CRUD operations, request validation, dependency injection, and cloud deployment on Render.

**Author:** [Barath6860](https://github.com/Barath6860)

## Live API

- [Swagger UI — interactive API documentation](https://fast-api-todo-project-1-nfks.onrender.com/docs)
- [ReDoc — API reference](https://fast-api-todo-project-1-nfks.onrender.com/redoc)

The application was previously deployed successfully on Render. Current availability is not guaranteed; free services may take longer to respond after inactivity. The API has no authentication, so use only non-sensitive demo data.

## Features

- Create, list, retrieve, update and delete TODO tasks.
- Persist tasks in PostgreSQL using SQLAlchemy ORM.
- Validate incoming requests and serialize responses using Pydantic.
- Automatically generate task IDs and default completion status to `false`.
- Return HTTP 404 when a requested task does not exist.
- Manage database sessions with FastAPI dependency injection.
- Explore and test endpoints through Swagger UI or Postman.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Python 3.11 | Backend language |
| FastAPI | REST API framework |
| SQLAlchemy | ORM and database connectivity |
| PostgreSQL | Relational database |
| psycopg | PostgreSQL driver |
| Pydantic | Input validation and response schemas |
| python-dotenv | Environment configuration |
| Uvicorn | ASGI server |
| Postman / Swagger UI | Manual API testing |
| Render | Cloud hosting |

## Architecture

```mermaid
flowchart TD
    A[Client / Postman / Swagger UI] -->|HTTP request| B[FastAPI routes: main.py]
    B --> C[Pydantic schemas: schemas.py]
    B --> D[Database session: get_db]
    D --> E[SQLAlchemy ORM: models.py]
    E --> F[Engine and driver: database.py]
    F --> G[(PostgreSQL: todos)]
    G --> F
    F --> E
    E --> B
    B -->|JSON response| A
```

FastAPI receives requests, validates data using Pydantic, and uses a SQLAlchemy session to interact with PostgreSQL. The response schema controls the fields returned to the client.

## Project structure

```text
Fast-API-TODO-Project/
├── main.py           # FastAPI routes and session dependency
├── database.py       # Database engine, session factory and ORM base
├── models.py         # SQLAlchemy Todo model
├── schemas.py        # Pydantic request and response models
├── requirements.txt  # Python dependencies
├── .python-version   # Python 3.11 runtime configuration
├── .gitignore        # Excludes local environment and generated files
└── README.md         # Project documentation
```

### Database model

Table: `todos`

| Column | SQLAlchemy type | Description |
| --- | --- | --- |
| `id` | Integer | Primary key, indexed, generated for new records |
| `title` | String | Required task title; not nullable |
| `description` | String | Optional task description; nullable |
| `completed` | Boolean | Completion status; defaults to false |

### Pydantic schemas

- `TodoBase`: title, optional description (defaults to `None`) and completed (defaults to `False`).
- `TodoCreate`: inherits the base fields for create and update requests.
- `Todo`: inherits the base fields and adds an integer `id` for responses; `from_attributes=True` enables serialization from ORM objects.

The application uses `Base.metadata.create_all(bind=engine)` at startup/import to create missing tables. This is not a database migration system.

## Getting started locally (Windows PowerShell)

### 1. Clone the repository

```powershell
git clone https://github.com/Barath6860/Fast-API-TODO-Project.git
cd Fast-API-TODO-Project
```

### 2. Create and activate a virtual environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

The repository currently includes additional packages beyond this project's direct dependencies. If installation is slow or fails due to unrelated packages, the core dependencies can be installed in a clean environment instead:

```powershell
python -m pip install fastapi uvicorn sqlalchemy "psycopg[binary]" python-dotenv pydantic
```

### 4. Configure PostgreSQL

Create a PostgreSQL database named `fastapi_todo` using pgAdmin or PostgreSQL tools. Create a local `.env` file in the project root:

```dotenv
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/fastapi_todo
```

Replace the username, password, host and port with your actual database settings. URL-encode reserved characters in the password (for example, `@` becomes `%40`). Never commit `.env` to GitHub. The database must exist before starting the app.

### 5. Run the API

```powershell
python -m uvicorn main:app --reload --port 8000
```

Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) in a browser to test the endpoints. The current code does not define a root `/` endpoint, so visiting the base URL alone returns 404.

## API reference

All successful CRUD endpoints currently use HTTP 200. The following examples are illustrative; IDs and stored values depend on the database.

| Method | Endpoint | Operation | Success | Missing record |
| --- | --- | --- | --- | --- |
| POST | `/todos` | Create a task | 200 | — |
| GET | `/todos` | List all tasks | 200 | — |
| GET | `/todos/{todo_id}` | Retrieve one task | 200 | 404 |
| PUT | `/todos/{todo_id}` | Update a task | 200 | 404 |
| DELETE | `/todos/{todo_id}` | Delete a task | 200 | 404 |

### 1. Create a TODO — `POST /todos`

Request body:

```json
{
  "title": "Buy groceries",
  "description": "Buy milk and rice"
}
```

Example response:

```json
{
  "title": "Buy groceries",
  "description": "Buy milk and rice",
  "completed": false,
  "id": 1
}
```

### 2. List all TODOs — `GET /todos`

Example response:

```json
[
  {
    "title": "Buy groceries",
    "description": "Buy milk and rice",
    "completed": false,
    "id": 1
  }
]
```

An empty database returns `[]`.

### 3. Retrieve a TODO — `GET /todos/1`

Returns the single task object with ID 1, if present.

### 4. Update a TODO — `PUT /todos/1`

Request body:

```json
{
  "title": "Buy groceries",
  "description": "Milk and rice purchased",
  "completed": true
}
```

The response returns the updated task including its ID. This endpoint uses `TodoCreate` and updates all schema fields, not just supplied fields: omitted description and completed values revert to their schema defaults. It is not a PATCH endpoint.

### 5. Delete a TODO — `DELETE /todos/1`

Example response:

```json
{
  "message": "Todo deleted successfully"
}
```

### Error handling

A missing task returns HTTP 404:

```json
{
  "detail": "Todo not found"
}
```

Invalid input, such as a missing required title or a non-integer path ID, returns HTTP 422 validation errors.

## Testing with Postman

Create two environments and define the same variable in both:

| Environment | Variable | Value |
| --- | --- | --- |
| dev | `baseURL` | `http://localhost:8000` |
| prod | `baseURL` | `https://fast-api-todo-project-1-nfks.onrender.com` |

Use `{{baseURL}}/todos` as the request URL, select the appropriate HTTP method, and choose **Body → raw → JSON** for POST and PUT. For local testing, Uvicorn must be running. For production testing, select `prod`.

### Manual test checklist

| Test | Expected outcome |
| --- | --- |
| Create a task with title and description | 200 and generated ID |
| List tasks | 200 and array |
| Retrieve existing ID | 200 and task object |
| Update completion status | 200 and updated object |
| Delete existing ID | 200 and confirmation message |
| Retrieve a nonexistent ID | 404 |
| Create without title | 422 |

A successful production POST request with a generated ID was demonstrated during development. The remaining rows describe expected behavior from the source code, not independently executed test results.

## Deployment on Render

1. Create a PostgreSQL database on Render.
2. Create a Python Web Service connected to this GitHub repository, using the `main` branch.
3. Configure the build command: `pip install -r requirements.txt`.
4. Configure the start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`.
5. Set `DATABASE_URL` in the web service environment to the hosted database connection URL (not localhost). Prefer the internal URL for services in the same supported region/network. If necessary, specify the `postgresql+psycopg://` driver prefix.
6. Deploy and open the service URL with `/docs` appended.

Use Render's runtime logs to inspect incoming API requests. To connect pgAdmin from your computer, use the database's external hostname, database name, username, password and configured port (normally 5432), with SSL and network access configured appropriately.

## Troubleshooting

| Issue | Fix |
| --- | --- |
| Pylance cannot resolve imports | Select `venv/Scripts/python.exe` in VS Code and install packages using that interpreter. |
| `No module named 'psycopg'` | Install `python -m pip install "psycopg[binary]"` in the active environment. |
| Database hostname resolution fails | Check the URL and percent-encode reserved password characters. |
| ID missing from API response | Use a response schema that declares `id`; refresh the ORM object after commit. |
| `ECONNREFUSED` in Postman | Start local Uvicorn or select the deployed production environment. |
| 404 on root URL | Open `/docs` or an implemented API endpoint. |
| Slow cloud builds | Review and reduce unnecessary dependencies; use the configured Python version. |

## Learning outcomes

This project demonstrates REST API design, CRUD operations, ORM models, Pydantic schema inheritance, database session lifecycle, dependency injection, exception handling, environment variables, API testing and deployment.

## Limitations and future improvements

- No authentication or per-user authorization; public endpoints can modify shared demo records.
- Add JWT authentication and ownership checks before storing private data.
- Add automated tests, pagination and database migrations (Alembic).
- Use `model_dump()` instead of deprecated Pydantic `dict()` calls and modernize model configuration.
- Reduce and pin the dependency list; disable verbose SQL logging in production.
- Add a dedicated health endpoint and structured error handling.

These are proposed improvements, not currently implemented features.

