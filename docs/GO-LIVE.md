# Publish Krillion so friends can play from a URL

GitHub stores the source code. It is not the game website. Render can host both the public game website and its multiplayer server.

## 1. Deploy both services on Render

1. Sign in at https://dashboard.render.com/.
2. Choose **New → Blueprint**.
3. Connect the GitHub repository `TristanFourman/Krillion-Game`.
4. Render reads `render.yaml` and should create two services:
   - `krillion-game-server` — the Node.js + Socket.IO multiplayer server.
   - `krillion-game` — the public static website.
5. First, open the server service's **Environment** settings and set `CLIENT_ORIGIN` to `*` for the initial smoke test. Save and let it redeploy.
6. Copy the server's HTTPS URL, for example `https://krillion-game-server.onrender.com`.
7. Open the website service's **Environment** settings and set `VITE_SERVER_URL` to that exact server HTTPS URL. Save and let the website redeploy.

## 2. Share the game

1. Copy the public URL shown for the `krillion-game` static site.
2. Open it on your Chromebook and your friends' devices.
3. Create a Puffer Party room and share the room code.

If the website loads but multiplayer cannot connect, check that `VITE_SERVER_URL` is the server URL and that the server's `CLIENT_ORIGIN` allows the website origin. For a stricter production setting, change `CLIENT_ORIGIN` from `*` to the exact website URL (including https, no trailing slash), then redeploy the server.

## Important current limitations

- Render's free server may sleep when idle; the first connection after inactivity can take a little time.
- Party rooms currently live in server memory and are lost on a server restart. One server instance is suitable for an initial friend test, not durable production.
- The current starter implementation is a playable foundation, not a finished production release. Add reconnect handling, persistent storage, anti-spam limits, expanded answer validation, and multi-device testing before wider launch.
