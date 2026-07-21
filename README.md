# Aman Jaiswal — Portfolio

A single-page portfolio (plain HTML/CSS/JS, no build step) generated from the resume.

## Run locally
Just open `index.html` in a browser, or serve it:
```
npx serve .
```

## Deploy to Vercel (free)

**Option A — Vercel CLI (fastest, no GitHub needed)**
```
npm i -g vercel
vercel
```
Follow the prompts (link/create project, accept defaults). It deploys instantly to a `*.vercel.app` URL. Run `vercel --prod` to promote to production.

**Option B — GitHub + Vercel dashboard**
1. Push this folder to a new GitHub repo.
2. Go to https://vercel.com/new, import the repo.
3. Framework preset: "Other" (static site) — no build command needed.
4. Deploy.

## Before you ship
- Update the LinkedIn URL in [script.js](script.js) (currently a placeholder guess: `linkedin.com/in/aman-jaiswal`).
- Double check phone/email in [index.html](index.html) match what you want public.
