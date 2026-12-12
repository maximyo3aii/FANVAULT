# FANVAULT

## ESP32-CAM

See [Windows setup, wiring and hardware verification](hardware/README.md). The artwork QR is available at submission. The separate locker access pass still requires staff inspection.

## Run the Windows prototype

The Windows launcher places Base44's temporary files under `%LOCALAPPDATA%\FanVault\DevTemp` for that server process. Keep this folder intact while the server is running. Base44 creates a fresh media directory on each start. If a cleanup tool removes the active directory, stop the local server and run `Start-FanVault.cmd` again, then reselect the photo. Restarting cannot recover deleted files.
Use Node 26 and npm. From this directory, run `npm ci` on a fresh checkout. Link the intended Base44 app if needed and set the public app ID in `.env.local`. Run `.\Start-FanVault.cmd` and open http://localhost:5173/. The launcher starts the Base44 CLI on port 4400 and Vite on port 5173. Keep the terminal open. Starting it again reuses a running session.

The CLI handles local sign-in and private files. Local CLI accounts and uploads can be temporary. The development Worker uses the local D1 binding in Vite for demo records because the CLI does not provide TanStack handlers with a service credential. Its state lives under `.wrangler`. The two concept festivals, eight demonstration stations and sample campaigns are deterministic. No setup writes to production are made on startup. Configured AI calls still reach their respective providers and may incur costs.

## Android over USB on Windows

The test APK opens the local FANVAULT server inside an Android app. Keep the PC running, the server window open and the cable connected. The APK contains a connection help screen and uses the same server as the desktop browser. It requires a hosted HTTPS deployment and a new build to work independently of the PC.

1. Connect one unlocked Android phone with USB debugging enabled and allow this computer when prompted. Install Android SDK Platform-Tools if needed.
2. Double-click `Install-APK.cmd` next to `FANVAULT.apk`. This installs the debug build, starts or reuses the server, forwards ports 5173 and 4400 and opens the app.
3. After reconnecting the phone, use `Connect-Android.cmd` to restore the connection. Tap **Reîncearcă** if the connection screen is still visible.

Run `Build-APK.cmd` to rebuild from `mobile` with Android Studio's JDK 21, Android SDK 36 and Build Tools 35.0.0. It verifies the debug signature and writes `FANVAULT.apk` here. Web changes are served directly from the PC.

## Server settings
Keep real values in the ignored `.env.local` file for local development. Restart after changes. For hosting, set each needed name separately in Base44 dashboard secrets or with `base44 secrets set`. Never use the VITE_ prefix for provider credentials.

- GEMINI_API_KEY authenticates VAULTBOT. GEMINI_MODEL defaults to gemini-3.5-flash-lite.
- CV_SERVICE_KEY and CV_SERVICE_SECRET authenticate Imagga. Uploads are sent as image bytes only. Missing credentials enable demo/manual review. A photo cannot authorize a deposit.
- GCV_SERVICE_KEY is optionally used by the existing Google Cloud Vision tools. CV_CUSTOM_KEY authenticates the legacy custom endpoint configured via CV_SERVICE_URL. These must be separate from Imagga.

Signed-in chat uses a bounded per-user, per-Worker limit (8 model requests per minute). Personal results and assignments come from the user's own records. For high-volume hosted use, enforce an additional shared quota at the edge.

## Demo and hosted data
The event configuration is in `src/lib/events.ts`. All other application code is JavaScript and JSX. The selected event persists in browser storage. The maps, 2027 dates, sample artists and sample demand are illustrative. In hosted mode, Base44 supplies entity storage. Use the organizer dashboard's Load demo data action **only in an authorized demo environment** to materialize missing campaigns and lockers before accepting demo gifts. The fallback catalog alone does not provision real hardware. A verified ticket for the same festival is required for selection. Staff must approve inspection before the QR appears and give final clearance after deposit.

## Verification
Run `npm run typecheck` for the event configuration, `npm run lint`, `npm test` and `npm run build`. Tests use an in-memory SQLite fixture, stubbed framework wiring and mocked provider responses. They do not use live credentials.

## Base44 project notes
## Build and publish

```bash
npm run build         # -> dist/client (assets) + dist/server (the Worker)
base44 deploy         # or publish from the Base44 builder
```

There is no `index.html`: the HTML document is rendered on the server from `src/routes/__root.jsx`. The build runs through the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/), so dev and build both execute server code in `workerd`.

## How the pieces fit

- **Pages** are files in `src/routes/`. A route's `loader` runs on the server for a document request and in the browser for a client navigation; `Route.useLoaderData()` gives the component the resolved data.
- **Server functions** (in `src/lib/server-fns.js`, created with the first one) are RPCs created with `createServerFn`. `src/start.js` runs every one of them through `authMiddleware`, which sends the visitor's token along, so `context.getBase44()` returns a client acting as that visitor and entity access rules apply. `context.getBase44().asServiceRole` bypasses them, so use it only after authenticating the caller (`.middleware([requireUser])`) and checking they may access the records involved: server functions and server routes are public endpoints anyone can call with any input. See **Server Security** in `AGENTS.md`. Call it only in handlers that need Base44: it reads the platform headers, and a handler that never calls it works without them.
- **Secrets** are read in server code with `import { secrets } from "base44:runtime"` → `secrets.get("NAME")`, inside a handler. Never `process.env`.
- **Server routes** (`src/routes/api/*.js`) are raw HTTP endpoints for URLs something other than the app's own code requests (webhooks, downloads, feeds); the app's pages call server functions. Routes for callers without a Base44 login go under `src/routes/api/public-routes/`, the only prefix a Private app leaves open; one whose caller can prove itself (webhook, signed link) checks it with `verifyCaller` from `src/lib/auth-middleware.js`. `src/start.js` runs every request through `base44RequestMiddleware`, so their `server.handlers` receive the same `context.getBase44()` (`({ request, params, context }) => …`).
- **Server-only code** lives in `*.server.js` files (TanStack refuses to bundle them for the browser).
- **Auth** is resolved client-side after hydration (`useAuth()`); the server is anonymous on a document request, so give per-user pages `ssr: false`.
- **Sign-in and gated pages** are not wired in the starter: `src/components/auth/` holds the pages (login, register, password reset, MCP consent) and a login gate for `src/routes/_authed/`, to add when the app needs them. See **Adding Authentication** in `AGENTS.md`.
- **AI**: TanStack AI is installed and runs on the Base44 AI gateway, with no API key and usage billed to the app's AI credits. `gatewayModel(context.getBase44())` in `src/lib/ai.server.js` builds the adapter; `AGENTS.md` has a streaming chat example (a server function plus `useChat`).
- **Caching**: the platform caches only what a route opts into via `headers()` (`Cache-Control: public, s-maxage=…`). Everything else is served fresh.
