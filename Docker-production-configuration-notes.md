(WORK IN PROGRESS)

## Customize the docker services configuration

The default web stack will store database and log data in docker volumes.

You can customize where data/logs are stored by adding a `docker-compose.overrides.yml` file

```
version: "2.1"
services:

  production:
    volumes:
      # Add a custom config for pootle
      - /apps/pootle/pootle.conf:/app/pootle.conf

  postgres:
    volumes:
      # Persist postgres data to a directory on host filesystem
      - /apps/postgres/data:/var/lib/postgresql/data

  redis:
    volumes:
      # Persist redis data to a directory on host filesystem
      - /apps/redis/data:/data

volumes:
  production-logs:/apps/pootle/logs
  web-logs:/apps/nginx/logs

```