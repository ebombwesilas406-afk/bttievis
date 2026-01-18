# bttievis Django Project

This is a full-blown Django project scaffold for an Electronic Voting System (MVP).

## Project Structure

- `bttievis/` - main project directory
- `core/` - main application with the following models:
  - User
  - Election
  - Position
  - Candidate
  - VoterState
  - Vote
  - AuditLog
- `templates/` - contains all Django templates and HTMX support
- `static/` - contains all static assets
- `Dockerfile` - Docker configuration for the project
- `docker-compose.dev.yml` - Docker Compose file for development
- `.github/workflows/ci.yml` - GitHub CI workflow to run tests and lint
- `requirements.txt` - Python requirements file
- `.env.example` - example environment variables
- `settings.py` - configured settings for sqlite3 (dev) and PostgreSQL (prod)
- `manage.py` - Django manage script
- `LICENSE` - MIT License

## Installation

1. Clone the repository.
2. Install dependencies from `requirements.txt`.
3. Configure your `.env` file based on `.env.example`.
4. Run migrations:
   ```bash
   python manage.py migrate
   ```
5. Run the development server:
   ```bash
   python manage.py runserver
   ```

## Environment Variables
- `DATABASE_URL` - Connection string for the PostgreSQL database in production.
- `FEATURE_ADMISSION_ONLY` - Toggles admission-number-only mode.
- Media storage configured to use local storage in development and S3 for production when configured.

## Usage
- Default authentication is via `admission_number` and `password`.
- Create models, views, and adjust configurations as necessary.
