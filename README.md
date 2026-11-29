# HLB PLUX Enterprise – POS & Business Management

```
index.html   → Complete working system in one page. Runs on GitHub Pages with no setup.
app/         → Supabase-backed version (cloud database, real multi-user accounts). Schema, login, dashboard built.
```

## 1. Publish on GitHub Pages (2 minutes)
1. Create a new GitHub repository (e.g. `hlb-plux-pos`).
2. Upload **all files in this folder** (keep `.nojekyll`), or:
   ```bash
   git init && git add . && git commit -m "HLB PLUX POS"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/hlb-plux-pos.git
   git push -u origin main
   ```
3. Repository → **Settings → Pages** → *Deploy from a branch* → `main` / `(root)` → Save.
4. Open `https://YOUR-USERNAME.github.io/hlb-plux-pos/`.

## 2. Signing in
- The site opens on a **sign-in page**.
- Administrator: username **`admin`**, password **`12345`**.
- After signing in, a banner asks you to change the default password. You can change it any time from **Password** in the sidebar.
- The administrator sets or resets other users' passwords in **Users → Password**. A user whose password was set by an administrator must choose their own at next sign-in.
- Five wrong attempts lock sign-in for 30 seconds. Passwords are stored only as salted SHA-256 hashes in the browser; failed and successful sign-ins appear in Audit Logs.
- Refunds and order deletion ask the signed-in user to re-enter their password.

> `index.html` keeps its data in the browser for the session. For shared, permanent multi-device data use the Supabase version in `app/`.

## 3. Supabase version (`/app`)
1. Create a free Supabase project.
2. SQL Editor → run in order: `app/supabase/migrations/001` … `004`.
3. Authentication → turn **off** public sign-ups. Create the administrator with email `admin@hlbplux.local` (the sign-in page turns the username `admin` into this address). First user becomes Super Admin.
   Note: Supabase's minimum password length is 6 by default, so `12345` may be refused there; use at least 6 characters.
4. Authentication → URL Configuration → set Site URL to your GitHub Pages URL.
5. Edit `app/js/core/config.js` with your Project URL and **anon** key.
6. `supabase functions deploy admin-users` (password reset / user creation / user deletion).
7. Open `https://YOUR-USERNAME.github.io/hlb-plux-pos/app/`.

**Never commit the `service_role` key.**

## Features
Dashboard with any period (today … custom range) · POS with barcode entry, discounts, split payments, hold/resume · receipts (58mm/80mm/A4, searchable numbers like `HLB-000232`) · refunds, change order user, delete order (permission + audit) · inventory with shop/warehouse stock and adjustments · customers, suppliers, expenses · CSV/Excel/JSON import with column mapping · reports with PDF/Excel/CSV export · users, roles, granular and Premium POS permissions · audit log · light/dark mode.
