# Kijani backend setup (Step 1)

Your site stays on GitHub Pages. Supabase (free tier) adds accounts, a shared database and the rules that stop fake points.

## Do this once
1. Go to supabase.com, sign up and click **New project**. Name it `kijani`, pick a strong database password (save it), and choose the region closest to Kenya (for example Europe or South Africa if offered).
2. Open **SQL Editor → New query**, paste everything from `schema.sql`, and click **Run**. You should see "Success". Run it only once.
3. Open **Authentication → Providers** and make sure **Email** is on. (Phone login comes later.)
4. Open **Authentication → URL Configuration** and set **Site URL** to your GitHub Pages link, for example `https://YOUR-USERNAME.github.io/REPO-NAME/`.
5. Open **Project Settings → API**. Copy the **Project URL** and the **anon public** key into `config.js`. Do NOT copy the `service_role` key anywhere.
6. Upload `config.js` and the `backend` files to your GitHub repo (see below).
7. Make yourself admin so you can review proofs. Sign up once on the site (step 2 of this project) with your email, then in SQL Editor run:
   `update public.profiles set is_admin = true where id = (select id from auth.users where email = 'YOUR@EMAIL');`

## Files to add to your repo
- `config.js` in the root, next to `index.html`
- `backend/schema.sql` and `backend/BACKEND-SETUP.md` in a folder called `backend`

## What the database enforces
- Points, caps and review rules are decided on the server. The browser cannot change a balance.
- One entry per action a day, tree planting once a week, a 25 pt daily cap (Nairobi time).
- Only an admin can approve proofs, and never their own.
- Withdrawals: min KES 50, max KES 500 a week, one a day, 10 pts = KES 1.
- Every points change is a hash-linked ledger row. Users can read only their own data.

## Next steps
- Step 2: the website adds login and saves everything to Supabase.
- Step 3: admin review page and proof photo upload.
- Step 4: M-Pesa payouts through a licensed payments partner.
