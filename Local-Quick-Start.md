## Prerequisites

- Docker with Docker Compose support

## Environment Setup

Create or edit `docker/.env` for local development. At minimum, set:

- `DEBUG=True`
- `DJANGO_SECRET_KEY`
- `ALLOWED_HOSTS=localhost,127.0.0.1`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`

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
