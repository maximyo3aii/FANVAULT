# FANVAULT

*Made by fans. Delivered to artists.*

FANVAULT is a festival prototype that gives fans a designated place to leave handmade gifts for artists. Fans submit a photo before the event, track their gift on a phone and use a QR pass at a supervised locker. Festival staff use a separate dashboard to see what each compartment holds, who the gift is for and which items are ready to collect.

[How it works](#how-it-works) · [Windows setup](#run-the-windows-prototype) · [Android over USB](#android-over-usb-on-windows) · [ESP32-CAM guide](hardware/README.md) · [Developer notes](#developer-notes)

> **Prototype status**  
> Beach, Please! and NIBIRU are concept environments. The maps, 2027 dates, sample artists and demand figures are illustrative. The Android test APK needs a Windows PC running the local server and a USB connection.

## Why we built FANVAULT

Imagine spending a week drawing a portrait of your favorite artist. You arrive at the festival with the drawing in your bag. Where do you leave it? Who makes sure it reaches the right team? How do you know when someone has collected it?

FANVAULT gives that drawing a record the fan and festival staff can follow. The artist's team sets a limit on how many gifts it can receive. Fans find out whether they have a place before bringing their work. At collection time, staff can group gifts by artist and see exactly which compartments to visit.

## How it works

1. **Submit a creation.** Choose the festival and artist, upload a photo, and describe the gift and its size. The app creates an artwork QR code linked to the submission.
2. **Check eligibility.** Image recognition helps flag possible mismatches with the artist's rules. Staff review the submission. Selection requires a verified ticket for the same event.
3. **Allocate places.** If the artist has room for every eligible submission, everyone gets a place. If demand exceeds capacity, a free random draw determines who gets a place. The remaining fans join a waiting list.
4. **Find the locker.** Selected fans can check their assignment in **My Gifts** and locate the station on the event map. Staff inspect the physical gift before authorizing the separate locker access pass.
5. **Compare the artwork.** At the station, the ESP32-CAM captures the item for comparison with the uploaded photo. Staff review uncertain results or mismatches.
6. **Complete the handoff.** After final clearance, staff collect the gifts by artist and record delivery. Fans can follow the latest recorded status in **My Gifts**.

### Why there are two QR codes

| Code | When it appears | What it does |
| --- | --- | --- |
| Artwork QR | When the fan submits a creation | Identifies the submission for review and comparison. It cannot open a locker. |
| Locker access pass | After selection and staff inspection | Authorizes the approved deposit at the assigned compartment. |

A close visual match cannot prove that two objects are identical or that a gift is safe. Staff remain responsible for physical inspection and final clearance.

### Community Choice

Fans can opt in to share artwork in the gallery and like other fans' creations. Community Choice recognizes popular work independently of the locker draw. For example, if an artist accepts 20 gifts and 35 fans qualify, the draw assigns 20 places and the other 15 fans join the waiting list. A fan's like count has no effect on those odds.

## What the prototype brings together

| Component | Role |
| --- | --- |
| **FANVAULT** | The fan interface for browsing campaigns, submitting artwork, viewing passes and tracking gifts. |
| **FANVAULT Control** | The organizer dashboard for reviewing gifts, checking reservations and grouping collections by artist. |
| **ESP32-CAM** | Captures QR codes and fresh photos at the station. See the [Windows setup, wiring and hardware verification guide](hardware/README.md). |
| **Imagga** | Supplies image tags for the preliminary category check. |
| **VAULTBOT** | Uses Gemini to answer questions. Personal results and assignments come from the signed-in user's records. |

The two interfaces share a backend. The demo includes **two festival environments, eight example stations and a set of sample campaigns**. A station on the map represents configured inventory. Connecting a physical camera or locker requires separate hardware setup.

## Run the Windows prototype

Use **Node.js 26** and **npm**. From the project root, install dependencies on a fresh checkout.

```powershell
npm ci
```

Link the intended Base44 app if needed and set the public app ID in `.env.local`. See [Server settings](#server-settings) for optional provider credentials. Then start the prototype.

```powershell
.\Start-FanVault.cmd
```

Open [http://localhost:5173/](http://localhost:5173/) and keep the terminal open. The launcher starts the Base44 CLI on port `4400` and Vite on port `5173`. Running the launcher again reuses an active session.

### Local data and uploads

- The CLI handles local sign-in and private files. Local accounts and uploads can be temporary.
- The launcher places temporary files under `%LOCALAPPDATA%\FanVault\DevTemp\` for the server process. Keep that folder intact while the server is running. Base44 creates a fresh media directory on each start.
- If a cleanup tool removes the active directory, stop the server, run `Start-FanVault.cmd` again and reselect the photo. Restarting cannot recover deleted files.
- The development Worker uses the local D1 binding in Vite for demo records because the CLI does not provide TanStack handlers with a service credential. Local D1 state lives under `.wrangler\`.
- Startup uses deterministic demo data and makes no production setup writes. Configured AI calls still reach external providers and may incur costs.

## Android over USB on Windows

The test APK opens the same local FANVAULT server as the desktop browser. Keep the PC running, the server window open and the cable connected. Running independently of the PC requires a hosted HTTPS deployment and a new Android build.

1. Install Android SDK Platform-Tools if needed. Connect one unlocked Android phone with USB debugging enabled and authorize the computer when prompted.
2. Double-click `Install-APK.cmd` next to `FANVAULT.apk`. The script installs the debug build, starts or reuses the server, forwards ports `5173` and `4400`, and opens the app.
3. After reconnecting the phone, run `Connect-Android.cmd` to restore the connection. If the connection help screen remains visible, tap **Reîncearcă**.

To rebuild the Android wrapper from `mobile`, run `Build-APK.cmd` with Android Studio's JDK 21, Android SDK 36 and Build Tools 35.0.0. The script verifies the debug signature and writes `FANVAULT.apk` to the project root. The PC serves web changes directly.

## Server settings

Store local values in the ignored `.env.local` file and restart the server after changes. For hosting, set each required name separately in Base44 dashboard secrets or with `base44 secrets set`. Never use the `VITE_` prefix for provider credentials.

| Variable | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Authenticates VAULTBOT. |
| `GEMINI_MODEL` | Selects the chat model. The project default is `gemini-3.5-flash-lite`. |
| `CV_SERVICE_KEY` and `CV_SERVICE_SECRET` | Authenticate Imagga. FANVAULT sends image bytes only. Missing credentials enable demo or manual review. |
| `GCV_SERVICE_KEY` | Optional credential for the Google Cloud Vision tools. |
| `CV_SERVICE_URL` and `CV_CUSTOM_KEY` | Configure and authenticate the legacy custom endpoint. |

Keep provider credentials separate. Signed-in chat allows eight model requests per minute per user, per Worker. For high-volume hosted use, enforce an additional shared quota at the edge.

## Developer notes

### Demo and hosted data

Event configuration lives in `src/lib/events.ts`. The rest of the application uses JavaScript and JSX. The selected event persists in browser storage.

In hosted mode, Base44 supplies entity storage. Use **Load demo data** in the organizer dashboard only in an authorized demo environment. This action creates missing demo campaigns and lockers before you accept test gifts. The fallback catalog alone does not provision hardware.

### Verification

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

The type check covers the event configuration. Tests use an in-memory SQLite fixture, stubbed framework wiring and mocked provider responses. They do not use live credentials. Verify the camera separately using the [hardware guide](hardware/README.md).

### Build and publish

```bash
npm run build
```

The build produces `dist/client` for assets and `dist/server` for the Worker. The server renders the HTML document from `src/routes/__root.jsx`, so there is no static `index.html`. The [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/) runs server code in `workerd` during development and builds.

When ready to publish, confirm the linked Base44 app and target environment. Use the Base44 builder or run the deployment command separately.

```bash
base44 deploy
```

<details>
<summary>Base44 and TanStack implementation notes</summary>

#### Pages and authentication

Pages live in `src/routes/`. A route's `loader` runs on the server for document requests and in the browser for client navigation. Read the resolved data with `Route.useLoaderData()`.

Authentication resolves on the client after hydration through `useAuth()`. The server is anonymous on a document request. Set `ssr: false` on per-user pages. The starter provides login, registration, password reset, MCP consent and a gate for `src/routes/_authed/` in `src/components/auth/`. See **Adding Authentication** in `AGENTS.md` for wiring instructions.

#### Server functions and permissions

Use `createServerFn` for application RPCs. The starter groups these functions in `src/lib/server-fns.js` when the first one is created. In `src/start.js`, `authMiddleware` forwards the visitor's token so `context.getBase44()` acts as the visitor and respects entity access rules.

Treat every server function and server route as a public endpoint. Validate input and permissions on the server. The `asServiceRole` client bypasses entity access rules. Use it only after authenticating the caller with `.middleware([requireUser])` and checking authorization for the specific records involved. See **Server Security** in `AGENTS.md`.

Only call `context.getBase44()` in handlers that require Base44. It reads platform headers. Handlers that never call it can run without those headers.

#### Server routes and secrets

Use `src/routes/api/*.js` for raw HTTP endpoints such as webhooks, downloads and feeds. Pages in the app use server functions. For callers without a Base44 login, a private app leaves only the `src/routes/api/public-routes/` prefix open. Verify signed links and webhooks with `verifyCaller` from `src/lib/auth-middleware.js`.

In `src/start.js`, `base44RequestMiddleware` runs on every request. Route handlers receive `request`, `params` and `context`, including `context.getBase44()`.

Keep server-only code in `*.server.js` files so TanStack excludes it from browser bundles. In Base44 runtime handlers, read secrets inside the handler using `secrets.get("NAME")` from `base44:runtime`. Avoid `process.env` in those handlers.

#### AI gateway and caching

The starter also includes TanStack AI support through the Base44 AI gateway. Gateway usage draws on the app's AI credits without a separate provider key. The adapter is built by `gatewayModel(context.getBase44())` in `src/lib/ai.server.js`. See `AGENTS.md` for a streaming example using a server function and `useChat`. The direct Gemini configuration for VAULTBOT is documented under [Server settings](#server-settings).

Routes opt into platform caching through `headers()` with a directive such as `Cache-Control: public, s-maxage=…`. Other responses are served fresh.

</details>
