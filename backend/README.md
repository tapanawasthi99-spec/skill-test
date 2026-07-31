# School Management System - Backend

REST API server built with Node.js, Express, and PostgreSQL.

## Tech Stack

- **Runtime**: Node.js v18+
- **Framework**: Express.js
- **Database**: PostgreSQL
- **Authentication**: JWT (access token + refresh token, stored in HTTP-only cookies)
- **CSRF Protection**: HMAC-signed token verified on every mutating request via `x-csrf-token` header
- **Password Hashing**: Argon2
- **Validation**: Zod
- **Email**: Resend API

## Project Structure

```
backend/
src/
    config/             # DB pool, CORS, and env config
    middlewares/        # Auth, CSRF, API access guard, error handlers
    modules/            # Feature modules (router + controller + service + repository)
        auth/
        students/
        staffs/
        classes/
        sections/
        departments/
        notices/
        leave/
        class-teacher/
        roles-and-permissions/
        access-control/
        account/
        dashboard/
    routes/             # v1 router that mounts all modules
    shared/             # Shared repository helpers
    templates/          # Email HTML templates
    utils/              # DB query wrapper, error classes, helpers
```

## Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in the values listed below.

| Variable | Description |
|---|---|
| `PORT` | Port the server listens on (default: 5007) |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_ACCESS_TOKEN_SECRET` | Secret for signing access tokens |
| `JWT_REFRESH_TOKEN_SECRET` | Secret for signing refresh tokens |
| `CSRF_TOKEN_SECRET` | Secret for HMAC CSRF signing |
| `JWT_ACCESS_TOKEN_TIME_IN_MS` | Access token TTL in milliseconds |
| `JWT_REFRESH_TOKEN_TIME_IN_MS` | Refresh token TTL in milliseconds |
| `CSRF_TOKEN_TIME_IN_MS` | CSRF token TTL in milliseconds |
| `EMAIL_VERIFICATION_TOKEN_SECRET` | Secret for email verification tokens |
| `EMAIL_VERIFICATION_TOKEN_TIME_IN_MS` | Email token TTL in milliseconds |
| `PASSWORD_SETUP_TOKEN_SECRET` | Secret for password setup tokens |
| `PASSWORD_SETUP_TOKEN_TIME_IN_MS` | Password setup token TTL in milliseconds |
| `RESEND_API_KEY` | API key from resend.com |
| `MAIL_FROM_USER` | Sender address for outgoing emails |
| `UI_URL` | Frontend URL used in email links |
| `API_URL` | Backend URL used in email links |
| `COOKIE_DOMAIN` | Cookie domain (`localhost` for local dev) |

### 3. Create and seed the database

```bash
createdb school_mgmt
psql -d school_mgmt -f ../seed_db/tables.sql
psql -d school_mgmt -f ../seed_db/seed-db.sql
```

### 4. Start the server

```bash
npm start
```

Server starts on `http://localhost:5007`.

## Quick Start with Dev Script

A single script handles PostgreSQL installation (if needed), DB setup, seeding, and server startup.

```bash
# From project root
bash scripts/dev.sh start    # setup DB and start server
bash scripts/dev.sh test     # setup DB, run API tests, then stop

# From backend directory
npm run dev     # setup DB and start server
npm test        # setup DB, run API tests, then stop
```

## npm Scripts

| Script | Description |
|---|---|
| `npm start` | Start the server (no setup) |
| `npm run dev` | Set up DB if needed, then start the server |
| `npm test` | Set up DB, start server, run API tests, stop server |

## Authentication Flow

1. `POST /api/v1/auth/login` with `{ "username": "<email>", "password": "<password>" }`
2. Server sets three HTTP-only cookies: `accessToken`, `refreshToken`, `csrfToken`
3. All subsequent requests must include the `csrfToken` cookie value in the `x-csrf-token` request header
4. When the access token expires, call `GET /api/v1/auth/refresh` to rotate it

Default admin credentials:

```
username: admin@school-admin.com
password: 3OU4zn3q6Zh9
```

## API Reference

Base URL: `http://localhost:5007/api/v1`

All routes except login and refresh require a valid `accessToken` cookie and `x-csrf-token` header.

### Auth

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/login` | No | Login and receive session cookies |
| GET | `/auth/refresh` | No | Rotate access and CSRF tokens |
| POST | `/auth/logout` | Yes | Logout and clear cookies |
| GET | `/auth/verify-email/:token` | Token | Verify email address |
| POST | `/auth/setup-password` | Token | Set password after account creation |
| POST | `/auth/resend-email-verification` | Yes | Resend verification email |
| POST | `/auth/resend-pwd-setup-link` | Yes | Resend password setup link |
| POST | `/auth/reset-pwd` | Yes | Reset a user password |

### Students

| Method | Path | Description |
|---|---|---|
| GET | `/students` | List students. Optional query params: `name`, `className`, `section`, `roll` |
| POST | `/students` | Add a new student |
| GET | `/students/:id` | Get student detail |
| PUT | `/students/:id` | Update student |
| POST | `/students/:id/status` | Enable or disable student account (`{ "status": true/false }`) |

### Staffs

| Method | Path | Description |
|---|---|---|
| GET | `/staffs` | List all staff members |
| POST | `/staffs` | Add a new staff member |
| GET | `/staffs/:id` | Get staff detail |
| PUT | `/staffs/:id` | Update staff member |
| POST | `/staffs/:id/status` | Enable or disable staff account |

### Teachers

| Method | Path | Description |
|---|---|---|
| GET | `/teachers` | List all teachers |

### Classes

| Method | Path | Description |
|---|---|---|
| GET | `/classes` | List all classes |
| POST | `/classes` | Create a class |
| GET | `/classes/:id` | Get class detail |
| PUT | `/classes/:id` | Update class |
| DELETE | `/classes/:id` | Delete class |

### Sections

| Method | Path | Description |
|---|---|---|
| GET | `/sections` | List all sections |
| POST | `/sections` | Create a section |
| GET | `/sections/:id` | Get section detail |
| PUT | `/sections/:id` | Update section |
| DELETE | `/sections/:id` | Delete section |

### Departments

| Method | Path | Description |
|---|---|---|
| GET | `/departments` | List all departments |
| POST | `/departments` | Create a department |
| GET | `/departments/:id` | Get department detail |
| PUT | `/departments/:id` | Update department |
| DELETE | `/departments/:id` | Delete department |

### Notices

| Method | Path | Description |
|---|---|---|
| GET | `/notices` | List notices for the current user |
| POST | `/notices` | Create a notice |
| GET | `/notices/pending` | List notices pending approval |
| GET | `/notices/:id` | Get notice detail |
| PUT | `/notices/:id` | Update notice |
| POST | `/notices/:id/status` | Approve or reject a notice |
| GET | `/notices/recipients/list` | List recipient groups (compact) |
| GET | `/notices/recipients` | List recipient groups |
| POST | `/notices/recipients` | Create a recipient group |
| GET | `/notices/recipients/:id` | Get recipient group detail |
| PUT | `/notices/recipients/:id` | Update recipient group |
| DELETE | `/notices/recipients/:id` | Delete recipient group |

### Leave

| Method | Path | Description |
|---|---|---|
| GET | `/leave/policies` | List all leave policies |
| POST | `/leave/policies` | Create a leave policy |
| GET | `/leave/policies/me` | Get the leave policy assigned to the current user |
| PUT | `/leave/policies/:id` | Update a leave policy |
| POST | `/leave/policies/:id/status` | Approve or reject a policy |
| GET | `/leave/policies/:id/users` | Get users assigned to a policy |
| POST | `/leave/policies/:id/users` | Assign users to a policy |
| DELETE | `/leave/policies/:id/users` | Remove users from a policy |
| GET | `/leave/request` | Get current user leave history |
| POST | `/leave/request` | Submit a leave request |
| PUT | `/leave/request/:id` | Update a leave request |
| DELETE | `/leave/request/:id` | Delete a leave request |
| GET | `/leave/pending` | List all pending leave requests (admin) |
| POST | `/leave/pending/:id/status` | Approve or reject a leave request |

### Roles and Permissions

| Method | Path | Description |
|---|---|---|
| GET | `/roles` | List all roles and their permissions |

### Dashboard

| Method | Path | Description |
|---|---|---|
| GET | `/dashboard` | Get statistics and summary for the current user |

## Running API Tests

With the server already running:

```bash
node ../test-api.js
```

Or use `npm test` from the `backend` directory to have the script start and stop the server automatically.
