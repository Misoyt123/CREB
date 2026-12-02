# CRE Billionaire PWA (v29)

The v29 build (stamp 26.12.02 0529hrs) as an installable Progressive Web App.
`index.html` is the delivered v29 standalone plus PWA wiring only (manifest
link, theme colour, favicon, service-worker registration). The delivered game
file in `~/workspace/your_files/cre-billionaire-v29/` is untouched.

## Run it locally

```sh
cd cre-billionaire-pwa-v29
python3 -m http.server 8931
# open http://localhost:8931/
```

localhost counts as a secure context, so the service worker registers there.
Over plain HTTP on any other host it will not — the PWA needs HTTPS hosting
to be installable on a phone (see PLAY-STORE-PATH.md).

## Files

- `index.html` — the game
- `manifest.webmanifest` — app name, icons, colours, start URL
- `sw.js` — offline cache (cache name `cre-billionaire-v29`)
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — app icons
- `favicon.ico` — browser tab icon
- `PLAY-STORE-PATH.md` — the road from this PWA to Google Play

## Verified 1 Dec 2026 (v29 — re-verify below)

Headless Chrome, phone viewport (390×844): page title, game UI present,
manifest valid, 512 icon fetchable, service worker registered and active,
offline reload serves the game, zero console/page/request errors — 7/7.
