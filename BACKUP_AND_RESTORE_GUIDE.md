# Backup & Disaster Recovery Guide — Develop With Aman

## 1. What to Back Up
1. **Centralized MySQL / MariaDB Database** (all customers, orders, leads, payments, products, activity logs).
2. **Uploaded Media (`public_html/uploads/`)** (admin-uploaded product images).
3. **Private Configuration (`app_private/config/env.php`)** (store securely in an encrypted password manager — NEVER inside `public_html/` or public Git).

## 2. Creating Backups on EngineHost cPanel
### Method A: phpMyAdmin Export
1. Open **cPanel → phpMyAdmin**.
2. Select your production database (`YOUR_DATABASE_NAME`).
3. Click **Export** → choose **SQL** (or **Custom → gzipped**) → click **Go**.
4. Save the `.sql.gz` file to an offline/encrypted backup drive (never leave `.sql` dumps inside `public_html/`).

### Method B: cPanel Backup Wizard
1. Open **cPanel → Backup Wizard → Back Up → Partial Backup**.
2. Download **MySQL Databases** and **Home Directory** (`public_html/uploads/`).

### Method C: Automated Cron Job (If Supported by Your EngineHost Plan)
Verify in cPanel → **Cron Jobs** whether `mysqldump` is permitted, then store backups outside `public_html/` (e.g., `/home/USER/private_backups/`):
```bash
0 2 * * * mysqldump -h YOUR_DATABASE_HOST -u YOUR_DATABASE_USERNAME -p'YOUR_DATABASE_PASSWORD' YOUR_DATABASE_NAME | gzip > /home/$USER/private_backups/dwa_$(date +\%F).sql.gz
```

## 3. Restoring & Verifying a Backup
1. **Test in a staging database first** before touching production.
2. In phpMyAdmin, select the target database → click **Import** → select the `.sql` / `.sql.gz` backup → click **Go**.
3. Confirm table row counts (`users`, `customers`, `orders`, `leads`, `products`) match expected counts.
4. Check `https://YOUR_DOMAIN_NAME/api/health` returns `{"ok":true,"database":"connected"}`.

## 4. Code Rollback Procedure
- Git backup checkpoint `backup/nextjs-head-20261228` and tag `v1.0.0-nextjs-backup` preserve the pre-migration repository state.
- Keep the previous working `ENGINEHOST_PRODUCTION.zip` release archive offline before deploying updates.
