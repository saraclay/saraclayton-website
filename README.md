# saraclayton.com — offline mirror

Static copy of https://www.saraclayton.com/ (Squarespace), captured 2026-11-28,
made fully self-contained so it works airgapped and can be uploaded to any
static host (S3, GCS, nginx, GitHub Pages, ...).

## Run it locally

```sh
cd saraclayton.com
python3 -m http.server 8741
# open http://127.0.0.1:8741/
```

Any static file server works (`npx serve`, `caddy file-server`, nginx, etc.).
No build step, no dynamic backend needed.

## What was localized

- All pages (`index.html`) and all Squarespace CSS/JS bundles,
  image variants (`content/v1/...`), site fonts, and the resume PDF.
- Squarespace CDN assets (`images/file.squarespace-cdn.com`,
  `assets.squarespace.com`, `static1.squarespace.com`) — copied under the same
  path layout at the mirror root.
- Adobe Typekit fonts (Europa) — downloaded into `af/.../l.woff2` and the
  Typekit loader (`ik/*.js`) patched to request them from `/af/...` locally.
- Webpack runtime (`extract-css-runtime-*.js`) patched so lazy-loaded chunks
  resolve to `/universal/...` locally instead of the CDN.
- `p.gif` (Typekit tracking beacon) → local 1x1 stub.
- Query strings encoded into filenames (`img.jpg?format=1500w` →
  `img@format=1500w.jpg`) because static hosts treat `?` as a query separator.

## Known limitations (expected offline)

- `POST /api/census/render-batch` — Squarespace telemetry; fails silently.
- A few background-image icons referenced only by the unused dialog/search
  stylesheets (`universal/images-v6/icons/icon-plus-16-dark.png` and friends)
  could not be fetched (upstream CDN blocks them); they are never displayed
  on this site.
- Outbound profile links (LinkedIn, Figma deck, Dropbox Replay) still point
  to the internet; they are plain anchors, not resources.
- The cart page was intentionally removed at the owner's request; the header
  cart icon links back to the homepage.

## Uploading to S3 / GCS

Upload the **contents** of this folder to the bucket root (files reference
each other with relative and root-relative paths, so the site must be served
from the bucket/domain root).

```sh
# S3
aws s3 sync . s3://YOUR-BUCKET/ --delete
# GCS
gcloud storage rsync . gs://YOUR-BUCKET --recursive
```

Content types are inferred from extensions (all filenames keep real
extensions). Recommended extra bucket settings:

- S3: enable static website hosting with `index.html` as the index document;
  add a CORS-free default — no config needed since no cross-origin requests occur.
- GCS: set `index.html` as the main page suffix on the website config.
- If serving under a sub-path instead of the root, rewrite the few
  root-relative (`/universal/...`) references first.

## Rebuilding the mirror

Helper scripts (kept one level up from this folder):

- `localize.py` — wget mirror post-pass: rewrites absolute URLs to local paths.
- `finalize.py` — canonicalizes query-encoded asset names, fetches missing
  assets, rewrites protocol-relative/absolute/root-relative references.
- `check_links.py` — verifies every local reference resolves.
