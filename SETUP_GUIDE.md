# Setup Guide — GitHub + Cloudflare + Supabase (Free & Ultra-Secure)

Follow these steps once to bring your personal app suite online.

---

## Step 1: Publish `personal-brand-kit` (5 minutes)

1. Create a new GitHub repository called `personal-brand-kit` (can be **Public** so your apps can load `theme.css` without auth issues—it only contains colors and fonts, no private data!).
2. Push this folder to GitHub:
   ```bash
   git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/personal-brand-kit.git
   git push -u origin main
   ```
3. Log in to **Cloudflare** (free account) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**:
   - Select `personal-brand-kit`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `.`
   - Click **Save and Deploy**
4. You now have a live central theme URL:
   `https://personal-brand-kit.pages.dev/theme.css`
   (Update `YOUR-BRAND-URL` in `iphone-pwa-head.html` and `BRAND.md` with your exact URL!)

---

## Step 2: Set Up Cloudflare Zero Trust Access (10 minutes, Free)

This puts an unbreakable login wall in front of your private apps **before any code even loads**.

1. In Cloudflare Dashboard, open **Zero Trust** (free plan covers up to 50 users).
2. Go to **Access** → **Access Groups** → **Add a Group**:
   - Name: `Just Us`
   - Include → **Emails**: add your email and Sara's email.
3. *(Optional)* Create a second Access Group called `Friends` where you can add/remove friend emails anytime.
4. Whenever you deploy a private app on Cloudflare Pages (e.g. `expenses-app.pages.dev`, or later `expenses.yourdomain.com`):
   - Go to **Zero Trust** → **Access** → **Applications** → **Add an application** → **Self-hosted**
   - Enter the app's URL/subdomain
   - **Session Duration:** `1 month` (keeps iPhone Home Screen PWAs logged in smoothly!)
   - **Policy:** Allow → Assign Group `Just Us` (or `Friends`)

---

## Step 3: Set Up Supabase for Private Data Apps (10 minutes, Free)

Use this for apps that sync shared data between you and Sara (Expense Tracker, Personal Flight Database).

1. Create a free account at [supabase.com](https://supabase.com) and create a new project.
2. **Disable public signups (Critical!):**
   - Go to **Authentication** → **Providers** → **Email** → turn **OFF** *"Allow new users to sign up"* (or go to **Authentication** → **Settings** → disable signups).
3. Manually create **only 2 users** under **Authentication** → **Users** → **Add user** (one for Hannes, one for Sara).
4. Enable **Row-Level Security (RLS)** on every table so Postgres only allows authenticated requests from your two user IDs.

---

## Step 4: Connect Your Custom Domain & Subdomains (Whenever You're Ready Later)

1. Check where your domain is registered (your registrar or Lovable).
2. Add the domain to **Cloudflare (Free DNS)** and update nameservers at your registrar (copy your existing Lovable DNS records first so your main site stays live with zero downtime).
3. In **Cloudflare Pages** → your app → **Custom domains**, add clean subdomains:
   - `brand.yourdomain.com` → `personal-brand-kit` (Public)
   - `expenses.yourdomain.com` → Expense Tracker (`Just Us`)
   - `flights.yourdomain.com` → Flight Database (`Just Us`)
   - `checklist.yourdomain.com` → Airline Checklist (`Just Us` or `Friends`)
   - `pogo.yourdomain.com` → Pokémon GO Tracker (`Friends` or `Public`)
