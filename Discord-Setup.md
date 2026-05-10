# Discord Bot Setup

This page walks through creating the Discord application and bot used by the [Discord Bridge](Discord-Bridge), generating the bot token, and inviting the bot to a server. For the runtime architecture (session flow, idle eviction, delivery policy) see [Discord Bridge](Discord-Bridge); for systemd installation and `.env` workflow see [Deployment Guide](Deployment-Guide#discord-bridge-process-lifecycle).

> **Discord OAuth login** for the website (the `Discord` button on `/login`) is a different surface — that's covered in [OAuth Setup](OAuth-Setup#discord). This page is specifically about the **bot** that hosts the in-DM gameplay experience.

## 1. Create the Discord application

1. Sign in to the [Discord Developer Portal](https://discord.com/developers/applications).
2. Click **New Application**, give it a name (e.g. `MUDdown` or `MUDdown-staging`), accept the developer terms, and create it.
3. Optional: under **General Information**, set an application icon and a short description. These appear in the bot's Discord profile.

## 2. Add the bot user

1. In the application's left sidebar, open the **Bot** tab.
2. Click **Reset Token** to generate a fresh bot token.
3. **Copy the token immediately and store it somewhere secure (a password manager, a server-side secret store, or a `.env` file with mode `600`).**

> **Treat the bot token as a credential.**
>
> If the token ever lands in a Git commit, an issue, a chat log, a screenshot, or any place that's not your secrets store, **rotate it immediately** by clicking **Reset Token** again. Anyone holding the token can fully impersonate the bot.

In the same **Bot** tab, configure:

- **Privileged Gateway Intents → Message Content Intent**: **enable** this. The bridge needs the contents of inbound DMs to forward gameplay commands upstream. With this disabled, slash commands still work but freeform DM input appears non-responsive.
- **Public Bot**: leave **off** unless you specifically want anyone to be able to add the bot to their own server.
- **Requires OAuth2 Code Grant**: leave **off**.

## 3. Required intents and OAuth2 scopes

The bridge requests these gateway intents at runtime (see [`packages/discord-bridge/src/bridge.ts`](https://github.com/MUDdown/MUDdown/blob/main/packages/discord-bridge/src/bridge.ts)):

- `Guilds` — needed to register guild-scoped slash commands when `MUDDOWN_DISCORD_GUILD_ID` is set.
- `GuildMessages` — receive command interactions from guild channels.
- `DirectMessages` — receive DM interactions and freeform DM text.
- `MessageContent` (privileged) — read inbound DM message bodies.

Required OAuth2 scopes for the invite URL:

- `bot` — adds the bot user to the target guild.
- `applications.commands` — allows the bot to register slash commands.

## 4. Generate the invite URL

In the developer portal, open **OAuth2 → URL Generator** and select:

- Scopes: `bot`, `applications.commands`
- Bot Permissions: `Send Messages`, `Embed Links`, `Use Slash Commands` (the portal exposes equivalent integer flags)

The portal builds a URL of the form:

```
https://discord.com/api/oauth2/authorize?client_id=<your-application-id>&permissions=<permissions-bitfield>&scope=bot+applications.commands
```

Replace the placeholders with the real values from your application's **General Information** page (Application ID) and **OAuth2 → URL Generator** (Permissions). Open the URL in a logged-in browser and pick the guild to add the bot to.

> The values above are **placeholders only**. Do not paste a real `client_id` into a public document, issue, or chat — anyone with the application ID and the bot's invite link can add the bot to other servers.

## 5. (Optional) Use a development guild for fast iteration

Global slash commands take up to ~1 hour to propagate. During development, set `MUDDOWN_DISCORD_GUILD_ID` to a guild ID you control so command registration is guild-scoped (visible within seconds):

```bash
# In packages/discord-bridge/.env
MUDDOWN_DISCORD_GUILD_ID=<your-dev-guild-id>
```

To find a guild ID, enable **Developer Mode** in Discord (User Settings → Advanced → Developer Mode), then right-click the guild and pick **Copy Server ID**.

For production deployments, **omit** `MUDDOWN_DISCORD_GUILD_ID` so commands register globally.

## 6. Populate `.env` and start the bridge

The bridge's `.env` file lives at `packages/discord-bridge/.env`. The repo ships an `.env.example` you can copy:

```bash
cd /opt/muddown/packages/discord-bridge
cp .env.example .env
chmod 600 .env
chown muddown:muddown .env  # match your service user
```

Fill in:

- `MUDDOWN_DISCORD_BOT_TOKEN=<paste-token-here>` — the value you copied in step 2.
- `MUDDOWN_SERVER_URL=ws://localhost:3300/ws` (same host) or `wss://your-host/ws` (remote).
- Optional: `MUDDOWN_DISCORD_GUILD_ID`, `MUDDOWN_DISCORD_FEED_CHANNEL_ID` (see below), plus the runtime tunables documented in [Deployment Guide](Deployment-Guide#configuring-the-bridge).

### Optional: public feed channel

Set `MUDDOWN_DISCORD_FEED_CHANNEL_ID` to a Discord channel ID (17–20 digits, no leading zero) to enable a public feed of `scope="world"` system events (server boot/reboot, scheduled downtime, public events). Leave it unset to disable the feed entirely. The bridge fails fast at startup if the value is not a valid snowflake.

Right-click the target channel in Discord with **Developer Mode** enabled and choose **Copy Channel ID**. The bot's role needs **View Channel**, **Send Messages**, and **Embed Links** in that channel.

Then enable and start the systemd unit (already installed by `deploy/setup.sh`):

```bash
sudo systemctl enable --now muddown-discord-bridge
sudo journalctl -u muddown-discord-bridge -f
```

You should see a `logged in as <bot-tag>; registered N slash commands (<scope>)` line within a few seconds.

## 7. Verify the bot

In any channel of the invited guild, type `/play`. The bot should respond with an ephemeral acknowledgement and DM you the OAuth login link. Continue in DMs to complete account linking and character selection. The full slash-command surface (`/play`, `/who`, `/switch`, `/quit`) is documented in [Discord Bridge](Discord-Bridge#slash-commands).

## Token rotation checklist

If you suspect a leak (or every 6–12 months as routine hygiene):

1. Open the application's **Bot** tab and click **Reset Token**.
2. Update `packages/discord-bridge/.env` on every host running the bridge.
3. Restart: `sudo systemctl restart muddown-discord-bridge`.
4. The previous token is invalidated immediately on reset — any clients still holding it will fail to authenticate.

## See also

- [Discord Bridge](Discord-Bridge) — runtime architecture, slash commands, idle/delivery policy.
- [Deployment Guide](Deployment-Guide#discord-bridge-process-lifecycle) — systemd, `.env` workflow, runtime tunables.
- [OAuth Setup](OAuth-Setup) — Discord login provider for the website (separate from the bot).
