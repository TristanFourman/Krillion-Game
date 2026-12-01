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

- Deploy the server workspace to a persistent Node host. Copy server/.env.example and set CLIENT_ORIGIN to your deployed client origin. The server must support long-lived WebSocket connections.
- Deploy the client workspace to Vercel. Set VITE_SERVER_URL to the public server URL. Build command: npm run build --workspace client; output directory: client/dist.
- Multiplayer room state currently lives in server memory and resets if the server restarts. Add Redis/PostgreSQL before scaling to multiple server instances.

See docs/DEPLOYMENT.md, docs/ARCHITECTURE.md, AGENTS.md, and CLAUDE.md for project details and cross-assistant continuity.
