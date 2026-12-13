# OurAPI2026 — University Report REST API

A Flask-based REST API for managing university students and their academic reports. The project is built with Flask, Flask-Smorest, Flask-SQLAlchemy, and Marshmallow, with SQLite used for local persistence.

## Features

- Student and report management through REST endpoints.
- Authentication resources and user-related database models.
- SQLAlchemy models and database initialization.
- Request validation and serialization with Marshmallow.
- Interactive API documentation with Swagger UI.

> The exact available routes and request schemas are defined by the registered API blueprints. Start the application and consult Swagger UI for the current API contract.

## Technology stack

- Python
- Flask
- Flask-Smorest
- Flask-SQLAlchemy / SQLAlchemy
- Marshmallow
- SQLite
- Docker (configuration included in the repository)

## Repository structure

```text
OurAPI2026/
├── models/                 # Database models (students, reports, users, tokens, etc.)
├── resources/              # API resources / blueprints (students, reports, authentication)
├── instance/               # Local instance data (for example, SQLite database)
├── classroom2.py           # Main Flask-Smorest application entry point
├── app.py                  # Earlier application implementation
├── classroom1.py           # Earlier classroom implementation
├── db.py                   # SQLAlchemy database extension
├── schemas.py              # Marshmallow schemas
├── requirements.txt        # Python dependencies
├── dockerfile              # Docker configuration
└── README.md
```

Some files represent earlier iterations of the coursework. The current application entry point shown in the project is `classroom2.py`.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/foertexx/OurAPI2026.git
cd OurAPI2026
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the application

```bash
flask --app classroom2 run --debug
```

The local server is available at:

```text
http://127.0.0.1:5000
```

## API documentation

Open Swagger UI while the server is running:

```text
http://127.0.0.1:5000/swagger-ui
```

Use the Swagger interface to inspect the registered endpoints, required fields, response formats, and try requests.

## Database

The application configures SQLite with the database URI:

```text
sqlite:///university.db
```

The database tables are initialized when the application starts. Local database files and environment-specific data should not be committed to Git.

## Docker

A Docker configuration is included. Build and run it from the repository root after confirming that the Dockerfile copies all application packages and required files:

```bash
docker build -t ourapi2026 -f dockerfile .
docker run --rm -p 5000:5000 ourapi2026
```

Then visit `http://127.0.0.1:5000/swagger-ui`.

## Security notes

- Do not commit real passwords, API keys, tokens, or local database files.
- If a development administrator account is created automatically, replace its default password and move credentials to environment variables before sharing or deploying the application.
- Use a production WSGI server and disable debug mode outside local development.

## Development checklist

- [ ] Verify all student, report, and authentication endpoints in Swagger UI.
- [ ] Add automated tests for successful requests, validation errors, and missing records.
- [ ] Confirm relationships and cascading behavior between database models.
- [ ] Verify Docker builds and starts the application successfully.
- [ ] Move development credentials and configuration to environment variables.

---

Repository: [foertexx/OurAPI2026](https://github.com/foertexx/OurAPI2026)
