# sortand.com

Marketing site for **Sortand** — vision AI for poultry sorting (formerly Parvada, then Sortant).

Static one-page site served by **GitHub Pages** at https://sortand.com.

## The name
The brand is the wordplay: *sort **and*** — sort **and** act, sort **and** count, sort **and** learn,
sort **and** prove. Sorting is a decision; the "and" is what you do with it. The hero headline
rotates through those verbs, and the "The difference" section is built around the four of them.

## Structure
- `index.html` — the landing page (self-contained: inline CSS, no build step, no dependencies).
- `CNAME` — custom domain (`sortand.com`) for GitHub Pages.
- `.nojekyll` — skip Jekyll processing; serve files as-is.
- `assets/` — carried over from the Sortant site:
  - `hero.mp4` / `hero_poster.jpg` — hero loop: chicks being detected as they fall.
  - `machine.mp4` / `machine_poster.jpg` — machine motion study.
  - `wing_zoom_infographic_{female,male,reverse}.{mp4,png}` — Grad-CAM wing-sexing explainers.
  - `mark.png` — brand mark (still the Parvada-era symbol).
  - `favicon.png` — chick glyph favicon.

## Local preview
```
python3 -m http.server 8001
# open http://localhost:8001
```

## Deploy
Pushing to `main` auto-publishes via GitHub Pages (deploy from branch → root).

DNS (GoDaddy → GitHub Pages):
- `A @` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `CNAME www` → `maxcodyevans.github.io`

## TODO
- Stand up the `hello@sortand.com` mailbox (the contact CTA is the only conversion point).
- Swap the Parvada-era mark for a finalized Sortand logo/wordmark.
- Decide the sortant.com → sortand.com redirect once this is live.
- Trim/lazy-load the heavy `assets/` videos (~53 MB total).
