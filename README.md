# Krillion Game 🦐🌊

A deep-sea reverse-trivia game. Give an accepted answer, earn points, and dive deeper. Includes a daily solo dive and real-time Puffer Party multiplayer.

## Run locally

Requires Node.js 20+.

```bash
npm install
npm run dev
```

This starts the Vite client and Socket.IO game server. Open the local URL in multiple browser windows to test a party.

## Deploy
- Deploy `server/` as a persistent Node service (Render, Railway, Fly.io, etc.). Set `CLIENT_ORIGIN` to the deployed client URL.
- Deploy `client/` to Vercel or another static host. Set `VITE_SERVER_URL` to the server's public URL.
- The multiplayer server is authoritative for turns, lives, used answers, and fuse timing. Do not deploy it as a serverless function.

## Project layout
- `client/` — React + Vite UI
- `server/` — Socket.IO room server
- `shared/` — prompt data and shared game rules
- `docs/` — architecture and deployment notes

See `AGENTS.md` and `CLAUDE.md` for AI-coding continuity notes.
