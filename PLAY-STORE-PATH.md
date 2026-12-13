# CRE Billionaire — Path to Google Play

## What this package is

The v40 build (stamp 26.12.12 1745hrs) as an installable Progressive Web App. The
game file itself is untouched apart from five small PWA additions in this copy:
a manifest link, a theme colour, a favicon, and service-worker registration.
Everything else is the delivered v40 standalone, byte for byte.

**Files in this folder**

| File | What it is |
|---|---|
| `index.html` | The v40 game + PWA wiring (2,237,179 bytes) |
| `manifest.webmanifest` | App name, icons, colours, start URL |
| `sw.js` | Offline cache — the whole game works with no connection after first visit |
| `icon-192.png`, `icon-512.png` | App icons (royal blue, gold $, skyline) |
| `icon-512-maskable.png` | Maskable icon for Android adaptive icons |
| `favicon.ico` | Browser tab icon |

**Verified 12 Dec 2026** (v40 package) (headless Chrome, phone viewport, local server): page
title, game UI, manifest parses, 512 icon fetchable, service worker registered
and active, offline reload serves the game, zero console/page/request errors —
7/7 checks.

## How to install it on your Galaxy S25

The folder needs to be served over HTTPS (a service worker will not run over
plain HTTP, except on localhost). Once it is hosted:

1. Open the URL in Chrome on the phone.
2. Tap **Install app** (or ⋮ → **Add to Home screen**).
3. The game opens full-screen from its own icon, like a native app, and works
   offline after the first visit.

## The road to Google Play

Your bar for the game has always been a commercially-released, for-profit
Android Google Play game. The PWA above is step 1. The rest of the road,
current as of 1 Dec 2026:

1. **PWA — done.** HTTPS + manifest + service worker + 512 px icon. This package.
2. **Package it as a Trusted Web Activity (TWA).** Google's official route for
   PWAs on Play: a thin Android app that opens your PWA full-screen in the
   user's browser. Free tools do this — **Bubblewrap** (Google's CLI, v1.27.0,
   Oct 2026) or **PWABuilder** (uses Bubblewrap behind the scenes). Output is a
   signed Android App Bundle (`.aab`).
3. **Target Android 16 (API 36).** New apps and updates must target it (since
   31 Aug 2026); Bubblewrap 1.25.0+ targets it.
4. **Prove the app and the site belong together.** Publish a Digital Asset
   Links file (`/.well-known/assetlinks.json`) on the hosting domain containing
   the Play App Signing SHA-256 fingerprint.
5. **Play Console developer account — $25 one-time.** New *personal* accounts
   (created after 13 Nov 2023) must first run a closed test with at least
   **12 testers opted in for 14 consecutive days**, then apply for production
   access (Google says usually reviewed within 7 days).
6. **Store listing.** Screenshots, the 512×512 icon (in this package), a feature
   graphic (1024×500), description, privacy policy, Data safety form, content
   rating. Reviews can take up to 7 days.

## What still needs doing before a store submission

- **HTTPS hosting + a domain.** The TWA needs a public URL, and
  `assetlinks.json` lives on that domain. (This is also what the PWA needs to
  be installable on your phone.)
- **Local auto-save — DONE in v27.** The game now auto-saves to localStorage
  (single slot `creBillionaire.autosave`, written at every month boundary and
  whenever the app is backgrounded or closed, with a Resume / Start fresh
  prompt on a fresh load). The manual `.txt` save/load still works. This was
  flagged in the original UI review and is now delivered.
- **Store assets.** Feature graphic, phone screenshots, privacy policy,
  description, Data safety form.
- **The closed test.** 12 testers for 14 days, if the developer account is a
  new personal one.

## Sources (checked 30 Nov 2026; auto-save item updated 1 Dec 2026)

- https://progressivewebapps.com/installation/app-stores/
- https://www.mobiloud.com/blog/publishing-pwa-app-store/
- https://vaadin.com/blog/submitting-a-pwa-to-google-play-store-using-bubblewrap
- https://railsfast.com/how-to-publish-an-app
