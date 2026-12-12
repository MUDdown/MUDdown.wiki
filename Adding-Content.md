# Adding Content

This guide covers how to add rooms, items, and NPCs to the MUDdown world. All game content lives in `packages/server/world/`.

## Adding a Room

Room files are Markdown with YAML frontmatter, located in `packages/server/world/<region>/<room-id>.md`.

### Structure

```markdown
---
id: my-room
region: northkeep
lighting: bright
connections:
  north: target-room-id
  south: other-room-id
items:
  - item-id-1
  - item-id-2
---
:::room{id="my-room" region="northkeep" lighting="bright"}
# My Room Title

Narrative description of the room. Write 2-3 sentences describing what the player sees, hears, and feels.

## Exits
- [North](go:north) — A path leads north toward the gate.
- [South](go:south) — The road continues south.

## Present
- A [town crier](npc:crier) stands near the fountain.

## Items
- A [rusty key](item:rusty-key) lies in the dust.
:::
```

### Rules

1. **`id` must match** — The `id` in frontmatter and in `:::room{id="..."}` must be identical
2. **Bidirectional exits** — If room A connects north to room B, room B **must** connect south to room A. The `world-integrity.test.ts` enforces this.
3. **Items in frontmatter** — List item IDs in the YAML `items:` array for the runtime loader. The `## Items` section is the display template.
4. **Region folder** — Place the file in the matching region directory
5. **Valid lighting** — Use: `bright`, `warm`, `overcast`, `ethereal`, `dim`, or `dark`
6. **One line per paragraph** — Write each paragraph on one source line, with a blank line between paragraphs. Every newline is a line break in the Markdown Text dialect, and `world-integrity.test.ts` fails a hard-wrapped paragraph.

### Frontmatter Fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `id` | Yes | string | Unique room identifier (kebab-case) |
| `region` | Yes | string | Region name matching the folder |
| `lighting` | Yes | string | Lighting level |
| `connections` | Yes | object | Direction → target room ID |
| `items` | No | string[] | Item IDs available in the room |

---

## Adding an Item

Item definitions are JSON files in `packages/server/world/items/<item-id>.json`.

### Basic Item

```json
{
  "id": "silver-coin",
  "name": "Silver Coin",
  "description": "A tarnished silver coin stamped with the seal of Northkeep.",
  "weight": 0.1,
  "rarity": "common",
  "fixed": false
}
```

### Equippable Item

Add `"equippable": true` and `"slot"`:

```json
{
  "id": "shortsword",
  "name": "Dull Shortsword",
  "description": "A short blade with a worn leather grip. Better than nothing.",
  "weight": 1.5,
  "rarity": "common",
  "fixed": false,
  "equippable": true,
  "slot": "weapon"
}
```

Slots: `weapon`, `armor`, `accessory`

### Usable Item

Add `"usable": true` and `"useEffect"`:

```json
{
  "id": "bread",
  "name": "Loaf of Bread",
  "description": "A warm, crusty loaf from Marta's bakery.",
  "weight": 0.5,
  "rarity": "common",
  "fixed": false,
  "usable": true,
  "useEffect": "eat"
}
```

Use effects: `eat`, `light`, `read`, `bless`, `fish`, `look-through`

### Fixed Item

Set `"fixed": true` for items that can't be picked up:

```json
{
  "id": "notice-board",
  "name": "Notice Board",
  "description": "A weathered board covered in pinned notices and proclamations.",
  "weight": 50.0,
  "rarity": "common",
  "fixed": true,
  "usable": true,
  "useEffect": "read"
}
```

### Item Fields

| Field | Required | Type | Description |
|-------|----------|------|-------------|
| `id` | Yes | string | Unique ID (kebab-case), matches filename |
| `name` | Yes | string | Display name |
| `description` | Yes | string | Examination text |
| `weight` | Yes | number | Weight in arbitrary units |
| `rarity` | Yes | string | `common`, `uncommon`, `rare`, `legendary` |
| `fixed` | Yes | boolean | If true, can't be picked up |
| `equippable` | No | boolean | If true, can be equipped |
| `slot` | Equippable only | string | `weapon`, `armor`, `accessory` |
| `usable` | No | boolean | If true, can be used |
| `useEffect` | Usable only | string | Effect type |

### Adding a Combine Recipe

Edit `packages/server/world/recipes.json`:

```json
[
  {
    "item1": "crowbar",
    "item2": "locked-chest",
    "result": "gold-ring",
    "description": "You wedge the crowbar under the chest lid and snap the lock."
  }
]
```

Remember to add the result item as its own JSON file.

---

## Adding an NPC

NPC definitions are JSON files in `packages/server/world/npcs/<npc-id>.json`.

### Basic NPC with Static Dialogue

```json
{
  "id": "crier",
  "name": "Town Crier",
  "description": "A stout man in a feathered cap with a brass bell.",
  "location": "town-square",
  "dialogue": {
    "root": {
      "text": "Hear ye, hear ye! Welcome to Northkeep!",
      "options": [
        { "label": "What news?", "next": "news" },
        { "label": "Farewell", "next": null }
      ]
    },
    "news": {
      "text": "Strange lights have been seen near the old ruins to the north...",
      "options": [
        { "label": "Tell me more", "next": "ruins" },
        { "label": "Farewell", "next": null }
      ]
    }
  }
}
```

### NPC with Combat Stats

```json
{
  "id": "wolf",
  "name": "Grey Wolf",
  "description": "A large grey wolf with yellow eyes.",
  "location": "deep-forest",
  "combat": {
    "hp": 12,
    "maxHp": 12,
    "ac": 13,
    "attack": 4,
    "damage": "1d6"
  },
  "dialogue": { ... }
}
```

### NPC with LLM-Enhanced Dialogue

Add a `"backstory"` field — the LLM uses this to generate dynamic responses:

```json
{
  "id": "priestess",
  "name": "Priestess Sera",
  "description": "A serene woman in silver-white robes.",
  "location": "temple",
  "backstory": "Sera has served the Temple of the Silver Moon for twenty years...",
  "dialogue": { ... }
}
```

### Lifecycle Hooks

NPCs can have `onCreate`, `onReset`, and `onContact` hooks defined in `packages/server/src/hooks.ts`. The `onContact` hook fires when a player enters the NPC's room.

---

## Testing Your Content

After adding content, run the world integrity tests:

```bash
cd packages/server && npx vitest run tests/world-integrity.test.ts
```

This validates:
- All room exit connections are bidirectional
- All item references in rooms point to valid item definitions
- All NPC locations point to valid rooms
- Room IDs match between frontmatter and container block attributes

Run the full test suite before committing:

```bash
npm run test:all
```
