# LLM Integration

MUDdown uses the **Vercel AI SDK** with **Claude** (Anthropic) to power several AI features. All LLM features are optional — the game works fully without an API key.

## Configuration

| Env Variable | Default | Description |
|-------------|---------|-------------|
| `ANTHROPIC_API_KEY` | — | Anthropic API key (required to enable LLM features) |
| `LLM_PROVIDER` | auto-detect | `"anthropic"` or `"none"` |
| `LLM_MODEL` | `claude-haiku-4-5-20251001` | Model to use |

When no API key is set, all LLM features gracefully fall back to static content.

## Features

### 1. Dynamic Room Descriptions

When a player enters a room, the server sends the static room description immediately, then (if LLM is configured) generates a brief **second-person atmospheric impression** and sends it as a separate `type: "narrative"` blockquote.

**How it works:**
- System prompt instructs Claude to write 1-2 sentences using "you" perspective
- Player name is never included — only "you" / "your"
- Context includes room description, lighting, player class, HP, equipment
- Exits are intentionally excluded from the prompt (they're in the static room)
- A 6-second timeout ensures the player never waits
- A stale-room guard checks `session.currentRoom === roomId` before sending

**Example output:**
> The cool air of the gate settles against your skin as torchlight flickers across the worn stone walls.

### 2. NPC Dialogue

NPCs with a `backstory` field in their JSON definition get AI-enhanced dialogue. Instead of fixed dialogue trees, Claude generates contextual responses based on:
- The NPC's backstory and personality
- The player's class, equipment, and current state
- The conversation history

NPCs without backstories use static dialogue trees.

### 3. Hints

The `hint` command generates context-aware suggestions using:
- Current room and available exits
- Player's inventory and equipment
- Nearby NPCs and items
- Recent actions

### 4. Lore RAG

The `lore` / `ask` command uses an in-memory **TF-IDF vector store** built from:
- Room descriptions
- Item descriptions
- NPC backstories
- Help text

Player questions are embedded and matched against the store using cosine similarity. The top results are sent as context to Claude for a natural-language answer.

## Architecture

```
Player command
    │
    ▼
Server checks isLlmConfigured()
    │
    ├── No  → Use static fallback
    │
    └── Yes → Build context + system prompt
              │
              ▼
         generateObject() / generateText()
         (Vercel AI SDK → Anthropic API)
              │
              ▼
         Sanitize output (neutralize :::, links, headings)
              │
              ▼
         Send to player as narrative/dialogue/system message
```

## Sanitization

All LLM output is **sanitized** before delivery to prevent injection:
- `:::` sequences are prefixed with zero-width spaces (prevents fake container blocks)
- Scheme links like `](item:...)` are broken (prevents fake interactive links)
- Leading `#` headings are neutralized (prevents fake section headers)
- Newlines are collapsed to spaces (for single-line outputs)

This is handled by `sanitizeRoomDescription()` in `packages/server/src/helpers.ts`. The `buildNarrativeImpression()` helper in the same file wraps the sanitized text in a blockquote format (prefixing each line with `> `) for delivery as a `type: "narrative"` message.

## Adding LLM to an NPC

1. Add a `"backstory"` field to the NPC's JSON file in `packages/server/world/npcs/`
2. The backstory should describe the NPC's history, personality, knowledge, and speech patterns
3. The server automatically detects the backstory and uses LLM dialogue when available

## Testing

LLM tests mock the `generateObject` call and validate:
- System prompt content (second person, no player name, formatting rules)
- User message content (room name, perspective, requirements)
- Timeout behavior (returns null after 6 seconds)
- Error handling (schema validation failures, API errors)
- Sanitization of generated text

Run LLM tests:
```bash
cd packages/server && npx vitest run tests/llm.test.ts
```
