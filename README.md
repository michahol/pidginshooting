# Pidgin Shooting

Lads on tour, Lagos to Accra. Translate real BBC News Pidgin passages into English, crack the Pidgin words and bag the pigeons. 10 days, solo, pass-the-phone or online head to head.

## Features
- 3D GameCube-style beach in Lagos (custom WebGL): live ocean, palms, pirogue, the lads, Tunde and Kwame, pigeons, cutscenes
- Easy / Normal / Hard: 1, 2 or 3 sentences, with a timer scaled to the passage
- Meaning-based scoring in the browser (no AI, no costs), Pidgin-word "pigeons", own-words, speed and streak bonuses
- Types with your phone's own keyboard (Gboard etc.): its prediction strip and haptics, and the play screen resizes to fit above it. Settings has a switch to the built-in Gboard-style keyboard (sized to match Gboard on iPhone)
- Online head-to-head with 4-letter room codes, no accounts (Durable Objects)
- 20 achievements, original highlife soundtrack, Wave Race-style lens droplets

## Files
- `worker.js` – Cloudflare Worker: serves the game, fetches BBC Pidgin, caches a sentence pool for 30 minutes, runs online rooms.
- `wrangler.jsonc` – Worker config (Durable Object binding + migration).
- `index.html` – the same game as a standalone page (no online play; falls back to public relays for fetching).

## Deploy
Cloudflare dashboard → Workers & Pages → Create → Import a repository → this repo → Deploy.
