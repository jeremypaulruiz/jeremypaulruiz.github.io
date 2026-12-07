# Setup guide: from zero to live site

Total cost: **$0 for hosting** + **about $10–15/year for a domain** (optional, can add later).
Time: about 30–45 minutes.

## Step 1: Create a GitHub account (free)
1. Go to https://github.com/signup.
2. Pick your username carefully. If you skip the custom domain, your site will be `https://USERNAME.github.io`.
3. Turn on two-factor authentication (Settings → Password and authentication). You're in security, recruiters may look.

## Step 2: Create the repository
1. Click **+** (top right) → **New repository**.
2. Name it exactly `USERNAME.github.io` (your username, lowercase).
3. Set it to **Public**, leave everything else unchecked, click **Create repository**.

## Step 3: Upload the site files
1. Unzip the starter site on your computer.
2. On the new repo page, click **uploading an existing file**.
3. Drag **everything inside** the unzipped folder (not the folder itself) into the browser.
   Tip: folders starting with `_` (like `_posts`) are sometimes hidden. On Mac press `Cmd+Shift+.` in Finder to show them; on Windows, View → Show → Hidden items.
4. Click **Commit changes**.

## Step 4: Turn on GitHub Pages
1. Repo → **Settings** → **Pages**.
2. Source: **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.
3. Wait 1–2 minutes, refresh. You'll see "Your site is live at https://USERNAME.github.io".

## Step 5: Make it yours
Edit files right in the browser: open a file → pencil icon → change → **Commit changes**. The site rebuilds in about a minute.
1. `_config.yml`: name, tagline, LinkedIn and GitHub links.
2. `about.md`, `projects.md`, `index.md`: replace everything marked PLACEHOLDER.
3. Rewrite or delete the sample post in `_posts/`.

## Step 6: Write a new post
1. Open `_templates/post-template.md`, copy its contents.
2. Go to the `_posts` folder → **Add file** → **Create new file**.
3. Name it `2026-12-14-my-post-title.md` (today's date, dashes, `.md`).
4. Paste, fill in, **Commit changes**. Done, it's live.
For screenshots: upload them to `assets/img/` and reference them as `![alt text](/assets/img/name.png)`.

## Step 7 (optional): Custom domain, about $10–15/year
1. Buy a domain. Cloudflare Registrar sells at cost with no markup (https://domains.cloudflare.com). `.com` and `.dev` are both around $10–15/yr; Porkbun and Namecheap are fine too. Check the **renewal** price, not just year one.
2. In GitHub: repo → Settings → Pages → **Custom domain** → enter `yourname.dev` → Save.
3. At your registrar's DNS settings add:
   - Four `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` → `USERNAME.github.io`
   - On Cloudflare, set these records to **DNS only** (grey cloud) at first.
4. Wait for the DNS check to pass (minutes to a few hours), then tick **Enforce HTTPS**.
5. In `_config.yml` set `url: "https://yourname.dev"`.
6. Recommended: verify the domain under your GitHub account (Settings → Pages → Add a domain) so nobody else can claim it.

## Step 8: Link it on LinkedIn
- Profile → **Contact info** → Website → add your URL (type: Portfolio).
- Add it to the **Featured** section, and share each new post as a LinkedIn post.
