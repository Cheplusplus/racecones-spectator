# Race Cones — Live Spectator

A single, self-contained web page that lets anyone watch a Race Cones race **live in a browser** — no app install. It subscribes to the same Supabase Realtime broadcast the phone app uses.

## How it works
- The **host phone** (connected to the master cone over Bluetooth) taps **Broadcast live** on the Race tab → gets a **4-char room code**.
- Spectators open this page and enter the code (or use a deep link: `?code=ABCD`).
- Read-only: spectators receive the live clock, splits, last/best, and the rally driver dashboard.

## Deploy (GitHub Pages)
1. Push this repo to GitHub.
2. Settings → **Pages** → *Build and deployment* → **Deploy from a branch** → Branch: **main**, folder: **/ (root)** → Save.
3. The site goes live at `https://<user>.github.io/<repo>/`.
4. Share a link with the code baked in: `https://<user>.github.io/<repo>/?code=ABCD`.

## Updating
Edit `index.html`, commit, and push — Pages redeploys automatically.

## Config
Supabase URL + anon (publishable) key are in `index.html`. The anon key is safe to ship in a client. Only Realtime **Broadcast** is used — no database, no auth.
