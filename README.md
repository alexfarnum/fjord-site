# Fjord — website

Plain HTML/CSS/JS site for **www.thisisfjord.com**, hosted free on GitHub Pages.

## Folder structure

```
/ (repo root)
├── index.html        ← the one-page site
├── CNAME             ← tells GitHub Pages your domain (www.thisisfjord.com)
├── css/
│   └── style.css     ← all styling + the hero animation + header behaviour
├── images/           ← put your 10 hero JPGs here (see images/README-rename-your-photos.txt)
└── fonts/            ← put your 8 font files here (see fonts/README-add-your-fonts.txt)
```

## Before you publish

1. **Add your photos** to `images/` using the exact names in `images/README-rename-your-photos.txt`.
2. **Add your fonts** to `fonts/` using the exact names in `fonts/README-add-your-fonts.txt`.
3. **Fill in the copy** in `index.html` — the About / Location / Bookings / Journal / FAQs / Contact sections have placeholder text marked "Add … here."
4. Point the **BOOK** button and the Bookings "Book a session" button at your real booking URL (search `href="#bookings"` and `data-book-link` in `index.html`).

## Part 1 — Put the site on GitHub

The easiest route (no command line):

1. Go to https://github.com and sign in (create a free account if needed).
2. Click **New repository**. Name it anything (e.g. `fjord-site`). Set it to **Public**. Click **Create repository**.
3. On the new repo page, click **uploading an existing file**.
4. Drag in **everything** from this folder — `index.html`, `CNAME`, and the `css`, `images`, `fonts` folders (drag the folders in so the structure is preserved). Click **Commit changes**.

## Part 2 — Turn on GitHub Pages

1. In the repo, go to **Settings → Pages** (left sidebar).
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Set **Branch** to `main` and folder to `/ (root)`. Click **Save**.
4. Wait ~1 minute. A green box appears with your temporary URL:
   `https://<your-username>.github.io/fjord-site/` — open it to confirm the site works.

## Part 3 — Connect your Squarespace domain (www.thisisfjord.com)

You keep the domain registered with Squarespace and just point its DNS at GitHub.

### 3a. In GitHub
1. **Settings → Pages → Custom domain**, enter `www.thisisfjord.com`, click **Save**.
   (The included `CNAME` file already sets this, but confirm it's there.)

### 3b. In Squarespace (DNS settings)
Go to **Settings → Domains → thisisfjord.com → DNS / DNS Settings**, then add these records:

**For the `www` subdomain (a CNAME):**

| Type  | Host | Value |
|-------|------|-------|
| CNAME | www  | `<your-username>.github.io` |

**For the root/apex `thisisfjord.com` (four A records pointing at GitHub Pages):**

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

> Remove any conflicting existing A/CNAME records for `@` and `www` that point to Squarespace, or the domain will keep resolving to Squarespace.

### 3c. Back in GitHub
1. DNS changes can take from a few minutes up to 48 hours to propagate.
2. Once it resolves, tick **Enforce HTTPS** in **Settings → Pages** (a free certificate is issued automatically).

That's it — `https://www.thisisfjord.com` will now serve your GitHub Pages site.

## Header behaviour (built in)

- Hidden while you're on the hero; **fades in when you scroll to the About section.**
- Center **temperature counts up from 55° to 190°** as you scroll down the page.
- The whole header (F°, temperature, BOOK, hamburger, underline) **inverts colour** to match the section behind it. Sections carry a `data-theme="light"` or `data-theme="dark"` attribute — set any future dark/image section to `dark` and the header adapts automatically.

## Editing later

Edit files directly on GitHub (click a file → pencil icon → Commit), or edit locally and re-upload. Changes go live within a minute of committing.

## Local preview (optional)

From this folder run: `python3 -m http.server 8000`, then open http://localhost:8000
