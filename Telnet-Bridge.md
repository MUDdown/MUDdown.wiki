# Telnet Bridge

MUDdown includes a **telnet bridge** that lets classic telnet clients connect to the MUDdown game server. The bridge acts as a TLS → WebSocket proxy, translating between the telnet protocol and MUDdown's JSON wire protocol.

## Quick Start

Connect from any TLS-capable client:

```bash
# Using ncat with TLS
ncat --ssl muddown.com 2323
```

## Features

| Feature | Details |
|---------|---------|
| **Telnet protocol** | IAC negotiation: NAWS (window size), TTYPE (terminal type), ECHO, SGA |
| **ANSI detection** | Automatically detects ANSI-capable clients via TTYPE and renders in color |
| **Plain text fallback** | Clients that don't report a terminal type get clean plain text output |
| **Link modes** | `plain` (default: `North (go north)`), `numbered` (`North [1]`, type `1` to use), and `osc8-send` (auto-enabled for MUD clients that advertise the OSC 8 `send:` capability — see below) |
| **Browser auth** | `login` command opens a browser URL for OAuth; the bridge polls for the token |
| **OSC 8 hyperlinks** | When the client advertises `OSC_HYPERLINKS` via NEW-ENVIRON, the login URL is wrapped as a clickable OSC 8 hyperlink |
| **`send:` game links** | When the client advertises `OSC_HYPERLINKS_SEND`, every MUDdown game link becomes a native clickable action (supported by Mudlet, Fado, MudForge) |
| **Tooltips & menus** | Per-scheme tooltip text and right-click menu of related actions, gated on `OSC_HYPERLINKS_TOOLTIP` / `OSC_HYPERLINKS_MENU` |
| **Guest play** | Connect and play immediately without logging in |
| **Character management** | Select or create characters after login |
| **TLS connections** | All connections are TLS-encrypted on port 2323 |
| **Keepalive** | IAC NOP pings to detect dead connections |

## In-Bridge Commands

These commands are handled locally by the bridge and are not sent to the game server:

| Command | Description |
|---------|-------------|
| `quit` / `exit` | Disconnect from the bridge |
| `linkmode` | Toggle between `plain` and `numbered` link display modes |
| `legend` | Show a quick reference of MUDdown text formatting symbols |
| `login` | Start browser-based OAuth login flow |

## Numbered Link Mode

When `linkmode` is set to `numbered`, interactive links are displayed with a number:

```
North [1] — The road continues into the forest.
South [2] — A path leads back to the village.

> 1
```

Typing the number executes the associated command (e.g., `go north`).

## Architecture

The bridge is a standalone Node.js process in `packages/bridge/`:

```
Telnet Client  ←→  TLS Socket  ←→  BridgeServer  ←→  WebSocket  ←→  Game Server
                   (port 2323)     (per-session)      (ws://...)    (port 3300)
```

Each telnet connection gets its own `TelnetSession` which:
1. Negotiates telnet options (NAWS, TTYPE, ECHO, SGA)
2. Detects ANSI capability from the reported terminal type
3. Opens a `MUDdownConnection` WebSocket to the game server
4. Renders incoming MUDdown messages as ANSI or plain text
5. Forwards user input as game commands

## Configuration

The bridge reads environment variables (or a `.env` file):

| Variable | Default | Description |
|----------|---------|-------------|
| `BRIDGE_PORT` | `2323` | TLS listen port |
| `TELNET_TLS_CERT` | — | Path to TLS certificate file (required) |
| `TELNET_TLS_KEY` | — | Path to TLS private key file (required) |
| `GAME_SERVER_URL` | `ws://localhost:3300/ws` | WebSocket URL of the MUDdown game server |
| `PUBLIC_BASE_URL` | _(derived from `GAME_SERVER_URL`)_ | Public HTTPS base URL shown to users in the browser login prompt (e.g. `https://muddown.com`). Set this when the bridge connects to the game server on `localhost` but users must reach it over the public domain. |
| `TELNET_KEEPALIVE_MS` | `30000` | Keepalive interval in milliseconds |
| `BRIDGE_SERVER_NAME` | `MUDdown` | Server name shown in the welcome banner |

## Deployment

### systemd

A service file is provided at `deploy/muddown-bridge.service`:

```bash
sudo cp deploy/muddown-bridge.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now muddown-bridge
```

### Firewall

Open port 2323 for TLS telnet connections:

```bash
sudo ufw allow 2323/tcp comment "Telnet TLS"
```

### Running manually

```bash
cd packages/bridge
TELNET_TLS_CERT=/path/to/cert.pem TELNET_TLS_KEY=/path/to/key.pem GAME_SERVER_URL=ws://localhost:3300/ws npm start
```

## Development

```bash
# Build
npx turbo run build --filter=@muddown/bridge...

# Run tests (133 bridge unit tests)
npx turbo run test --filter=@muddown/bridge

# Dev mode
cd packages/bridge && npm run dev
```

## Compatible Clients

The bridge works with any telnet client. Clients that report a known terminal type via TTYPE get ANSI color output:

### Basic terminal clients (plain or ANSI text)

- **PuTTY** — ANSI
- **macOS Terminal** (`telnet`) — Plain text (no TTYPE)
- **iTerm2** (via `telnet`) — Plain text (no TTYPE)
- **ncat / netcat** — Plain text
- **xterm / VT100** — ANSI

### MUD clients (OSC 8 `send:` capable)

These clients advertise `OSC_HYPERLINKS*` capabilities via NEW-ENVIRON. The bridge auto-detects them and renders every game link as a native clickable action, optionally with a tooltip and right-click menu.

- **Mudlet** — ANSI + full OSC 8 suite (`send:`, `prompt:`, tooltip, menu)
- **Fado** — ANSI + `send:`
- **MudForge** — ANSI + `send:`
- **TinTin++** — ANSI (no `send:` support today; falls back to plain link mode)
- **MUSHclient** — ANSI (no `send:` support today; falls back to plain link mode)

Clients that don't negotiate TTYPE receive plain text output, which is fully functional but uncolored.

## Mudlet / MUD-client OSC 8 Integration

The bridge speaks a superset of RFC-1572 NEW-ENVIRON plus the [Mudlet OSC 8 extensions](https://wiki.mudlet.org/w/Manual:OSC) so clickable links, tooltips, and right-click menus work in any MUD client that advertises the `OSC_HYPERLINKS*` capabilities — with no additional configuration on the player's side.

### Capability negotiation

On connection the bridge sends `IAC DO NEW-ENVIRON`. When the client responds `WILL NEW-ENVIRON` the bridge sends `IAC SB NEW-ENVIRON SEND USERVAR "OSC_HYPERLINKS" USERVAR "OSC_HYPERLINKS_SEND" USERVAR "OSC_HYPERLINKS_TOOLTIP" USERVAR "OSC_HYPERLINKS_MENU" IAC SE` asking the client which it supports.

The client replies with `IAC SB NEW-ENVIRON IS USERVAR <name> VALUE <"1"|"0"|""> … IAC SE`. Any USERVAR with value `"1"` (or a non-`"0"` value) is added to the session's capability set.

### Capability flags

| USERVAR | Unlocks |
|---------|---------|
| `OSC_HYPERLINKS` | Login URL rendered as an OSC 8 clickable hyperlink |
| `OSC_HYPERLINKS_SEND` | Game links rendered as `ESC]8;;send:<command>ESC\<text>ESC]8;;ESC\` — clicking executes the command |
| `OSC_HYPERLINKS_TOOLTIP` | Adds `"tooltip": "..."` to the per-link `?config=` JSON for on-hover text |
| `OSC_HYPERLINKS_MENU` | Adds `"menu": [...]` to `?config=` JSON for a right-click context menu of related actions |

Capabilities are cumulative: `OSC_HYPERLINKS_TOOLTIP` alone (without `OSC_HYPERLINKS_SEND`) produces no tooltips, because there is no `send:` URI to attach them to.

### What you see per scheme

With all four capabilities advertised, the bridge emits this metadata:

| Link scheme | Tooltip | Right-click menu |
|-------------|---------|------------------|
| `[North](go:north)` | `Go north` | Go · Look |
| `[town crier](npc:crier)` | `Talk to town crier` | Talk · Examine · ─ · Attack |
| `[rusty key](item:rusty-key)` | `Examine rusty key` | Examine · Get · Drop |
| `[@Alice](player:alice)` | `Look at Alice` | Look · Tell (inserts `tell Alice ` into input, does not send) |
| `[combat help](help:combat)` | `Help: combat` | *(none — single action)* |
| `[look around](cmd:look)` | `look` | *(none — single action)* |

Tell is implemented via Mudlet's `prompt:` URI, which places text in the input line without sending so you can finish typing the message.

### Limits and safety

- **URL length cap**: Mudlet silently drops OSC 8 URIs longer than 4096 bytes. The bridge caps each config field at 200 Unicode code points so a hostile NPC name or over-long display text cannot blow past that.
- **Control-byte stripping**: every tooltip/menu string is stripped of C0/C1/DEL bytes before JSON-encoding so nothing can smuggle an ESC terminator out of the envelope. The entire `?config=` payload is then percent-encoded, which by construction cannot contain an ESC.
- **Invalid JSON** is silently ignored by Mudlet and the bare `send:` URI still works, so enrichments degrade gracefully.

### Verifying negotiation

The bridge logs a single summary line per session:

```
[bridge] [abc123] negotiation complete: ttype=["Mudlet 5.x"], colorLevel=truecolor, cols=100, capabilities=["OSC_HYPERLINKS", "OSC_HYPERLINKS_SEND", "OSC_HYPERLINKS_TOOLTIP", "OSC_HYPERLINKS_MENU"], effectiveLinkMode=osc8-send
```

If `capabilities=[]` but you expected a capability to be present, the most common cause is a typo in the client's USERVAR name or the client responding with `"0"` instead of `"1"`.

### Overriding link mode

Even on a fully-capable client a player can fall back to the simpler forms with the `linkmode` command:

- `linkmode osc8-send` — clickable OSC 8 `send:` URIs (default when advertised)
- `linkmode numbered` — `North [1]`, type the number to execute
- `linkmode plain` — `North (go north)`, type the command manually

The override persists for the session.
