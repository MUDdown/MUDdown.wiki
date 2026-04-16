# Terminal Client

The MUDdown terminal client is a **Node.js CLI app** (`apps/terminal/`) that renders MUDdown markup as styled ANSI terminal output. It consumes the same `@muddown/client` library used by the web, desktop, and mobile clients.

## Architecture

```
apps/terminal/
├── src/
│   └── main.ts           # CLI entry point: readline, display, connection
├── dist/                  # Compiled output (tsc)
├── package.json           # @muddown/terminal, bin → ./dist/main.js
└── tsconfig.json          # Extends root, outDir: ./dist

packages/client/
└── src/
    └── terminal-renderer.ts  # Pure-function MUDdown → ANSI renderer
```

The architecture follows two principles:

1. **The renderer is a pure function.** `renderTerminal(muddown, options)` takes a MUDdown string and returns a styled string plus an array of numbered links. It never writes to stdout. This makes it testable, reusable by the future telnet bridge, and decoupled from any I/O framework.

2. **The CLI app is a thin host.** `apps/terminal/src/main.ts` wires the renderer to Node's `readline` for input and `process.stdout` for output, using `MUDdownConnection` for WebSocket communication. It also implements the interactive startup wizard, shell mode, and browser-based OAuth login.

### Dependencies

| Package | Purpose |
|---------|---------|
| `@muddown/client` | `renderTerminal()`, `MUDdownConnection`, `CommandHistory` |
| `@muddown/shared` | `ServerMessage`, wire protocol types, `CHARACTER_CLASSES` |
| `chalk` (v5) | ANSI color output (ESM) |
| `ws` | Node.js WebSocket client (assigned to `globalThis.WebSocket` for `MUDdownConnection`) |

## Terminal Renderer API

The renderer lives in `packages/client/src/terminal-renderer.ts` and exports:

### `renderTerminal(muddown, options)`

```typescript
function renderTerminal(
  muddown: string,
  options?: TerminalRenderOptions,
): { text: string; links: NumberedLink[] };
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `cols` | `number` | `80` | Column width for word wrapping |
| `linkMode` | `LinkMode` | `"osc8"` | `"osc8"`, `"numbered"`, or `"plain"` |
| `ansi` | `boolean` | `true` | `false` uses `plainTheme` (identity functions) |
| `theme` | `TerminalTheme` | `darkTheme` | Custom theme override |

Returns `{ text, links }` where `text` is the rendered string and `links` is populated only in `"numbered"` mode.

### `wordWrap(text, cols)`

ANSI-aware word wrapper. Strips ANSI escape sequences and OSC 8 hyperlinks when measuring visible character width, preserving them in the output.

### Themes

```typescript
interface TerminalTheme {
  block: Record<string, BlockStyles>;  // keyed by block type
  inline: InlineStyles;                // bold, italic, code
  rule: (s: string) => string;         // horizontal rules
}
```

Two built-in themes:
- **`darkTheme`** — ANSI colors: green (room), red (combat), yellow (system), cyan (dialogue), magenta (narrative)
- **`plainTheme`** — identity functions (no escapes), used when `ansi: false`

### Link Rendering

| Mode | Output |
|------|--------|
| `osc8` | `\x1b]8;;muddown://go/north\x1b\\North\x1b]8;;\x1b\\` — terminal hyperlink |
| `numbered` | `North [1]` + populates `links` array with `{ index: 1, command: "go north" }` |
| `plain` | `North (go north)` — parenthesized command |

Player links (`player:uuid`) special-case: the display name is used instead of the UUID in numbered legends and plain-mode parentheses.

## Build & Development

```bash
# From repo root — build terminal + its dependencies
npx turbo run build --filter=@muddown/terminal...

# Start the terminal client (connects to wss://muddown.com by default)
cd apps/terminal && npm start

# Start against local dev server
cd apps/terminal && node dist/main.js --server ws://localhost:3300/ws

# Run renderer tests (in client package)
cd packages/client && npm test
```

## Tests

The terminal renderer has a comprehensive test suite in `packages/client/tests/terminal-renderer.test.ts` covering:

| Area | Tests |
|------|-------|
| Word wrapping | 5 tests (wrapping, long words, short text, empty, zero cols) |
| Plain text rendering | 11 tests (headings, lists, bold/italic/code, links, fences, tables) |
| ANSI rendering | 6 tests (escape sequences, per-block-type styling) |
| Link modes | 5 tests (plain, numbered, osc8, player link special-casing) |
| Block type detection | 3 tests (room, combat, unknown fallback) |
| Word wrap integration | 2 tests (narrow vs wide output) |
| Full room rendering | 2 tests (end-to-end with all sections, numbered link table) |

Run with:

```bash
cd packages/client && npm test
```

## Key Implementation Details

### WebSocket Polyfill

`MUDdownConnection` expects a browser-style `WebSocket` global. The terminal client assigns Node's `ws` to `globalThis.WebSocket` at startup.

### CommandHistory Integration

The CLI wires `CommandHistory.up()` and `.down()` to readline keypress events, replacing Node's built-in readline history (`historySize: 0`). This keeps the history buffer shared with numbered link shortcuts and server commands.

### Display Loop

The `display()` helper clears the current readline prompt line (`\r\x1b[K`), prints the output, and re-prompts — preventing server messages from corrupting the input line.

### Terminal Resize

The `stdout.on("resize")` handler updates the column width so subsequent renders wrap to the new terminal size.

## Startup Wizard & Auth Flow

When `--server` is not provided, `main.ts` runs an interactive startup wizard before connecting. If `--server` is given, the wizard is skipped entirely.

### Game Directory

The wizard fetches `GET {httpBase}/api/games` and presents a numbered list of servers with certification status. The user picks a server or enters a custom URL. If the fetch fails, the client defaults to `wss://muddown.com/ws`.

### Browser-Based OAuth Login

The login flow avoids manual token copy/paste:

1. Generate a random `nonce` via `crypto.randomUUID()`.
2. Open the user's browser to `{httpBase}/auth/login?provider={provider}&login_nonce={nonce}` using platform-specific commands (`open` on macOS, `xdg-open` on Linux, `cmd /c start` on Windows).
3. Poll `GET {httpBase}/auth/token-poll?nonce={nonce}` every 2 seconds (up to 60 attempts).
4. On `200`, extract the session token. On `202`, keep polling. On failure, fall back to guest.
5. Fetch characters, allow selection or creation, then exchange the session token for a short-lived WebSocket ticket via `GET /auth/ws-ticket`.

The nonce ties the browser session to the terminal instance without exposing the token in the URL bar.

### Character Creation

If the user has no characters (or chooses to create one), the wizard prompts for a name and a class (from `CHARACTER_CLASSES` in `@muddown/shared`), then calls `POST /auth/create-character`.

## Client Modes

The terminal client operates in two modes, tracked by a `mode` variable:

### Game Mode (`mode = "game"`)

Active while a WebSocket connection is open. Input is sent to the server as commands. Client-side commands (`/inventory`, `legend`, `quit`) are intercepted before sending. In `numbered` link mode, numeric input activates the corresponding link shortcut.

### Shell Mode (`mode = "shell"`)

Entered when the connection closes without auto-reconnect (e.g., after `quit`, or if max reconnect attempts are exhausted). The prompt changes to `muddown> `. Shell commands (`games`, `connect`, `reconnect`, `help`, `version`, `clear`, `quit`) are handled locally. If a session token exists, `reconnect` automatically fetches a fresh ws-ticket before connecting.
