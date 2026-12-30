# [Your Name] — YouTube Thumbnail Design Portfolio

A single-page portfolio website built with Tailwind CSS (CDN), ready to publish on GitHub Pages.

## What changed in this version
- **Fixed image/title mismatches**: every portfolio card now loads the correct thumbnail for its title (previously several numbered image files were accidentally reused across different cards).
- **Fixed slow loading**: every image was compressed and resized (full site images folder went from ~20MB to ~2.3MB). Off-screen images now lazy-load, and font files load via preconnect for a faster first paint.
- **Mobile polish**: tightened spacing/padding across the hero, portfolio grid, and about section specifically for phone screens, so it reads as one cohesive flow rather than feeling too sparse or disconnected.
- **About section photo**: replaced a placeholder stock image with a clean "add your photo" placeholder — swap in your real photo whenever ready.

## Before you publish — things to replace
1. **Your name**: find-and-replace every `[Your Name]`-style placeholder with your actual name.
2. **Your Instagram link**: already set to `https://www.instagram.com/muhammad2819ahmad/` — update if this changes.
3. **Your photo**: replace the "Add your photo here" placeholder in the About section with a real photo.

## How to publish on GitHub Pages
1. Create a repository on GitHub.
2. Upload `index.html` and the `images/` folder, keeping the same structure.
3. Go to **Settings → Pages**, set Source to the `main` branch, `/ (root)`, and Save.
4. Your live URL appears within 1–2 minutes.

No build step — it's a fully static site.
