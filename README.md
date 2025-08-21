# LAMP on AWS Linux (Amazon Linux 2 & 2023) — Step‑by‑Step Guide

This README shows how to install and configure **LAMP** (Linux, **Apache**, **MariaDB/MySQL**, **PHP**) on an **Amazon EC2** instance running **Amazon Linux 2** or **Amazon Linux 2023**.

> ✅ Uses **Apache (httpd)**, **MariaDB** (default on Amazon Linux), and **PHP**.  
> ✅ Covers both **mod_php (simple on AL2)** and **PHP‑FPM (recommended & required on AL2023)**.  
> ✅ Uses `systemctl` (modern) not legacy `service`.  
> 📝 Note: `apache2` and `service apache2` are **Ubuntu/Debian** commands. On Amazon Linux, the service is **`httpd`**.

---

## 0) Prerequisites

1. **Launch an EC2 instance**
   - AMI: **Amazon Linux 2** (AL2) or **Amazon Linux 2023** (AL2023)
   - Instance type: `t2.micro`/`t3.micro` (for testing)
   - Storage: ≥ 8 GB recommended
   - Key pair: your `.pem` file

2. **Security Group (very important)**
   - Inbound rules:
     - **SSH**: TCP **22** from your IP
     - **HTTP**: TCP **80** from `0.0.0.0/0`
     - **HTTPS**: TCP **443** from `0.0.0.0/0` (for TLS, optional now)
     - *(Optional)* **MySQL/Aurora**: TCP **3306** — **restrict** to trusted sources only (e.g., your app server or office IP).

3. **Connect via SSH**
   ```bash
   ssh -i /path/to/your-key.pem ec2-user@<EC2_PUBLIC_IP>
   ```

---

## 1) Update the OS

### Amazon Linux 2
```bash
sudo yum update -y
```

### Amazon Linux 2023
```bash
sudo dnf update -y
```

---

## 2) Install Apache, MariaDB, PHP

### Amazon Linux 2
```bash
# Apache + MariaDB + PHP (mod_php) + common extensions
sudo yum install -y httpd mariadb-server \
  php php-mysqlnd php-cli php-json php-zip php-gd php-mbstring php-xml php-opcache

# (Optional) PHP-FPM if you prefer FPM instead of mod_php
sudo yum install -y php-fpm
```

### Amazon Linux 2023
```bash
# Apache + MariaDB + PHP-FPM (preferred on AL2023) + extensions
sudo dnf install -y httpd mariadb105-server \
  php php-fpm php-mysqlnd php-cli php-json php-zip php-gd php-mbstring php-xml php-opcache
```
> If `mariadb105-server` is unavailable on your image, use `mariadb-server`.

> **Need MySQL 8.x instead of MariaDB?** Install the MySQL Community repo from Oracle and then `dnf/yum install mysql-community-server`. Otherwise stick to MariaDB on Amazon Linux.

---

## 3) Start and enable services

```bash
# Apache
sudo systemctl enable httpd
sudo systemctl start httpd

# MariaDB
sudo systemctl enable mariadb
sudo systemctl start mariadb

# PHP-FPM (only if you installed php-fpm)
sudo systemctl enable php-fpm
sudo systemctl start php-fpm
```

Check status:
```bash
systemctl is-active httpd mariadb php-fpm
```

---

## 4) Secure MariaDB (highly recommended)

Run hardening:
```bash
sudo mysql_secure_installation
```
Recommended answers:
- Set root password: **Y** (choose a strong one)
- Remove anonymous users: **Y**
- Disallow remote root login: **Y**
- Remove test database: **Y**
- Reload privilege tables: **Y**

Create an app DB and user (example):
```bash
sudo mysql -u root -p -e "\
CREATE DATABASE appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; \
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'Strong_Passw0rd!'; \
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost'; \
FLUSH PRIVILEGES;"
```

---

## 5) Document root and test PHP page

Default Apache **DocumentRoot** on Amazon Linux is `/var/www/html`.

Create a PHP info test page:
```bash
echo '<?php phpinfo();' | sudo tee /var/www/html/info.php > /dev/null
```

Set typical permissions (keep `ec2-user` as editor; Apache runs as `apache` user):
```bash
sudo chown -R ec2-user:ec2-user /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

Open:
```
http://<EC2_PUBLIC_IP>/info.php
```
You should see the PHP info page. **Delete it later**:
```bash
sudo rm -f /var/www/html/info.php
```

---

## 6) Enable PHP in Apache

### Option A — **mod_php** (simplest, **AL2 only**)
If you installed `php` **without** `php-fpm` on AL2, Apache will load the PHP module automatically. Verify that `/etc/httpd/conf.modules.d/` contains a PHP module file, and that `/etc/httpd/conf/httpd.conf` includes:
```
AddType application/x-httpd-php .php
DirectoryIndex index.php index.html
```
Restart Apache:
```bash
sudo systemctl restart httpd
```

### Option B — **PHP‑FPM** (recommended; **required on AL2023**)
1. Ensure these Apache modules are loaded (they usually are by default):
   - `proxy`, `proxy_fcgi`, `setenvif`, `mime`, `dir`
2. Configure Apache to send `.php` files to PHP‑FPM via **Unix socket**.

Create `/etc/httpd/conf.d/php-fpm.conf`:
```bash
sudo tee /etc/httpd/conf.d/php-fpm.conf >/dev/null <<'APACHE'
# Use PHP-FPM for .php files
<IfModule proxy_fcgi_module>
    # Serve PHP via unix socket
    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php-fpm/www.sock|fcgi://localhost/"
    </FilesMatch>

    # Ensure index.php is a directory index
    DirectoryIndex index.php index.html
</IfModule>
APACHE
```

3. Configure PHP‑FPM pool user/group and socket permissions.

Edit `/etc/php-fpm.d/www.conf`:
```
user = apache
group = apache

listen = /run/php-fpm/www.sock
listen.owner = apache
listen.group = apache
listen.mode = 0660
```

4. Restart services:
```bash
sudo systemctl restart php-fpm
sudo systemctl restart httpd
```

---

## 7) VirtualHost (optional, multiple sites or a domain)

Create `/etc/httpd/conf.d/app.conf`:
```bash
sudo tee /etc/httpd/conf.d/app.conf >/dev/null <<'VHOST'
<VirtualHost *:80>
    ServerName yourdomain.com
    ServerAlias www.yourdomain.com
    DocumentRoot /var/www/app/public

    <Directory /var/www/app/public>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  /var/log/httpd/yourapp_error.log
    CustomLog /var/log/httpd/yourapp_access.log combined

    # If using PHP-FPM (recommended on AL2023)
    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php-fpm/www.sock|fcgi://localhost/"
    </FilesMatch>
</VirtualHost>
VHOST
```

Create the docroot and a test file:
```bash
sudo mkdir -p /var/www/app/public
echo "<?php echo 'Hello from LAMP on Amazon Linux!';" | sudo tee /var/www/app/public/index.php >/dev/null
sudo chown -R ec2-user:ec2-user /var/www/app
sudo find /var/www/app -type d -exec chmod 755 {} \;
sudo find /var/www/app -type f -exec chmod 644 {} \;

sudo systemctl restart httpd
```

---

## 8) Enable HTTPS (Let’s Encrypt)

> For production, always use TLS.

**Using Certbot (snap) with Apache plugin:**
```bash
# Install snapd (AL2/AL2023)
sudo yum -y install snapd || sudo dnf -y install snapd
sudo systemctl enable --now snapd.socket
sudo ln -s /var/lib/snapd/snap /snap
sudo snap install core
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Obtain and install certs for Apache
sudo certbot --apache -d yourdomain.com -d www.yourdomain.com --agree-tos -m you@example.com --redirect

# Test auto-renewal
sudo certbot renew --dry-run
```

---

## 9) Useful commands

```bash
# Apache
sudo systemctl start httpd
sudo systemctl restart httpd
sudo systemctl status httpd
sudo tail -f /var/log/httpd/access_log /var/log/httpd/error_log

# MariaDB
sudo systemctl start mariadb
sudo systemctl restart mariadb
sudo systemctl status mariadb

# PHP-FPM
sudo systemctl start php-fpm
sudo systemctl restart php-fpm
sudo systemctl status php-fpm
```

---

## 10) Troubleshooting

- **Using Ubuntu commands on Amazon Linux**
  - `apache2` → should be `httpd`
  - `service` → prefer `systemctl`
  - Nginx paths like `/etc/nginx/...` are for **LEMP**, not LAMP.

- **403 Forbidden**
  - Check directory/file perms under DocumentRoot.
  - Ensure `<Directory>` block has `Require all granted`.

- **PHP downloads instead of running**
  - `mod_php` not enabled (AL2) or PHP‑FPM handler missing (AL2023). Revisit section **6**.

- **`503 Service Unavailable` or `File not found` for PHP**
  - `php-fpm` not running or wrong socket path. Ensure `/run/php-fpm/www.sock` matches both Apache and FPM configs.

- **Port 80 not reachable**
  - Confirm Security Group inbound rule (HTTP 80) and that Apache is running: `systemctl status httpd`.

- **Switching from mod_php to PHP-FPM on AL2**
  - Install `php-fpm`, add the `php-fpm.conf` handler file, then disable any `libphp` LoadModule if present to avoid conflicts.

---

## 11) One‑shot quick script — AL2 with mod_php

```bash
#!/usr/bin/env bash
set -e

sudo yum update -y
sudo yum install -y httpd mariadb-server php php-mysqlnd php-cli php-json php-zip php-gd php-mbstring php-xml php-opcache

sudo systemctl enable httpd mariadb
sudo systemctl start httpd mariadb

# Secure MariaDB (set your own password interactively later)
# sudo mysql_secure_installation

echo '<?php phpinfo();' | sudo tee /var/www/html/info.php >/dev/null
sudo chown -R ec2-user:ec2-user /var/www/html
sudo systemctl restart httpd

echo "LAMP (mod_php) ready on AL2. Visit: http://<EC2_PUBLIC_IP>/info.php"
```

---

## 12) One‑shot quick script — AL2023 with PHP‑FPM

```bash
#!/usr/bin/env bash
set -e

sudo dnf update -y
sudo dnf install -y httpd mariadb105-server \
  php php-fpm php-mysqlnd php-cli php-json php-zip php-gd php-mbstring php-xml php-opcache || \
sudo dnf install -y httpd mariadb-server \
  php php-fpm php-mysqlnd php-cli php-json php-zip php-gd php-mbstring php-xml php-opcache

sudo systemctl enable httpd mariadb php-fpm
sudo systemctl start httpd mariadb php-fpm

# Configure PHP-FPM socket permissions
sudo sed -i 's/^user = .*/user = apache/' /etc/php-fpm.d/www.conf
sudo sed -i 's/^group = .*/group = apache/' /etc/php-fpm.d/www.conf
sudo sed -i 's|^listen = .*|listen = /run/php-fpm/www.sock|' /etc/php-fpm.d/www.conf
if ! grep -q "^listen.owner" /etc/php-fpm.d/www.conf; then
  echo -e "listen.owner = apache\nlisten.group = apache\nlisten.mode = 0660" | sudo tee -a /etc/php-fpm.d/www.conf
fi
sudo systemctl restart php-fpm

# Apache handler for PHP-FPM
sudo tee /etc/httpd/conf.d/php-fpm.conf >/dev/null <<'APACHE'
<IfModule proxy_fcgi_module>
    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php-fpm/www.sock|fcgi://localhost/"
    </FilesMatch>
    DirectoryIndex index.php index.html
</IfModule>
APACHE

# Test page
echo '<?php phpinfo();' | sudo tee /var/www/html/info.php >/dev/null
sudo chown -R ec2-user:ec2-user /var/www/html

sudo systemctl restart httpd

echo "LAMP (PHP-FPM) ready on AL2023. Visit: http://<EC2_PUBLIC_IP>/info.php"
```

---

## 13) Clean up

After verifying PHP works, remove the info page:
```bash
sudo rm -f /var/www/html/info.php
```

---

### You’re done!
You now have a **LAMP stack** on Amazon Linux. Deploy your app into `/var/www/html` or create a **VirtualHost** as shown to host multiple sites or a domain.
