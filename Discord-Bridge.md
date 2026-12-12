# Discord Bridge

The Discord bridge (`packages/discord-bridge`) lets players play MUDdown through Discord DMs. A public channel or guild can host the entry slash commands, but actual gameplay runs in the bot DM session for each Discord user.

## Slash Commands

The bridge registers four slash commands at startup. When `MUDDOWN_DISCORD_GUILD_ID` is set, registration is guild-scoped (instant); when unset, it is global (subject to Discord's propagation delay).

| Command | Purpose |
|---------|---------|
| `/play` | Begin OAuth account-link, then character selection. Continues in DMs. |
| `/who` | Report the active session's character, websocket connection state, uptime, and time since last user activity (with an "(idle — eligible for eviction)" hint when activity is older than `IDLE_TIMEOUT_MS`). |
| `/switch` | Open the character picker again to change which character is active. |
| `/quit` | Close the gameplay session immediately. |

`/play` replies with an ephemeral acknowledgement and the rest of the flow runs in the bot DM channel. If the bot cannot DM the user (DMs disabled for the server), `/play` reports the failure and stops without leaving partial state.

## Session Flow

1. `/play` opens a DM with the OAuth login link (provider=`discord`, with a one-time `login_nonce`).
2. The bridge polls `/auth/token-poll?nonce=…` until the user completes the browser login (HTTP 200 → token; 202/429/5xx → keep polling; other 4xx → give up).
3. `/auth/me` and `/auth/characters` are fetched with the bearer token.
4. With one character: the bridge auto-activates it. With multiple: a Discord select-menu picker is sent in DM (timeout `PICKER_TIMEOUT_MS`, currently 5 minutes).
5. `/auth/select-character` is called, then `/auth/ws-ticket` returns a short-lived websocket ticket and the upstream MUDdown WebSocket connects.
6. DM text from the user is forwarded upstream as raw commands. Server envelopes are rendered as Discord embeds with action-row buttons and select menus for in-game links.
7. `/switch` re-opens the picker; `/quit` tears down the session.

There is one active gameplay session per Discord user — opening a new one closes the previous one cleanly.

## Rendered Output (Embeds, Buttons, Select Menus)

Server-emitted MUDdown is rendered to Discord components by `packages/discord-bridge/src/render.ts`:

- Container blocks (`:::room`, `:::system`, …) become embeds (title from the block heading; color hints by container type).
- Inline links such as `[north](go:north)`, `[a rusty key](item:rusty-key)`, `[town crier](npc:crier)` become buttons in an action row. The angle-bracket form, such as `[open chest](<cmd:open chest>)`, becomes a button too.
- Backslash-escaped characters in link labels (`\]`, `\[`, `\\`, …) are unescaped before rendering so authored Markdown displays literally.
- When more interactive links exist than fit in Discord's component budget (5 buttons per row × 5 rows, 25 select-menu options), the extra links are collapsed into a select menu and a `"More actions (showing N of M)"` annotation is appended so it is obvious the list was truncated.
- Button styles map by integer convention (1 Primary / 2 Secondary / 3 Success / 4 Danger). Link-style (5) buttons would require a URL instead of a `customId`, so any unexpected style falls back to Secondary with a console warning.

Each Discord interaction (button click or select-menu pick) is `deferUpdate()`-acknowledged; failures fall through to a single ephemeral follow-up so the player sees something and the original interaction is not left dangling.

## Activity Tracking and Idle Eviction

Each open session records `lastActivityAt` whenever the player produces inbound activity:

- A DM message that the bridge successfully forwards upstream.
- A button click or select-menu pick that the bridge successfully dispatches as a gameplay command.
- A non-gameplay user interaction on an existing session: `/who`, `/switch`, or a character-select dropdown pick. Slash commands that have no session yet (e.g. the initial `/play`) cannot refresh a timer that does not exist.

Server-pushed messages do **not** refresh the timer — activity must be user-originated so an AFK player whose game continues to push ambient updates still ages out.

A periodic sweep runs every `IDLE_CHECK_INTERVAL_MS` (60s). Sessions whose `lastActivityAt` is at least `IDLE_TIMEOUT_MS` old (30 minutes by default) are closed with a DM telling the player the session ended. Per-user errors during the sweep are isolated so one failing close cannot starve the rest of the batch. The sweep timer is `unref()`'d so it never keeps the Node.js process alive on its own.

## Reconnect and Delivery Policy

The upstream WebSocket uses `MUDdownConnection`'s built-in autoReconnect:

- On `onReconnecting`, the bridge fetches a fresh `/auth/ws-ticket` using the session's bearer token. Any failure (including a missing session) is logged and rethrown so the connection layer escalates to `onReconnectError` instead of silently retrying with a stale ticket.
- On `onReconnectError` or a non-reconnecting `onClose`, the session is closed with notification — the player gets a DM explaining the disconnect.
- On `onDisplaced` (server closed the upstream WebSocket with code `4002` because the same character logged in from another client), the bridge sends a single explanatory DM and calls `closeSession` so auto-reconnect is suppressed. The handler is a no-op when `isShuttingDown` is set so a graceful bridge restart does not double-message users.
- On a *reconnecting* `onClose`, the bridge sends one "Connection to MUDdown lost — attempting to reconnect..." DM, deduplicated per reconnect cycle by `ReconnectNotifier`. When the socket re-opens, a single "Reconnected to MUDdown" DM resolves the cycle. The initial connect produces no DM (no prior reconnecting marker exists).

DM delivery from the server has a small linear-backoff retry inside the bridge:

- Up to `GAMEPLAY_DELIVERY_RETRIES` attempts per envelope (currently 3).
- Backoff between attempts is `min(GAMEPLAY_DELIVERY_BACKOFF_MS × attempt, MAX_GAMEPLAY_DELIVERY_BACKOFF_MS)` (250 ms × n, capped at 5 s).
- `MAX_CONSECUTIVE_DELIVERY_FAILURES` (3) consecutive envelope failures for the same user terminate the session with a "your delivery channel appears unavailable" DM. A successful delivery resets the streak to zero.

## Configuration (Environment Variables)

For walkthrough on creating the Discord application, enabling intents, and generating the bot token, see [Discord Setup](Discord-Setup). For the operator-side `.env` workflow and systemd unit, see [Deployment Guide](Deployment-Guide#configuring-the-bridge).

| Variable | Required | Default | Description |
|----------|:--------:|:-------:|-------------|
| `MUDDOWN_DISCORD_BOT_TOKEN` | yes | — | Bot token from the Discord developer portal. **Treat as a credential** — rotate immediately if leaked. |
| `MUDDOWN_SERVER_URL` | yes | — | `ws://` or `wss://` URL of the upstream MUDdown game server. |
| `MUDDOWN_DISCORD_GUILD_ID` | no | _(unset)_ | Guild for guild-scoped slash-command registration during development. Omit for global registration. |
| `MUDDOWN_DISCORD_PUBLIC_BASE_URL` | no | _(derived)_ | Public HTTP base for browser-facing auth login links sent to users in DMs (e.g. `https://muddown.com`). Set this when the game server is bound to `localhost` and not reachable by players directly. When unset, the HTTP equivalent of `MUDDOWN_SERVER_URL` is used (which is usually wrong on a production host where `ws://localhost:3300` resolves to the server box, not the public domain). Trailing slash is stripped automatically. |
| `MUDDOWN_DISCORD_FEED_CHANNEL_ID` | no | _(unset)_ | Channel ID (Discord snowflake — 17–20 digits, no leading zero) for the public world-feed channel. When unset, the feed is disabled. See [Public Feed Channel](#public-feed-channel) below. |
| `MUDDOWN_DISCORD_IDLE_TIMEOUT_MS` | no | `1800000` | Inactivity threshold (ms) before an idle DM session is evicted. |
| `MUDDOWN_DISCORD_IDLE_CHECK_INTERVAL_MS` | no | `60000` | Idle sweep cadence (ms). |
| `MUDDOWN_DISCORD_DELIVERY_RETRIES` | no | `3` | Per-envelope retry attempts on transient DM failure. |
| `MUDDOWN_DISCORD_DELIVERY_BACKOFF_MS` | no | `250` | Linear-backoff base (ms) between retries (`backoff = base × attempt`). |
| `MUDDOWN_DISCORD_MAX_DELIVERY_BACKOFF_MS` | no | `5000` | Hard cap (ms) on per-attempt backoff. |
| `MUDDOWN_DISCORD_MAX_CONSECUTIVE_DELIVERY_FAILURES` | no | `3` | Consecutive envelope failures that terminate the session. |

`loadConfig` validates the URL scheme and parses each tunable as a positive integer; misconfiguration throws `DiscordBridgeConfigError` at startup rather than failing on the first DM.

## Public Feed Channel

The bridge can mirror world-scope server announcements (boot, scheduled reboot, shutdown, public events) into a single shared Discord channel, separate from the per-user DM gameplay flow. This is governed by the optional `MUDDOWN_DISCORD_FEED_CHANNEL_ID` env var.

- **Disabled by default.** Leave the variable unset to skip feed publishing.
- **Snowflake-validated.** The value must be 17–20 digits with no leading zero. Anything else fails fast at startup with `DiscordBridgeConfigError`.
- **Required bot permissions in the channel:** View Channel, Send Messages, Embed Links.
- **What gets published.** Only envelopes whose body opens with `:::system{... scope="world"}`. Per-player system blocks (welcome, inventory, who, help, hint, errors) are filtered out by the `isWorldScopeEnvelope()` detector and never reach the feed channel. This matches the multi-user-transport rule in [spec §3.6](https://github.com/MUDdown/MUDdown/blob/main/packages/spec/SPECIFICATION.md#36-system-block).
- **Server side.** The MUDdown server emits a `scope="world"` system block on `SIGTERM`/`SIGINT` shutdown via `broadcastWorld()`; additional lifecycle events (boot, scheduled downtime) can be added through the same helper.
- **How the bridge subscribes.** When `MUDDOWN_DISCORD_FEED_CHANNEL_ID` is set and the bot becomes ready, the bridge opens an unauthenticated read-only WebSocket to the server's `/feed` endpoint (the gameplay URL with the path overwritten — e.g. `wss://muddown.example/feed`). The connection auto-reconnects with full-jitter exponential backoff (1s → 30s cap). Each received envelope is re-validated by `isWorldScopeEnvelope()` (defense-in-depth — the server is the authoritative scope router, but the bridge re-checks before posting to a public channel) and runs through `stripInteractiveLinks()` so `[north](go:north)` (or the angle-bracket form, such as `[open chest](<cmd:open chest>)`) is published as plain text rather than a dead button — a public channel has no per-user session to resolve interactive links against.
- **Safety net.** If the channel fetch fails or the configured ID resolves to a non-text-sendable channel, the feed is logged as disabled and the rest of the bridge keeps running. The subscriber is stopped cleanly on `shutdown()`.

## Shutdown and Restart Behavior

The bridge process handles `SIGTERM`/`SIGINT` as a graceful shutdown path:

- First signal: stops the idle sweep, clears pending character pickers, disposes upstream WebSocket connections, clears delivery-failure streaks, clears the session registry, and tears down the Discord client.
- Second signal received while shutdown is in progress: force-exits immediately.

This is intentional so service managers can request graceful termination first and only force-stop if cleanup hangs.

If `client.login()` fails on startup, the bridge stops the idle sweep and clears `client`/`config` before rethrowing, so a subsequent `main()` retry is not blocked by partial state.

## Operator Guidance (systemd / containers)

- Set `MUDDOWN_DISCORD_PUBLIC_BASE_URL` to the public HTTPS base (e.g. `https://muddown.com`) when the game server is bound to `localhost`. Without it, the `/play` login link sent to Discord users will point to `http://localhost:3300`, which is unreachable from their browsers.
- To enable freeform DM text commands, first toggle **Message Content Intent** on in the Discord Developer Portal (Bot → Privileged Gateway Intents), then set `MUDDOWN_DISCORD_ENABLE_MESSAGE_CONTENT_INTENT=true` in the bridge `.env`. When the var is unset or `false`, slash commands, buttons, and the feed channel still work but plain DM text is ignored.
- Send one `SIGTERM` first and allow a grace period for shutdown.
- Set termination/stop timeouts to cover expected cleanup once Discord gateway and upstream WebSocket teardown are fully wired.
- Use escalation only after timeout (`SIGKILL` or supervisor equivalent).
- Prefer lifecycle hooks (`ExecStop`, `preStop`) that issue one graceful signal, not rapid repeated signals.
- During restart windows, health checks may briefly fail while the process exits and relaunches; treat this as expected lifecycle behavior.

A reference systemd unit ships at [`deploy/muddown-discord-bridge.service`](https://github.com/MUDdown/MUDdown/blob/main/deploy/muddown-discord-bridge.service).

## Rich Presence Interaction

A player can enable desktop `discord_rich_presence` and also play via bridge DMs at the same time. That can produce two Discord-facing activity signals for the same user. This is valid and expected.

Recommended guidance:

- If the player wants a single signal while playing via bridge DMs, disable `discord_rich_presence` in the desktop app.
- If the player is fine with both signals, keep both enabled.

See [Desktop App](Desktop-App) for the desktop setting details.

## Documentation Sync Note

Maintainers should run the `wiki-sync` subagent from the main repository after changing bridge DM flow, slash-command surface, idle/reconnect/delivery policy, or `discord_rich_presence` behavior so `Discord-Bridge.md` and `Desktop-App.md` stay aligned.
