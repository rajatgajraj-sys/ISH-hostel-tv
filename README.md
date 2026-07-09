# ISH Hostel TV Screen

Full-screen 16:9 page displaying the ISH hostel TV image.

## Deploy to Vercel

1. Push this folder to a GitHub repo (files at the repo **root** — `index.html` must not be inside a subfolder).
2. In Vercel: **Add New → Project → Import** the repo.
3. Framework preset: **Other**. No build command, no output directory — leave defaults.
4. Deploy. The page is served at `/`.

The 404 NOT_FOUND error happens when Vercel finds no `index.html` at the deployment root.
