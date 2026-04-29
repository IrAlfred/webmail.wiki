# Running Cypht Selenium Tests Locally

Step-by-step guide for setting up and running the Selenium E2E test suite on a local
Linux machine (Debian, Ubuntu, or Kali).

---

## Prerequisites

### System packages

```bash
sudo apt update
sudo apt install -y \
    nginx \
    php-fpm php-sqlite3 php-mbstring php-curl php-xml php-zip \
    sqlite3 \
    python3 python3-pip \
    google-chrome-stable \
    chromium-driver \
    composer
```

> **Note:** On some systems ChromeDriver is at `/usr/bin/chromedriver` (Kali/Debian) or
> `/usr/lib/chromium/chromedriver` (Ubuntu). Verify with `which chromedriver`.

### Python packages

Create a virtual environment and install Selenium inside it:

```bash
python3 -m venv ~/cypht-selenium-env
source ~/cypht-selenium-env/bin/activate
pip install selenium
```

> You must **activate the virtual environment** (`source ~/cypht-selenium-env/bin/activate`)
> in every new terminal session before running the tests.

---

## 1. Clone the repository

```bash
git clone https://github.com/cypht-org/cypht.git /var/www/html/cypht
cd /var/www/html/cypht
```

---

## 2. Install PHP dependencies

```bash
composer install
```

---

## 3. Configure the application

Copy the example environment file and edit it:

```bash
cp .env.example .env
```

Set the following values in `.env`:

```env
DB_DRIVER=sqlite
DB_NAME=/tmp/test.db
DB_SOCKET=
SESSION_TYPE=PHP
USER_CONFIG_TYPE=DB
DEFAULT_SETTING_TEXT_ONLY=true
```

---

## 4. Generate the site

This compiles all JavaScript and CSS into `site/` and generates `config/` from `.env`:

```bash
php scripts/config_gen.php
```

---

## 5. Set up the database

```bash
php scripts/setup_database.php
chmod 666 /tmp/test.db
```

The `chmod 666` is required so the `www-data` PHP-FPM process can write to the database.

---

## 6. Create a test user account

```bash
php scripts/create_account.php testuser testuser
```

> Replace `testuser`/`testuser` with your preferred username and password. You will use
> the same values in `creds.py` later.

---

## 7. Configure Nginx

Create a virtual host file:

```bash
sudo nano /etc/nginx/sites-available/cypht-test.org
```

Paste the following (adjust the path and PHP-FPM socket version if needed):

```nginx
server {
    listen      80;
    listen      [::]:80;
    server_name cypht-test.org;
    set         $base /var/www/html/cypht;
    root        $base/site;

    index       index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        include      fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

> Adjust `php8.4-fpm.sock` to match your PHP version, e.g. `php8.1-fpm.sock`.

Enable the site and add the hostname to `/etc/hosts`:

```bash
sudo ln -s /etc/nginx/sites-available/cypht-test.org /etc/nginx/sites-enabled/
echo "127.0.0.1 cypht-test.org" | sudo tee -a /etc/hosts
sudo nginx -t && sudo systemctl reload nginx
```

---

## 8. Start required services

```bash
sudo systemctl start nginx
sudo systemctl start php8.4-fpm     # adjust version as needed
```

Verify the site loads:

```bash
curl -s -o /dev/null -w "%{http_code}" http://cypht-test.org/
# expected: 200
```

---

## 9. Set up mail services (Dovecot + Postfix)

`servers.py` (`server_stmp_and_imap_add`) connects to **localhost:143** (IMAP) and
**localhost:25** (SMTP) and waits for an "Authentication failed" response. Both services
must be running and reachable, or the test will hang until its 30-second timeout expires.

### Install packages

```bash
sudo apt install -y dovecot-core dovecot-imapd postfix
```

During the Postfix installer prompt choose **Local only** (or **No configuration**).

### Create the system mail user

Dovecot's PAM authentication requires a matching system account:

```bash
sudo useradd -m testuser 2>/dev/null || true
sudo mkdir -p /home/testuser/mail/.imap/INBOX
sudo chown -R testuser:testuser /home/testuser
sudo usermod -aG mail testuser
```

### Configure Dovecot

Allow plaintext auth over plain TCP and disable SSL (mirrors the CI setup):

```bash
echo "disable_plaintext_auth = no" | sudo tee -a /etc/dovecot/conf.d/10-auth.conf
sudo sed -i "s/auth_mechanisms = plain/auth_mechanisms = plain login/g" /etc/dovecot/conf.d/10-auth.conf
sudo sed -i "s/ssl = yes/ssl = no/g" /etc/dovecot/conf.d/10-ssl.conf
```

### Configure Postfix

```bash
sudo sed -i 's/#myorigin/myorigin/g' /etc/postfix/main.cf
```

### Start the services

```bash
sudo systemctl start dovecot postfix
```

Verify both are listening:

```bash
ss -tlnp | grep -E ':25 |:143 '
# Expected: entries for 0.0.0.0:25 (postfix) and 0.0.0.0:143 (dovecot)
```

> **After every reboot:** `sudo systemctl start dovecot postfix`

---

## 10. Configure Selenium credentials

Copy the example credentials file:

```bash
cd tests/selenium
cp local_creds.example.py creds.py
```

Edit `creds.py` to match your environment:

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.chrome.service import Service

chrome_options = Options()
chrome_options.add_argument('--headless=new')
chrome_options.add_argument('--no-sandbox')
chrome_options.add_argument('--disable-dev-shm-usage')
chrome_options.add_argument('--window-size=1920,1080')
chrome_options.add_argument('--disable-gpu')

RECIP = 'testuser@localhost'
IMAP_ID = '0'
DRIVER_CMD = Service('/usr/bin/chromedriver')   # adjust path if needed
SITE_URL = 'http://cypht-test.org/'
USER = 'testuser'
PASS = 'testuser'
DESIRED_CAP = None

def get_driver(cap):
    return webdriver.Chrome(service=DRIVER_CMD, options=chrome_options)

def success(driver):
    pass
```

---

## 11. Run the tests

Activate the virtual environment first if you haven't already in this terminal session:

```bash
source ~/cypht-selenium-env/bin/activate
```

### Run all suites

```bash
cd tests/selenium
bash runall.sh
```

### Run a single suite

```bash
cd tests/selenium
python3 -u profiles.py
python3 -u pages.py
python3 -u login.py
# etc.
```

---

## Troubleshooting

### Site returns 502 Bad Gateway
PHP-FPM is not running. Start it:
```bash
sudo systemctl start php8.4-fpm
```

### `permission denied` on `/tmp/test.db`
The `www-data` process cannot write to the database:
```bash
chmod 666 /tmp/test.db
```

### `/tmp/test.db` disappears after reboot
The file lives in `/tmp` which is cleared on reboot. Re-create it:
```bash
php scripts/setup_database.php
chmod 666 /tmp/test.db
php scripts/create_account.php testuser testuser
```

### `servers.py` hangs or times out on `server_stmp_and_imap_add`
Dovecot or Postfix is not running. The test connects to localhost:143 and localhost:25
and will hang for 30 seconds before failing if those ports are not open:
```bash
sudo systemctl start dovecot postfix
ss -tlnp | grep -E ':25 |:143 '
```

### ChromeDriver version mismatch
Chrome and ChromeDriver versions must match. Check:
```bash
google-chrome --version
chromedriver --version
```
If they differ, install the matching ChromeDriver from
[https://googlechromelabs.github.io/chrome-for-testing/](https://googlechromelabs.github.io/chrome-for-testing/).

### Tests fail with `navigation completion check timed out`
This means the browser cannot reach `http://cypht-test.org/`. Verify:
1. The hostname is in `/etc/hosts`
2. Nginx is running and the site responds: `curl http://cypht-test.org/`
3. `php scripts/config_gen.php` has been run after any `.env` changes

---

## Quick-start checklist

```
[ ] sudo systemctl start nginx php8.4-fpm
[ ] sudo systemctl start dovecot postfix
[ ] chmod 666 /tmp/test.db                    (after every reboot)
[ ] source ~/cypht-selenium-env/bin/activate  (in every new terminal)
[ ] creds.py exists in tests/selenium/
[ ] http://cypht-test.org/ returns 200
[ ] cd tests/selenium && bash runall.sh
```
