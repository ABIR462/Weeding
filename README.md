# Soubhik & Priti: wedding memories

A scroll-driven 3D journey (Three.js) through the haldi, sindoor daan, procession, Lakshmi's footprints and the bou bhat reception.
Plain static site: no build step, no dependencies to install.

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. On vercel.com choose **Add New, Project**, import the repository.
3. Framework Preset: **Other**. Leave build command and output directory empty, then **Deploy**.

Or from a terminal: `npx vercel --prod` inside this folder.

## Deploy on GitHub Pages
Push to GitHub, then **Settings, Pages**, source: deploy from branch `main`, folder `/ (root)`. All paths are relative, so it works under `https://<user>.github.io/<repo>/`.

## Run locally
Open a terminal in this folder and run `python3 -m http.server 8000`, then visit http://localhost:8000.
(Opening index.html by double-click will not load the photos, because browsers block local file requests.)

## Edit
- Photos: `photos/hd` (desktop, up to 2800px wide) and `photos/sd` (phones, 1400px). Keep the same file names.
- Captions, chapters and order: the `ZONES` list near the top of the script in `index.html`.
- Library: `vendor/three.min.js` (three.js r149), included so the site works offline.


## Controls
- **▶ অটো-স্ক্রল** button (top right) scrolls the whole story for you; **1× / 1.6× / 2.5×** changes the speed. Space pauses/resumes; touching or scrolling stops it.
- Fonts (Tiro Bangla, Hind Siliguri, Cormorant Garamond) are embedded, so Bengali renders correctly offline.
