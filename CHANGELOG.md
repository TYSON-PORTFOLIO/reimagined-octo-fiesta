# Changelog — Develop With Aman Ecosystem

All notable changes to the Website, E-Commerce Store, CRM Dashboard, Database, and EngineHost cPanel deployment package are logged here.

## [2.0.0] - 2026-12-28

### Added (EngineHost cPanel Production Architecture)
- **Git Checkpoint**: Created safe backup branch `backup/nextjs-head-20261228` and tag `v1.0.0-nextjs-backup` from restored `HEAD` (`5bbd88e`).
- **Centralized MySQL/MariaDB Database (`database/`)**: Converted schema to `utf8mb4` (`database/schema.sql`, `database/migrations/001_initial_schema.sql`, `database/initial_data.sql`, `database/README.md`) with 33 relational tables including `newsletter_subscribers` and `rate_limits`, foreign keys, indexes, and non-destructive `CREATE TABLE IF NOT EXISTS` / `INSERT IGNORE`.
- **PHP 8.x PDO REST API (`app_private/` + `public_html/api/index.php`)**: Built pure PHP 8.x backend (zero Composer runtime dependency) with PDO prepared statements, `HttpOnly`/`SameSite=Lax` JWT + DB `sessions` revocation, RBAC, DB-backed rate limiting, magic-byte image uploads, atomic `FOR UPDATE` checkout, guest UTR ownership verification (`orderNumber` + `email`), and sandboxed HMAC webhook support.
- **Static React 19 + Vite + Tailwind CSS v4 Frontend (`frontend/` → `public_html/`)**: Ported all 15+ public pages, e-commerce store, cart, 6-step UPI QR checkout, order tracking, customer account, Admin CRM (including Testimonials moderation & Low-Stock Alerts), SEO metadata + JSON-LD + `sitemap.xml` + `robots.txt`, and newsletter consent banner.
- **Commercial WebP Visual Assets**: Generated 9 `960x600` (`16:10`) WebP product/studio visuals in `public_html/images/products/`.
- **cPanel Security & Routing**: Added `public_html/.htaccess` (HTTPS redirect, CSP & security headers, API bypass, SPA fallback, sensitive directory blocking), `public_html/uploads/.htaccess` (blocks PHP/CGI execution), and private `.htaccess` guards.
- **Production Deliverables & Docs**: Added `CPANEL_INSTALLATION_GUIDE.md`, `API_DOCUMENTATION.md`, `SECURITY_REPORT.md`, `BACKUP_AND_RESTORE_GUIDE.md`, `DEPLOYMENT_READINESS_REPORT.md`, `tests/php_backend_test.php`, and `ENGINEHOST_PRODUCTION.zip`.

## [1.0.0] - 2026-12-27

### Added
- Initialized Next.js 16 + Prisma SQLite 15-page website, e-commerce store, and Admin CRM (`5bbd88e`).
