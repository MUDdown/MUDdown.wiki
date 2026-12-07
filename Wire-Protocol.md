# Wire Protocol

All communication between client and server uses **JSON envelopes** over WebSocket.

## Server → Client Messages

Every server message has this structure:

```json
{
  "v": 1,
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "room",
  "timestamp": "2026-04-10T12:00:00.000Z",
  "muddown": ":::room{id=\"town-square\"}\n# Town Square\n...\n:::",
  "meta": { "room_id": "town-square", "region": "northkeep" }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `v` | `1` | Protocol version (always 1) |
| `id` | string | UUID, unique per message |
| `type` | string | Message category |
| `timestamp` | string | ISO 8601 timestamp |
| `muddown` | string | MUDdown markup content |
| `meta` | object? | Optional metadata (room_id, region, inventoryState, commandId, commandDone, ready, etc.). Clients must ignore keys they don't recognise |

### Message Types

| Type | Purpose | When Sent |
|------|---------|-----------|
| `room` | Room description | Player enters a room or types `look` |
| `narrative` | Atmospheric text | LLM-generated impressions, item examination, ambient events |
| `system` | Server notifications | Help, inventory, who list, errors, welcome messages, command acknowledgements |
| `combat` | Combat update | Each round of combat |
| `dialogue` | NPC conversation | When talking to an NPC |

### System Message Subtypes

System messages wrap content in `:::system{type="..."}...:::`:

| Subtype | Purpose |
|---------|---------|
| `welcome` | Connection greeting |
| `notification` | General server message |
| `inventory` | Inventory display |
| `who` | Online player list |
| `help` | Help text |
| `error` | Error message |
| `shutdown` | World-scope server-shutdown notice |

### System Message Audience (`scope`)

The system block also carries an optional `scope` attribute that tells multi-user transports where the message belongs:

| Scope | Meaning |
|-------|---------|
| `player` *(default)* | Single recipient — must not leak to a shared channel |
| `world` | Broadcast-eligible — safe to share publicly |

```markdown
:::system{type="shutdown" scope="world"}
**Server**: shutting down. Reconnect in a moment.
:::
```

Multi-user transports (Discord bridge, IRC bridge) MUST publish only `scope="world"` to a shared channel by default; per-player scope requires explicit per-channel opt-in. Unknown values fall back to `player`. See [MUDdown Format → System Block Scope](MUDdown-Format#system-block-scope) and [spec §3.6](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#36-system-block).

### Terminal Messages

A `terminal` message carries output from a telnet game. It is built by the client (`TelnetSession`, from the game's bytes) and is **never sent by a MUDdown server**.

```json
{
  "v": 1,
  "id": "550e8400-e29b-41d4-a716-446655440002",
  "type": "terminal",
  "timestamp": "2026-12-06T12:00:00.000Z",
  "muddown": "```\nHello\n```",
  "meta": {
    "terminal": {
      "lines": [[{ "text": "Hello", "style": { "bold": true, "fg": { "kind": "palette", "index": 1 } } }]],
      "prompt": true,
      "replaces": "550e8400-e29b-41d4-a716-446655440001"
    }
  }
}
```

| `meta.terminal` field | Type | Description |
|-----------------------|------|-------------|
| `lines` | `TextRun[][]` | Lines, each a list of text runs |
| `prompt` | `true`? | The message is a single line with no line end yet (a prompt) |
| `replaces` | string? | `id` of the prompt message this one supersedes |

Types, from `@muddown/shared`:

- `TextRun` — `{ text: string; style?: TextStyle }`
- `TextStyle` — optional `fg` and `bg` (`Color`), plus the flags `bold`, `faint`, `italic`, `underline`, `strike`, `overline`, `inverse` (each `true` when set)
- `Color` — `{ kind: "palette"; index }` (0–255) or `{ kind: "rgb"; r; g; b }`

The `muddown` field is only a plain-text fallback: the same text in a fenced code block. Renderers must use `meta.terminal` and must never parse a terminal message's text as MUDdown, because everything a game sends is untrusted. `TerminalMessage` and `SessionMessage` (`ServerMessage | TerminalMessage`) are not yet in `SPECIFICATION.md`.

### Endpoints

A MUDdown server exposes its WebSocket protocol on its HTTP listener. The reference server at `packages/server` provides two paths:

| Path | Direction | Auth | Purpose |
|------|-----------|------|---------|
| `/` (with `?ticket=…` for authenticated play) | Both | Single-use ticket | Authenticated gameplay channel — full client/server message set above. |
| `/feed` | Server → client only | None (read-only) | Optional public feed. Emits only `:::system{scope="world"}` envelopes. Inbound data frames from a `/feed` client are a protocol violation; the server closes such connections with code `1003` (Unsupported Data). |

`/feed` is unauthenticated by design (everything it emits is already broadcast-eligible) and is rate-limited by per-IP and global concurrent-connection caps tunable via `FEED_CAP_PER_IP`, `FEED_CAP_TOTAL`, `FEED_PING_MS`, and `FEED_TRUST_PROXY`. See [spec §6.3](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#63-endpoints) for the contract and [Deployment Guide → Feed Endpoint](Deployment-Guide#feed-endpoint) for operator tunables.

---

## Client → Server Messages

```json
{
  "v": 1,
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "type": "command",
  "timestamp": "2026-04-10T12:00:01.000Z",
  "command": "go north"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `v` | `1` | Protocol version |
| `id` | string | UUID |
| `type` | string | `command`, `input`, or `ping` |
| `timestamp` | string | ISO 8601 |
| `command` | string? | The command string (for `command` and `input` types) |
| `args` | string[]? | Optional arguments |

### Client Message Types

| Type | Purpose |
|------|---------|
| `command` | Player-initiated command (e.g., `go north`, `talk crier`) |
| `input` | Response to a dialogue prompt or system prompt |
| `ping` | Keepalive signal |

---

## Interactive Link Schemes

MUDdown supports special link schemes for interactive elements. The client resolves these into actions or UI events.

| Scheme | Syntax | Action |
|--------|--------|--------|
| `go:` | `[North](go:north)` | Move in a direction |
| `cmd:` | `[Attack](cmd:attack guard)` | Execute any command |
| `item:` | `[rusty key](item:rusty-key)` | Examine an item |
| `npc:` | `[town crier](npc:crier)` | Examine or talk to an NPC |
| `player:` | `[@Tharion](player:uuid)` | Reference a player |
| `help:` | `[combat](help:combat)` | Open help topic |
| `url:` | `[wiki](url:https://...)` | Open external URL |

Clients should:
- `go:` → Send `go <direction>` command
- `cmd:` → Send the contained command
- `item:` → Send `examine <item-id>` command
- `npc:` → Send `examine <npc-id>` command
- `url:` → Open in browser (validate `https://` only)
- `help:` → Send `help <topic>` command

---

## Command Completion and Connection Readiness

The server tells a client when it has finished handling a command, and when the connect burst is over. See [SPECIFICATION.md §6.4](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#64-command-completion-and-connection-readiness).

### Command acknowledgement

When the handler for a `command` message returns, the server sends the client one `system` envelope with an empty `muddown` and:

| `meta` key | Type | Meaning |
|------------|------|---------|
| `commandId` | string | The `id` of the client message being acknowledged |
| `commandDone` | `true` | Every envelope the handler sent for that command came before this one |

```json
{ "v": 1, "id": "...", "type": "system", "timestamp": "...", "muddown": "", "meta": { "commandId": "c-42", "commandDone": true } }
```

- Output the handler awaits is sent before the acknowledgement. Later output (deferred narrative, timers, other players' actions) may arrive after it.
- No acknowledgement is sent for:
  - a command whose `id` is missing, empty, not a string, or longer than 128 characters (it is still handled)
  - a message dropped by [rate limiting](#rate-limiting)
  - a command that closes the connection (the close is the completion signal)
  - `input` and `ping` messages

### Connection readiness

The last envelope of the connect burst (welcome, room, inventory state) carries `meta.ready: true`. A client may wait for it before sending its first command. Later output may still arrive after it.

### Rendering rule

Clients must not render an envelope whose `muddown` is empty, so acknowledgements never show up as blank messages.

## Rate Limiting

The server uses a **token bucket** rate limiter per session:

| Parameter | Default | Env Variable |
|-----------|---------|-------------|
| Burst capacity | 20 | `RATE_LIMIT_BURST` |
| Refill rate | 5/sec | `RATE_LIMIT_REFILL` |

When the bucket is empty, commands are rejected with a system message until tokens refill.

---

## Session Lifecycle Close Codes

The server uses application-defined WebSocket close codes (4000–4999 range) to signal lifecycle reasons that clients must distinguish from transport-level disconnects:

| Code | Constant | Meaning | Client behavior |
|------|----------|---------|-----------------|
| `4001` | `WS_CLOSE_QUIT` | Player issued `quit`. | Do not auto-reconnect. |
| `4002` | `WS_CLOSE_DISPLACED` | A new connection authenticated as the same character; this session has been evicted. | Do not auto-reconnect. Surface a player-facing notice. |

Both constants are exported from `@muddown/shared`. Before closing with `4002` the server sends a single `:::system{type="notification" scope="player"}` block telling the player they were logged in from another location, then closes. Clients that auto-reconnect (web, desktop, mobile, terminal, telnet bridge, Discord bridge) suppress reconnection on either code so the displaced session does not ping-pong with the new one.

MUDdown's reference server implements **last-in wins** session policy: the new connection keeps its slot and the old one is closed. See [spec §6.3.3](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#633-session-lifecycle-close-codes) for the four-step concurrent-session contract.
