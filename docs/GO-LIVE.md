# Publish Krillion so friends can play from a URL

GitHub stores the source code. It is not the game website. The live game needs a hosted frontend and a persistent Socket.IO server.

## 1. Deploy the multiplayer server on Render

1. Sign in to Render and choose **New → Blueprint**.
2. Connect the GitHub repository `TristanFourman/Krillion-Game`.
3. Render reads `render.yaml` and creates the Node web service.
4. When prompted, set `CLIENT_ORIGIN` temporarily to `*` for initial smoke testing, or enter the Vercel URL after step 2. (For public production, set the exact Vercel origin.)
5. Wait for the service to become Live. Copy its HTTPS URL, e.g. `https://krillion-game-server.onrender.com`.

## 2. Deploy the website on Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import `TristanFourman/Krillion-Game`.
3. Keep the project root at the repository root.
4. The included `vercel.json` configures the Vite build and output.
5. Add environment variable `VITE_SERVER_URL` with the Render HTTPS URL from step 1.
6. Deploy. Vercel provides the shareable website URL.

## 3. Connect the two services

1. In Render, set `CLIENT_ORIGIN` to the exact Vercel URL (including https, no trailing slash).
2. Save/redeploy the Render service.
3. Open the Vercel URL on multiple devices. Create a Puffer Party room and share its room code.

## Important current limitations

- Render's free service may sleep when idle; the first connection after inactivity can take a little time.
- Party rooms currently live in server memory and are lost on a server restart. One server instance is suitable for an initial friend test, not durable production.
- The current starter implementation is a playable foundation, not a finished production release. Add reconnect handling, persistent storage, anti-spam limits, expanded answer validation, and multi-device testing before wider launch.
