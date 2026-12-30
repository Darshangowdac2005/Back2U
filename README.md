# Back2U — Lost & Found Management System

Back2U is a campus-focused lost-and-found platform that helps students and staff report missing items, browse found-item listings, submit ownership claims, and manage resolutions through an admin workflow.

The application is built with a **Flet web interface**, a **Flask REST API**, and **MySQL**.

## Features

### For users
- **Account registration and login** with bcrypt password hashing and JWT-based authentication.
- **Browse listings** of lost and found items.
- **Search and filter** listings by keyword and status.
- **Report an item** with a title, description, category, and lost/found status.
- **Submit a claim** with ownership-verification details.
- **Password recovery** using an email OTP with a 15-minute validity window.

### For administrators
- **Review pending claims** and approve or reject them.
- **Resolve listings** when a claim is approved.
- **Manage categories** by creating, listing, editing, and deleting them.
- **Email notifications** for password recovery and claim-resolution updates.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Python, Flet, Requests |
| Backend | Python, Flask, Flask-CORS |
| Database | MySQL, mysql-connector-python |
| Authentication | PyJWT, bcrypt |
| Configuration | python-dotenv |
| Notifications | SMTP email |

## How it works

```text
            Flet Web Interface
                    |
                    | HTTP / JSON
                    v
              Flask REST API
                    |
          +---------+----------+
          |         |          |
       Auth     Item & Claim  Admin
       Routes     Routes     Routes
          |         |          |
          +---------+----------+
                    |
                  MySQL
                    |
             Email Notifications
```

The frontend communicates with the backend through the API client. The backend handles authentication, item and claim workflows, category management, and database operations.

## Getting started

### Prerequisites

- Python installed
- MySQL Server running locally
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Darshangowdac2005/Back2U.git
cd Back2U
```

### 2. Configure and start the backend

Open a terminal:

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create your local environment file:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Edit `.env` and enter your MySQL credentials. The application creates the `back2u` database and required tables during backend startup, so the configured MySQL user needs permission to create the database if it does not already exist.

Start the API:

```bash
python server.py
```

The Flask API runs at `http://127.0.0.1:5000`.

### 3. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install the frontend dependencies and launch the application:

```bash
pip install -r requirements.txt
python main.py
```

The Flet interface opens in your browser at `http://localhost:8550`.

By default, the frontend connects to `http://127.0.0.1:5000/api`. To use a different backend URL, set the `API_BASE_URL` environment variable before launching the frontend.

## Environment variables

The backend reads its settings from `backend/.env`.

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Secret used to sign JWTs. Set a strong, private value. |
| `MYSQL_HOST` | MySQL host, usually `localhost`. |
| `MYSQL_USER` | MySQL username. |
| `MYSQL_PASSWORD` | MySQL password. |
| `MYSQL_DB` | Database name. Use `back2u`. |
| `EMAIL_SENDER` | Sender address used for outgoing email. |
| `EMAIL_HOST` | SMTP server hostname. |
| `EMAIL_USER` | SMTP login username. |
| `EMAIL_PASS` | SMTP login password or app password. |
| `EMAIL_PORT` | SMTP port; defaults to `587`. |

The email settings are optional for local exploration. Email delivery requires valid SMTP configuration. Never commit your real `.env` file or credentials.

## API overview

All API routes are served by the Flask backend on port `5000`.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/signup` | Register an account |
| `POST` | `/api/auth/login` | Log in and receive a JWT |
| `POST` | `/api/auth/forgot-password` | Request a password-reset OTP |
| `POST` | `/api/auth/reset-password` | Reset a password using an OTP |
| `GET` | `/api/items` | Browse items; supports status and search filters |
| `POST` | `/api/items` | Report a lost or found item |
| `POST` | `/api/items/{item_id}/claim` | Submit an item claim |
| `GET` | `/api/categories` | List available categories |
| `GET` | `/api/admin/claims/pending` | View pending claims (admin) |
| `POST` | `/api/admin/claims/resolve` | Approve or reject a claim (admin) |
| `GET` | `/api/admin/categories` | List categories (admin) |
| `POST` | `/api/admin/categories` | Create a category (admin) |
| `PUT` | `/api/admin/categories/{category_id}` | Update a category (admin) |
| `DELETE` | `/api/admin/categories/{category_id}` | Delete a category (admin) |

The API also exposes `GET /` as a simple backend status response.

## Project structure

```text
Back2U/
├── backend/
│   ├── config/          # MySQL connection and database setup
│   ├── models/          # User, item, claim, and notification models
│   ├── routes/          # Authentication, item, category, and admin APIs
│   ├── utils/           # Security and notification helpers
│   ├── server.py        # Flask application entry point
│   └── requirements.txt
├── frontend/
│   ├── components/      # Reusable Flet UI components
│   ├── views/           # Login, signup, listings, reporting, and admin views
│   ├── api_client.py    # HTTP client for the Flask API
│   ├── main.py          # Flet application entry point
│   └── requirements.txt
├── schema.sql           # Reference database schema
└── README.md
```

## Notes

- The project is designed to run locally with a MySQL instance and two Python environments (backend and frontend).
- The `backend/.env.example` file contains placeholders; replace them with your own local configuration.
- The default frontend API URL is intended for local development.
- Set a strong JWT secret and configure SMTP credentials before using the application outside a local development environment.

---

Built as a software development project by **Darshan Gowda C.**
