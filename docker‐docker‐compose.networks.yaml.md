```
# Example docker-compose with Docker networking support
# This demonstrates how to use Cypht with Docker networks
# The init-db.sh script ensures the database user works with Docker networking

services:
  db:
    image: mariadb:10
    # Ports are commented out when using internal networks only
    # ports:
    #   - "3306:3306"
    volumes:
      - ./data/mysql:/var/lib/mysql
      # Mount the initialization script to create user with Docker network permissions
      - ./docker/init-db.sh:/docker-entrypoint-initdb.d/01-init-user.sh:ro
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=cypht
      - MYSQL_USER=cypht
      - MYSQL_PASSWORD=cypht_password
    healthcheck:
      # Healthcheck uses localhost since it runs inside the container
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-ucypht", "-pcypht_password"]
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
      - DB_DRIVER=mysql
      - DB_HOST=db  # Use service name for Docker network connection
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