# BumbleBees Backend

REST API for the **BumbleBees** band website. It manages band groups, their songs, concerts and photos, and protects every write operation behind JWT authentication with role-based access.

Built with **FastAPI**, **Turso** (libSQL) for the database and **Cloudflare R2** for image storage.

---

## Table of contents

- [Tech stack](#tech-stack)
- [Features](#features)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Database schema](#database-schema)
- [Authentication and authorization](#authentication-and-authorization)
- [API reference](#api-reference)
- [Image storage](#image-storage)
- [CORS](#cors)
- [Architecture notes](#architecture-notes)

---

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | FastAPI, served by Uvicorn |
| Language | Python 3 |
| Database | Turso (libSQL / SQLite), accessed with the `libsql` client |
| Image storage | Cloudflare R2 (S3-compatible), accessed with `boto3` |
| Authentication | JWT (`PyJWT`), Bearer tokens |
| Password hashing | Argon2 (`argon2-cffi`) |
| Configuration | `pydantic-settings` + `.env` file |

---

## Features

- Full CRUD for **groups**, **musics**, **concerts** and **images**.
- Public read access, admin-only write access.
- Login with first name and password, returning a JWT access token.
- Image upload to Cloudflare R2, with the public URL stored in the database.
- Automatic table creation at application startup.
- Interactive API documentation (Swagger UI and ReDoc) provided by FastAPI.

---

## Project structure

```
BumbleBeesBackEnd/
├── app/
│   ├── main.py                  # FastAPI app, CORS, router registration, lifespan
│   ├── core/
│   │   ├── config.py            # Settings loaded from .env (pydantic-settings)
│   │   ├── jwt.py               # Create / verify JWT access tokens
│   │   └── security.py          # Argon2 password hashing and verification
│   ├── db/
│   │   ├── connection.py        # Turso (libSQL) connection factory
│   │   └── init_db.py           # CREATE TABLE IF NOT EXISTS statements
│   ├── dependencies/
│   │   └── authorisation.py     # get_current_user, require_role
│   ├── enum/
│   │   └── user_role.py         # UserRole enum (none, admin)
│   ├── models/                  # Plain Python domain classes
│   ├── repositories/            # SQL access layer (one repository per table)
│   ├── routers/                 # HTTP endpoints
│   ├── schemas/                 # Pydantic request/response schemas
│   ├── services/
│   │   ├── r2.py                # Upload / delete images in Cloudflare R2
│   │   └── user_service.py      # User creation and login logic
│   └── static/images/           # Static files mount
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Getting started

### Prerequisites

- Python 3.11 or newer
- A [Turso](https://turso.tech) database (URL and auth token)
- A [Cloudflare R2](https://developers.cloudflare.com/r2/) bucket with a public URL and an API token

### Installation

```bash
# 1. Clone the repository and enter it
git clone <repository-url>
cd BumbleBeesBackEnd

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create your .env file (see Configuration below)

# 5. Start the development server
uvicorn app.main:app --reload
```

The API is then available at `http://127.0.0.1:8000`.

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

Tables are created automatically on startup.

### Creating the first admin user

`POST /user/users` requires an admin, so the very first admin cannot be created through the API. Insert it directly into the `users` table with an Argon2 hash:

```python
from app.core.security import hash_password
print(hash_password("your-password"))
```

Then insert the row (for example from the Turso shell):

```sql
INSERT INTO users (firstname, role, password)
VALUES ('YourName', 'admin', '<argon2-hash-from-above>');
```

After that, log in through `/auth/login` and create other users through the API.

---

## Configuration

All settings are read from a `.env` file at the project root. **Never commit this file** (it is already listed in `.gitignore`).

| Variable | Description |
| --- | --- |
| `TURSO_DATABASE_URL` | Turso database URL (for example `libsql://<db>-<org>.turso.io`) |
| `TURSO_AUTH_TOKEN` | Turso authentication token |
| `JWT_SECRET_KEY` | Secret used to sign JWT tokens. Use a long random value |
| `JWT_ALGORITHM` | JWT signing algorithm, for example `HS256` |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime in minutes |
| `R2_ACCOUNT_ID` | Cloudflare account ID |
| `R2_ACCESS_KEY_ID` | R2 API access key ID |
| `R2_SECRET_ACCESS_KEY` | R2 API secret access key |
| `R2_BUCKET` | R2 bucket name |
| `R2_PUBLIC_URL` | Public base URL of the bucket (trailing slash is optional) |

Example `.env.example`:

```env
TURSO_DATABASE_URL=libsql://your-database.turso.io
TURSO_AUTH_TOKEN=your-turso-token

JWT_SECRET_KEY=change-me-to-a-long-random-string
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=60

R2_ACCOUNT_ID=your-cloudflare-account-id
R2_ACCESS_KEY_ID=your-r2-access-key-id
R2_SECRET_ACCESS_KEY=your-r2-secret-access-key
R2_BUCKET=your-bucket-name
R2_PUBLIC_URL=https://pub-xxxxxxxx.r2.dev
```

---

## Database schema

```mermaid
erDiagram
    groups ||--o{ musics : "has"
    users {
        INTEGER id PK
        TEXT firstname
        TEXT role
        TEXT password
    }
    groups {
        INTEGER id PK
        TEXT name
    }
    musics {
        INTEGER id PK
        TEXT title
        INTEGER group_id FK
    }
    concerts {
        INTEGER id PK
        TEXT address
        TEXT city
        DATE date
        TIME hour
    }
    images {
        INTEGER id PK
        TEXT title
        TEXT url
    }
```

| Table | Columns |
| --- | --- |
| `users` | `id`, `firstname` (not null), `role` (default `'none'`), `password` (Argon2 hash) |
| `groups` | `id`, `name` |
| `musics` | `id`, `title`, `group_id` → `groups.id` |
| `concerts` | `id`, `address` (nullable), `city`, `date` (nullable), `hour` (nullable) |
| `images` | `id`, `title` (nullable), `url` |

---

## Authentication and authorization

1. A client sends its credentials to `POST /auth/login`.
2. The API checks the Argon2 hash and returns a JWT (`sub` = user id, with an expiration claim).
3. The client sends the token on protected routes:

   ```
   Authorization: Bearer <access_token>
   ```

4. `get_current_user` decodes the token and loads the user from the database. An invalid or expired token, or an unknown user, returns `401`.
5. `require_role(UserRole.ADMIN)` returns `403` when the user is not an admin.

**Roles**

| Role | Meaning |
| --- | --- |
| `none` | Default role, no special privileges |
| `admin` | Can create, update and delete content and create users |

**Rule of thumb:** every `GET` route is public, every `POST`, `PUT` and `DELETE` route requires an admin.

---

## API reference

### Authentication

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/auth/login` | Public | Log in and get an access token |

Request body:

```json
{ "firstname": "YourName", "password": "your-password" }
```

Response:

```json
{ "access_token": "<jwt>", "token_type": "bearer" }
```

Returns `401` when the first name or password is incorrect.

### Users

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/user/users` | Admin | Create a user |

Request body:

```json
{ "firstname": "Alex", "role": "none", "password": "secret" }
```

`role` must be `none` or `admin`. The response contains `id`, `firstname` and `role` (the password is never returned).

### Groups

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/groups/` | Public | List all groups |
| `GET` | `/groups/{group_id}` | Public | Get one group |
| `POST` | `/groups/` | Admin | Create a group |
| `PUT` | `/groups/{group_id}` | Admin | Rename a group |
| `DELETE` | `/groups/{group_id}` | Admin | Delete a group **and all its musics** |

Body for `POST` and `PUT`: `{ "name": "string" }`

### Musics

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/musics/` | Public | List all musics |
| `GET` | `/musics/{music_id}` | Public | Get one music |
| `GET` | `/musics/group/{group_id}` | Public | List the musics of a group |
| `POST` | `/musics/` | Admin | Create a music |
| `PUT` | `/musics/{music_id}` | Admin | Update a music |
| `DELETE` | `/musics/{music_id}` | Admin | Delete a music |

Body for `POST` and `PUT`: `{ "title": "string", "group_id": 1 }`

Returns `404` when the referenced group does not exist.

### Concerts

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/concerts/` | Public | List all concerts, most recent date first |
| `GET` | `/concerts/{concert_id}` | Public | Get one concert |
| `POST` | `/concerts/` | Admin | Create a concert |
| `PUT` | `/concerts/{concert_id}` | Admin | Update a concert |
| `DELETE` | `/concerts/{concert_id}` | Admin | Delete a concert |

Body for `POST` and `PUT`:

```json
{
  "address": "12 Main Street",
  "city": "Brussels",
  "date_concert": "2027-03-14",
  "time_concert": "20:30:00"
}
```

Only `city` is required. `address`, `date_concert` and `time_concert` are optional.

### Images

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/images/` | Public | List all images |
| `GET` | `/images/{image_id}` | Public | Get one image |
| `POST` | `/images/` | Admin | Upload an image (multipart form) |
| `PUT` | `/images/{image_id}` | Admin | Update the title (form field) |
| `DELETE` | `/images/{image_id}` | Admin | Delete the image from the database and from R2 |

Upload example:

```bash
curl -X POST http://127.0.0.1:8000/images/ \
  -H "Authorization: Bearer <access_token>" \
  -F "title=Concert at the Ancienne Belgique" \
  -F "file=@photo.jpg"
```

Accepted extensions: `.jpg`, `.jpeg`, `.png`, `.webp`. Any other format returns `400`.

Response:

```json
{ "id": 1, "title": "Concert at the Ancienne Belgique", "url": "https://pub-xxxx.r2.dev/<uuid>.jpg" }
```

### Common error responses

| Status | Meaning |
| --- | --- |
| `400` | Invalid input (for example an unsupported image format) |
| `401` | Missing, invalid or expired token, or wrong login credentials |
| `403` | Authenticated but not an admin |
| `404` | Resource not found |
| `422` | Request validation error (FastAPI / Pydantic) |

---

## Image storage

Images are stored in **Cloudflare R2**, not on the API server's disk, so they survive redeployments.

- On upload, the file is renamed to a random UUID plus its original extension and sent to the bucket.
- The resulting public URL (`R2_PUBLIC_URL` + file name) is saved in the `images` table.
- If saving to the database fails after the upload, the file is removed from R2 so no orphan file is left behind.
- On delete, the database row is removed first, then the file is deleted from R2.

---

## CORS

Allowed origins are defined in `app/main.py`:

- `http://localhost:3000`
- `http://127.0.0.1:3000`
- `http://localhost:5173`
- `https://www.bumblebees.band`
- `https://www.bumblebees-frontend.vercel.app`
- `https://hervevandendrisse.com`

Credentials, all methods and all headers are allowed. Add your frontend URL to this list when deploying a new frontend.

---

## Architecture notes

The code follows a simple layered design:

```
Router  →  (Service)  →  Repository  →  Turso (libSQL)
```

- **Routers** define the HTTP endpoints, validate input and map results to JSON.
- **Services** hold business logic where it exists (user creation, login).
- **Repositories** contain all SQL, using parameterized queries (`?` placeholders) to prevent SQL injection.
- **Models** are plain Python classes; **schemas** are Pydantic models used for request and response validation.
