# GitHub Upload & Render.com Deployment Guide (Hindi + English)

Aapka **Develop With Aman** Next.js 16 + Prisma project ab GitHub aur Render.com ke liye bilkul clean aur ready hai.

---

## 1. GitHub Pe Upload Kyun Fail Ho Raha Tha (Aur Iska Fix)
- Aapke workspace me pehle `frontend/node_modules` (11,000+ files) aur `.zip` / EngineHost PHP folders the. GitHub Website (browser drag-and-drop) par **100 se zyada files ya `node_modules` drag karne par upload fail ho jata hai**.
- Humne ab:
  1. `.gitignore` me saari unnecessary files/folders (`node_modules/`, `.next/`, `.env*`, `*.db`, `*.zip`, `frontend/`, `app_private/`, `public_html/`, etc.) ignore kar di hain.
  2. Ek bilkul clean folder **`github-render-ready/`** bana diya hai jisme sirf zaroori clean source files hain (lagbhag ~135 files, 1 MB se bhi kam).

---

## 2. GitHub Pe Upload Karne Ke 2 Sabse Aasaan Tarike

### Tarika A (Best — Terminal Se Direct Push, Koi File Limit Nahi)
1. GitHub.com par jakar **New Repository** banayein (e.g. `develop-with-aman`, **README ya .gitignore tick mat karein**).
2. PowerShell kholkar `c:\Users\DELL\Desktop\AMAN` folder me yeh commands chalayein:
```powershell
git remote add origin https://github.com/YOUR_USERNAME/develop-with-aman.git
git branch -M main
git push -u origin main
```
*(Bas! `.gitignore` ki wajah se sirf clean code hi GitHub par jayega, `node_modules` ya secrets nahi jayenge.)*

### Tarika B (Bina Terminal Ke — GitHub Desktop App)
1. **GitHub Desktop** install karke login karein.
2. **File -> Add Local Repository** par click karke `c:\Users\DELL\Desktop\AMAN` (ya `c:\Users\DELL\Desktop\AMAN\github-render-ready`) select karein aur **Publish repository** par click kar dein.

*(Note: Browser ke github.com "Upload files" me ek baar me 100 files ki limit hoti hai, isliye Tarika A ya GitHub Desktop best hai.)*

---

## 3. Render.com Par Deploy Karne Ka Step-by-Step Process (1-Click Blueprint)

Repo me **`render.yaml`** pehle se add kar diya gaya hai jo Render par **Next.js App + PostgreSQL Database** dono apne aap setup karta hai:

1. [https://dashboard.render.com](https://dashboard.render.com) par GitHub se login karein.
2. Top right me **New + -> Blueprint** par click karein.
3. Apna GitHub repository (`develop-with-aman`) select karke **Connect** karein.
4. Blueprint screen par Render aapse **`SEED_ADMIN_PASSWORD`** puchega — apna strong admin password daal dein (baaki `DATABASE_URL`, `SESSION_SECRET`, `NODE_VERSION`, `render:build`, `render:start` sab **`render.yaml`** apne aap set kar dega).
5. **Apply / Deploy Blueprint** par click karein (`3–5` minute me build + database tables + seed automatic chal jayega).
6. Live hone ke baad Render aapko URL dega (jaise `https://develop-with-aman.onrender.com`):
   - Check karne ke liye `/api/health` kholein -> `{"ok":true,"status":"healthy","database":"connected"}` aayega.
   - Admin Panel: `/admin` (`dineshgupta789@gmail.com` + jo `SEED_ADMIN_PASSWORD` aapne diya).

---

## 4. Zaroori Notes (Render Free Tier Limits)
- **Auto Sleep:** Render Free Web Service 15 minute bina traffic ke sleep ho jati hai (pehli request par ~30 second me wapas jagti hai).
- **Free PostgreSQL Expiry:** Render ka Free PostgreSQL plan **30 days** baad expire hota hai — long-term business site ke liye Render Starter DB ($7/mo) ya external Neon/Supabase PostgreSQL URL use karein.
- **Image Uploads (`public/uploads/`):** Free container restart hone par runtime uploads reset ho sakte hain; permanent uploaded screenshots ke liye Render Persistent Disk (`/public/uploads`) ya Cloudinary/S3 jodein (`public/images/` ke icons GitHub se permanent rehte hain).
