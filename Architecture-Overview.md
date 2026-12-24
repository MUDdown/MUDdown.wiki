# Architecture Overview

MUDdown is a **Turborepo monorepo** with npm workspaces. All code is TypeScript (ES2022, strict mode, bundler module resolution).

## Package Map

```
MUDdown/
├── packages/
│   ├── spec/       — MUDdown specification (Markdown, no build)
│   ├── shared/     — TypeScript types: wire protocol, blocks, items, NPCs
│   ├── parser/     — MUDdown parser (blocks, attributes, sections, links)
│   ├── server/     — WebSocket game server (Node.js + ws, port 3300)
│   ├── telnet/     — Telnet client protocol and terminal text (no DOM)
│   ├── client/     — Framework-agnostic client library
│   ├── mcp/        — Model Context Protocol bridge
│   ├── harness/    — End-to-end test harness (private server launcher, muddown-harness CLI)
│   ├── e2e/        — End-to-end suites (protocol tests, Playwright browser tests)
│   ├── bridge/     — TLS telnet bridge (proxy to WebSocket game server)
│   └── discord-bridge/ — Discord bot bridge (play through DMs, embeds and buttons)
├── apps/
│   ├── website/    — Astro site: landing, spec, login, play client
│   ├── mobile/     — Expo React Native app (iOS/Android)
│   ├── desktop/    — Tauri v2 desktop app (macOS, Windows, Linux)
│   └── terminal/   — Node.js CLI client (ANSI output, readline)
└── turbo.json      — Build orchestration
```

## Dependency Graph

```
server         ──→  parser, shared
parser         ──→  shared
telnet         ──→  shared
client         ──→  telnet, shared
mcp            ──→  shared
bridge         ──→  client, shared
discord-bridge ──→  client, parser, shared
mobile         ──→  client, shared
desktop        ──→  client, shared
terminal       ──→  client, shared
harness        ──→  server, parser, shared
e2e            ──→  client, harness, server, parser, shared, website
website        ──→  client, spec (reads the spec's Markdown at build time)
```

## Packages

### `packages/spec`
The MUDdown specification document (v0.3.0-draft). Pure Markdown, no build step. Defines container blocks, link schemes, wire protocol, ARIA roles, and conformance levels.

### `packages/shared`
Shared TypeScript types used across all packages:
- `ServerMessage`, `ClientMessage` — wire protocol envelopes
- `BlockType`, `LinkScheme` — MUDdown structural types
- `ItemDefinition` — discriminated union (equippable/usable/base variants)
- `NpcDefinition`, `CombineRecipe` — game entity types
- `CharacterClass`, `CLASS_STATS` — player class definitions
- `EquipSlot` — weapon, armor, accessory

### `packages/parser`
Parses MUDdown markup into structured data:
- `parseBlocks()` — extract container blocks with attributes
- `parseAttributes()` — parse key=value pairs
- `extractLinks()` — find game links with scheme/target/display
- `parseSections()` — split content by H2 headings
- `parse()` — full document parser (frontmatter + blocks)
- `LineReader` — reads Markdown lines one at a time, by the line rules of the Markdown Text dialect
- `parseInline()` — reads a line's inline markup (emphasis, code spans, links) into text and spans

### `packages/server`
The game server (Node.js + `ws` on port 3300):
- Player session management and command handling
- World loader (rooms, items, NPCs, recipes from files)
- Combat system, NPC dialogue, item interactions
- GitHub/Google/Microsoft/Discord OAuth2 authentication
- SQLite persistence (players, world state, auth sessions)
- LLM integration (Vercel AI SDK + Claude) for NPC dialogue, hints, room descriptions, lore RAG
- Entity lifecycle hooks (onCreate, onReset, onContact)
- Rate limiting (token bucket per session)

### `packages/telnet`
Telnet client protocol and terminal text for playing telnet games from the browser. Pure TypeScript with no DOM, in five stages:
- Telnet parser and option negotiator (`TelnetParser`, `Negotiator`)
- Decoder — bytes to text in the negotiated encoding, tolerant of bad bytes
- ANSI/SGR colour codes and OSC 8 links (`AnsiParser`) — styled text runs, with a checked [link record](Wire-Protocol#link-records) for each link the client can make
- Line assembler (`LineAssembler`) — runs to lines and prompts
- Markdown tracker (`MarkdownTracker`) — follows OSC 67 sequences to tell which lines belong to a Markdown message. The negotiator reports the NEW-ENVIRON user variable `MARKDOWN`, so a game knows the client reads them

The negotiator also reports the fifteen `OSC_HYPERLINKS*` user variables of the OSC 8 standard: `1` for each link feature the client supports, `0` for the rest. When the player turns links off or on, it sends the new values of the ones the game asked about with `INFO`. `/connect` supports all of them except `OSC_HYPERLINKS_GMCP`.

`TelnetClient` chains the stages. See the `telnet-client` skill in the repo for the rules on untrusted game output.

### `packages/client`
Framework-agnostic client library:
- `MUDdownConnection` — WebSocket connection with auto-reconnect, `onDisplaced` event for last-in-wins session policy
- `renderMuddown()` — MUDdown-to-HTML renderer
- `renderTerminal()` — MUDdown-to-ANSI renderer (themed, width-aware, with link modes)
- `CommandHistory` — input history with up/down navigation
- `resolveGameLink()` — click handler for game links
- Inventory, hints, and link state management
- `TelnetSession` — browser WebSocket to a telnet game (through a relay), which turns plain game output into `terminal` messages and a game's Markdown messages into `narrative` and `update` messages (see [Wire Protocol → Terminal Messages](Wire-Protocol#terminal-messages))
- `renderTextRuns()` — text-run-to-HTML renderer for terminal messages; escapes every run
- `TelnetMessageBuilder` — turns a telnet client's events into the session messages `TelnetSession` emits
- `MarkdownDrawer` / `renderMarkdownMessage()` — draw Markdown Text lines as HTML, with links made by a link policy; `renderMarkdownMessage()` draws one whole message and drops its container fence lines
- `LinkEngine` — decides what a telnet game's links do: activation, menus, selections, look and timed visibility. It has no DOM; on `/connect`, `apps/website/src/lib/connect-links.ts` draws its results
- `MarkdownTranscript` — keeps the reader and drawer for a telnet game's Markdown message across its parts, and each message's task count for updates

### `packages/mcp`
Model Context Protocol bridge. Exposes 16 structured tools (look, go, examine, get, drop, inventory, equip, unequip, use, talk, attack, say, combine, lore, available_actions, game_command) and 5 read-only resources so AI agents can play the game through typed MCP interfaces. See [MCP Integration](MCP-Integration) for the full tool reference.

### `packages/harness`
End-to-end test harness (private package). Launches a private game server, drives ack-driven sessions, and watches server stderr for errors. Also provides the stub telnet game (`startTelnetStub`) and the `muddown-harness` CLI, including `muddown-harness relay` for pointing `/connect` at a real telnet game locally and `muddown-harness stub --script links` for a demonstration room with every kind of link.

### `packages/e2e`
End-to-end suites (private package). Protocol tests run against a private server on a fixture world (`test:e2e`); Playwright tests cover `/play` and `/connect` in a browser (`test:browser`).

### `packages/bridge`
TLS telnet bridge on port 2323. Proxies telnet clients to the WebSocket game server and renders MUDdown as ANSI text, with OSC 8 hyperlinks when the client supports them. See [Telnet Bridge](Telnet-Bridge).

### `packages/discord-bridge`
Discord bot bridge. Lets Discord users play through DMs, rendering MUDdown as embeds and buttons (no ANSI or OSC 8). See [Discord Bridge](Discord-Bridge).

### `apps/website`
Astro 7 static site:
- Landing page, features showcase, specification docs
- Login page (OAuth flows)
- Play page (full web MUD client with WebSocket connection)
- Connect page (`/connect`, a client for telnet games, with colours, Markdown messages and OSC 8 links)
- Privacy policy, licenses, games directory

### `apps/mobile`
Expo React Native app for iOS and Android. Consumes `@muddown/client` for rendering and connection. Includes character creation, inventory, and OAuth login via bearer tokens and `expo-secure-store`. See [Mobile Client](Mobile-Client) for architecture details.

### `apps/desktop`
Tauri v2 desktop app for macOS, Windows, and Linux. Rust backend provides native menu bar, system tray, OS notifications, and window state persistence. The webview frontend consumes `@muddown/client` for game rendering and connection. Features auto-updater with Ed25519 signature verification and GitHub Actions CI for cross-platform builds (.dmg, .msi, .AppImage/.deb). See [Desktop Client](Desktop-Client) for full details on architecture, CI, and updater configuration.

### `apps/terminal`
Node.js CLI client for playing MUDdown from the terminal. Renders MUDdown markup as ANSI-styled text using `renderTerminal()` from `@muddown/client`. Features readline input with command history, three link rendering modes (OSC 8 hyperlinks, numbered shortcuts, plain text), auto-reconnect, and inventory display. See [Terminal Client](Terminal-Client) for architecture and renderer API details.

## Build Commands

```bash
npm install                                       # Install all dependencies
npx turbo run build                               # Build everything
npx turbo run build --filter=@muddown/server...   # Build server + deps only
npx turbo run test                                # Run unit tests
npm run test:all                                  # Run unit, end-to-end and browser suites
```

## Test Suites

Unit tests use vitest. Run `npx turbo run test` for all of them, or `npx vitest run` inside a package. `npm run test:all` also runs the end-to-end suites in `packages/e2e`: protocol tests against a private server on a fixture world (`test:e2e`) and Playwright tests on `/play` and `/connect` (`test:browser`). The harness also provides a stub telnet game (`startTelnetStub`) for the telnet session tests, and `muddown-harness relay` to point the `/connect` page at a real telnet game locally.
