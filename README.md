# NK FASHIONS — Vercel Deployment Package

This package contains the complete **NK FASHIONS** interactive clothing website, organized for instant zero-config deployment on Vercel.

## Folder Structure

```
nk-fashions-vercel/
├── index.html          # Complete website (HTML, CSS & JavaScript)
├── assets/
│   └── images/         # All 12 product hanger images (Front, Side, Back)
├── vercel.json         # Vercel routing, caching & security headers
├── package.json        # Project metadata & local dev script
├── .gitignore
└── README.md
```

## Deploy to Vercel

### Option 1: GitHub + Vercel (Recommended)
1. Unzip this folder and push its contents to a new GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import that repository.
3. Leave **Framework Preset** as **Other** and click **Deploy**.

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd nk-fashions-vercel
vercel --prod
```

## Local Preview
```bash
npm run dev
```

## External Dependencies Loaded via CDN
- Tailwind CSS (`https://cdn.tailwindcss.com/3.4.17`)
- Google Fonts: `Cormorant Garamond` & `Inter`

## Updating Store Details
Open the website, click **+ Manage** → **Store Settings** to update your brand name, WhatsApp order number, or store location. Products added via **+ Manage** are saved in browser `localStorage`.
