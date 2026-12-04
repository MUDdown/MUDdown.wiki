# MCP Integration

MUDdown includes a **Model Context Protocol (MCP)** bridge (`packages/mcp/`) that allows AI agents to play the game through structured tool calls. An AI agent can explore rooms, fight NPCs, manage inventory, talk to characters, and ask lore questions — all through typed MCP tool interfaces.

## Overview

The MCP bridge connects to the game server over WebSocket (the same protocol as all other clients) and exposes the game as MCP **resources** (read-only state) and **tools** (actions).

```
AI Agent (Claude, etc.)
    │
    ▼
MCP Client (stdio transport)
    │
    ▼
muddown-mcp bridge
    │ WebSocket
    ▼
MUDdown Game Server
```

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `MUDDOWN_SERVER_URL` | `ws://localhost:3300` | Game server WebSocket URL |

## Resources (5)

Resources provide read-only access to current game state:

| Resource | URI | Description |
|----------|-----|-------------|
| Current Room | `muddown://room/current` | The player's current room as MUDdown markup |
| Inventory | `muddown://player/inventory` | Carried items and equipped gear |
| Player Stats | `muddown://player/stats` | HP, class, XP, equipment (JSON) |
| World Map | `muddown://world/map` | Discovered rooms and their exits (JSON) |
| Help | `muddown://help/commands` | Game command reference |

## Tools (16)

Tools let the agent take actions in the game:

### Movement & Observation

| Tool | Input | Description |
|------|-------|-------------|
| `look` | — | Look around the current room |
| `go` | `{ direction }` | Move in a direction (north, south, east, west, up, down) |
| `examine` | `{ target }` | Examine an item, NPC, or object in detail |
| `available_actions` | — | Structured summary: exits, NPCs, items, inventory |

### Inventory & Equipment

| Tool | Input | Description |
|------|-------|-------------|
| `get` | `{ item }` | Pick up an item from the room |
| `drop` | `{ item }` | Drop an item from inventory |
| `inventory` | — | Check inventory and equipment |
| `equip` | `{ item }` | Equip a weapon, armor, or accessory |
| `unequip` | `{ slot }` | Unequip from a slot (`weapon`, `armor`, `accessory`) |
| `use` | `{ item, target? }` | Use an item (eat, read, light, etc.) |
| `combine` | `{ item1, item2 }` | Combine two items into something new |

### Social & Combat

| Tool | Input | Description |
|------|-------|-------------|
| `talk` | `{ npc, message? }` | Talk to an NPC (optional freeform message for LLM dialogue) |
| `attack` | `{ target }` | Attack an NPC (initiates combat) |
| `say` | `{ message }` | Say something aloud in the room |
| `lore` | `{ question }` | Ask about game world lore (Retrieval-Augmented Generation) |

### Fallback

| Tool | Input | Description |
|------|-------|-------------|
| `game_command` | `{ command }` | Execute any raw command string |

## How It Works

1. On startup, the bridge connects to the game server via WebSocket
2. It sends `look` and `help` to prefetch initial state
3. The MCP server starts on stdio, waiting for tool calls
4. Each tool call translates to a game command sent over WebSocket
5. The bridge parses server responses ([MUDdown markup](MUDdown-Format) — the server's structured Markdown format for rooms, events, and game output) and updates cached state
6. Resources reflect the latest game state

### State Tracking

The bridge maintains local state extracted from server messages:

- `currentRoomId` / `currentRegion` — from room block metadata
- `inventoryState` — items and equipment from inventory messages
- `worldMap` — rooms discovered during exploration (exits, directions)

Parsing helpers (`parseNpcsFromRoom()`, `parseItemsFromRoom()`, `parseExitsFromRoom()`) extract structured data from MUDdown room blocks.

## Build & Usage

```bash
# Build
npx turbo run build --filter=@muddown/mcp...

# Run standalone (connects to local server)
cd packages/mcp && node dist/index.js

# Or configure as an MCP server in your AI tool
# (stdio transport — the bridge reads/writes JSON-RPC on stdin/stdout)
```

### Claude Desktop Configuration

To use with Claude Desktop, add to your MCP settings:

```json
{
  "mcpServers": {
    "muddown": {
      "command": "node",
      "args": ["/path/to/MUDdown/packages/mcp/dist/index.js"],
      "env": {
        "MUDDOWN_SERVER_URL": "ws://localhost:3300"
      }
    }
  }
}
```

## Tests

37 tests covering tool registration, input schemas and validation, command dispatch, state parsing, and edge cases:

```bash
cd packages/mcp && npm test
```
