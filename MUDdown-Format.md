# MUDdown Format

MUDdown is an extended Markdown format designed for game output. The full specification lives in [`packages/spec/SPECIFICATION.md`](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md).

## Container Blocks

Container blocks use `:::` fences with a type and optional attributes:

```markdown
:::room{id="town-square" region="northkeep" lighting="bright"}
# Town Square

A bustling plaza at the heart of Northkeep.

## Exits
- [North](go:north) — The Iron Gate

## Present
- A [town crier](npc:crier) announces the day's news.
:::
```

### Block Types

| Type | Purpose | ARIA Role | ARIA Live |
|------|---------|-----------|-----------|
| `room` | Room description + exits/items/NPCs | `role="main"` | — |
| `system` | Server messages, alerts, help | `role="alert"` | — |
| `combat` | Combat round transcript | `role="log"` | `aria-live="polite"` |
| `dialogue` | NPC dialogue with response options | `role="group"` | `aria-label="NPC dialogue"` |
| `npc` | NPC description block | — | — |
| `item` | Item description block | — | — |
| `map` | ASCII map | — | — |
| `player` | Player state block | — | — |

### Attributes

Attributes follow the type name in `key="value"` pairs:

```
:::room{id="town-square" region="northkeep" lighting="bright" visited=true}
```

Supported value types: strings (quoted), numbers, booleans (`true`/`false`).

### System Block Scope

The `system` block accepts an optional `scope` attribute that tells multi-user transports (Discord bridge, IRC bridge, telnet bridge) where the message belongs:

| Scope | Meaning | Examples |
|-------|---------|----------|
| `player` *(default)* | Single recipient — must not leak to a shared channel | welcome, inventory, who, help, hint, errors |
| `world` | Broadcast-eligible — safe to share publicly | server boot/reboot, scheduled downtime, public events |

```markdown
:::system{type="shutdown" scope="world"}
**Server**: shutting down. Reconnect in a moment.
:::
```

Rules (per [spec §3.6](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#36-system-block)):

- A block with `scope="world"` MUST be safe to share publicly. Per-player gameplay state MUST NOT use it.
- Multi-user transports MUST publish only `scope="world"` to a shared channel by default; per-player blocks require explicit per-channel opt-in.
- Unknown scope values fall back to `player`.

### Extension Blocks

Custom block types use the `x-` prefix: `:::x-custom{...}`. These are ignored by clients that don't recognize them.

---

## Sections

Room blocks are divided into sections by H2 headings:

| Section | Purpose |
|---------|---------|
| *(before first H2)* | Narrative description |
| `## Exits` | Available exits with `go:` links |
| `## Present` | NPCs in the room with `npc:` links |
| `## Items` | Items on the ground with `item:` links |

---

## Interactive Links

Standard Markdown link syntax with special schemes:

```markdown
[North](go:north)
[Attack the wolf](<cmd:attack wolf>)
[rusty key](item:rusty-key)
[town crier](npc:crier)
[@Tharion](player:some-uuid)
[combat help](help:combat)
[MUDdown](url:https://muddown.com)
```

A link target ends at the first space. A target that holds a space, or whose parentheses do not balance, must be written between angle brackets, as in `[Attack the wolf](<cmd:attack wolf>)`. A target whose parentheses balance should be. See [spec §4](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#4-interactive-links).

MUDdown's Markdown is the Markdown Text dialect (CommonMark with GitHub Flavored Markdown tables, strikethrough and task lists), read one line at a time. A pinned copy of the standard lives in [`packages/spec/standards/markdown-text/`](https://github.com/MUDdown/MUDdown/tree/main/packages/spec/standards/markdown-text).

See [Wire Protocol — Link Schemes](Wire-Protocol#interactive-link-schemes) for client handling.

---

## Player Mentions

```markdown
[@PlayerName](player:session-id)
```

The `@` prefix in display text indicates a player mention.

---

## YAML Frontmatter

Room files include YAML frontmatter for the world loader:

```yaml
---
id: town-square
region: northkeep
lighting: bright
connections:
  north: iron-gate
  south: docks
items:
  - notice-board
  - silver-coin
---
```

Wire protocol messages can also include frontmatter for metadata (message type, server info, timestamps), though the JSON envelope is the primary transport.

---

## Conformance Levels

The spec defines three conformance tiers:

| Level | Description |
|-------|-------------|
| **Text** | Plain Markdown rendering — no interactive links, no container block styling |
| **Interactive** | Clickable game links, styled container blocks |
| **Full** | Complete implementation: all link schemes, ARIA roles, inventory UI, combat blocks |

A plain Markdown viewer is a valid Text-level client.

---

## Accessibility

MUDdown is designed screenreader-first. Container blocks map to ARIA roles so assistive technology can announce rooms, alerts, combat, and dialogue appropriately. See the block types table above for role assignments.
