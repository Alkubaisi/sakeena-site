# Sakeena support / privacy site

Two static pages (no build step) that give you the **Support URL** and
**Privacy Policy URL** App Store Connect requires. Bilingual (English + Arabic).

- `index.html` → Support page  → becomes your **Support URL**
- `privacy.html` → Privacy Policy → becomes your **Privacy Policy URL**

## Deploy with GitHub Pages (free, ~3 min)
Your `sakeena` repo is private (private-repo Pages needs a paid plan), so use a
small **public** repo:

1. Create a public repo, e.g. `sakeena-site`.
2. Copy `index.html` and `privacy.html` into its root.
3. Repo → Settings → Pages → Source: **Deploy from a branch** → `main` / `/root` → Save.
4. After a minute your URLs are:
   - Support:  `https://<your-username>.github.io/sakeena-site/`
   - Privacy:  `https://<your-username>.github.io/sakeena-site/privacy.html`
5. Paste those into App Store Connect (Support URL + App Privacy → Privacy Policy URL).

## Alternatives
- Drag the folder onto **app.netlify.com/drop** for an instant URL.
- Or any static host (Cloudflare Pages, Vercel, a Notion public page, etc.).

Update the "last updated" date in `privacy.html` if you change the policy later.
