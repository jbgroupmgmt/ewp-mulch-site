# EWP Mulch — ewpmulch.com

Static marketing site for EWP Mulch, 2535 S 8th St, Rogers, AR 72758.
Plain HTML/CSS with a few lines of vanilla JS — no build step, no dependencies.

## What's in here

| File | What it is |
|---|---|
| `index.html` | Homepage |
| `pricing.html` | Products & pricing |
| `about.html` | About the business |
| `commercial.html` | Commercial / semi truckload |
| `404.html` | "Page not found" page (Vercel serves it automatically) |
| `styles.css` | All styling, shared by every page |
| `main.js` | Mobile menu toggle (the only JavaScript) |
| `vercel.json` | Tells Vercel to serve clean URLs (`/pricing` instead of `/pricing.html`) |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `images/` | Product photos, logo, favicon |
| `content.md` | Internal copy document — listed in `.gitignore`, so it is **never** uploaded or deployed |

## Previewing locally

Double-click `index.html` — it opens in your browser and everything works.
(Links between pages use the `.html` names so this works; on the live site
Vercel automatically shows them as clean URLs like `ewpmulch.com/pricing`.)

## Deploying to Vercel

The site deploys from a GitHub repository, so updates later are just
"edit, commit, push" and Vercel republishes automatically.

### Step 1 — Put the folder on GitHub

1. Go to <https://github.com> and sign in (create a free account if needed).
2. Click the **+** in the top-right corner → **New repository**.
3. Name it `ewp-website`, leave it **Private**, and do **not** check any of
   the "initialize" boxes. Click **Create repository**.
4. GitHub shows a page of setup commands. In Terminal, from this folder, run
   the three lines under **"…or push an existing repository"** — they look
   like:

   ```
   git remote add origin https://github.com/YOUR-USERNAME/ewp-website.git
   git branch -M main
   git push -u origin main
   ```

   (This folder is already a git repository with the site committed.)

   If `git push` asks for a password or fails with an authentication error:
   GitHub no longer accepts account passwords on the command line. The
   easiest fix is the free [GitHub Desktop](https://desktop.github.com) app —
   sign in, choose **Add Existing Repository**, pick this folder, and click
   **Push**. (Alternatively, create a Personal Access Token at
   github.com/settings/tokens and paste it when prompted for a password.)

### Step 2 — Connect the repository to Vercel

1. Go to <https://vercel.com/signup> and choose **Continue with GitHub**.
   Approve the authorization prompt.
2. On your Vercel dashboard, click **Add New…** → **Project**.
3. Find `ewp-website` in the repository list and click **Import**.
   (If it isn't listed, click **Adjust GitHub App Permissions** and grant
   Vercel access to the repository.)
4. On the configure screen:
   - **Framework Preset:** Other
   - **Build Command:** leave empty
   - **Output Directory:** leave as-is
   - Touch nothing else.
5. Click **Deploy**. In under a minute you get a live preview URL like
   `ewp-website-xxxx.vercel.app`. Click it and check the site over.

### Step 3 — Add the domain in Vercel

1. From the project page, open **Settings** → **Domains**.
2. Type `ewpmulch.com` and click **Add**. When asked, choose the option that
   redirects `www.ewpmulch.com` to `ewpmulch.com` (recommended).
3. Vercel will show the DNS records it needs, marked "Invalid Configuration"
   for now — that's expected. Keep this tab open; you'll copy the values
   into GoDaddy next. They will be:
   - An **A** record pointing to `76.76.21.21`
   - A **CNAME** for `www` pointing to `cname.vercel-dns.com`

   If Vercel shows different values, use exactly what Vercel shows.

### Step 4 — Point the domain at Vercel in GoDaddy

> **Read this first:**
> - The domain is **NOT being transferred** anywhere. It stays registered at
>   GoDaddy, and DNS stays managed at GoDaddy.
> - Do **NOT** change the nameservers. If GoDaddy or Vercel offers to
>   "use Vercel nameservers" or "transfer DNS", decline.
> - Do **NOT** touch the **MX records** or any Google/TXT records. Those run
>   the @ewpmulch.com email through Google Workspace — changing them breaks
>   email. You are only editing **one A record** and **one CNAME**.

1. Sign in at <https://godaddy.com>, click your name (top right) →
   **My Products**.
2. Next to **ewpmulch.com**, click **DNS** (or **Manage DNS**).
3. In the DNS records list, find the **A** record with name **@**.
   Click its pencil/edit icon and change **Value** to:

   ```
   76.76.21.21
   ```

   Leave the name as `@`. TTL can stay at its default. Save.
4. Find the **CNAME** record with name **www**. Edit it and change
   **Value** to:

   ```
   cname.vercel-dns.com
   ```

   Save. (If there is no `www` CNAME, click **Add New Record** →
   Type: CNAME, Name: `www`, Value: `cname.vercel-dns.com`.)
5. **Change nothing else.** Every MX, TXT, SRV, or other record stays
   exactly as it is.

### Step 5 — Verify

1. Back in the Vercel **Domains** tab, wait for both domains to show a
   green check / "Valid Configuration". Usually minutes; DNS can
   occasionally take up to an hour or two.
2. Visit `https://ewpmulch.com` — the site should load with a padlock
   (Vercel issues the SSL certificate automatically).
3. Send yourself a test email to the @ewpmulch.com address to confirm
   email still flows (it will, if the MX records were left alone).

## Updating the site later

1. Edit the HTML/CSS files.
2. In Terminal, from this folder:

   ```
   git add -A
   git commit -m "Describe the change"
   git push
   ```

3. Vercel redeploys automatically within a minute.

To update prices, edit `pricing.html` (both the table and the small prices on
the homepage cards in `index.html`).

## Swapping the hero photo

The homepage hero photo lives in the `<div class="hero-media">` block near
the top of `index.html` (currently the grinding photo). To change it, replace
the filenames in that `<picture>` element with a new image's files. The dark
overlay that keeps the headline readable is in the CSS and applies to any
photo automatically. Screens 900px and wider use the `-wide` 21:9 crop;
phones use the standard frame.
