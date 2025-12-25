# CLAUDE.md - Python Project Example

Complete CLAUDE.md for a Python/FastAPI project.

---

## Template

```markdown
# ProjectName

FastAPI backend with PostgreSQL database.

## Tech Stack
- Python 3.11+
- FastAPI
- SQLAlchemy 2.0
- PostgreSQL 15
- Pydantic v2
- Poetry for dependency management

## Project Structure
```
src/
├── api/
│   ├── routes/      # API route handlers
│   ├── deps.py      # Dependencies (auth, db)
│   └── main.py      # FastAPI app setup
├── core/
│   ├── config.py    # Settings/configuration
│   └── security.py  # Auth utilities
├── models/          # SQLAlchemy models
├── schemas/         # Pydantic schemas
├── services/        # Business logic
└── utils/           # Helper functions

tests/
├── api/             # API tests
├── services/        # Service tests
└── conftest.py      # Pytest fixtures
```

## Commands
```bash
poetry install       # Install dependencies
poetry run uvicorn src.api.main:app --reload  # Dev server
poetry run pytest    # Run tests
poetry run pytest --cov  # Tests with coverage
poetry run ruff check .  # Linting
poetry run mypy .    # Type checking
```

## Coding Standards

### Python
- Type hints on all functions
- Docstrings for public functions (Google style)
- Use dataclasses or Pydantic for data structures
- Async/await for I/O operations

### Naming
- Classes: PascalCase
- Functions/variables: snake_case
- Constants: UPPER_SNAKE_CASE
- Private: _prefixed

### FastAPI
- Use dependency injection
- Pydantic schemas for request/response
- HTTPException for errors
- Background tasks for long operations

## Important Files
- `src/core/config.py` - Settings from environment
- `src/api/deps.py` - Shared dependencies
- `alembic/` - Database migrations
- `pyproject.toml` - Project configuration

## Environment Variables
```
DATABASE_URL=postgresql://localhost/mydb
SECRET_KEY=your-secret-key
DEBUG=true
```

## Database
```bash
# Run migrations
poetry run alembic upgrade head

# Create new migration
poetry run alembic revision --autogenerate -m "description"
```

## Testing
- pytest for all tests
- pytest-asyncio for async tests
- Factory Boy for test data
- Coverage target: 80%+

## Don't
- Don't commit .env files
- Don't use `# type: ignore` without reason
- Don't skip migrations
- Don't hardcode secrets
- Don't use mutable default arguments
```

---

## Customization

### For Django

Replace FastAPI sections:
```markdown
## Tech Stack
- Python 3.11+
- Django 5.0
- Django REST Framework
- PostgreSQL 15

## Commands
python manage.py runserver    # Dev server
python manage.py test         # Run tests
python manage.py migrate      # Run migrations
```

### For Flask

```markdown
## Tech Stack
- Python 3.11+
- Flask 3.0
- SQLAlchemy 2.0
- Flask-RESTful

## Commands
flask run                     # Dev server
pytest                        # Run tests
```

### For Data Science

Add:
```markdown
## Tech Stack
- pandas
- numpy
- scikit-learn
- jupyter

## Commands
jupyter lab                   # Start Jupyter
```

---

## See Also

- [Minimal Example](Examples-CLAUDE-md-Minimal) - Bare minimum
- [TypeScript Example](Examples-CLAUDE-md-TypeScript) - TypeScript project
- [CLAUDE.md Guide](Configuration-CLAUDE-md) - Complete documentation
