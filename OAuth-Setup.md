# OAuth Setup

MUDdown supports four OAuth/OIDC identity providers for player authentication. All are optional — the game works without any configured.

## Supported Providers

| Provider | Protocol | Env Prefix |
|----------|----------|-----------|
| GitHub | OAuth 2.0 | `GITHUB_` |
| Google | OIDC | `GOOGLE_` |
| Microsoft | OIDC | `MICROSOFT_` |
| Discord | OAuth 2.0 | `DISCORD_` |

## Environment Variables

Each provider requires three environment variables:

```env
# GitHub
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GITHUB_CALLBACK_URL=https://muddown.com/auth/callback

# Google
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=https://muddown.com/auth/callback

# Microsoft
MICROSOFT_CLIENT_ID=your_microsoft_client_id
MICROSOFT_CLIENT_SECRET=your_microsoft_client_secret
MICROSOFT_CALLBACK_URL=https://muddown.com/auth/callback

# Discord
DISCORD_CLIENT_ID=your_discord_client_id
DISCORD_CLIENT_SECRET=your_discord_client_secret
DISCORD_CALLBACK_URL=https://muddown.com/auth/callback
```

For local development, use `http://localhost:3300/auth/callback` as the callback URL.

## Provider Setup

### GitHub

1. Go to [GitHub Developer Settings → OAuth Apps](https://github.com/settings/developers)
2. Click **New OAuth App**
3. Set the **Authorization callback URL** to your callback URL
4. Copy the Client ID and generate a Client Secret

### Google

1. Go to [Google Cloud Console → APIs & Services → Credentials](https://console.cloud.google.com/apis/credentials)
2. Create an **OAuth 2.0 Client ID** (Web application)
3. Add your callback URL to **Authorized redirect URIs**
4. Copy the Client ID and Client Secret

### Microsoft

1. Go to [Azure Portal → App registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps)
2. Register a new application
3. Under **Authentication**, add a **Web** platform with your callback URL
4. Under **Certificates & secrets**, create a new client secret
5. Copy the Application (client) ID and secret value

### Discord

1. Go to [Discord Developer Portal → Applications](https://discord.com/developers/applications)
2. Create a new application
3. Under **OAuth2**, add your callback URL to **Redirects**
4. Copy the Client ID and Client Secret

## How It Works

### Web Browser

1. Player clicks a login button on the `/login` page
2. Browser redirects to the provider's authorization endpoint
3. Player authenticates and grants access
4. Provider redirects back to the callback URL with an authorization code
5. Server exchanges the code for an access token
6. Server fetches the user profile (ID, email, display name)
7. A session is created (stored in SQLite) and a session cookie is set
8. Player can now create characters and save progress

### Desktop App

The desktop app cannot use cookies (Tauri webview has a separate cookie jar), so it uses **token polling with deep link fallback**:

1. App generates a cryptographically random `loginNonce` (UUID) and opens the system browser
2. Player authenticates in the browser (same OAuth flow as web)
3. Server stores the session token keyed by the nonce
4. App polls `GET /auth/token-poll?nonce=...` every 1.5s — the server returns the token exactly once (one-time retrieval), then deletes the entry
5. Alternatively, the server's relay page triggers a `muddown://auth/callback?token=...` deep link
6. Token is stored via `tauri-plugin-store` and used as a Bearer token for all requests

**Security model:**
- **Nonce secrecy** is the primary protection — the UUID is cryptographically random and known only to the app instance that generated it
- **One-time retrieval** — the token is deleted from the server after the first successful poll, preventing replay
- **Short TTL** — nonce entries expire after 10 minutes (cleanup runs every 5 minutes)
- **IP check** (defense-in-depth) — the server compares the poller's IP to the one that initiated the login. Note: this is a supplementary check, not a reliable security boundary, since VPNs, NAT, and shared IPs can cause legitimate mismatches. The nonce and one-time retrieval are the load-bearing protections
- **Future improvement** — server-side rate limiting per nonce (e.g., max 5 poll attempts per minute) would further mitigate brute-force guessing, though the 122-bit entropy of a UUID v4 makes this largely theoretical

See [Desktop Client — OAuth Login Flow](Desktop-Client#oauth-login-flow) for full details.

### Mobile App

The mobile app uses **Expo's system browser** with a deep link redirect:

1. App opens `{server}/auth/login?redirect_uri=muddown://auth` in a system browser
2. Player authenticates (same OAuth flow as web)
3. Server redirects to `muddown://auth?token=...`
4. App extracts the token and stores it in `expo-secure-store`
5. Token is used as a Bearer token for all requests

See [Mobile Client — Authentication Flow](Mobile-Client#authentication-flow) for full details.

## Login Page

The login page at `/login` shows buttons only for providers with configured credentials. If no providers are configured, the page explains that authentication is not available.

## Adding a New Provider

See the [OAuth Provider skill](https://github.com/MUDdown/MUDdown/blob/main/.github/skills/oauth-provider/SKILL.md) for a step-by-step guide to adding a new identity provider. The process involves:

1. Add the provider name to the shared `OAuthProvider` type
2. Add auth switch cases in `packages/server/src/auth.ts`
3. Add env variables to server configuration
4. Add a login button to `apps/website/src/pages/login.astro`
5. Add tests
