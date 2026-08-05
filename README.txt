STEP 1 — selfbuiltsystems.com (repo: sbs-3-door-funnel)
========================================================

This folder mirrors the repo structure exactly.

HOW TO DEPLOY (GitHub web, drag and drop):
1. Open github.com/spacecowboytriplejay/sbs-3-door-funnel
2. Click "Add file" -> "Upload files" (at the REPO ROOT, not inside a folder)
3. Drag the entire "client" folder from this pack into the upload area
4. GitHub keeps the folder structure:
   - client/index.html          -> REPLACES the existing file (favicon links + fixed og:image)
   - client/public/*            -> 7 NEW files (favicon.ico, favicon-96x96.png,
                                   apple-touch-icon.png, icon-192.png, icon-512.png,
                                   og-image.jpg, site.webmanifest)
5. Commit directly to main. Vercel auto-redeploys.

VERIFY AFTER DEPLOY:
- https://www.selfbuiltsystems.com/favicon.ico loads the S-mark
- View page source: <link rel="icon" ...> tags present in <head>
- Then in Google Search Console: URL inspection on the homepage -> Request indexing
  (Google updates the SERP favicon on recrawl, typically days, up to ~2 weeks)
