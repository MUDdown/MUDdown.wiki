# Terminal App

MUDdown has a **terminal client** for playing directly from your command line. It renders game output with ANSI colors, supports clickable terminal hyperlinks, and provides readline-based command input with history.

## Install & Run

The terminal client requires **Node.js 18+**. From the MUDdown repository:

```bash
npm install
npx turbo run build --filter=@muddown/terminal...
cd apps/terminal && npm start
```

Or connect to a specific server:

```bash
cd apps/terminal && node dist/main.js --server ws://localhost:3300/ws
```

## CLI Options

| Flag | Default | Description |
|------|---------|-------------|
| `--server <url>` | `wss://muddown.com` | WebSocket server URL |
| `--link-mode <mode>` | `osc8` | Link rendering mode: `osc8`, `numbered`, or `plain` |
| `--token <token>` | — | Authentication token for logged-in play |
| `--theme <name>` | `dark` | Color theme (future: custom themes) |
| `--no-color` | — | Disable ANSI colors (plain text output) |
| `-h`, `--help` | — | Show help message |
| `-v`, `--version` | — | Show version |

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

## Keyboard Controls

| Key | Action |
|-----|--------|
| `Up` / `Down` | Scroll through command history |
| `Enter` | Send command |
| `Ctrl+C` | Exit |

## Client Commands

| Command | Action |
|---------|--------|
| `/inventory`, `/inv` | Show carried and equipped items |
| `/quit`, `/exit` | Disconnect and exit |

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
| Character creation | ✓ | ✓ | ✓ | — |
| Inventory & equipment | ✓ | ✓ | ✓ | ✓ |
| Command history | ✓ | ✓ | ✓ | ✓ |
| Clickable game links | ✓ | ✓ | ✓ | ✓ (osc8) |
| OAuth login | ✓ | ✓ | ✓ | via `--token` |
| AI hints | ✓ | ✓ | ✓ | ✓ |
| ANSI colors | — | — | — | ✓ |
| Numbered link shortcuts | — | — | — | ✓ |
| Auto-reconnect | ✓ | ✓ | ✓ | ✓ |

## Connecting to a Server

By default the client connects to `wss://muddown.com`. For local development:

```bash
muddown --server ws://localhost:3300/ws
```

The prompt shows connection status:

- Green `> ` — connected
- Red `[disconnected] > ` — disconnected (auto-reconnect in progress)

## Troubleshooting

### Links aren't clickable

Your terminal may not support OSC 8 hyperlinks. Try `--link-mode numbered` or `--link-mode plain`.

### Colors look wrong

Some terminals don't support 256-color or truecolor ANSI. Try `--no-color` for plain text, or check your terminal's color settings.

### Can't connect

Verify the server is running and the URL is correct. The client needs network access to the server on port 3300 (local) or 443 (production via WSS).
