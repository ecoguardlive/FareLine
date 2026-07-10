# What's in this patch

Only the files that are new or changed since your last GitHub push —
everything here maps 1:1 to the same path in your repo
(`ecoguardlive/Fareline-Bus-Ticket-Booking`).

| File | Status | Why |
|---|---|---|
| `server/server.js` | **changed** | Now serves the frontend + `/api/*` from one process, fixes the crash-on-DB-error bug, adds `/api/health` |
| `index.html` | changed | PWA meta tags, manifest link, install button |
| `css/style.css` | changed | Admin dashboard, notifications, promo box, star ratings, install button styling |
| `js/app.js` | changed | Admin dashboard, promo codes, notifications, ratings |
| `js/storage.js` | changed | Admin/promo/review/notification storage + seeded demo admin |
| `js/data.js` | changed | Trip catalogue now respects admin cancel/add overrides |
| `manifest.json` | **new** | PWA manifest (required for "Install app") |
| `service-worker.js` | **new** | Offline caching (required for "Install app") |
| `icons/*.png` | **new** | App icons referenced by the manifest |
| `README.md` | changed | Documents all of the above + Railway deploy steps |

Untouched: `server/db.js`, `server/schema.sql`, `server/seed.js`,
`server/package.json`, `server/.env.example`.

## How to apply it

**Option A — GitHub web UI (no git needed)**
1. Open your repo → the folder you want to update (e.g. the repo root for
   `index.html`, `css/`, `js/`, `manifest.json`, `service-worker.js`,
   `icons/`; then separately `server/` for `server.js`).
2. Click **Add file → Upload files**.
3. Drag the matching file(s)/folder(s) from this patch into the upload box
   — GitHub will overwrite files with the same name/path automatically,
   and create new ones (`manifest.json`, `service-worker.js`, `icons/`).
4. Scroll down, add a commit message like "Add PWA support + fix server
   crash bug", and commit straight to `main`.

**Option B — git (faster if you have it installed)**
```bash
git clone https://github.com/ecoguardlive/Fareline-Bus-Ticket-Booking.git
cd Fareline-Bus-Ticket-Booking
# copy every file from this patch over the same path in the repo, e.g.:
cp -r /path/to/patch/* .
git add -A
git commit -m "Add PWA support + fix server crash bug"
git push origin main
```

Either way, pushing to `main` will trigger Railway's auto-deploy. Watch
the **Deployments** tab for the new build, then check the Deploy Logs for
`Fareline listening on http://localhost:XXXX` before reloading your
generated Railway link.

Also double-check **Settings → Root Directory** is `server` (no leading
slash) while you're in there.
