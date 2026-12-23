# Identity Rich website

Static one-page site, served by GitHub Pages.

## Files
- `index.html`: the whole site (styles and script inline).
- `rich.jpg`: the photo at the top of the page.
- `.nojekyll`: serve files as-is.

## Deploy (for the agent doing the push)
1. Put these files at the root of the repository's default branch and push.
2. Repo Settings → Pages: Source = "Deploy from a branch", branch = main (or the default), folder = / (root).
3. Do NOT set a custom domain and do NOT add a CNAME file yet. The domain hasn't been bought.
   The site will be live at https://<github-username>.github.io/<repo-name>/
4. Check the live site: tap Apply, answer the 4 questions.
   - Under $3,000 a month → "Watch on YouTube" screen.
   - $3,000+ → WhatsApp opens to +1 323 316 5771 with the answers typed in.

## Later, once identityrichbrand.co is bought
- Add a file named `CNAME` containing `identityrichbrand.co`, push, and set the custom domain in Settings → Pages, then tick "Enforce HTTPS".
- DNS at the registrar: A records for @ → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; CNAME for www → <github-username>.github.io

## To change later
- YouTube link for the under-$3K screen: `const YT=` near the top of the script in index.html.
- WhatsApp number: `const WA=` on the line above it.
