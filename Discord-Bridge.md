# Discord Bridge

The Discord bridge (`packages/discord-bridge`) lets players play MUDdown through Discord DMs. A public channel can host entry slash commands, but actual gameplay runs in the bot DM session for each Discord user.

## Session Flow

1. A player starts from `/play` or a DM to the bot.
2. The bridge maps the Discord user to one upstream MUDdown WebSocket session.
3. Commands entered in DM are forwarded upstream; server envelopes return as embeds and buttons.
4. Character selection and `/switch` keep the session tied to one active character at a time.

## Shutdown and Restart Behavior

The bridge process handles `SIGTERM`/`SIGINT` as a graceful shutdown path:

- First signal: runs the exported bridge shutdown routine (the entrypoint's shutdown bridge hook) and then exits.
- Second signal received while shutdown is in progress: force-exits immediately.

This behavior is intentional so service managers can request graceful termination first and only force-stop if cleanup hangs.

## Operator Guidance (systemd / containers)

- Send one `SIGTERM` first and allow a grace period for shutdown.
- Set termination/stop timeouts to cover expected cleanup once Discord gateway and upstream WebSocket teardown are fully wired.
- Use escalation only after timeout (`SIGKILL` or supervisor equivalent).
- Prefer lifecycle hooks (`ExecStop`, `preStop`) that issue one graceful signal, not rapid repeated signals.
- During restart windows, health checks may briefly fail while the process exits and relaunches; treat this as expected lifecycle behavior.

## Rich Presence Interaction

A player can enable desktop `discord_rich_presence` and also play via bridge DMs at the same time. That can produce two Discord-facing activity signals for the same user. This is valid and expected.

Recommended guidance:

- If the player wants a single signal while playing via bridge DMs, disable `discord_rich_presence` in the desktop app.
- If the player is fine with both signals, keep both enabled.

See [Desktop App](Desktop-App) for the desktop setting details.

## Documentation Sync Note

Maintainers should run the `wiki-sync` subagent from the main repository after changing bridge DM flow or `discord_rich_presence` behavior so `Discord-Bridge.md` and `Desktop-App.md` stay aligned.
