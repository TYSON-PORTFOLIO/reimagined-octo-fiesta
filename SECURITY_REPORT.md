# Security Audit & Hardening Report — Develop With Aman

## 1. Architecture & Isolation
- **Private Code & Secrets Outside `public_html/`:** `app_private/config/env.php`, controllers, models, middleware, SQL files (`database/`), and logs (`storage/`) reside outside `public_html/`.
- **Defense-in-Depth `.htaccess` Rules:** Both `app_private/.htaccess`, `database/.htaccess`, `storage/.htaccess`, and `public_html/.htaccess` deny direct HTTP access to sensitive directories and `.sql`, `.env`, `.log`, `.md`, and `.lock` files.
- **Upload Directory Protection:** `public_html/uploads/.htaccess` disables PHP, CGI, and script execution (`Options -ExecCGI -Indexes`, `RemoveHandler`, `<FilesMatch>` denial).

## 2. Vulnerability Controls Implemented
| Risk | Mitigation Implemented |
|---|---|
| **SQL Injection** | 100% PDO prepared statements with `PDO::ATTR_EMULATE_PREPARES => false` across all controllers and `PricingService`. |
| **XSS & Content Injection** | React automatic escaping, `Content-Security-Policy` header, `X-Content-Type-Options: nosniff`, and CSV formula injection escaping (`csv_escape_cell`). |
| **CSRF** | `verify_same_origin()` validates `Origin` and `Sec-Fetch-Site` headers on all state-changing routes + `SameSite=Lax` cookies. |
| **Authentication & Sessions** | `password_hash(..., PASSWORD_BCRYPT, ['cost' => 12])`, HS256 JWT in `HttpOnly; Secure; SameSite=Lax` cookie, server-side revocation in `sessions` table, and session invalidation on password reset. |
| **Broken Access Control & IDOR** | `require_user()` and `require_staff_or_admin($permission)` enforce role + permission checks; `/api/orders/{id}` and `/api/orders/{id}/cancel` verify `order.customer_id === user.customerId` unless Staff/Admin. |
| **File Upload Abuse** | `UploadController` enforces 2MB cap, requires `products.manage` RBAC permission, and inspects file magic bytes (`PNG`, `JPEG`, `WEBP`, `GIF`), rejecting SVG and PHP payloads. |
| **Payment Tampering** | Server-side subtotal/discount/shipping calculation (`PricingService`); UTR submission sets `PENDING_VERIFICATION` only (never `PAID`); guest UTR submission requires matching `orderNumber` + `email`; gateway webhooks stay disabled (`503`) until HMAC secret & live approval are provided. |
| **Rate Limiting & Abuse** | DB-backed `rate_limits` sliding window on login, register, forgot-password, enquiries, newsletter, testimonials, checkout, and order tracking. |
| **Security Headers** | `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `Strict-Transport-Security`, and `Content-Security-Policy`. |

## 3. Secrets & Credential Hygiene
- **No production secrets exist in Git, frontend bundles, or `ENGINEHOST_PRODUCTION.zip`.**
- `app_private/config/env.example.php` contains placeholders (`YOUR_DATABASE_HOST`, `YOUR_DATABASE_NAME`, `YOUR_DATABASE_USERNAME`, `YOUR_DATABASE_PASSWORD`) only.
- **Action Required Before Going Live:** Replace default seeded test passwords (`ChangeMe!Admin2026`, `StaffTest!2026`, `CustomerTest!2026`) immediately after importing `database/initial_data.sql` and configure a strong 32+ character `SESSION_SECRET` in `app_private/config/env.php`.
