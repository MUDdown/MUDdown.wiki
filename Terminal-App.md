# Terminal App

MUDdown has a **terminal client** for playing directly from your command line. It renders game output with ANSI colors, supports clickable terminal hyperlinks, and provides readline-based command input with history.

## Install & Run

The terminal client requires **Node.js 22+**; building it from the monorepo requires **Node.js 22.23.4+**.

### From the repository (development)

Build and run from the MUDdown monorepo:

```bash
npm install
npx turbo run build --filter=@muddown/terminal...
cd apps/terminal && npm start -- --server ws://localhost:3300/ws
```

`npm start` runs `node dist/main.js` under the hood. Pass flags after `--`.

### Global install (standalone)

If the package is linked or installed globally (`npm link` from `apps/terminal`), the `muddown` command becomes available:

```bash
muddown --server wss://muddown.com
```

## CLI Options

| Flag | Default | Description |
|------|---------|-------------|
| `--server <url>` | — | WebSocket server URL (skips startup wizard) |
| `--link-mode <mode>` | `osc8` | Link rendering mode: `osc8`, `numbered`, or `plain` |
| `--token <token>` | — | Session token (skips login prompt) |
| `--theme <name>` | `dark` | Color theme (currently only `dark` is supported) |
| `--no-color` | — | Disable ANSI colors (plain text output) |
| `-h`, `--help` | — | Show help message |
| `-v`, `--version` | — | Show version |

> If neither `--server` nor `--token` is given, the client launches an interactive startup wizard (see below).

## Link Modes

The terminal client offers three ways to render interactive game links:

### `osc8` (default)

Uses [OSC 8 terminal hyperlinks](https://gist.github.com/egmontkob/eb114294efbcd5adb1944c9f3cb5feda) — clickable text in supported terminals (iTerm2, Windows Terminal, GNOME Terminal 3.26+, etc.). Links appear as underlined text that you can click or Cmd/Ctrl-click.

### `numbered`

Each link gets a numbered shortcut. Type the number and press Enter to activate it:

```
Town Square

A bustling marketplace.

## Exits
- North — Market Road [1]
- South — Harbor District [2]

  [1] go north
  [2] go south
```

### `plain`

Shows the command in parentheses after the link text:

```
- North (go north) — Market Road
- South (go south) — Harbor District
```

Best for basic terminals and screen readers.

## Startup Wizard

When you run `muddown` without `--server`, an interactive wizard guides you through setup:

1. **Game picker** — Fetches the [games directory](https://muddown.com/games) and presents a numbered list of servers. Pick a server or enter a custom WebSocket URL.
2. **Login** — Choose to log in via your browser or play as a guest.
3. **Provider picker** — If logging in, choose an OAuth provider (GitHub, Google, Microsoft, or Discord).
4. **Browser-based login** — Your browser opens automatically to the login page. The client polls for completion — no need to copy/paste tokens.
5. **Character selection** — Pick an existing character or create a new one (name + class).

After setup, you're connected and playing. The wizard is fully skipped if you pass `--server`.

## Keyboard Controls

| Key | Action |
|-----|--------|
| `Up` / `Down` | Scroll through command history |
| `Enter` | Send command |
| Number + `Enter` | Activate a numbered link shortcut (in `numbered` mode) |
| `Ctrl+C` | Exit |

## In-Game Commands

These commands work while connected to a server:

| Command | Action |
|---------|--------|
| `/inventory`, `/inv` | Show carried and equipped items |
| `legend`, `/legend` | Toggle the numbered link legend on/off |
| `quit`, `exit`, `/quit`, `/exit` | Disconnect from the server |

All other input is sent to the server as a game command.

## Shell Mode

When the connection closes without auto-reconnect, the client enters **shell mode** (prompt changes to `muddown> `). Shell commands let you reconnect or browse servers without restarting:

| Command | Action |
|---------|--------|
| `games`, `browse` | Browse the games directory and pick a new server |
| `connect <url>` | Connect to a specific WebSocket URL |
| `reconnect`, `rc` | Reconnect to the last server |
| `legend` | Toggle numbered link legend |
| `version`, `ver` | Show client version |
| `clear`, `cls` | Clear the terminal screen |
| `help`, `?` | Show shell help |
| `quit`, `exit` | Exit the client |

## Color Theme

The default dark theme uses:

| Block Type | Color |
|------------|-------|
| Room | Green headings, white text |
| Combat | Red |
| System | Yellow |
| Dialogue | Cyan |
| Narrative | Magenta |

Inline formatting is preserved: **bold**, *italic*, and `code` render with ANSI styles. Use `--no-color` for uncolored output.

## Feature Comparison

| Feature | Web | Desktop | Mobile | Terminal |
|---------|:---:|:-------:|:------:|:--------:|
| Play the game | ✓ | ✓ | ✓ | ✓ |
| Character creation | ✓ | ✓ | ✓ | ✓ |
| Inventory & equipment | ✓ | ✓ | ✓ | ✓ |
| Command history | ✓ | ✓ | ✓ | ✓ |
| Clickable game links | ✓ | ✓ | ✓ | ✓ (osc8) |
| OAuth login | ✓ | ✓ | ✓ | ✓ (browser) |
| AI hints | ✓ | ✓ | ✓ | ✓ |
| ANSI colors | — | — | — | ✓ |
| Numbered link shortcuts | — | — | — | ✓ |
| Auto-reconnect | ✓ | ✓ | ✓ | ✓ |
| Shell mode | — | — | — | ✓ |

## Connecting to a Server

Without `--server`, the startup wizard lets you pick a server from the games directory. For local development, skip the wizard:

```bash
muddown --server ws://localhost:3300/ws
```

The prompt shows connection status:

- Green `> ` — connected
- Red `[disconnected] > ` — disconnected (auto-reconnect in progress)
- `muddown> ` — shell mode (disconnected, no auto-reconnect)

If the server displaces the session because the same character logged in from another client, the terminal prints a yellow notice ("You have been logged in from another location.") and drops to shell mode without auto-reconnecting. Use `reconnect` to claim the session back.

## Troubleshooting

### Links aren't clickable

Your terminal may not support OSC 8 hyperlinks. Try `--link-mode numbered` or `--link-mode plain`.

### Colors look wrong

Some terminals don't support 256-color or truecolor ANSI. Try `--no-color` for plain text, or check your terminal's color settings.

### Can't connect

Verify the server is running and the URL is correct. The client needs network access to the server on port 3300 (local) or 443 (production via WSS).
