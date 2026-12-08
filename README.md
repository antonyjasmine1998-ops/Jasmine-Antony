# Antony Jasmine - portfolio (static site)

Plain HTML, CSS and JavaScript. No build step.

## Files
- `index.html`: the whole site (home + "Store listings" view at `#store-listings`)
- `assets/profile.jpg`: profile photo (full quality)
- `assets/apps/`: app icons (replace with your original icon files, same names)
- `assets/work/`: put your full-quality work here (design, posters, store-listings, videos)
- `vercel.json`: clean URLs and long-lived caching for `/assets`

## Add your real work
1. Save an image in `assets/work/...` (for example `assets/work/posters/family-boy.jpg`).
2. In `index.html`, find the tile or `.shot` placeholder and put the image inside:
   - tile: `<div class="thumb c1"><img src="assets/work/design/igrammar.jpg" alt="iGrammar store screenshots"></div>`
   - store screenshot: `<div class="shot c1"><img src="assets/work/store-listings/igrammar-1.png" alt="iGrammar screenshot 1"></div>`
3. Set the tile's `href` to the project or video link.

## Deploy on Vercel
**Option A: dashboard**
1. Put this folder in a GitHub repository.
2. On vercel.com choose Add New > Project, import the repository.
3. Framework preset: Other. Leave build command and output directory empty. Deploy.

**Option B: CLI**
```
npm i -g vercel
cd this-folder
vercel        # preview
vercel --prod # production
```

Custom domain: Project > Settings > Domains.
