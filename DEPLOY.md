# Deploying Your Portfolio

## Your files

```
Design career/
├── index.html       ← rename portfolio.html to this
├── content.json     ← all your editable content
├── admin.html       ← your visual CMS editor
└── DEPLOY.md        ← this file
```

---

## The full workflow

```
Your files → GitHub → Netlify → live site
```

Every time you push a change to GitHub, Netlify picks it up and 
redeploys automatically. No manual uploads. This is industry standard.

---

## Step 1 — Rename portfolio.html → index.html

Netlify serves `index.html` as the homepage.

---

## Step 2 — Put your files on GitHub

**Option A — GitHub Desktop (recommended, no command line)**
1. Download [GitHub Desktop](https://desktop.github.com) and sign up at [github.com](https://github.com)
2. Open GitHub Desktop → **File → New Repository**
3. Name it `portfolio`, choose your `Design career` folder as the local path
4. Click **Publish repository** (set to Private if you want)

**Option B — GitHub in the browser**
1. Go to [github.com](https://github.com) → **New repository** → name it `portfolio`
2. Drag your files into the repo via the web UI

---

## Step 3 — Connect Netlify to GitHub

1. Go to [netlify.com](https://netlify.com) → **Add new site → Import from Git**
2. Choose **GitHub** and authorise Netlify
3. Select your `portfolio` repo
4. Leave build settings blank (no build step needed — it's plain HTML)
5. Click **Deploy site**

Netlify gives you a live URL instantly. Every future push to GitHub auto-deploys.

---

## Step 4 — Add a custom domain

1. In Netlify: **Site settings → Domain management → Add custom domain**
2. Enter your domain (e.g. `kwadwom.com`)
3. Update your domain's DNS to point to Netlify — they walk you through it exactly
4. SSL is automatic and free

---

## Editing content (your CMS workflow)

1. Go to `yoursite.netlify.app/admin.html`
2. Enter your password (`kwadwo2026` — change this before going live)
3. Edit text, swap image URLs, manage projects
4. Click **Save changes** → downloads updated `content.json`
5. Replace `content.json` in your GitHub repo:
   - **GitHub Desktop:** drag the new file in → write a commit message → Push
   - **GitHub web:** open `content.json` in the repo → click the pencil icon → paste the new content → commit
6. Netlify auto-deploys in ~30 seconds

---

## Hosting images

Don't put image files in the GitHub repo — large files slow it down.
Use a free image host and paste the URL into the admin panel instead.

**Recommended: [Cloudinary](https://cloudinary.com)** (free tier, unlimited transformations)
1. Sign up free
2. Upload your project images
3. Copy the image URL → paste into admin panel

---

## Changing your password

Open `admin.html` and find:

```js
const PASSWORD = 'kwadwo2026';
```

Change it, commit to GitHub, Netlify redeploys.

---

## What you're learning

| Concept | What it is | Where else you'll see it |
|---|---|---|
| GitHub repo | Version-controlled source of truth for your files | Every dev team uses this |
| Netlify CI/CD | Auto-deploys when code changes | Vercel, Render, Railway |
| JAMstack | JS + API/JSON + Markup | Webflow, Framer, Next.js |
| Headless CMS | Content separate from template | Sanity, Contentful, Prismic |

You're now running the same architecture as design studios and 
product teams. The tools get fancier, the pattern stays the same.
