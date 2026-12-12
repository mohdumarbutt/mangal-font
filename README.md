# Mangal Regular (मंगल रेगुलर) — Hindi Font & Global CDN

A clean, ready-to-deploy setup to host **Mangal Regular** (`Mangal Regular.ttf`) with an interactive showcase frontend on **Vercel** and global font delivery via **jsDelivr CDN** and **Vercel Edge Network**.

## Credits
- **Developer & Designer:** Mohd Umar Butt ([GitHub](https://github.com/mohdumarbutt) · [LinkedIn](https://www.linkedin.com/in/mohdumarbutt))

## Project Structure
```text
.
├── index.html          # Combined single-file showcase, live type tester, glyph map & CDN builder
├── Mangal Regular.ttf  # Devanagari TrueType font (675 glyphs, 2048 UPM)
├── mangal-regular.css  # Ready-to-import @font-face stylesheet for jsDelivr / Vercel
└── vercel.json         # CORS + immutable Edge CDN caching headers for Vercel
```

## Deploy to Vercel + jsDelivr CDN
1. Create a public GitHub repository (e.g. `mangal-regular-font`) under `mohdumarbutt` and push all files in this folder.
2. **jsDelivr CDN** is automatically live as soon as the repo is public:
   - Font URL: `https://cdn.jsdelivr.net/gh/mohdumarbutt/mangal-regular-font@main/Mangal%20Regular.ttf`
   - CSS URL: `https://cdn.jsdelivr.net/gh/mohdumarbutt/mangal-regular-font@main/mangal-regular.css`
3. **Vercel Frontend & Edge CDN**: Import the GitHub repository into [Vercel](https://vercel.com/new) (Framework Preset: **Other**, Output Directory: `.`) and deploy. `vercel.json` automatically adds `Access-Control-Allow-Origin: *` so other websites can also load the font directly from your Vercel URL.
