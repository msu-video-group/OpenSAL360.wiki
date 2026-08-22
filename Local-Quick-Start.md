## Prerequisites

- Docker with Docker Compose support

## Environment Setup

Create or edit `docker/.env` for local development using the following example:

```
DEBUG=True
DJANGO_SECRET_KEY=NVdN600SaATap0NM-5ULCOMU-zgi-NXHwOa5jGymI9G8TmG8NkyM1hF7HRD2tqkS
POSTGRES_DB=salimouse
POSTGRES_USER=salimouse
POSTGRES_PASSWORD=VTfjGTgnwkGrOKLDd5lBs9Bz1e_kBYVoj_PY-WxS
DB_HOST=db
DB_PORT=5432
ALLOWED_HOSTS=localhost,127.0.0.1
NEW_RELIC_LICENSE_KEY=bef0e8a4a826645f90b31be15911cdbdb0e4605f
```

For local development, you can leave the random values as shown above. The application will still start successfully. Before deploying to production, make sure to replace all placeholder values with secure, production-ready credentials.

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
