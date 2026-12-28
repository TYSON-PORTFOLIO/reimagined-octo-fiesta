# Deployment Readiness Report — Develop With Aman (EngineHost cPanel)

**Date:** 2026-12-28  
**Target Hosting:** EngineHost (`https://enginehost.in/`) — cPanel / Apache or LiteSpeed / PHP 8.x / MySQL or MariaDB  
**Deployment Package:** `ENGINEHOST_PRODUCTION.zip`

---

## 1. Executive Summary & Feature Classification

| Module | Status | Notes |
|---|---|---|
| 15-Page Public Website + Cart/Track/Account/Auth | **Implemented & Built** | Static React 19 + Vite + Tailwind CSS v4 bundle in `public_html/` |
| E-Commerce Store & 40/30/30 UPI QR Checkout | **Implemented** | Server-side coupon/shipping/total calculation, atomic `FOR UPDATE` stock decrement, UTR verification (`PENDING_VERIFICATION`) |
| Online Payment Gateway Webhook | **Implemented (Disabled / Sandbox)** | `POST /api/payments/webhook` returns `503` while `PAYMENT_GATEWAY_PROVIDER=sandbox`; live payments remain off until explicitly approved |
| Admin & CRM Dashboard (`/admin`) | **Implemented & Built** | Overview KPIs, 6-month chart, Low-stock alerts, Leads & Follow-Ups, Customers 360 & Notes, Orders/Payments/Refunds, Products archiving, Coupons, Reviews moderation, CSV Reports |
| Centralized Database (`database/schema.sql`) | **Implemented** | 33-table MySQL/MariaDB `utf8mb4` schema + `initial_data.sql` |
| PHP 8.x PDO REST API (`app_private/` + `public_html/api/`) | **Implemented** | Pure PHP 8.x PDO (zero Composer runtime dependency), RBAC, CSRF, DB rate limiting, magic-byte upload checks |
| SEO & Marketing Assets | **Implemented** | Dynamic page `<title>`, meta description, canonical URLs, JSON-LD (`Organization` & `Product`), `robots.txt`, `sitemap.xml`, Newsletter consent |
| EngineHost Live Deployment & Live DB Tests | **Pending / Requires Configuration** | Awaits user's Domain Name, DB Host/Name/User/Password, and cPanel extraction |

---

## 2. Actual Test Results (Strictly Observed)

### A. Local Development & Production Build Tests (Executed & Passed)
1. **TypeScript Typecheck (`cd frontend && npm run typecheck`)**: **Passed** (`0` errors).
2. **ESLint Check (`cd frontend && npm run lint`)**: **Passed** (`0` errors, `0` warnings).
3. **Production Static Build (`cd frontend && npm run build`)**: **Passed** — compiled into `public_html/index.html` (`1.81 kB`) and `public_html/assets/` (`index-CPpZwE14.js`, `vendor-BJbL7Dak.js`, `icons-C_kNDZEo.js`, `index-kX_0UkXS.css`).
4. **PHP 8.4 Syntax Lint (`php -l`)**: **Passed** on all `18` PHP files in `app_private/` and `public_html/api/index.php`.
5. **PHP Backend Unit & Security Tests (`php tests/php_backend_test.php`)**: **21 passed, 0 failed** (bcrypt hashing, HS256 JWT sign/verify/expiry, PNG/JPEG/WEBP magic bytes, SVG/PHP upload rejection, CSV formula escape, registration/checkout validation, shipping calculation, `utf8mb4` non-destructive SQL verification).
6. **Local PHP Server Smoke Test (`php -S 127.0.0.1:18998 -t public_html public_html/api/index.php`)**:
   - `GET /` returned `HTTP 200`.
   - `GET /api/health` without configured DB returned `HTTP 503` with `{"ok":false,"status":"degraded","service":"develop-with-aman","database":"unreachable",...}` and leaked zero secrets or paths.
7. **Production `localhost` Scan**: Confirmed zero hardcoded `localhost` or `127.0.0.1` URLs in `public_html/index.html`, `public_html/api/index.php`, and `app_private/` runtime code.

### B. Actual EngineHost Hosting & Live MySQL Tests (NOT Yet Run)
- Live MySQL/MariaDB integration tests (PDO connection, `schema.sql` import, live login/checkout/CRM roundtrips on EngineHost): **Not run locally** (`mysql` server and `pdo_mysql` CLI extension are not installed on this Windows workstation, and live EngineHost DB credentials have not yet been supplied).
- HTTPS / AutoSSL, LiteSpeed/Apache `.htaccess` rewrite verification, and `mod_rewrite` SPA fallback on EngineHost: **Pending live upload & verification**.

---

## 3. EngineHost Hosting Requirements & Unknowns

- **Required PHP Version:** PHP 8.1+ (tested locally on PHP 8.4.28).
- **Required PHP Extensions:** `pdo`, `pdo_mysql`, `json`, `mbstring`, `openssl` (optional for local; standard on cPanel), `session`.
- **Database:** MySQL 5.7+ / 8.0+ or MariaDB 10.3+ (`utf8mb4`, InnoDB).
- **Composer / Node.js on Server:** **Not required** in production.
- **Cron Jobs:** Optional (only needed if automating `mysqldump` backups).
- **EngineHost Plan Attributes Currently `UNKNOWN` (Verify in cPanel):**
  - Exact PHP version & enabled extensions (`pdo_mysql`, `fileinfo`, `gd`)
  - Exact MySQL/MariaDB version & `DB_HOST` (`localhost` vs remote host)
  - Apache vs LiteSpeed & `mod_rewrite` confirmation
  - `memory_limit`, `upload_max_filesize`, `max_execution_time`, storage/RAM/CPU/inode limits
  - SSH access, Cron availability, AutoSSL status, and exact domain document root

---

## 4. Remaining Manual Configuration Before Going Live
1. Upload and extract `ENGINEHOST_PRODUCTION.zip` in EngineHost cPanel File Manager (recommended: account home directory above `public_html/`).
2. Create MySQL database + user with all privileges, then import `database/schema.sql` and `database/initial_data.sql` in **phpMyAdmin**.
3. Copy `app_private/config/env.example.php` → `app_private/config/env.php` and fill your exact `APP_URL`, `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, and a 32+ char random `SESSION_SECRET`.
4. Update `public_html/sitemap.xml` with your live domain name.
5. Enable HTTPS via **AutoSSL** in cPanel.
6. Verify `https://YOUR_DOMAIN_NAME/api/health` returns `200 OK` (`database: "connected"`), sign in at `/login`, and **immediately change all default seeded passwords**.

---

## 5. Authorization Needed to Proceed
Deployment to your live EngineHost account has **not** been executed. Please review this report and `CPANEL_INSTALLATION_GUIDE.md`, and share your domain/DB credentials (or confirm when you have uploaded `ENGINEHOST_PRODUCTION.zip`) so we can complete live post-deployment verification.
