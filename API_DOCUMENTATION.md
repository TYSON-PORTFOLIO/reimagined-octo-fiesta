# REST API Documentation — Develop With Aman

All endpoints are served under `/api/*` via `public_html/api/index.php` and `app_private/controllers/*` using PDO prepared statements and JSON responses.

## 1. Health Check
- `GET /api/health` — Verifies database connectivity (`SELECT 1`). Returns `200` when healthy or `503` when degraded. Never exposes credentials, secrets, or server paths.

## 2. Authentication & Sessions
Sessions use signed HS256 JWT tokens in an `HttpOnly`, `SameSite=Lax`, `Secure` (on HTTPS) cookie (`dwa_session`), backed by the `sessions` table for server-side revocation.
- `POST /api/auth/register` — `{ name, email, phone, password, city?, state? }` → Creates `CUSTOMER` user + links `customers` profile.
- `POST /api/auth/login` — `{ email, password }` → Sets session cookie. Rate-limited (`15/min`).
- `POST /api/auth/logout` — Revokes active token in `sessions` and clears cookie.
- `GET /api/auth/me` — Returns current authenticated user profile & role.
- `POST /api/auth/forgot-password` — `{ email }` → Creates 30-min hashed reset token in `password_reset_tokens`.
- `POST /api/auth/reset-password` — `{ token, password }` → Updates bcrypt password hash and revokes all active sessions.

## 3. Public Catalog & Website Endpoints
- `GET /api/categories` — Lists active categories with product counts.
- `GET /api/products?q=&category=&type=&sort=&featured=` — Search, filter, and sort active non-archived products.
- `GET /api/products/{slug}` — Full product details, multi-angle images, variants, features, and stock.
- `POST /api/products/{slug}/notify` — `{ email }` → Registers out-of-stock alert.
- `GET /api/demos` — Lists active demo showcases.
- `POST /api/enquiries` — `{ name, email, phone, projectType, budgetRange?, requirements, productId?, source? }` → Atomically upserts `customers`, creates `enquiries`, creates `leads` (`NEW`), and logs `activity_logs`.
- `POST /api/newsletter` — `{ email, consent: true }` → Records explicit consent in `newsletter_subscribers`.
- `GET /api/testimonials` — Lists published testimonials.
- `POST /api/testimonials` — Submits client feedback into moderation queue (`is_published = 0`).

## 4. E-Commerce Cart, Wishlist, Checkout & Orders
- `GET /api/cart` | `POST /api/cart` | `PATCH /api/cart` | `DELETE /api/cart?productId=`
- `GET /api/wishlist` | `POST /api/wishlist` | `DELETE /api/wishlist?productId=` *(Requires auth)*
- `POST /api/coupons/validate` — `{ code, subtotal }` → Validates active coupon (`AMAN10`, `LAUNCH500`).
- `POST /api/checkout` — Server-side price calculation, atomic `FOR UPDATE` inventory decrement, idempotency deduplication, `UPI_QR` 40% advance or 100% full order creation.
- `GET /api/orders` — Authenticated customer's order history.
- `GET /api/orders/{id}` — Customer-owned or Staff/Admin order details (IDOR protected).
- `POST /api/orders/track` — `{ orderNumber, email }` → Public order tracking.
- `POST /api/orders/{id}/upi-proof` — `{ utrNumber, orderNumber?, email? }` → Sets payment status to `PENDING_VERIFICATION` (never `PAID` from client).
- `POST /api/orders/{id}/cancel` — Cancels `PENDING` order and restores inventory atomically.
- `POST /api/payments/webhook` — Disabled (`503`) while `PAYMENT_GATEWAY_PROVIDER=sandbox`; verifies HMAC-SHA256 signature & `webhook_events` idempotency when enabled.

## 5. Secure File Upload & Admin CRM Endpoints (`ADMIN` / `STAFF` RBAC)
- `POST /api/uploads` — Requires `products.manage`. Validates `2MB` max size and magic bytes (`PNG`, `JPEG`, `WEBP`, `GIF`).
- `GET /api/admin/overview` — KPIs, 6-month revenue chart, low-stock alerts, overdue follow-ups, audit logs.
- `GET /api/admin/leads` | `PATCH /api/admin/leads/{id}`
- `GET /api/admin/followups` | `POST /api/admin/followups` | `PATCH /api/admin/followups/{id}`
- `GET /api/admin/customers` | `GET /api/admin/customers/{id}` | `POST /api/admin/customers/{id}/notes`
- `GET /api/admin/orders` | `PATCH /api/admin/orders/{id}` *(Payment verification, shipping updates, refunds with stock restore)*
- `GET /api/admin/products` | `POST /api/admin/products` | `PATCH /api/admin/products/{id}` | `DELETE /api/admin/products/{id}` *(Soft-archives products to protect order history)*
- `GET /api/admin/coupons` | `POST /api/admin/coupons` | `PATCH /api/admin/coupons/{id}`
- `GET /api/admin/testimonials` | `PATCH /api/admin/testimonials/{id}`
- `GET /api/admin/reports` — Daily/Weekly/Monthly/Yearly sales, best-selling products, lead funnel, top customers, inventory report.
