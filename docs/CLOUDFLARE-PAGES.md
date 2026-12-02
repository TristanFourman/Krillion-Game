# Free frontend hosting with Cloudflare Pages

This project can keep its existing Render multiplayer server and move only the browser game to Cloudflare Pages. No paid domain is required; Pages supplies a `*.pages.dev` address.

## 1. Create the Pages project

1. Sign in to the Cloudflare dashboard.
2. Open **Workers & Pages** and choose **Create application**.
3. Choose **Pages** and **Connect to Git**.
4. Authorize GitHub if prompted, then select `TristanFourman/Krillion-Game`.
5. Configure the production deployment:

| Setting | Value |
| --- | --- |
| Project name | `krillion-game` (or another available name) |
| Production branch | `main` |
| Framework preset | `Vite` |
| Root directory | `/` (repository root; leave default) |
| Build command | `npm run build` |
| Build output directory | `client/dist` |

6. Add this build environment variable before deploying:

| Variable | Value |
| --- | --- |
| `VITE_SERVER_URL` | The existing Render **server** URL, including `https://`, with no trailing slash |

Do not use the Render static-site URL for `VITE_SERVER_URL`. It must be the separate `krillion-game-server` web service URL.

7. Select **Save and Deploy**. Cloudflare will provide a `https://<project-name>.pages.dev` URL after a successful deployment.

## 2. Allow the new frontend on the multiplayer server

In the Render dashboard, open the existing `krillion-game-server` service and go to **Environment**. Set `CLIENT_ORIGIN` to the exact Pages production origin, for example:

```
https://krillion-game.pages.dev
```

Use the actual Pages hostname Cloudflare assigned. Do not include a path or trailing slash. Save the change and let Render redeploy the server.

The server currently reads `CLIENT_ORIGIN` for both Express CORS and Socket.IO CORS. The browser client reads `VITE_SERVER_URL` at build time, so if the server URL changes, update the Pages variable and trigger a new Pages deployment.

## 3. Test before sharing

1. Open the Pages URL on a normal, unrestricted network.
2. Open the same URL on two separate devices or browser profiles.
3. Create a Puffer Party room on one device and join with the room code on the other.
4. Start the party and verify that turns, accepted answers, lives, and the fuse update on both screens.
5. Only then share the URL with the group.

## Important limitations

- Cloudflare Pages hosting for this static frontend can use the free `pages.dev` hostname. The existing Render server remains a separate service.
- A school web filter may still block a new hostname by category. A different URL is not a guaranteed way through the filter. If it is blocked, ask the instructor or IT administrator to review/approve it; do not try to evade school controls.
- The multiplayer server stores rooms in memory. Rooms are lost if the server restarts, and this initial version is not designed for multiple server instances.
- Cloudflare account sign-in and GitHub authorization must be completed by the account owner in the dashboard; this repository integration cannot be authorized from the code alone.
