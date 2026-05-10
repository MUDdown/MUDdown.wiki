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
| `meta` | object? | Optional metadata (room_id, region, inventoryState, etc.) |

### Message Types

| Type | Purpose | When Sent |
|------|---------|-----------|
| `room` | Room description | Player enters a room or types `look` |
| `narrative` | Atmospheric text | LLM-generated impressions, item examination, ambient events |
| `system` | Server notifications | Help, inventory, who list, errors, welcome messages |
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

## Rate Limiting

The server uses a **token bucket** rate limiter per session:

| Parameter | Default | Env Variable |
|-----------|---------|-------------|
| Burst capacity | 20 | `RATE_LIMIT_BURST` |
| Refill rate | 5/sec | `RATE_LIMIT_REFILL` |

When the bucket is empty, commands are rejected with a system message until tokens refill.
