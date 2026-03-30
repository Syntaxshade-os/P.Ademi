# P. Ademi Journal

A minimal Astro journal/blog starter designed for deployment on Cloudflare Pages with `p-ademi.com`.

## What is included

- Minimal homepage
- Journal page
- Essays page
- Archive page
- About page
- Markdown content collection for posts
- Dark, elegant reading-first design
- Favicon and basic SEO metadata

## Local setup

```bash
npm install
npm run dev
```

## Create a new post

Add a new Markdown file in `src/content/blog/`:

```md
---
title: Your Title
description: A short summary.
pubDate: 2026-03-29
tags:
  - journal
  - writing
---

Your post content here.
```

## Build for production

```bash
npm run build
```

## Deploy to Cloudflare Pages

1. Push this project to a GitHub repository.
2. In Cloudflare, go to **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**.
3. Select your repo.
4. Use these build settings:
   - **Framework preset:** Astro
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
5. After deployment, open the Pages project settings and attach the custom domain `p-ademi.com`.
6. Add `www.p-ademi.com` too if you want both versions.

## Suggested next edits

- Replace the About page with your real bio
- Add your email and socials
- Replace the sample posts with your own journal entries
- Add analytics later if you care, not because every website thinks it deserves surveillance
