# Pidgin Shooting

Lads on tour, Lagos to Accra. Translate real BBC News Pidgin passages into English, crack the Pidgin words and bag the pigeons. 10 rounds, solo or 2 players.

- `worker.js` – Cloudflare Worker: serves the game, fetches BBC Pidgin stories and caches a pool of passages for 30 minutes. No AI, no paid services.
- `wrangler.jsonc` – Worker config used by Cloudflare's GitHub deploy.
- `index.html` – the same game as a standalone page (falls back to public relays for fetching).

Deploy: Cloudflare dashboard → Workers & Pages → Create → Import a repository → this repo → Deploy.
