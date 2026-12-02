# Krillion Game 🦐🌊

A deep-sea reverse-trivia game. Give an accepted answer, earn points, and dive deeper. Includes a daily solo dive and real-time Puffer Party multiplayer.

## Current build

- Daily Dive with seven UTC-date-seeded questions.
- Six scoring tiers and answer normalization with cautious one-character typo tolerance.
- Puffer Party rooms for 2–16 players, room codes, shared prompts, turn passing, lives, and a server-controlled fuse.
- Responsive React interface and a separate Socket.IO game server.
- Fourteen starter prompts. The answer bank is intentionally an initial curated sample and needs expansion before a public launch.

## Run locally

Requires Node.js 20+.

```bash
npm install
npm run dev
```

The client runs at http://localhost:5173 and the game server at http://localhost:3001. Open multiple browser windows or devices to test a room.

## Deploy

- **Free frontend option:** Cloudflare Pages can host the Vite client on a free `*.pages.dev` address. Use the repository root, build command `npm run build`, output directory `client/dist`, and set `VITE_SERVER_URL` to the existing Render multiplayer server URL.
- Keep the Socket.IO server on Render (or another persistent Node host). Set its `CLIENT_ORIGIN` environment variable to the exact deployed frontend origin.
- Follow [docs/CLOUDFLARE-PAGES.md](docs/CLOUDFLARE-PAGES.md) for the step-by-step setup. A Cloudflare/GitHub dashboard authorization step is required from the account owner.
- Multiplayer room state currently lives in server memory and resets if the server restarts. Add Redis/PostgreSQL before scaling to multiple server instances.

See docs/DEPLOYMENT.md, docs/ARCHITECTURE.md, AGENTS.md, and CLAUDE.md for project details and cross-assistant continuity.
