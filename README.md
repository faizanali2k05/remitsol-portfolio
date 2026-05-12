# RemitSol — Stablecoin Remittance Rails

**Live Portfolio**: https://remitsol.vercel.app

## 📂 Organized Project Structure ✅

```
remitsol/
├── 📄 index.html                 # Main portfolio homepage
├── 📄 vercel.json                # Vercel deployment configuration
├── 📄 .gitignore
├── 📄 DEPLOYMENT.md
├── 📄 README.md
│
├── 📁 assets/                    # All project assets (organized)
│   ├── 📁 brand/                 # Favicons & icons (12 files)
│   │   ├── favicon.svg, favicon-16.png, favicon-32.png
│   │   ├── favicon-48.png, favicon-64.png, favicon.ico
│   │   ├── apple-touch-icon.png, pwa-icon-192.png
│   │   ├── pwa-icon-512.png, pwa-maskable-512.png
│   │   ├── og-image.png, manifest.json
│   │
│   ├── 📁 images/                # Logos (9 files)
│   │   ├── logo-mark (SVG + 5 PNG sizes)
│   │   └── logo-horizontal (SVG + PNG variants)
│   │
│   ├── 📁 icons/                 # UI icons (ready)
│   └── 📁 fonts/                 # Custom fonts (ready)
│
├── 📁 app/                       # Web application
│   ├── index.html
│   ├── styles/ & scripts/
│
└── 📁 public/                    # Static files
```

## 🎯 Routing

| Route | Content |
|-------|---------|
| `/` | Portfolio |
| `/app` | Web app |
| `/assets/brand/*` | Favicons, icons, OG images |
| `/assets/images/*` | Logos |

## ✅ Complete & Ready

- [x] All 21 assets organized
- [x] No unnecessary files
- [x] Favicon & manifest updated
- [x] Clean root directory
- [x] Ready for Vercel deployment

## 🚀 Deploy Now

```bash
git add .
git commit -m "RemitSol: organized assets"
git push origin main
```

Then connect to Vercel at https://vercel.com

See [DEPLOYMENT.md](DEPLOYMENT.md) for details.

## Deployment to Vercel

### Option 1: Using Vercel CLI

```bash
# Install Vercel CLI globally (one time)
npm install -g vercel

# Deploy
vercel
```

### Option 2: Connect GitHub Repository

1. Push this project to GitHub
2. Go to https://vercel.com
3. Click "New Project"
4. Select your GitHub repository
5. Vercel will auto-detect and deploy

## No Build Required

This is a **static site** — no Node.js, no venv, no build process needed. Just HTML, CSS, and JavaScript.

Files are served as-is directly from the repository.

## Quick Start

1. Add your web app files to the `/app` folder
2. Update app/index.html with your actual web application code
3. Commit and push to GitHub (or deploy via Vercel CLI)
4. Vercel will serve:
   - Portfolio at the root (`/`)
   - Web app at `/app`

## Environment

No environment setup needed:
- ✅ No Python venv required
- ✅ No Node.js required  
- ✅ No build tools required
- ✅ Just static HTML, CSS, JS files

## Notes

- Brand assets are located in `/brand` and referenced at `/brand/` in URLs
- The manifest.json can be moved to `/public` if needed
- All files are deployed exactly as they are (static hosting)
