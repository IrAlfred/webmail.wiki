```
# Example docker-compose with Docker networking support using PostgreSQL
# This demonstrates how to use Cypht with Docker networks and a PostgreSQL backend.
#
# Note: PostgreSQL does not have the same host-qualified user problem as MariaDB/MySQL.
# The official postgres image already creates the database and user from env vars,
# and its default pg_hba.conf allows connections from other containers in the same
# Docker network using password authentication.

services:
  db:
    image: postgres:16
    # Ports are commented out when using internal networks only
    # ports:
    #   - "5432:5432"
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=cypht
      - POSTGRES_USER=cypht
      - POSTGRES_PASSWORD=cypht_password
    healthcheck:
      # Healthcheck uses localhost since it runs inside the container
      test: ["CMD-SHELL", "pg_isready -U cypht -d cypht -h localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - cypht-internal

  cypht:
    image: cypht/cypht:latest
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "81:80"
    environment:
      - AUTH_USERNAME=admin
      - AUTH_PASSWORD=admin
      - DB_CONNECTION_TYPE=host
      - DB_DRIVER=pgsql
      - DB_HOST=db        # Use service name for Docker network connection
      - DB_PORT=5432
      - DB_NAME=cypht
      - DB_USER=cypht
      - DB_PASS=cypht_password
      - SESSION_TYPE=DB
      - USER_CONFIG_TYPE=DB
    volumes:
      - ./data/log/nginx:/var/log/nginx
      - ./data/log/php:/var/log/php
      - ./data/log/supervisord:/var/log/supervisord
      - ./data/fonts:/usr/local/share/cypht/site/fonts
    networks:
      - cypht-webmail
      - cypht-internal

networks:
  cypht-webmail:
    external: true
  cypht-internal:
    external: false



```