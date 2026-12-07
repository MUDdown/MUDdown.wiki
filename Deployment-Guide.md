# Deployment Guide

MUDdown runs on a **Debian 13+ (Trixie)** server with nginx for the static site and a reverse proxy to the WebSocket game server.

## Server Components

| Component | Technology | Port |
|-----------|-----------|------|
| Static website | nginx serving Astro build output | 443 (HTTPS) |
| Game server | Node.js + ws | 3300 (proxied via nginx) |
| Database | SQLite (via better-sqlite3) | File-based |
| TLS | Let's Encrypt (certbot); hybrid post-quantum key exchange (X25519MLKEM768) | — |

## Environment Variables

### Server Core

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3300` | WebSocket server port (`0` picks a free port) |
| `MUDDOWN_DB` | `muddown.sqlite` | SQLite database file path |
| `WEBSITE_ORIGIN` | `http://localhost:4321` | CORS allowed origin |
| `MUDDOWN_WORLD_DIR` | `packages/server/world` | Load the world from another directory (the e2e suites use a fixture world) |
| `MUDDOWN_SEED` | *(unset)* | Integer `0`–`4294967295`; makes game randomness deterministic. For tests, not production |

### Rate Limiting

| Variable | Default | Description |
|----------|---------|-------------|
| `RATE_LIMIT_BURST` | `20` | Token bucket burst capacity |
| `RATE_LIMIT_REFILL` | `5` | Tokens per second refill rate |

### OAuth Providers

Each provider needs a client ID, secret, and callback URL:

| Provider | Variables |
|----------|----------|
| GitHub | `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_CALLBACK_URL` |
| Google | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` |
| Microsoft | `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_CALLBACK_URL` |
| Discord | `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DISCORD_CALLBACK_URL` |

Callback URLs default to `http://localhost:{PORT}/auth/callback`. In production, set these to your domain (e.g., `https://muddown.com/auth/callback`).

### LLM

| Variable | Default | Description |
|----------|---------|-------------|
| `ANTHROPIC_API_KEY` | — | Enables AI features when set |
| `LLM_PROVIDER` | auto-detect | `"anthropic"` or `"none"` |
| `LLM_MODEL` | `claude-haiku-4-5-20251001` | Claude model to use |

## Setup Steps

### 1. System Dependencies

```bash
sudo apt update && sudo apt install -y build-essential nginx certbot python3-certbot-nginx curl
curl -fsSL https://deb.nodesource.com/setup_22.x -o /tmp/nodesource_setup.sh
sudo bash /tmp/nodesource_setup.sh && sudo apt install -y nodejs
node -v   # must be 22.23.4 or newer
```

> **Node.js version:** The website build (Astro 7) requires Node.js 22.23.4+, which Debian's stock `nodejs` package does not provide. `deploy/setup.sh` installs or upgrades Node from NodeSource, and the deploy workflow aborts before updating `/opt/muddown` if the host's Node is older than `engines.node` in the root `package.json`.

> **Debian version:** Debian 13 or newer is required. nginx uses the system OpenSSL, and Debian 12's OpenSSL 3.0 can't offer the post-quantum key exchange that `deploy/nginx/tls-key-exchange.conf` sets up; Debian 13 ships OpenSSL 3.5. `deploy/setup.sh` stops early on older releases.

> **Build tools:** `build-essential` is required. better-sqlite3 ships prebuilt binaries, but npm still runs `node-gyp rebuild` for it (npm drops its `gypfile: false` flag when installing from the lockfile), and that fails without `make`.

### 2. Clone and Build

```bash
git clone https://github.com/MUDdown/MUDdown.git /opt/muddown
cd /opt/muddown
npm install
npx turbo run build --filter='!@muddown/desktop'
```

> **Note:** `@muddown/desktop` is excluded because its build requires the Rust/Tauri toolchain. The desktop app has its own [CI workflow](Desktop-Client#ci-build-matrix).

### 3. Environment File

Create `/opt/muddown/packages/server/.env`:

```env
PORT=3300
MUDDOWN_DB=/opt/muddown/muddown.sqlite
WEBSITE_ORIGIN=https://muddown.com
GITHUB_CLIENT_ID=your_id
GITHUB_CLIENT_SECRET=your_secret
GITHUB_CALLBACK_URL=https://muddown.com/auth/callback
ANTHROPIC_API_KEY=sk-ant-...
```

### 4. Systemd Service

The deploy config lives in `deploy/muddown-server.service`. Install it:

```bash
sudo cp deploy/muddown-server.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now muddown-server
```

### 5. Nginx Configuration

Config files are in `deploy/nginx/`:
- `muddown.conf` — Main site config (static files + WebSocket proxy)
- `muddown-proxy.conf` — WebSocket proxy settings
- `security-headers.conf` — CSP, HSTS, and other security headers
- `security-headers-connect.conf` — a copy of the site headers for the `/connect` page, whose CSP `connect-src` is `'self' wss:` so the page can open a WebSocket to any game server. Every other header must match `security-headers.conf` (a test checks this)
- `tls-key-exchange.conf` — TLS key exchange groups: hybrid post-quantum `X25519MLKEM768` first, classical X25519/P-256/P-384 as fallbacks. Installed to `/etc/nginx/conf.d/` so it also covers the HTTPS block certbot adds

```bash
sudo cp deploy/nginx/muddown.conf /etc/nginx/sites-available/muddown.conf
sudo cp deploy/nginx/muddown-proxy.conf /etc/nginx/snippets/muddown-proxy.conf
sudo cp deploy/nginx/security-headers.conf /etc/nginx/snippets/muddown-security-headers.conf
sudo cp deploy/nginx/security-headers-connect.conf /etc/nginx/snippets/muddown-security-headers-connect.conf
sudo cp deploy/nginx/tls-key-exchange.conf /etc/nginx/conf.d/muddown-tls-key-exchange.conf
sudo ln -s /etc/nginx/sites-available/muddown.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

#### Connect page locations

`muddown.conf` serves the telnet web client at `/connect` with two locations, `location = /connect` and `location ^~ /connect/` (so `/connected` is not caught). Both include `snippets/muddown-security-headers-connect.conf` instead of the normal headers snippet.

- `deploy/setup.sh` and `deploy/patch-nginx.sh` copy the snippet to `/etc/nginx/snippets/muddown-security-headers-connect.conf`. `setup.sh` warns, and `patch-nginx.sh` logs, when the live site config does not include it.
- Certbot edits the live `/etc/nginx/sites-available/muddown.conf`, so the two `/connect` locations must be merged into it by hand, taken from the repo's `muddown.conf` (`patch-nginx.sh` writes it to `muddown.conf.repo-new`). Until then `/connect` is served with the strict headers and cannot reach any game.
- While the live config lacks them, `patch-nginx.sh` still applies the snippets and reloads nginx, then exits `2`. The deploy workflow reports that as a pending site merge, not a failure.

### 6. TLS Certificate

```bash
sudo certbot --nginx -d muddown.com -d www.muddown.com
```

### 7. Verify

```bash
# Check the game server
systemctl status muddown-server

# Check nginx
curl -I https://muddown.com

# Test WebSocket
wscat -c wss://muddown.com/ws

# Check post-quantum key exchange (needs OpenSSL 3.5+; repeat with :2323 for the telnet bridge)
echo | openssl s_client -connect muddown.com:443 -groups X25519MLKEM768 2>/dev/null | grep "Negotiated TLS1.3 group"
```

## CI/CD

GitHub Actions handles build, test, and deploy on push to `main`. The workflow:
1. Install dependencies
2. Build all packages (excluding `@muddown/desktop`, which requires Rust/Tauri and has its own CI workflow)
3. Run all unit tests, plus the end-to-end protocol and Playwright browser suites in separate jobs
4. Deploy to the production server (if on `main`)

After restarting the services, the deploy fails unless ports 443 and 2323 both negotiate `X25519MLKEM768` with a client that offers only that group, so a change that drops post-quantum key exchange can't go unnoticed.

## Discord Bridge Process Lifecycle

When deployed, the Discord bridge (`packages/discord-bridge`) uses signal-driven shutdown:

- `SIGTERM`/`SIGINT` initiates graceful shutdown by calling the bridge shutdown routine, which stops the idle sweep, clears pending character pickers, disposes upstream WebSocket connections, and tears down the Discord client.
- A second signal during shutdown forces immediate process exit.
- If the initial `client.login()` fails, the bridge stops the idle sweep and clears its `client`/`config` references before rethrowing so a subsequent restart attempt is not blocked by partial state.

For orchestration reliability:

- Configure stop timeouts / grace periods to allow clean bridge disconnects.
- Send one graceful signal first; escalate only after timeout.
- For systemd, prefer `KillSignal=SIGTERM` and a sensible `TimeoutStopSec`. A reference unit file ships at [`deploy/muddown-discord-bridge.service`](https://github.com/MUDdown/MUDdown/blob/main/deploy/muddown-discord-bridge.service).
- For containers/Kubernetes, set `terminationGracePeriodSeconds` and use a `preStop` hook if you need custom drain behavior.
- Expect brief health-check disruption during intentional restarts.

### Server-side shutdown notice

The MUDdown game server itself emits a `scope="world"` system block ("**Server**: shutting down. Reconnect in a moment.") to every connected session at the top of its `SIGTERM`/`SIGINT` handler before it closes WebSockets. This is useful context for graceful-restart procedures: clients see the notice in-band, and the same notice mirrors to the configured Discord feed channel via the bridge's `/feed` subscriber.

### Feed endpoint

The game server exposes an unauthenticated read-only WebSocket endpoint at `/feed` (alongside the authenticated `/ws` gameplay path). It only ever emits `:::system{scope="world"}` envelopes — server boot, scheduled reboot, shutdown, public events. The Discord bridge's feed subscriber consumes this endpoint when `MUDDOWN_DISCORD_FEED_CHANNEL_ID` is configured. See [Wire Protocol → Endpoints](Wire-Protocol#endpoints) and [spec §6.3](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#63-endpoints).

Because `/feed` is unauthenticated, the server applies per-IP and global concurrent-connection caps and a periodic ping/pong keepalive. Tunables (positive integers; invalid values fail fast at startup):

| Variable | Default | Purpose |
|----------|---------|---------|
| `FEED_CAP_PER_IP` | `4` | Maximum concurrent `/feed` connections per client IP. |
| `FEED_CAP_TOTAL` | `100` | Maximum concurrent `/feed` connections globally. |
| `FEED_PING_MS` | `30000` | Ping cadence (ms); peers that miss a pong before the next tick are terminated. |
| `FEED_TRUST_PROXY` | _(unset)_ | Set to `1` only when behind a reverse proxy that appends the real client IP to `X-Forwarded-For`. When set, the server reads the rightmost `X-Forwarded-For` entry for per-IP accounting; otherwise the socket peer address is used (clients cannot forge that). |

### Configuring the bridge

`deploy/setup.sh` installs the systemd unit but leaves it **disabled**. Operators opt in:

1. Copy the in-repo template (also done automatically by `setup.sh` on first run):

   ```bash
   cd /opt/muddown/packages/discord-bridge
   cp .env.example .env
   chmod 600 .env
   chown muddown:muddown .env
   ```

2. Edit `/opt/muddown/packages/discord-bridge/.env` and set at minimum:

   - `MUDDOWN_DISCORD_BOT_TOKEN` — bot token from the Discord developer portal. Treat this as a credential. **Never commit it, paste it into chat, or inline it in `Environment=` lines of a systemd unit.** If it ever leaks, regenerate it immediately.
   - `MUDDOWN_SERVER_URL` — `ws://localhost:3300/ws` for same-host deployments, or `wss://...` across a network boundary.

3. Optional knobs (each is a positive integer; invalid values fail fast at startup):

   | Variable | Default | Purpose |
   |----------|---------|---------|
   | `MUDDOWN_DISCORD_GUILD_ID` | _(unset)_ | Guild-scoped slash-command registration for fast dev iteration. Omit for global registration. |
   | `MUDDOWN_DISCORD_FEED_CHANNEL_ID` | _(unset)_ | Channel ID (Discord snowflake — 17–20 digits, no leading zero) for the public world-feed channel. When unset the feed is disabled. The bot needs **View Channel**, **Send Messages**, and **Embed Links** in that channel. See [Discord Bridge → Public Feed Channel](Discord-Bridge#public-feed-channel). |
   | `MUDDOWN_DISCORD_IDLE_TIMEOUT_MS` | `1800000` | Idle DM session eviction threshold (ms). |
   | `MUDDOWN_DISCORD_IDLE_CHECK_INTERVAL_MS` | `60000` | Idle sweep cadence (ms). |
   | `MUDDOWN_DISCORD_DELIVERY_RETRIES` | `3` | Per-envelope retry attempts on transient DM failure. |
   | `MUDDOWN_DISCORD_DELIVERY_BACKOFF_MS` | `250` | Linear-backoff base between retries (ms). |
   | `MUDDOWN_DISCORD_MAX_DELIVERY_BACKOFF_MS` | `5000` | Hard cap on per-attempt backoff (ms). |
   | `MUDDOWN_DISCORD_MAX_CONSECUTIVE_DELIVERY_FAILURES` | `3` | Consecutive envelope failures that terminate the session. |

4. Enable and start:

   ```bash
   sudo systemctl enable --now muddown-discord-bridge
   sudo journalctl -u muddown-discord-bridge -f
   ```

The systemd unit reads from `EnvironmentFile=-/opt/muddown/packages/discord-bridge/.env` (the leading `-` makes it optional, so an unconfigured host won't fail to start the rest of the stack). The unit also runs hardened (`NoNewPrivileges`, `ProtectSystem=strict`, restricted address families and syscalls) — see the unit file for the full sandbox.

For Discord developer portal setup (creating the application, configuring intents, generating the OAuth invite URL), see [Discord Bridge](Discord-Bridge).

## Database

SQLite stores:
- **Player accounts** — OAuth identity, created characters
- **Character state** — room, inventory, equipment, HP
- **World state** — room items, NPC HP, defeated NPC tracking
- **Auth sessions** — session tokens linked to accounts

The database file is specified by `MUDDOWN_DB`. Back it up regularly:

```bash
sqlite3 /opt/muddown/muddown.sqlite ".backup /backups/muddown-$(date +%Y%m%d).sqlite"
```
