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

## Customer & product records
- **Customers → click a name**: full record with purchases (every receipt and item), products bought, loyalty points history and the credit account ledger. Edit details, set the **credit limit** (needs the *Set customer credit limits* permission), receive payments, adjust points.
- **Credit sales**: choose *Credit* at the POS for a customer; it is blocked above the available credit (limit minus balance). Part-payment now is supported.
- **Loyalty**: earn 1 point per GH₵ X and redeem at the POS (X and the point value are set in Settings). Refunds and deleted orders reverse points and credit.
- **Inventory → click a product**: stock history (every sale, refund, adjustment, import), sales by receipt, and which customers bought it. Edit name, category, SKU/barcode, unit, prices and reorder level; quantities change only through *Adjust stock*.
- Past receipts always keep the price and product name they were sold at.

## Product columns and the stock register
- **Inventory → Products**: choose which columns to show with **Columns** (SKU, supplier, shelf/location, cost, price, shop, warehouse, total, total in, total out, reorder level, expiry, date added, status). Click a price, cost, reorder level or location in the table to edit it in place (Enter saves, Esc cancels; below-cost prices are refused).
- **Receive stock** (supplier, invoice no., unit cost, shop or warehouse, optional weighted-average cost and supplier balance) and **Issue stock** (damaged, expired, lost, returned, internal use, samples) record every entry and exit. Sales, refunds, imports, adjustments and deleted products are recorded too.
- **Inventory → Stock register**: every movement for every product with In / Out / balance after, reference (receipts link through), party (supplier or customer), who did it. Filter by period, entries/exits/type, or search; export CSV/Excel.
- Each product's own page shows its full history with total in and total out.

## Menus
- **Products** is its own menu (like Customers): product list, add/edit/delete, columns, inline editing, and each product's record.
- **Inventory** is for stock: totals (retail and all), shop vs warehouse, receive / issue / adjust stock, and the stock register.
- **Customers** now record a location (area / town) when added; it shows in the table, search and the customer record.
- **+ New** (top bar) is the shortcut menu: New sale, Add product, Add customer, Receive/Issue stock, Record expense. Items appear according to each user's permissions.
- **Dashboard** is for monitoring only: sales for any period, profit, needs-attention list (stock, expiry, credit limits, money owed, refunds and deleted orders), stock health, system overview, payment methods, top products and customers, recent orders, recent activity, recent stock movements and credit watch.

## Product categories
**Products → Categories** lists every category with its product count, units in stock and retail value. Add, rename (all its products move with it) and delete (only when it has no products). Categories can also be created while adding or editing a product, or from **+ New → Add category**. Use the category filter above the product list, or click a category name to see its products. Duplicates (ignoring upper/lower case) are refused, and every change is audit-logged.
