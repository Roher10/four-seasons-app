# Four Seasons — Guest App (static)

A single-file guest app: booking, confirmation, digital room key, dining, spa, concierge, and account. No build step, no framework. Installable to the home screen as a PWA.

## Files

- `index.html` — the entire app (all pages, routing, logic)
- `manifest.json` — home-screen install metadata
- `sw.js` — service worker (offline + install support)
- `icon-192.png`, `icon-512.png`, `icon-180.png` — app icons

Keep all files in the same folder.

## Run it locally

Just open `index.html` in a browser. (For the install/offline features to work, it needs to be served over http/https — see deploy below. Double-clicking still runs the app itself.)

## Deploy — pick one, all are one step

**Vercel**
1. vercel.com → Add New → Project → Import your repo (or drag the folder in the Vercel dashboard).
2. Framework Preset: **Other**. No build command, no output directory.
3. Deploy.

**Netlify (drag & drop)**
1. app.netlify.com → Sites → drag the whole folder onto the page. Done.

**GitHub Pages**
1. Upload these files to a repo (root level).
2. Repo → Settings → Pages → Source: Deploy from branch → `main` / root → Save.
3. Your site appears at `https://<you>.github.io/<repo>/`.

## Add to home screen

- **iPhone (Safari):** Share → Add to Home Screen.
- **Android (Chrome):** the in-app Install banner appears, or menu → Install app.

The app runs full-screen like a native app once installed.

## Notes

- Bookings persist in the browser via `localStorage` — confirming a stay activates the digital key and fills the home and account screens. Clearing site data resets it.
- All content (rooms, rates, venues, profile) is placeholder — edit the `data` section near the top of the `<script>` in `index.html`.
