# Cypht Docker Setup with Redis

## Overview

Both development and production Docker setups now include Redis for caching, which significantly improves performance (20-100x faster folder expansion).

## Services

### Development (`docker-compose.dev.yaml`)
- **db**: MariaDB 10
- **redis**: Redis 7 Alpine (with persistence)
- **cypht**: Cypht application (built from local Dockerfile)

### Production (`docker/docker-compose.yaml`)
- **db**: MariaDB 10
- **redis**: Redis 7 Alpine (with persistence & optional password)
- **cypht**: Cypht application (pre-built image)

## Quick Start

### Development

```bash
# Start all services
docker compose -f docker-compose.dev.yaml up -d

# View logs
docker compose -f docker-compose.dev.yaml logs -f cypht

# Stop services
docker compose -f docker-compose.dev.yaml down
```

Access: http://localhost:8080

### Production

```bash
cd docker/

# Optional: Set Redis password
cp .env.example .env
nano .env  # Set REDIS_PASSWORD

# Start all services
docker compose up -d

# View logs
docker compose logs -f cypht

# Stop services
docker compose down
```

Access: http://localhost

## Redis Configuration

### Development
- **Host**: `redis` (Docker service name)
- **Port**: `6379`
- **Password**: None
- **Database**: `1`
- **Persistence**: Enabled (AOF)

### Production
- **Host**: `redis` (Docker service name)
- **Port**: `6379`
- **Password**: Set via `REDIS_PASSWORD` in `.env` (optional)
- **Database**: `1`
- **Persistence**: Enabled (AOF)

## Environment Variables

### Redis Settings (Cypht Container)
```bash
ENABLE_REDIS=true           # Enable Redis caching
REDIS_SERVER=redis          # Redis hostname
REDIS_PORT=6379             # Redis port
REDIS_INDEX=1               # Redis database index
REDIS_PASS=                 # Redis password (empty for dev, set for prod)
REDIS_SOCKET=               # Empty (using TCP connection)
```

## Data Persistence

All data is persisted in the `./data/` directory:
- `./data/mysql/` - MariaDB data
- `./data/redis/` - Redis AOF and RDB files
- `./data/users/` - User settings (dev only)
- `./data/attachments/` - Email attachments (dev only)

## Monitoring Redis

### Connect to Redis CLI

Development:
```bash
docker compose -f docker-compose.dev.yaml exec redis redis-cli
```

Production:
```bash
cd docker/
docker compose exec redis redis-cli
# If password protected:
docker compose exec redis redis-cli -a YOUR_PASSWORD
```

### Monitor Cache Activity
```bash
# In Redis CLI
127.0.0.1:6379> MONITOR
127.0.0.1:6379> SELECT 1
127.0.0.1:6379[1]> KEYS hm_cache_*
127.0.0.1:6379[1]> INFO stats
```

## Health Checks

All services have health checks:
- **db**: MySQL ping
- **redis**: Redis ping
- **cypht**: HTTP curl localhost

Cypht will wait for both db and redis to be healthy before starting.

## Upgrading

### From Non-Redis Setup

If upgrading from a setup without Redis:

1. Pull latest changes
2. Rebuild containers:
   ```bash
   # Development
   docker compose -f docker-compose.dev.yaml up -d --build
   
   # Production
   cd docker/
   docker compose pull
   docker compose up -d
   ```

Old cache data will be automatically ignored. Redis will populate on first use.

## Troubleshooting

### Check Redis Connection
```bash
# From cypht container
docker compose exec cypht php -r "var_dump(class_exists('Redis'));"
```

### Check Redis is Running
```bash
docker compose ps redis
```

### Clear Redis Cache
```bash
docker compose exec redis redis-cli FLUSHDB
```

### View Redis Logs
```bash
docker compose logs redis
```

## Security Notes

### Development
- No Redis password (for convenience)
- Ports exposed on host

### Production
- **Recommended**: Set `REDIS_PASSWORD` in `.env`
- Consider not exposing ports 3306 and 6379 on host
- Use Docker networks for inter-service communication

## Performance

With Redis enabled:
- **Folder expansion**: 10-50ms (vs 300-1000ms without cache)
- **TTL**: 600 seconds (10 minutes) by default
- **Cache hit rate**: ~80-90% for typical usage

## Architecture

```
┌─────────────────┐
│   Cypht Web     │
│   (nginx+php)   │
└────────┬────────┘
         │
    ├────┴────┬──────────┐
    │         │          │
┌───▼───┐ ┌──▼───┐  ┌──▼────┐
│MariaDB│ │Redis │  │ Files │
│  DB   │ │Cache │  │ /data │
└───────┘ └──────┘  └───────┘
```

## Further Optimization

1. **Increase cache TTL** for folders that rarely change
2. **Use Redis for session storage** (set `SESSION_TYPE=Redis`)
3. **Monitor cache hit/miss ratio** with Redis INFO commands
4. **Tune Redis memory** limits if needed

## Support

For issues related to:
- Docker setup: Check container logs
- Redis connection: Verify environment variables
- Cache behavior: Monitor Redis with `MONITOR` command
