# NULLFORGE — Concept Armament Landing Page

A single-page static site. No build step, no dependencies — pure HTML/CSS/JS with image assets.

```
nullforge-site/
├── index.html        # the page (entry point Vercel serves at /)
├── assets/           # 8 render images (sys-01..04, clay-01..04)
├── vercel.json       # static config: clean URLs + asset caching
└── .gitignore
```

## Deploy to Vercel

### Option A — Vercel CLI (fastest)
```bash
npm i -g vercel        # once
cd nullforge-site
vercel                 # preview deploy, follow prompts
vercel --prod          # production deploy
```
When asked for settings, accept defaults. Framework preset: **Other**. No build command, no output directory — Vercel serves the folder as static and uses `index.html` as the root.

### Option B — Git + Vercel dashboard
1. Push this folder to a GitHub/GitLab/Bitbucket repo.
2. In the Vercel dashboard: **Add New… → Project → Import** the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. **Deploy.**

### Option C — Drag & drop
Go to vercel.com → new project → drop the `nullforge-site` folder onto the import area.

## Notes
- Everything is relative-pathed (`assets/…`), so it also works from any subpath or static host (Netlify, GitHub Pages, S3).
- `vercel.json` sets a 1-year immutable cache on `/assets/*` and basic security headers.
- All imagery is conceptual industrial design / worldbuilding — fiction only.
