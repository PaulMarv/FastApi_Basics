# FastAPI Product API

A small FastAPI project for learning how to build a REST API with PostgreSQL, SQLAlchemy, Pydantic, and environment variables.

## Features

- FastAPI app with product CRUD routes
- PostgreSQL database connection with SQLAlchemy
- Pydantic model validation
- Environment-based database configuration
- CORS enabled for `http://localhost:3000`

## Requirements

- Python 3.13+
- PostgreSQL
- A PostgreSQL database named `todo_db`

## Setup

Create and activate a virtual environment:

```zsh
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```zsh
python -m pip install fastapi uvicorn sqlalchemy psycopg2 python-dotenv
```

Create a `.env` file from the example:

```zsh
cp .env.example .env
```

Update `.env` with your PostgreSQL connection string:

```env
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/todo_db
```

If your password contains special characters, URL-encode them. For example, `@` becomes `%40`.

## Run The App

Start the development server:

```zsh
python -m uvicorn main:app --reload
```

Open the API in your browser:

```text
http://127.0.0.1:8000
```

Interactive API docs:

```text
http://127.0.0.1:8000/docs
```

## Main Endpoints

- `GET /` - health check message
- `GET /products` - list all products
- `GET /products/{product_id}` - get one product
- `POST /products` - create a product
- `PUT /products/{product_id}` - update a product
- `DELETE /products/{product_id}` - delete a product

## Project Files

- `main.py` - FastAPI routes and app setup
- `database.py` - database engine and session setup
- `database_models.py` - SQLAlchemy database models
- `model.py` - Pydantic request/response model
- `.env.example` - example environment variables
