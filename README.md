# FastAPI Student Management API

A REST API built with FastAPI for managing students and courses. It uses JWT authentication, Argon2 password hashing, and role-based access control with two checks: authenticated users can create and read records, and admins can modify or delete them. The project was built to practice backend development with FastAPI, Pydantic, SQLAlchemy, and SQLite.

## Features

- User registration and login with JWT access tokens (30-minute expiry)
- Password hashing with Argon2 (via `pwdlib`); plain-text passwords are never stored
- Alternative API key authentication through the `X-API-KEY` header
- Role-based access control: users have a `role` of `user` (default) or `admin`
- Create and list courses (creating a course requires an admin)
- Create, retrieve, update, partially update, and delete students (update and delete require an admin)
- Pagination, filtering by course, and sorting by ID, name, or age on the student list
- Request validation with Pydantic
- Course IDs are checked before a student is created or updated
- Separate routers for users, students, and courses

## Tech Stack

- Python
- FastAPI
- Pydantic
- SQLAlchemy
- SQLite
- PyJWT
- pwdlib (Argon2)
- python-dotenv
- Uvicorn

## Project Structure

```text
.
├── routers/
│   ├── __init__.py
│   ├── courses.py
│   ├── students.py
│   └── users.py
├── auth.py
├── database.py
├── main.py
├── models.py
├── schemas.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Setup

Clone the repository:

```bash
git clone https://github.com/saurav274/fastapi-student-management-api.git
cd fastapi-student-management-api
```

Create and activate a virtual environment.

Windows (PowerShell):

```bash
python -m venv venv
venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create your environment file from the example.

Windows:

```bash
copy .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

Open `.env` and set your own values:

```env
SECRET_KEY=your-generated-secret
API_KEY=your-api-key
```

Generate a secure secret key with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Both variables are required. The application raises an error at startup if either one is missing. Never commit your real `.env` file.

Run the application from the project root:

```bash
uvicorn main:app --reload
```

The API is available at `http://127.0.0.1:8000`. On first run, SQLAlchemy creates a `students.db` SQLite file in the directory you start the app from.

## API Documentation

FastAPI provides interactive documentation:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

In Swagger UI, click **Authorize** to log in with a username and password, or to enter the API key.

## Authentication

There are two ways to authenticate.

**1. JWT**

1. Register with `POST /user/register`.
2. Log in with `POST /user/login` (form fields `username` and `password`). The response contains an access token.
3. Send the token on each request: `Authorization: Bearer <token>`.

Tokens expire after 30 minutes, after which you must log in again.

**2. API key**

Send the value of `API_KEY` from your `.env` file in the `X-API-KEY` header. The API key is not tied to a user. It works only on endpoints marked "JWT or API key" in the tables below, and it never grants admin access.

Where both are sent, the JWT is checked first. If it is invalid or expired, the API key is checked next. If neither is valid, the API returns `401`.

## Roles and Access Control

Every user has a `role`. New accounts always get the role `user`. The only role the code checks for is `admin`. A non-admin who calls an admin-only endpoint receives `403 Admin access required`.

The role is read from the database on every request, so a role change takes effect immediately without logging in again.

### Creating the first admin

The API has no endpoint for creating or promoting an admin, and registration cannot set a role. An admin is created by editing the database directly. Admin-only actions, including creating courses, are not possible until this is done.

1. Start the app once so `students.db` is created.
2. Register a user through `POST /user/register`.
3. Promote that user (this example uses the `sqlite3` command-line tool):

```bash
sqlite3 students.db "UPDATE Users SET role='admin' WHERE username='your_username';"
```

Any SQLite client, such as DB Browser for SQLite, can make the same change.

## API Endpoints

The "Auth" column shows what each endpoint accepts:

- **None**: no authentication
- **JWT**: a valid access token
- **JWT or API key**: either one
- **Admin JWT**: a token for a user whose role is `admin`

### Users

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /user/register | None | Register a new user |
| POST | /user/login | None | Log in and receive a JWT access token |
| GET | /user/me | JWT | Get the current user (`id` and `username`) |

### Students

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /students | JWT or API key | Create a student |
| GET | /students | JWT or API key | List students with pagination, filtering, and sorting |
| GET | /students/{student_id} | JWT or API key | Get a student by ID |
| PUT | /students/{student_id} | Admin JWT | Replace a student's name, age, and course |
| PATCH | /students/{student_id} | Admin JWT | Partially update a student |
| DELETE | /students/{student_id} | Admin JWT | Delete a student |

### Courses

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /courses | Admin JWT | Create a course |
| GET | /courses | JWT or API key | List all courses |

## Query Parameters

`GET /students` accepts these query parameters:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `page` | `1` | Page number (minimum 1) |
| `limit` | `10` | Students per page (minimum 1, no maximum) |
| `course_id` | none | Only return students in this course; an unknown ID returns `404` |
| `sort_by` | `id` | One of `id`, `name`, `age`; any other value falls back to `id` |
| `sort_order` | `desc` | `asc` or `desc` |

Example:

```text
GET /students?page=1&limit=10&sort_by=age&sort_order=asc
```

## Validation Rules

| Field | Rule |
|-------|------|
| Username | 3 to 30 characters |
| Password | 8 to 128 characters |
| Student name (POST, PUT) | 3 to 25 characters |
| Student age (POST, PUT) | 18 to 60 |
| Student `course_id` (POST, PUT) | Required; must be an existing course |
| Course name | 2 to 45 characters; must be unique |

## Example Usage

The examples use bash syntax. On Windows, use Git Bash, call `curl.exe` instead of `curl`, or use Swagger UI.

```bash
# Register
curl -X POST http://127.0.0.1:8000/user/register \
  -H "Content-Type: application/json" \
  -d '{"username": "saurav", "password": "strongpassword123"}'

# Log in (returns an access token)
curl -X POST http://127.0.0.1:8000/user/login \
  -d "username=saurav&password=strongpassword123"

# Create a course (admin token required; see "Creating the first admin")
curl -X POST http://127.0.0.1:8000/courses \
  -H "Authorization: Bearer <your_token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Computer Science"}'

# Create a student
curl -X POST http://127.0.0.1:8000/students \
  -H "Authorization: Bearer <your_token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Rahul Sharma", "age": 20, "course_id": 1}'

# List students using the API key instead of a token
curl http://127.0.0.1:8000/students \
  -H "X-API-KEY: <your_api_key>"
```

## Database

The project uses SQLite (`students.db`, created in the directory where the app is started). Tables for students, courses, and users are created from the SQLAlchemy models at startup. The users table stores only hashed passwords.

## Limitations

- **No way to create an admin through the API.** The first admin must be set by editing the database manually. Registration always creates a `user`.
- **Only two roles exist.** The code checks only for `admin`. The `role` column is a plain string with no database-level restriction on its values, and `/user/me` does not return the role.
- **The API key is a shared secret, not a user identity.** Anyone holding it can create and read students and list courses. It cannot perform admin actions.
- **No schema migrations.** Tables are created with `create_all`, which does not alter existing tables. A `students.db` created before the `role` column was added will not have it. Delete the file (this erases its data) and let the app recreate it, or add a migration tool such as Alembic.
- **Courses are limited.** There is no get-by-ID, update, or delete for courses. The create route has no explicit check for duplicate names, so a duplicate is not reported with a dedicated error message.
- **PATCH is less strictly validated than POST and PUT.** `PATCH /students/{id}` does not apply the name and age rules listed above.
- **No upper limit on `limit`.** A client can request any page size.
- **Unrecognized `sort_by` values are ignored** rather than rejected.
- **JWT handling is basic.** The 30-minute expiry is hardcoded. There are no refresh tokens, logout, or token revocation.
- **No automated tests.**
- **Not deployed.** The project is intended for local development.

## Future Improvements

- A seed command or setting for creating the first admin
- Apply the same validation rules to `PATCH` as to `POST` and `PUT`
- Course update and delete endpoints, and a clear error for duplicate course names
- A maximum value for `limit`
- Database migrations with Alembic
- Automated tests with pytest
- Deployment

## Status

This is an ongoing learning project and is extended as new backend concepts are learned.