# Student Management System – Backend

This is the Python (FastAPI) backend for the Student Management Module.

## Architecture

- FastAPI
- SQLAlchemy
- SQLite (Ready for Postgres on Render)
- Alembic
- PyJWT

## Local Setup

1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   .\venv\Scripts\Activate.ps1  # Windows
   # or source venv/bin/activate # Linux/Mac
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run migrations:
   ```bash
   alembic upgrade head
   ```
4. Run the server:
   ```bash
   uvicorn main:app --reload
   ```

*Note: On first startup, an admin user (`admin@school.com` / `password`) is automatically created for testing.*

## Deployment

Connect this repository to Render and deploy using the `render.yaml` Blueprint, or set it up as a Web Service using the commands in `render.yaml`.
