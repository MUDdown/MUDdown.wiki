# Desktop Client

The MUDdown desktop client is a **Tauri v2** app that wraps the same `@muddown/client` library used by the web and mobile clients inside a native shell. It provides OS-level features (menu bar, system tray, notifications, window state persistence) while sharing all rendering, connection, and game logic with the other clients.

## Architecture

```
apps/desktop/
├── src/                     # Frontend (TypeScript + HTML + CSS)
│   ├── main.ts              # Game client: auth, characters, WebSocket, rendering
│   ├── index.html           # Single-page app shell
│   └── styles.css           # Dark terminal theme (CSS custom properties)
├── src-tauri/               # Rust backend (native shell)
│   ├── src/lib.rs           # Menu bar, system tray, Tauri commands
│   ├── Cargo.toml           # Rust dependencies (tauri, plugins)
│   ├── tauri.conf.json      # App config, CSP, updater settings
│   ├── Entitlements.plist   # macOS hardened runtime entitlements
│   ├── build.rs             # Tauri build script
│   └── icons/               # App icons (PNG, ICO, ICNS)
├── vite.config.ts           # Vite bundler config (port 1420)
├── package.json             # npm scripts, workspace deps
├── tsconfig.json            # TypeScript config (noEmit)
└── UPDATER_KEYS.md          # Key rotation procedure
```

### Dependencies

The desktop app depends on two workspace packages:

- **`@muddown/client`** — `renderMuddown()`, `MUDdownConnection`, `CommandHistory`, `resolveGameLink()`, inventory/hint state
- **`@muddown/shared`** — `ServerMessage`, `ClientMessage`, wire protocol types

The Rust backend uses these Tauri plugins:

| Plugin | Purpose |
|--------|---------|
| `tauri-plugin-notification` | Native OS notifications (mentions, combat, NPC contact) |
| `tauri-plugin-window-state` | Persist and restore window size/position across sessions |
| `tauri-plugin-store` | Key-value storage for app preferences |
| `tauri-plugin-updater` | Auto-update with Ed25519 signature verification |

### Tauri Commands

The Rust backend exposes two `#[tauri::command]` functions invoked from JS:

| Command | Signature | Purpose |
|---------|-----------|---------|
| `set_window_title` | `(window, title: String)` | Update the native window title (e.g., current room name) |
| `send_notification` | `(app, title: String, body: String)` | Send a native OS notification |

Menu actions (File → Connect/Disconnect, View → Clear/Focus/Inventory/Hints, Help → Commands/About) are emitted as `"menu-action"` events and handled by the JS frontend via `listen("menu-action", ...)`.

## Build & Development

```bash
# Install all workspace dependencies (from repo root)
npm install

# Start dev server (Vite on :1420 + Tauri native shell)
cd apps/desktop && npm run dev

# Production build (outputs to src-tauri/target/release/bundle/)
cd apps/desktop && npm run tauri build

# Build only workspace deps (useful before tauri build)
npx turbo run build --filter=@muddown/client... --filter=@muddown/shared...
```

## CI Build Matrix

The GitHub Actions workflow (`.github/workflows/desktop-build.yml`) builds on every push/PR that touches `apps/desktop/`, `packages/client/`, `packages/shared/`, or the workflow file itself.

| Platform | Target | Artifact |
|----------|--------|----------|
| `macos-latest` | `aarch64-apple-darwin` | `.dmg` |
| `macos-latest` | `x86_64-apple-darwin` | `.dmg` |
| `ubuntu-22.04` | `x86_64-unknown-linux-gnu` | `.AppImage`, `.deb` |
| `windows-latest` | `x86_64-pc-windows-msvc` | `.msi` |

The workflow uses `Swatinem/rust-cache@v2` to cache Rust dependencies per target. Build artifacts are uploaded via `actions/upload-artifact@v4`. On `main` branch pushes, a release job downloads all artifacts for potential GitHub Release creation.

macOS builds include an Apple notarization verification step (`xcrun stapler validate`) that runs when Apple secrets are configured. The step gracefully skips when `APPLE_ID` is absent, so unsigned development builds are unaffected.

### Code Signing

| Platform | Method |
|----------|--------|
| macOS | Apple notarization via `APPLE_CERTIFICATE`, `APPLE_ID`, `APPLE_TEAM_ID` secrets |
| Windows | Authenticode signing via SignPath (free open-source tier) |
| Linux | Not applicable (AppImage/deb are unsigned) |

## Auto-Updater

The desktop app includes Tauri's built-in updater plugin with **Ed25519 signature verification**.

### Configuration

In `tauri.conf.json` → `plugins.updater`:

```json
{
  "active": false,
  "pubkey": "",
  "endpoints": [
    "https://github.com/MUDdown/MUDdown/releases/latest/download/latest.json"
  ]
}
```

- **`active`**: Set to `true` when a key pair has been generated and the public key is populated.
- **`pubkey`**: The Ed25519 public key used to verify update signatures. Generated with `npx @tauri-apps/cli signer generate`.
- **`endpoints`**: Points to the `latest.json` manifest published alongside each GitHub Release.

### Runtime Signature Validation

Signature verification happens at two levels:

1. **Rust layer** (`tauri-plugin-updater`): The updater plugin automatically validates every downloaded update artifact against the `pubkey` before applying it. This is built into Tauri's updater flow — no custom Rust code is needed.
2. **JS layer** (`@tauri-apps/plugin-updater`): The JS API (`check()`, `downloadAndInstall()`) surfaces the updater's result. The frontend can display update-available prompts and handles errors if signature validation fails.

If a signature does not match — whether due to tampering, a forged release, or a key mismatch — the update is **rejected** and the app remains on its current version.

### Key Rotation

Full procedure is documented in `apps/desktop/UPDATER_KEYS.md`:

1. Generate a new Ed25519 key pair: `npx @tauri-apps/cli signer generate -w ~/.tauri/muddown.key`
2. Update `tauri.conf.json` → `plugins.updater.pubkey` with the new public key.
3. Update the `TAURI_SIGNING_PRIVATE_KEY` GitHub Actions secret.
4. Update `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` if the key is password-protected.
5. Create a new signed release. Previous releases signed with the old key will **not** be accepted by clients running the new version.

### Integration Test Plan

> **Status:** Planned but not yet implemented (see Phase 5 in `PROJECT_PLAN.md`).

The CI workflow will include a test that:
1. Builds a properly signed release artifact.
2. Verifies the updater accepts the valid signature.
3. Tampers with the artifact (re-signs or modifies it) and verifies the updater **rejects** the invalid signature.

## CSP Configuration

The desktop app's Content Security Policy (`tauri.conf.json` → `app.security.csp`) allows:

- `connect-src`: WebSocket to `localhost:3300` and `muddown.com` (plus HTTPS for OAuth)
- `style-src`: Google Fonts (Inter, JetBrains Mono) + `unsafe-inline` (required for Tauri webview)
- `font-src`: Google Fonts CDN
- `img-src`: `self` + `data:` URIs

All other directives inherit from `default-src 'self'`. The full policy string is in `src-tauri/tauri.conf.json` → `app.security.csp`.

## OAuth Login Flow

The desktop app uses a **browser-based OAuth flow with token polling**, different from the web client's cookie-based approach.

### How it works

1. User clicks a provider button (GitHub, Google, Microsoft, or Discord)
2. The app generates a random `loginNonce` (UUID) and opens the system browser to:
   `{server}/auth/login?provider=...&redirect_uri=muddown://auth/callback&login_nonce=...`
3. User authenticates in the browser
4. The server renders an **HTML relay page** (not a raw 302) that attempts a `muddown://auth/callback?token=...` deep link with a clickable fallback
5. **Two competing return paths** — both deliver the same session UUID; whichever completes first wins:
   - **Deep link**: Tauri's `onOpenUrl` handler in `main.ts` catches `muddown://auth/callback?token=...` and calls `saveToken()`
   - **Token polling**: The app polls `GET /auth/token-poll?nonce=...` every 1.5 seconds for up to **5 minutes** (client-side timeout). The server returns the token once the OAuth flow completes (one-time retrieval — the poll entry is deleted after success). During polling, the UI shows *"Waiting for authentication in browser…"*. On timeout, polling stops and the UI shows *"Login timed out. Please try again."* — the user can click a provider button to restart. Server-side, nonce entries expire after **10 minutes** (independent of the client timeout); an expired nonce returns `202 pending` (indistinguishable from "not yet completed")
6. Whichever path saves first calls `cancelLoginTimers()` to stop the other. If both fire, `saveToken()` writes the same token value twice — this is idempotent and harmless
7. Token is stored in `auth.json` via `tauri-plugin-store`
8. Subsequent requests use `Authorization: Bearer {token}` headers

**Race behavior details for maintainers:** The server creates one `sessionToken` and delivers it through two independent channels — the relay page HTML (deep link) and the `completedLogins` map (polling). The deep link is baked into the relay page at render time, so the server's one-time retrieval on `/token-poll` does not prevent the deep link from also delivering the token. If `saveToken()` fails on the deep link path (e.g., disk error), the error is caught and logged (`[deep-link] Failed to persist token`), but `cancelLoginTimers()` still runs, stopping the poll fallback. In this edge case the user sees the login UI reset and can retry. The `completedLogins` entry remains available for a new poll attempt if the app re-initiates login within the 10-minute TTL.

### Why token polling?

During development (`tauri dev`), the app runs in a webview at `localhost:1420` — not from an installed `.app` bundle. Custom URI schemes (`muddown://`) are only registered when the app is properly installed. Token polling provides a reliable fallback that works in all environments.

### Security

- The `loginNonce` is a cryptographically random UUID (122-bit entropy) known only to the app instance
- Tokens are **one-time retrieval**: the entry is deleted after the first successful poll
- Nonce entries expire after **10 minutes** (cleanup runs every 5 minutes)
- **IP check** (defense-in-depth): the server compares the poller's IP to the one that initiated the login. This is a supplementary check — VPNs, NAT, and shared IPs can cause legitimate mismatches, so nonce secrecy and one-time retrieval are the primary protections
- The relay page sends `Cache-Control: no-store` to prevent token caching
- **Future improvement**: server-side rate limiting per nonce would further mitigate brute-force polling, though UUID v4 entropy makes this largely theoretical

#### Deep link token delivery

The `onOpenUrl` handler in `main.ts` receives `muddown://auth/callback?token=<session-uuid>` from the relay page. The session token appears in the URL for the duration of the handoff. Mitigations in place:

- The URL is handled by the OS URI dispatch system (LaunchServices on macOS, intent system on Windows/Linux) — it does not pass through a shell or appear in shell history
- The relay page is server-rendered HTML with `Cache-Control: no-store`; modern browsers do not record custom-scheme redirects in navigation history
- The app immediately persists the token to `tauri-plugin-store` (`auth.json`) via `saveToken()` and does not log or retain the URL
- The session token is an opaque UUID (not an OAuth access token), but it is a 7-day credential — treat it accordingly
- Token polling is the **preferred path** and avoids deep link delivery entirely; the deep link is a convenience fallback for installed builds

**Note for maintainers:** OS-level debug logging (e.g., macOS Console.app) may capture URI scheme dispatches at verbose levels. This is inherent to all apps using deep link authentication (Slack, VS Code, banking apps). If this risk profile is unacceptable for a future deployment, the deep link path can be disabled entirely in favor of token polling only.

### Session resume

On launch, the app calls `loadToken()` to read a previously stored token from the Tauri store. `loadToken()` only checks whether a token string exists locally — it performs no expiry or signature validation. If a token is found, the app calls `checkAuthAndRoute()`, which sends `GET /auth/me` to the server with the token as a Bearer header. The server validates the session (checking existence and 7-day expiry). If the server returns 401 or 403, the stored token is cleared and the login screen is shown.
