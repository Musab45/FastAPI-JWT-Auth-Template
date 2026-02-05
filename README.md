# FastAPI JWT Auth Template

A production-ready FastAPI application template with JWT authentication, user management, and PostgreSQL database integration.

## Features

- 🔐 JWT-based authentication (access & refresh tokens)
- 👤 User registration and management
- 🗄️ PostgreSQL database with SQLAlchemy ORM
- 🏗️ Clean architecture with repositories and services
- 📝 Pydantic validation for request/response models
- 🔒 Password hashing with bcrypt
- 🚦 Rate limiting with SlowAPI
- 📚 Auto-generated API documentation

## Project Structure

```
app/
├── api/v1/          # API routes (auth, users)
├── core/            # Core utilities (security, exceptions)
├── db/              # Database configuration and repositories
├── models/          # SQLAlchemy models
├── schemas/         # Pydantic schemas
└── services/        # Business logic
```

## Requirements

- Python 3.9+
- PostgreSQL

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd FastAPI-JWT-Auth-Template
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file in the root directory:
```env
# Application
APP_NAME="BootCamp API"
APP_VERSION="1.0.0"
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# JWT
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
```

5. Set up the database:
```bash
# Create your PostgreSQL database
createdb your_database_name
```

## Running the Application

Start the development server:
```bash
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`

## API Documentation

Once running, visit:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## API Endpoints

### Authentication
- `POST /api/v1/auth/register` - Register a new user
- `POST /api/v1/auth/login` - Login and get tokens
- `POST /api/v1/auth/refresh` - Refresh access token

### Users
- `GET /api/v1/users/me` - Get current user profile
- `PUT /api/v1/users/me` - Update current user profile