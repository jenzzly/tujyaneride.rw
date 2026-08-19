# Tujyane Ride — Website

Marketing website for **Tujyane Ride Ltd**, a ride-sharing app registered in Rwanda (RDB registration, 17 May 2026).

Live site (once deployed): `https://tujyaneride.rw`

## What's in this repo

```
├── index.html        # the whole site (single page)
├── assets/
│   ├── style.css      # design system + layout
│   ├── main.js        # mobile menu + scroll animations
│   └── logo.jpeg       # company logo
├── CNAME              # custom domain config for GitHub Pages
└── README.md
```

No build step — it's plain HTML/CSS/JS, so GitHub Pages can serve it directly.

## Deploy on GitHub Pages

1. Create a new GitHub repository (e.g. `tujyane-ride-website`).
2. Push everything in this folder to the repo's default branch (`main`):
   ```bash
   git init
   git add .
   git commit -m "Launch Tujyane Ride website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Connecting the tujyaneride.rw domain

The `CNAME` file in this repo already contains `tujyaneride.rw`, which tells GitHub Pages to serve the site on that domain once DNS is pointed at GitHub.

At your domain registrar (wherever `tujyaneride.rw` is registered — RICTA-accredited registrars handle `.rw` domains), add these DNS records:

**If using the apex domain `tujyaneride.rw`:**
| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

**If you'll use `www.tujyaneride.rw` instead:**
| Type | Host | Value |
|------|------|-------|
| CNAME | www | `<your-username>.github.io` |

Then in **Settings → Pages → Custom domain**, enter `tujyaneride.rw`, save, and once DNS propagates (can take a few hours), check **Enforce HTTPS**.

## Editing content

Everything lives in `index.html` — sections are labeled with HTML comments (`<!-- HERO -->`, `<!-- HOW IT WORKS -->`, etc.). Colors and fonts are defined once at the top of `assets/style.css` under `:root` if you want to adjust the palette.

## Contact details used on the site

Pulled directly from the RDB registration certificate:
- Email: tujyaneride@gmail.com
- Phone: +250 785 033 066
- Registered office: Akintwari, Kibagabaga, Kimironko, Gasabo, Umujyi wa Kigali, Rwanda
