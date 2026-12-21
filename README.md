# JWT-AUTH

A small authentication application built with FastAPI. It provides a web interface for registration and login, stores users in PostgreSQL, and uses signed JWT cookies to protect the dashboard route.

## Features

- User registration and login pages
- Bcrypt password hashing
- JWT sessions stored in an HTTP-only cookie
- PostgreSQL-backed user storage
- Protected dashboard with username and token expiry
- Automatic Swagger and ReDoc documentation

## Technology

- [FastAPI](https://fastapi.tiangolo.com/)
- [Uvicorn](https://www.uvicorn.org/)
- [Jinja2](https://jinja.palletsprojects.com/)
- [PostgreSQL](https://www.postgresql.org/) and `psycopg2`
- [python-jose](https://python-jose.readthedocs.io/) for JWT operations
- [Passlib](https://passlib.readthedocs.io/) for Bcrypt password hashing

## Project Structure

```text
.
├── app.py          # FastAPI application, database helpers, and routes
├── auth.py         # JWT creation and verification
├── cryptn.py       # Password hashing and verification
├── templates/      # Jinja2 HTML templates
├── static/         # Page-specific CSS
├── requirements.txt
└── README.md
```

## Prerequisites

- Python 3.10 or newer
- A running PostgreSQL database

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/TharunReddy0309/JWT-AUTH.git
cd JWT-AUTH
```

### 2. Create a virtual environment

Linux or macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```dotenv
dburl=postgresql://username:password@localhost:5432/database_name
secret_key=replace-with-a-long-random-secret
algo=HS256
```

`dburl` must be a valid PostgreSQL connection URL. `secret_key` signs and verifies JWTs, so keep it private and use a strong, unique value in production.

## Run the Application

```bash
uvicorn app:app --reload
```

Open:

- Application: http://127.0.0.1:8000/
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

At startup, the application connects to PostgreSQL and creates the `users` table if needed:

```sql
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    username TEXT UNIQUE,
    password TEXT
);
```

## Usage

1. Visit `/register` and create a username and password.
2. The password is hashed with Bcrypt before it is stored.
3. Visit `/login` and sign in.
4. A successful login creates a JWT with a 30-minute expiration and stores it in the `token` HTTP-only cookie.
5. `/dashboard` verifies the cookie and displays the authenticated username and token expiry.

Duplicate usernames are rejected during registration. Missing or invalid tokens redirect dashboard requests to `/login`.

## Routes

| Method | Route | Description |
|---|---|---|
| `GET` | `/` | Home page |
| `GET` | `/register` | Registration form |
| `POST` | `/register` | Create a user |
| `GET` | `/login` | Login form |
| `POST` | `/login` | Authenticate and set the JWT cookie |
| `GET` | `/dashboard` | Protected dashboard |

## Security Notes

- Never commit `.env` or production secrets.
- Use a strong, randomly generated `secret_key`.
- Add HTTPS and production-safe cookie settings before public deployment.
- For a public deployment, add rate limiting, stronger input validation, and CSRF protection.
