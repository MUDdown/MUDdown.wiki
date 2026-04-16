# Mobile Client

The MUDdown mobile client is an **Expo React Native** app (`apps/mobile/`) that provides native iOS and Android gameplay. It consumes `@muddown/client` and `@muddown/shared` from the monorepo.

## Architecture

```
apps/mobile/
├── index.ts                     # Entry point (registerRootComponent)
├── App.tsx                      # Root component, React Navigation stack
├── app.json                     # Expo config (SDK 54, deep links, icons)
├── metro.config.js              # Monorepo-aware bundler config
├── package.json                 # @muddown/mobile
└── src/
    ├── auth.ts                  # Token storage (SecureStore), authFetch wrapper
    ├── constants.ts             # Server URL resolution (dev vs prod)
    ├── theme.ts                 # Dark color palette, shared styles
    ├── types.ts                 # Navigation param types (discriminated union)
    ├── screens/
    │   ├── LoginScreen.tsx      # OAuth login + guest mode
    │   ├── CharacterScreen.tsx  # Character list, creation, class stats
    │   └── GameScreen.tsx       # WebSocket game session + rendering
    └── components/
        ├── CommandInput.tsx     # Text input with history, send button
        └── MuddownView.tsx      # Native MUDdown markup renderer
```

### Dependencies

| Package | Purpose |
|---------|---------|
| `@muddown/client` | `MUDdownConnection`, `CommandHistory`, `resolveGameLink`, `buildWsUrl` |
| `@muddown/shared` | `ServerMessage`, `CHARACTER_CLASSES`, `CLASS_STATS`, `CharacterClass` |
| `@react-navigation/native-stack` | Screen stack navigation |
| `expo-web-browser` | System browser for OAuth login |
| `expo-secure-store` | Encrypted token storage on device |
| `expo-constants` | Runtime access to `app.json` config |
| `expo-linking` | Deep link URL handling |

### Dependency Graph

```
mobile ──→ client ──→ shared
       ──→ shared
```

## Authentication Flow

The mobile app uses **bearer token authentication** (not cookies) because Expo's system browser has its own cookie jar inaccessible to `fetch()`.

```
1. User taps "Log In"
2. expo-web-browser opens: {SERVER_URL}/auth/login?redirect_uri=muddown://auth
3. User authenticates with OAuth provider
4. Server redirects to: muddown://auth?token=...
5. App extracts token, saves to SecureStore
6. authFetch() adds "Authorization: Bearer {token}" to all requests
7. GET /auth/ws-ticket → one-time ticket for WebSocket auth
8. MUDdownConnection.connect(ticket) → authenticated session
```

Guest mode skips steps 1-6 and connects without a ticket.

### Token Storage

- **Mechanism**: `expo-secure-store` (encrypted OS keychain)
- **Key**: `muddown_auth_token`
- **Helpers**: `setToken()`, `getToken()`, `clearToken()`, `authFetch()`

### Session Resume

On launch, the app calls `GET /auth/me` with the stored token. If valid and an active character exists, it skips login/character screens and goes directly to the game.

## Navigation

Uses React Navigation v7 with a native stack navigator and three screens:

| Screen | Params | Purpose |
|--------|--------|---------|
| Login | none | OAuth login or guest entry |
| Character | none | Character list and creation |
| Game | `{ wsUrl, mode, ticket? }` | Gameplay session |

All transitions use `navigation.replace()` to prevent back-navigation (no going back to login from the game screen).

The `GameScreenParams` type is a **discriminated union**:
- `{ mode: "guest", wsUrl }` — no ticket needed
- `{ mode: "authenticated", wsUrl, ticket }` — one-time WS ticket

## MuddownView Component

A purpose-built native renderer for MUDdown markup (not a WebView or generic Markdown library).

**Block-level**: headings, lists, blockquotes, tables, paragraphs, container block fences (stripped).

**Inline**: bold, italic, code, game links (tap to send command), external links (opens browser).

Uses `useMemo` on parsed blocks for performance. Consecutive body lines are accumulated into single paragraphs (matching the HTML renderer behavior).

## Metro Configuration

The Metro bundler config handles three monorepo concerns:

1. **Watch folders**: `packages/shared`, `packages/client`, `packages/parser` are added so changes trigger rebuilds
2. **Module resolution**: Resolves from both project-level and root `node_modules`
3. **Custom resolver**: Maps `.js` import specifiers to `.ts`/`.tsx` source (workspace packages use `.js` extensions in TypeScript imports)

## Server URL Resolution

| Mode | iOS | Android |
|------|-----|---------|
| Development | `http://localhost:3300` | `http://10.0.2.2:3300` (emulator gateway) |
| Production | `https://muddown.com` (from `app.json` extras) | Same |

## Build & Development

```bash
# From repo root
npm install

# Start Expo dev server
cd apps/mobile && npm start

# Launch on specific platform
cd apps/mobile && expo start --ios
cd apps/mobile && expo start --android
```

For physical device testing, see the [mobile-testing skill](https://github.com/MUDdown/MUDdown/blob/main/.github/skills/mobile-testing/SKILL.md).

## Testing

The mobile app does not have its own test suite. Game logic is covered by the `@muddown/client` and `@muddown/server` test suites (run `npx turbo run test` from the repo root). Device testing is done manually via Expo Go and iOS Simulator — see the mobile-testing skill for the full procedure.
