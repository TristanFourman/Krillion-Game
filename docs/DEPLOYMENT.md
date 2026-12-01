# Deployment

Local: Node 20+, run npm install then npm run dev. The Vite client and Socket.IO server start together.

Server: deploy the server workspace to a persistent Node host. Set CLIENT_ORIGIN to the deployed client origin. It exposes /health and Socket.IO; it needs long-lived WebSocket support and must not be deployed as a serverless-only function.

Client: deploy the client workspace to Vercel. Set VITE_SERVER_URL to the public server origin. Build command: npm run build --workspace client. Output: client/dist.

Current limitations: multiplayer room state is in memory and resets on server restart. For multi-instance production hosting, add Redis and persistent storage. User accounts, daily streak persistence, sound effects, and a public leaderboard are not implemented yet.