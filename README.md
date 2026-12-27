# Single Screen Portfolio

A guns.lol style portfolio with no scrolling, single screen. Ready to publish with a free name.com domain + GitHub Pages.

## Files
- `index.html` — Entire site (HTML + CSS in one file)
- `CNAME` — Custom domain redirect (write your domain)
- `README.md` — This file

## Features
- **No scrolling:** `overflow: hidden`, page never scrolls, full single screen
- **Single file:** Only `index.html` needed, no setup
- **Responsive:** Scales properly as screen grows or shrinks
- **Minimal:** Dark theme, monospace font, not colorful

## Setup

### 1. Edit content
In `index.html`, replace the following with your own info:
- `[İSİN]` → Your name / surname
- `tuana.akcay2018@gmail.com` → Your email
- GitHub / LinkedIn usernames
- Project titles, descriptions and tags

### 2. Upload to GitHub
1. Create a new **public repository** on [github.com](https://github.com) (e.g. `portfolio`).
2. Upload `index.html`, `CNAME`, `README.md`, `profil.jpg`, `bg.jpg` and `favicon.ico` to this repo.
3. Go to repository **Settings > Pages**.
4. Under "Build and deployment", select **Source: Deploy from a branch**.
5. Select branch `main` (or `master`) and click **Save**.
6. Your site goes live at `https://username.github.io/repo-name/`.

### 3. name.com Domain Connection
To connect the free domain from name.com via GitHub Student Pack:

**Set DNS records in your name.com panel as follows:**

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | username.github.io |

> Replace `username.github.io` with your own GitHub Pages URL.

**Update the CNAME file:**
Open the `CNAME` file in the repo and write only your domain, for example:

```
example.com
```

Then upload the file back to the repo. GitHub Pages automatically recognizes the custom domain and enables HTTPS.

### 4. Live
Within a few minutes your site will be accessible at `https://example.com`. No scrolling.