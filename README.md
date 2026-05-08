# Deploying Milestone Moments Website

Static site files live in **`frontend/web/`** (pure HTML/CSS, no dependencies). Suitable for GitHub Pages, Netlify, or any static host — aligned with **`docs/COMPATIBILITY_RULES.md`** (no unsolicited npm tooling in this folder).

---

## Option 1 — GitHub Pages (free)

1. Create a GitHub account at [https://github.com](https://github.com).
2. **New repository:** `milestonemoments-app` — set visibility to **Public** (unless you use GitHub Enterprise with Pages on private repos).
3. Upload **all files** from `frontend/web/` (`index.html`, `privacy.html`, `terms.html`, this `README.md` if you want it public).
4. In the repo: **Settings → Pages**.
5. **Source:** Deploy from branch → **`main`** (or `gh-pages`, depending on your default branch).
6. **Folder:** `/ (root)` (or `/docs` if you put the site inside `docs/`).
7. Wait about **two minutes**, then reload the Pages settings page for the published URL.

Your site will be live at:

`https://yourusername.github.io/milestonemoments-app/`

(Replace **`yourusername`** with your GitHub username or org.)

### URLs to use in App Store Connect

| Purpose | Example URL |
|--------|----------------|
| **Support URL** | `https://yourusername.github.io/milestonemoments-app/` |
| **Privacy Policy URL** | `https://yourusername.github.io/milestonemoments-app/privacy.html` |
| **Terms URL** | `https://yourusername.github.io/milestonemoments-app/terms.html` |

Keep **`privacy.html`** and **`terms.html`** filenames stable if the iOS app or marketing links to them.

---

## Option 2 — Custom domain (`milestonemoments.app`)

1. Register **`milestonemoments.app`** via a registrar (e.g. Namecheap).
2. On **Netlify** (free tier): drag and drop the `frontend/web/` folder or connect the Git repo; set the publish directory to the folder containing `index.html`.
3. In Netlify (**Domain settings**), add the custom apex or `www` hostname and follow DNS instructions (typically **A/CNAME** records).
4. Optional: rename paths with Netlify redirects (e.g. `/privacy` → `/privacy.html`) if you prefer extensionless URLs in App Store Connect.

Example production URLs:

- `https://milestonemoments.app/`
- `https://milestonemoments.app/privacy.html` (or `/privacy` with redirects)
- `https://milestonemoments.app/terms.html` (or `/terms`)

After DNS propagates, update **Support**, **Privacy**, and **Terms** in App Store Connect to match **`docs/APP_STORE_CONNECT.md`**.

---

## Local preview

Open `index.html` in a browser from disk, or run any static server from `frontend/web/`, for example:

```bash
cd frontend/web && python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
