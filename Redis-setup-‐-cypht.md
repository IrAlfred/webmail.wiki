# Redis setup - cypht

## Install redis-server

## Start redis-server

## Check status

```
redis-cli -h 127.0.0.1 -p 6379 ping

//output
PONG
```

### Check socket value

```
redis-cli config get unixsocket*

//output
1) "unixsocketperm"
2) "0"
3) "unixsocket"
4) ""
```
The value of the unix socket is empty in this case `4) ""`.



## Monitor

```
redis-cli monitor
```




# Redis with Docker

```
# this is a demo of using the production cypht image

services:
  db:
    image: mariadb:10
    ports:
      - "3306:3306"
    volumes:
      - ./data/mysql:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=cypht
      - MYSQL_USER=cypht
      - MYSQL_PASSWORD=cypht_password
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-ucypht", "-pcypht_password"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - ./data/redis:/data
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD:-}
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped

  cypht:
    image: cypht/cypht:2.4.2
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    ports:
      - "80:80"
    environment:
      - AUTH_USERNAME=admin
      - AUTH_PASSWORD=admin
      - DB_CONNECTION_TYPE=host
      - DB_DRIVER=mysql
      - DB_HOST=db
      - DB_NAME=cypht
      - DB_USER=cypht
      - DB_PASS=cypht_password
      - SESSION_TYPE=DB
      - USER_CONFIG_TYPE=DB
      # Redis Configuration
      - ENABLE_REDIS=true
      - REDIS_SERVER=redis
      - REDIS_PORT=6379
      - REDIS_INDEX=1
      - REDIS_PASS=${REDIS_PASSWORD:-}
      - REDIS_SOCKET=
    volumes:
      - ./data/log/nginx:/var/log/nginx
      - ./data/log/php:/var/log/php
      - ./data/log/supervisord:/var/log/supervisord
      - ./data/fonts:/usr/local/share/cypht/site/fonts
    restart: unless-stopped
```

## For development

```

# this file should be used for development, not production

services:
  db:
    image: mariadb:10
    ports:
      - "3306:3306"
    volumes:
      - ./data/mysql:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=root_password
      - MYSQL_DATABASE=cypht
      - MYSQL_USER=cypht
      - MYSQL_PASSWORD=cypht_password
    stop_grace_period: 30s
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - ./data/redis:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    stop_grace_period: 30s
  
  cypht:
    build:
      context: .
      dockerfile: ./docker/Dockerfile
      args:
        WITH_DEBUG: true
    depends_on:
      db:
        condition: service_started
      redis:
        condition: service_healthy
    volumes:
      - ./data/users:/var/lib/hm3/users
      - ./data/attachments:/var/lib/hm3/attachments
      - ./data/app_data:/var/lib/hm3/app_data
      - ./data/sqlite:/var/lib/hm3/sqlite
      # The following allow for some live code updates during development
      - ./lib:/usr/local/share/cypht/lib
      - ./modules:/usr/local/share/cypht/modules
      - ./scripts:/usr/local/share/cypht/scripts
    ports:
      - "8080:80"
    environment:
      - AUTH_USERNAME=admin
      - AUTH_PASSWORD=admin
      - DB_CONNECTION_TYPE=host
      - DB_DRIVER=mysql
      - DB_HOST=db
      - DB_NAME=cypht
      - DB_USER=cypht
      - DB_PASS=cypht_password
      - SESSION_TYPE=DB
      - USER_CONFIG_TYPE=DB
      # Redis Configuration
      - ENABLE_REDIS=true
      - REDIS_SERVER=redis
      - REDIS_PORT=6379
      - REDIS_INDEX=1
      - REDIS_PASS=
      - REDIS_SOCKET=
    extra_hosts:
      host.docker.internal: host-gateway  # for xdebug
    stop_grace_period: 30s
```
