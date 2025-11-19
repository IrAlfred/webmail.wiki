# PHPUnit Test Configuration Quick Reference

## TL;DR - Quick Start (Automated)

```bash
# Interactive setup script (easiest)
./tests/phpunit/setup.sh
```

## TL;DR - Quick Start (Manual)

```bash
# 1. Create test database
mysql -u root -p -e "CREATE DATABASE cypht_test; CREATE USER 'cypht_test'@'localhost' IDENTIFIED BY 'cypht_test'; GRANT ALL PRIVILEGES ON cypht_test.* TO 'cypht_test'@'localhost'; FLUSH PRIVILEGES;"

# 2. Setup database tables
php scripts/setup_database.php

# 3. Run tests
vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml
```

## Configuration Priority (Highest to Lowest)

1. **Environment variables** (e.g., `export DB_NAME=my_test_db`)
2. **`.env.test`** (required - gitignored local config)
3. **Hard-coded defaults in `setup_db()` function**

Note: `.env.test` must exist. Copy from template: `cp .env.test.example .env.test`

## Common Use Cases

### First Time Setup
Create `.env.test` from template:
```bash
cp .env.test.example .env.test
# Then run tests
vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml
```

### Override Database Settings (Temporary)
```bash
export DB_NAME=my_custom_test_db
export DB_USER=my_test_user
export DB_PASS=my_test_pass
vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml
```

### Override Database Settings (Permanent - Local)
Create `.env.test`:
```bash
cp .env.test.example .env.test
# Edit .env.test with your values
nano .env.test
```

### Use Non-Standard MySQL Port
In `.env.test`:
```env
DB_HOST=127.0.0.1:3307
```

### Use PostgreSQL Instead of MySQL
In `.env.test`:
```env
DB_DRIVER=pgsql
DB_PORT=5432
```

### Use SQLite
In `.env.test`:
```env
DB_DRIVER=sqlite
DB_SOCKET=/tmp/cypht_test.db
```

## Files Involved in Test DB Configuration

| File | Purpose | Tracked in Git? |
|------|---------|----------------|
| `.env.test.example` | Template for test configuration | ✅ Yes |
| `.env.test` | Your local test config (required) | ❌ No (gitignored) |
| `tests/phpunit/bootstrap.php` | Loads .env.test | ✅ Yes |
| `tests/phpunit/mocks.php` | `setup_db()` function | ✅ Yes |

## Troubleshooting

**"Failed opening required '.env.test'" or similar**
```bash
# Create .env.test from template
cp .env.test.example .env.test
```

**"Access denied for user"**
```bash
# Check user exists and has permissions
mysql -u cypht_test -p
# If fails, recreate user (see Quick Start)
```

**"Unknown database 'cypht_test'"**
```bash
# Create database
mysql -u root -p -e "CREATE DATABASE cypht_test;"
# Setup tables
php scripts/setup_database.php
```

**"Connection refused"**
```bash
# Check MySQL is running
systemctl status mysql
# or
brew services list | grep mysql
```

**Tests fail after changing database name**
- Make sure you updated `.env.test` (not `.env.example`)
- Clear PHPUnit cache: `rm -rf tests/phpunit/.phpunit.cache`
- Verify environment is loaded: `php -r "require 'tests/phpunit/bootstrap.php'; echo env('DB_NAME');"`

## See Also

- Full documentation: [tests/phpunit/README.md](README.md)
- Contributing guide: [CONTRIBUTING.md](../../CONTRIBUTING.md)
- Main environment config: [.env.example](../../.env.example)
