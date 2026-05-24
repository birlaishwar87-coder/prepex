# Prepex Landing Page

Static landing page for [Prepex](https://prepex.io) — the execution layer for JEE aspirants.

Redesigned in the **Landin** Framer-template aesthetic: dark theme, lime-green accent, pill nav, glass cards, premium typography.

## Tech

- Pure HTML + CSS + vanilla JS — single file (`index.html`)
- No build step, no framework, no dependencies
- Inter Tight + Instrument Serif via Google Fonts
- Tally form embed for waitlist capture
- WhatsApp community CTA
- YouTube explainer video embed
- Fully responsive (mobile, tablet, desktop)
- Respects `prefers-reduced-motion`

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire landing page |
| `vercel.json` | Cache headers + cleanUrls config |
| `.gitignore` | Standard Node + macOS + Vercel ignores |
| `README.md` | This file |

## Deploy to Vercel (drag-and-drop, no CLI)

1. Go to **[vercel.com/new](https://vercel.com/new)** and sign in
2. Scroll down to the *"Or drag a folder here to deploy it"* drop zone
3. Drag the entire `prepex-landing` folder onto it
4. **Project name:** `prepex-landing` (or anything you like)
5. **Framework Preset:** Other (it's static HTML)
6. Click **Deploy**

Your live URL will be `prepex-landing.vercel.app` (or similar). It's live in ~30 seconds.

## Deploy via GitHub (auto-redeploys on every push)

```bash
cd prepex-landing
git init
git add .
git commit -m "Initial commit: Prepex landing page"
gh repo create prepex-landing --public --source=. --remote=origin --push
```

Then on Vercel: **New Project → Import Git Repository → select prepex-landing → Deploy.**
Now every `git push` to `main` auto-deploys.

## Updating the page

1. Edit `index.html`
2. If using drag-deploy: go to vercel.com → your project → **Deployments** → drag the folder again
3. If using GitHub: `git commit -am "Update copy" && git push`

## Custom domain

In your Vercel project: **Settings → Domains → Add Domain → enter `prepex.io`** (or whichever domain you own). Vercel walks you through DNS setup — typically takes <5 min.

## Where the waitlist emails go

Submissions to the Tally form (`https://tally.so/r/A78bZB`) land in the Tally dashboard at [tally.so](https://tally.so) under your forms. Export as CSV, connect to Google Sheets, Notion, or Zapier.

## Things to update later

- Replace `100` waitlist count as the WhatsApp group grows (search `>100<` in `index.html`)
- When the Founding 100 is full, soften or hide the WhatsApp CTAs
- Add real OG image at `og-image.png` and update `<meta property="og:image">` for prettier link previews
