# Telnet Bridge

MUDdown includes a **telnet bridge** that lets classic telnet clients connect to the MUDdown game server. The bridge acts as a TCP/TLS → WebSocket proxy, translating between the telnet protocol and MUDdown's JSON wire protocol.

## Quick Start

Connect from any telnet client:

```bash
telnet muddown.com 2323
```

Or with TLS (if the server has certificates configured):

```bash
# Using ncat with TLS
ncat --ssl muddown.com 2324
```

## Features

| Feature | Details |
|---------|---------|
| **Telnet protocol** | IAC negotiation: NAWS (window size), TTYPE (terminal type), ECHO, SGA |
| **ANSI detection** | Automatically detects ANSI-capable clients via TTYPE and renders in color |
| **Plain text fallback** | Clients that don't report a terminal type get clean plain text output |
| **Link modes** | `plain` (default: `North (go north)`) and `numbered` (`North [1]`, type `1` to use) |
| **Browser auth** | `login` command opens a browser URL for OAuth; the bridge polls for the token |
| **Guest play** | Connect and play immediately without logging in |
| **Character management** | Select or create characters after login |
| **TLS support** | Optional TELNETS listener on port 2324 |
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
Telnet Client  ←→  TCP Socket  ←→  BridgeServer  ←→  WebSocket  ←→  Game Server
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
| `TELNET_PORT` | `2323` | TCP listen port |
| `TELNET_TLS_PORT` | `2324` | TLS listen port (only if cert/key are set) |
| `TELNET_TLS_CERT` | — | Path to TLS certificate file |
| `TELNET_TLS_KEY` | — | Path to TLS private key file |
| `GAME_SERVER_URL` | `ws://localhost:3300/ws` | WebSocket URL of the MUDdown game server |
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

Open port 2323 for telnet connections:

```bash
sudo ufw allow 2323/tcp comment "Telnet"
```

### Running manually

```bash
cd packages/bridge
GAME_SERVER_URL=ws://localhost:3300/ws npm start
```

## Development

```bash
# Build
npx turbo run build --filter=@muddown/bridge...

# Run tests (44 unit tests)
npx turbo run test --filter=@muddown/bridge

# Dev mode
cd packages/bridge && npm run dev
```

## Compatible Clients

The bridge works with any telnet client. Clients that report a known terminal type via TTYPE get ANSI color output:

- **PuTTY** — ANSI
- **macOS Terminal** (`telnet`) — Plain text (no TTYPE)
- **iTerm2** (via `telnet`) — Plain text (no TTYPE)
- **Mudlet** — ANSI
- **TinTin++** — ANSI
- **MUSHclient** — ANSI
- **ncat / netcat** — Plain text
- **xterm / VT100** — ANSI

Clients that don't negotiate TTYPE receive plain text output, which is fully functional but uncolored.
