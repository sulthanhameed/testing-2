# Hi 👋

A tiny greeting site. Deployed on Vercel.

## Local development

```bash
npm install
npm run dev
```

Open http://localhost:5173.

## Build for production

```bash
npm run build
npm run preview
```

## Deploy to Vercel

### Option A — Dashboard (recommended)

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Vercel auto-detects Vite. Click **Deploy**.
4. Done — every `git push` to `main` auto-deploys.

### Option B — CLI

```bash
npm install -g vercel
vercel login
vercel          # preview deploy
vercel --prod   # production deploy
```

## Project structure

```
.
├── api/                  # Serverless functions (deployed to /api/*)
│   └── health.ts         # GET /api/health
├── public/               # Static assets, copied to site root
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── App.tsx           # Main UI
│   ├── index.css         # Tailwind + animations
│   ├── main.tsx          # React entry
│   └── utils/cn.ts       # Tailwind class helper
├── vercel.json           # Vercel config
├── .vercelignore         # Files Vercel should ignore
├── .gitignore            # Files Git should ignore
├── .env.example          # Env-var template
├── index.html            # HTML shell
├── package.json          # Scripts + deps
├── tsconfig.json
└── vite.config.ts
```

## Environment variables

Copy the template and fill in real values:

```bash
cp .env.example .env.local
```

In Vercel, add vars under **Project → Settings → Environment Variables**.
In Vite, only vars prefixed with `VITE_` are exposed to the browser.

## Custom domain

1. **Project → Settings → Domains → Add**
2. Add these DNS records at your registrar:

| Type  | Name | Value                   |
| ----- | ---- | ----------------------- |
| A     | @    | `76.76.21.21`           |
| CNAME | www  | `cname.vercel-dns.com`  |

HTTPS is auto-provisioned via Let's Encrypt.
