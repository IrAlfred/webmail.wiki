# PHPUnit Tests for Cypht

## Database Setup

## PHPUnit Tests for Cypht

## Quick Start (Automated)

Run the interactive setup script:

```bash
./tests/phpunit/setup.sh
```

This script will:
- Create `.env.test` from the template
- Help you configure database settings
- Optionally create the database and user
- Set up database tables

## Quick Start (Manual)

1. **Create the test database and user:**

   ```sql
   CREATE DATABASE cypht_test;
   CREATE USER 'cypht_test'@'localhost' IDENTIFIED BY 'cypht_test';
   GRANT ALL PRIVILEGES ON cypht_test.* TO 'cypht_test'@'localhost';
   FLUSH PRIVILEGES;
   ```

2. **Run the database setup script:**

   ```bash
   php scripts/setup_database.php
   ```

3. **Run the tests:**

   ```bash
   php vendor/phpunit/phpunit/phpunit --configuration tests/phpunit/phpunit.xml
   ```

   Or use the shorthand:

   ```bash
   vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml
   ```

## Configuration

### Environment Variables

Tests require a `.env.test` file in the root directory. This file is gitignored and must be created from the template:

```bash
cp .env.test.example .env.test
```

The default values in `.env.test.example` are:

- **DB_DRIVER**: `mysql` (also supports `pgsql`, `sqlite`)
- **DB_HOST**: `127.0.0.1`
- **DB_PORT**: `3306`
- **DB_NAME**: `cypht_test`
- **DB_USER**: `cypht_test`
- **DB_PASS**: `cypht_test`

### Custom Configuration

You can override these values in two ways:

#### Option 1: Create `.env.test` (Recommended)

Copy `.env.test.example` to `.env.test` and modify the values:

```bash
cp .env.test.example .env.test
```

Then edit `.env.test` with your custom values. This file is gitignored and won't be committed.

#### Option 2: Use Environment Variables

Set environment variables before running tests:

```bash
export DB_NAME=my_custom_test_db
export DB_USER=my_test_user
export DB_PASS=my_test_pass
php vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml
```

#### Option 3: Use PHPUnit Environment Variables

Edit `tests/phpunit/phpunit.xml` and add/modify the `<php>` section:

```xml
<php>
    <env name="DB_NAME" value="my_custom_test_db"/>
    <env name="DB_USER" value="my_test_user"/>
    <env name="DB_PASS" value="my_test_pass"/>
</php>
```

## Different Database Drivers

### MySQL (Default)

```bash
# Already configured by default
php vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml
```

### PostgreSQL

Update `.env.test`:

```env
DB_DRIVER=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=cypht_test
DB_USER=cypht_test
DB_PASS=cypht_test
```

Create PostgreSQL database:

```sql
CREATE DATABASE cypht_test;
CREATE USER cypht_test WITH PASSWORD 'cypht_test';
GRANT ALL PRIVILEGES ON DATABASE cypht_test TO cypht_test;
```

### SQLite

Update `.env.test`:

```env
DB_DRIVER=sqlite
DB_SOCKET=/tmp/cypht_test.db
```

## Using a Different Port

If your MySQL runs on a non-standard port (e.g., 3307), update `.env.test`:

```env
DB_HOST=127.0.0.1:3307
```

Or for PostgreSQL on port 5433:

```env
DB_HOST=127.0.0.1:5433
```

## Running Specific Test Suites

```bash
# Run a specific test suite
vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml --testsuite db

# Run a specific test file
vendor/bin/phpunit tests/phpunit/db.php

# Run with verbose output
vendor/bin/phpunit --configuration tests/phpunit/phpunit.xml --verbose
```

## Troubleshooting

### Database Connection Issues

1. Verify your database is running:
   ```bash
   mysql -u cypht_test -p
   ```

2. Check your configuration:
   ```bash
   cat .env.test.local  # or .env.test if no local file
   ```

3. Verify the database exists:
   ```sql
   SHOW DATABASES LIKE 'cypht_test';
   ```

### Permission Issues

If you get permission errors, ensure the test user has proper privileges:

```sql
GRANT ALL PRIVILEGES ON cypht_test.* TO 'cypht_test'@'localhost';
FLUSH PRIVILEGES;
```

**Tests fail after changing database name**
- Make sure you updated `.env.test` (not `.env.example`)
- Clear PHPUnit cache: `rm -rf tests/phpunit/.phpunit.cache`
- Verify environment is loaded: `php -r "require 'tests/phpunit/bootstrap.php'; echo env('DB_NAME');"`

## CI/CD Integration

For continuous integration, set environment variables in your CI configuration:

**GitHub Actions example:**

```yaml
env:
  DB_NAME: cypht_test
  DB_USER: root
  DB_PASS: root
  DB_HOST: 127.0.0.1
```

**GitLab CI example:**

```yaml
variables:
  DB_NAME: cypht_test
  DB_USER: cypht_test
  DB_PASS: cypht_test
```
