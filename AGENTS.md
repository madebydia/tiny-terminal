# AGENTS.md — orientation for agents working in this repo

tiny-terminal ([tiny-terminal.com](https://tiny-terminal.com)) is a fake
terminal for toddlers/pre-readers: type anything, get a fun safe response —
no errors, no failure states. Single HTML file, zero dependencies, runs
offline. A full Spanish version lives at `/es/`.

## Working here

- Files: `index.html` (EN, all markup/CSS/JS inline), `es/index.html` (ES),
  plus `og.png`, `social-preview.png`, `robots.txt`, `sitemap.xml`, `CNAME`.
- Test locally: `python3 -m http.server 8873 --bind 127.0.0.1` and open
  http://127.0.0.1:8873/ (use the hostname guard knowledge below — local
  copies must not send analytics).
- Exercise every input category (animals, vehicles, colors, letters, numbers,
  gibberish, challenges), the parent panel, copy link, dark/light mode, and
  mobile width. Zero console errors is the bar.

## Deploy

- Branch-based GitHub Pages from `main`; `CNAME` pins tiny-terminal.com.
- Domain is Cloudflare-proxied → GitHub "Enforce HTTPS" unavailable, `http://`
  serves 200 with no redirect. Known; don't try to fix in-repo.
- `sitemap.xml` (2 URLs: `/` and `/es/`) + `robots.txt` are committed; update
  them if the URL set changes.

## Conventions and gotchas

- **EN/ES parity is a hard rule.** `es/index.html` must mirror every EN
  feature (parent panel, EN↔ES toggle in both titlebars, attribution,
  copy-link). Port EN changes to ES in the same change.
- **Plausible is hostname-guarded**: analytics only load on tiny-terminal.com,
  so local/preview copies never send events. Preserve the guard in both
  languages. Only three fixed event names (`First Input`, `Parent Panel
  Opened`, `Related Work Click`); typed input is never transmitted — keep it
  that way.
- **Claim accuracy**: activity counts must match reality (the site says
  "60 STEM activities" exactly — no "+"). If you change a number, verify it
  against the source (buildwithyourkid.com/12-weeks).
- No accounts, no ads, no cookies by design.

## Sitekeeper handoff notes (2026-12-09)

- The three Plausible custom-event goals (First Input, Parent Panel Opened, Related Work
  Click) must exist in the Plausible dashboard; the site fires the events regardless, so
  if the goals were never created there, the data lands nowhere. Verify before assuming
  analytics is healthy.
- This repo's one repeated mistake is process, not code: a 2026-11-23 fix initially
  pushed without `git add`-ing its new ES files, so the live site didn't change. Confirm
  `git status` is clean before pushing, and re-verify the live page (Pages builds fail
  silently).
