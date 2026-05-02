# FastAPI Registration Service

A simple FastAPI service with a user registration endpoint using SQLite database.

## Features

- User registration endpoint (`POST /register`)
- Username and email uniqueness validation
- Secure password hashing with SHA-256 and salt
- SQLite database with SQLAlchemy ORM
- Automatic database table creation
- List users endpoint (`GET /users`)
- Interactive API documentation (Swagger UI) at `/docs`

## API Endpoints

### `GET /`
Returns service information.

**Response:**
```json
{
  "message": "Registration Service API",
  "docs": "/docs"
}
```

### `POST /register`
Registers a new user.

**Request body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securepassword123"
}
```

**Success response (201):**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com",
  "created_at": "2023-10-01T12:00:00"
}
```

**Error responses:**
- `400 Bad Request` - Username or email already exists

### `GET /users`
Returns list of all registered users.

**Response:**
```json
[
  {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "created_at": "2023-10-01T12:00:00"
  }
]
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/sam-molty/fastapi-registration-service.git
cd fastapi-registration-service
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Start the server:
```bash
python main.py
```
or
```bash
uvicorn main:app --reload
```

2. The server will start at `http://localhost:8000`

3. Access the interactive API documentation at `http://localhost:8000/docs`

## Database

- Uses SQLite with SQLAlchemy ORM
- Database file: `users.db` (created automatically in the project root)
- Table `users` with columns: id, username, email, password_hash, salt, created_at, updated_at

## Password Security

- Passwords are hashed using SHA-256 with a random 16-byte salt
- Salt is stored alongside the hash for verification
- Plain passwords are never stored in the database

## Development

### Running tests
```bash
# Install test dependencies
pip install pytest httpx

# Run tests
pytest
```

### Code structure
- `main.py` - Main application with all endpoints and database setup
- `requirements.txt` - Python dependencies
- `.gitignore` - Git ignore file

## License

MIT