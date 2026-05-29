## Prerequisites

- Docker with Docker Compose support
- a public domain name pointed to the target server
- ports `80` and `443` available on the host

## Environment Setup

Before deploying publicly, update `docker/.env` with production values. At minimum, review:

- `DEBUG=False`
- `DJANGO_SECRET_KEY`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `ALLOWED_HOSTS`

If you use New Relic monitoring in production, also set:

- `NEW_RELIC_LICENSE_KEY`

## Review Deployment Files

Check these files before going live:

- `docker-compose.production.yml`
- `docker/nginx/nginx.conf`
- `docker/certbot/init-certificate.sh`

## Configure the Domain

The repository uses placeholder domains: `example.com` and `your@email.com`. Replace them with your real domain in:

- `docker/nginx/nginx.conf`
- `docker/certbot/init-certificate.sh`

## Initialize TLS Certificates

Run the certificate bootstrap script:

```bash
./docker/certbot/init-certificate.sh
```

This script:

- downloads recommended TLS parameters if needed
- creates a temporary dummy certificate
- starts Nginx
- requests a real Let's Encrypt certificate
- reloads Nginx after the certificate is issued

## Start the Production Stack

```bash
docker compose -f docker-compose.production.yml up --build -d
```

The main services are:

- `web`: Django application
- `db`: PostgreSQL
- `nginx`: public HTTP and HTTPS entrypoint
- `certbot`: certificate management

## Access the Application

- Main site: `https://<your-domain>/`
- Admin panel: `https://<your-domain>/admin/`

## Notes

- Certificate files are stored under `app_data/certbot/`.
