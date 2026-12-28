# EngineHost cPanel Installation Guide — Develop With Aman

This guide walks you through deploying `ENGINEHOST_PRODUCTION.zip` onto **EngineHost cPanel** (`https://enginehost.in/`) step by step.

## Prerequisites & Credentials Needed
Before starting, have these ready from your EngineHost Client Area / cPanel:
1. **Domain Name** (e.g. `https://YOUR_DOMAIN_NAME`)
2. **Database Host** (check cPanel MySQL info — often `localhost`, do not assume)
3. **Database Name** (`YOUR_DATABASE_NAME`)
4. **Database Username** (`YOUR_DATABASE_USERNAME`)
5. **Database Password** (`YOUR_DATABASE_PASSWORD`)

---

## Step-by-Step Deployment

### 1. Access EngineHost cPanel
1. Log in to the **EngineHost Client Area** (`https://enginehost.in/`).
2. Open your hosting service and click **Login to cPanel**.

### 2. Check PHP Version & Extensions
1. In cPanel, open **Select PHP Version** (or **MultiPHP Manager**).
2. Ensure **PHP 8.1, 8.2, 8.3, or 8.4** is active for your domain.
3. Confirm these PHP extensions are enabled:
   - `pdo`, `pdo_mysql`, `mysqli`, `json`, `mbstring`, `openssl`, `fileinfo` (or standard core binary checks).

### 3. Create MySQL Database & User
1. In cPanel, open **MySQL® Database Wizard** (or **MySQL® Databases**).
2. Create a new database → note the exact `YOUR_DATABASE_NAME`.
3. Create a new database user with a strong password → note `YOUR_DATABASE_USERNAME` and `YOUR_DATABASE_PASSWORD`.
4. Assign **ALL PRIVILEGES** to the user on that database and click **Make Changes**.

### 4. Import Database Schema & Initial Data
1. In cPanel, open **phpMyAdmin**.
2. Click your new database in the left sidebar.
3. Click the **Import** tab → **Choose File** → upload `database/schema.sql` → click **Import** (or **Go**).
4. Repeat **Import** with `database/initial_data.sql` for a fresh installation (contains roles, permissions, categories, packages, coupons, and sample data).

### 5. Upload & Extract `ENGINEHOST_PRODUCTION.zip`
**Recommended Location (Keeps `app_private/`, `database/`, `storage/` outside `public_html/`):**
1. Open **cPanel File Manager**.
2. Navigate to your **account home directory** (`/home/YOUR_CPANEL_USER/`) — one level *above* `public_html/`.
   *(Note: If you are deploying to an Addon Domain whose document root is `/home/YOUR_CPANEL_USER/yourdomain.com/`, extract inside that domain folder and verify `.htaccess` blocks `app_private/`, `database/`, and `storage/`).*
3. Click **Upload**, select `ENGINEHOST_PRODUCTION.zip`, and wait for 100%.
4. Right-click `ENGINEHOST_PRODUCTION.zip` → **Extract** → confirm extraction.
5. Verify that `public_html/index.html`, `public_html/.htaccess`, `public_html/api/index.php`, `app_private/`, `database/`, and `storage/` are in place, then delete the uploaded `.zip` file from the server.

### 6. Configure Production Database & Environment
1. In File Manager, open `app_private/config/`.
2. Copy `env.example.php` to `env.php`.
3. Edit `app_private/config/env.php` and replace ONLY the placeholders with your exact values:
   - `'APP_URL' => 'https://YOUR_DOMAIN_NAME'`
   - `'DB_HOST' => 'YOUR_DATABASE_HOST'`
   - `'DB_NAME' => 'YOUR_DATABASE_NAME'`
   - `'DB_USER' => 'YOUR_DATABASE_USERNAME'`
   - `'DB_PASS' => 'YOUR_DATABASE_PASSWORD'`
   - `'SESSION_SECRET' => '<generate a random 48+ character secret string>'`
   - Keep `'PAYMENT_GATEWAY_PROVIDER' => 'sandbox'` until online card gateway credentials are approved.
4. Set file permissions on `app_private/config/env.php` to `0640` or `0600`.
5. Ensure `public_html/uploads/` and `storage/logs/` are writable (`0755`).

### 7. Configure Domain, Document Root & AutoSSL (HTTPS)
1. In cPanel → **Domains**, confirm your domain points to `public_html` (or your domain's document root).
2. In cPanel → **SSL/TLS Status** (AutoSSL), click **Run AutoSSL** to issue/verify HTTPS for your domain.
3. Update `public_html/sitemap.xml` by replacing `YOUR_DOMAIN_NAME` with your live domain.

### 8. Verify Production Deployment
1. Open `https://YOUR_DOMAIN_NAME/api/health` in your browser.
   - Expected response (`HTTP 200`): `{"ok":true,"status":"healthy","service":"develop-with-aman","database":"connected",...}`
   - Confirm no database passwords or internal paths appear.
2. Visit `https://YOUR_DOMAIN_NAME/` and test navigation, search, category filters, and nested page refresh (e.g., `/products/complete-game-package`).
3. Visit `/login` and sign in with the seeded Admin account (`dineshgupta789@gmail.com` / `ChangeMe!Admin2026`), then **change the admin password immediately** (or update `password_hash` via phpMyAdmin).
4. Submit a test enquiry on `/enquiry` and verify it appears in `/admin` → **Leads & Follow-Ups**.
5. Place a test cart order on `/checkout`, verify it appears in `/admin` → **Orders & Payments**, and test UTR verification.
6. Confirm a database export backup works in **phpMyAdmin → Export**.
