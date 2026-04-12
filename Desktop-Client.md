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
