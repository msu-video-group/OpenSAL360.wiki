## Prerequisites

- Docker with Docker Compose support

## Environment Setup

Create or edit `docker/.env` for local development using the following example:

```
DEBUG=True
DJANGO_SECRET_KEY=your_secret_code
POSTGRES_DB=salimouse
POSTGRES_USER=salimouse
POSTGRES_PASSWORD=your_password
DB_HOST=db
DB_PORT=5432
ALLOWED_HOSTS=localhost,127.0.0.1
NEW_RELIC_LICENSE_KEY=your_license
```

For local development, you can leave the placeholder values as shown above. The application will still start successfully. Before deploying to production, make sure to replace all placeholder values with secure, production-ready credentials.

## Start the Debug Stack

If you are running the project from Windows, you may need to normalize the line endings of the entrypoint script first:

```bash
dos2unix web/entrypoint.sh
```

Then start the stack:

```bash
docker compose -f docker-compose.debug.yml up
```

The main services are:

- `web`: Django application
- `db`: PostgreSQL

## Access the Application

- Main site: `http://localhost/`
- Admin panel: `http://localhost/admin/`

## Create an Admin User

```bash
docker compose -f docker-compose.debug.yml exec web python manage.py createsuperuser
```

## Useful Development Commands

Open a Django shell:

```bash
docker compose -f docker-compose.debug.yml exec web python manage.py shell
```

View logs:

```bash
docker compose -f docker-compose.debug.yml logs -f web
docker compose -f docker-compose.debug.yml logs -f db
```
