# www.reachapp-people.com — home page

A static page (no build step): `index.html`, `assets/`, icons. English, Spanish and
German, chosen from the browser's language, with a switcher; Spanish visitors see the
Spanish screenshots.

- Preview: double-click `index.html`, or `python3 -m http.server` in this folder.
- Screenshots: `assets/screens/*.webp` (and `es/`), made from the app's demo mode
  (`Marketing/Screenshots/make-screenshots.sh`), 660 px wide.
- Links kept from the old site: `/privacy-policy`, `/terms-conditions`, `/support`
  (the app and App Store Connect point at these), and the Community Rules on
  join.reachapp-people.com/rules.

## Hosting
The current www site is a Framer project. To serve this page instead, host this folder
(GitHub Pages like join.reachapp-people.com, Netlify or Cloudflare Pages) and point the
`www` DNS record at it. The privacy, terms and support pages must move with it, or those
links break.
