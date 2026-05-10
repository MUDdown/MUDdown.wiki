# Desktop App

MUDdown has a native desktop app for **macOS**, **Windows**, and **Linux**. It provides the same game experience as the [web client](https://muddown.com/play) with added OS-level features like native menus, system tray, and notifications.

## Download & Install

The easiest way is the [**Downloads page**](https://muddown.com/download) — it auto-detects your OS and links to the latest signed installer. You can also browse all assets on the [GitHub Releases page](https://github.com/MUDdown/MUDdown/releases).

Direct permalinks (always resolve to the latest signed release):

- macOS (Apple Silicon): <https://muddown.com/download/macos-arm64>
- macOS (Intel): <https://muddown.com/download/macos-x64>
- Windows: <https://muddown.com/download/windows>
- Linux (AppImage): <https://muddown.com/download/linux-appimage>
- Linux (Debian): <https://muddown.com/download/linux-deb>
- Linux (RPM): <https://muddown.com/download/linux-rpm>

| Platform | File | Install |
|----------|------|---------|
| macOS (Apple Silicon) | `MUDdown_x.x.x_aarch64.dmg` | Open the `.dmg` and drag MUDdown to Applications |
| macOS (Intel) | `MUDdown_x.x.x_x64.dmg` | Open the `.dmg` and drag MUDdown to Applications |
| Windows | `MUDdown_x.x.x_x64.msi` | Run the installer and follow the prompts |
| Linux (AppImage) | `MUDdown_x.x.x_amd64.AppImage` | `chmod +x` and run directly |
| Linux (Debian) | `MUDdown_x.x.x_amd64.deb` | `sudo dpkg -i MUDdown_x.x.x_amd64.deb` |

### Verify the signature

The Downloads page lists each asset's SHA256 digest and includes copy-paste verification commands. In short:

- **macOS** — `spctl -a -t exec -vv /Applications/MUDdown.app` should print `accepted` with the developer's Team ID; `xcrun stapler validate` should confirm the notarization staple.
- **Windows** — `signtool verify /pa /v MUDdown_x.x.x_x64_en-US.msi` should chain to *Microsoft ID Verified Code Signing PCA 2024* with publisher `StickMUD Entertainment LLC`.
- **Linux** — verify the SHA256 from the Downloads page against `sha256sum` on the downloaded file.

### Uninstall

| Platform | Steps |
|----------|-------|
| macOS | Drag MUDdown from Applications to Trash |
| Windows | Settings → Apps → MUDdown → Uninstall |
| Linux (AppImage) | Delete the `.AppImage` file |
| Linux (Debian) | `sudo apt remove muddown` |

## Features

### System Tray

MUDdown sits in your system tray with a connection status indicator. Right-click the tray icon for:

- **Show MUDdown** — bring the window to focus
- **Quit** — exit the app

### Native Menu Bar

| Menu | Actions |
|------|---------|
| **File** | Connect, Disconnect, Quit |
| **View** | Clear Output, Focus Input, Toggle Inventory, Toggle Hints |
| **Help** | Game Commands, About MUDdown |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + L` | Clear the output pane |
| `Cmd/Ctrl + K` | Focus the command input |
| `Up / Down` | Scroll through command history |

### Native Notifications

The desktop app sends OS notifications for:

- **Player mentions** — when another player mentions you in chat
- **Combat events** — when combat actions occur
- **NPC contact** — when an NPC's lifecycle triggers (e.g., greeting on room entry)

Notifications respect your operating system's Do Not Disturb / Focus settings.

### Persistent Window State

Your window size and position are saved automatically and restored when you relaunch the app. No configuration needed.

### Auto-Updates

When enabled, the app checks for updates automatically and verifies their authenticity with Ed25519 signature verification before installing. Updates are downloaded from GitHub Releases.

### Discord Rich Presence

The desktop app can show your current MUDdown activity on your Discord profile via Discord's [Rich Presence](https://discord.com/developers/docs/rich-presence/overview) feature. **It's off by default and entirely opt-in** — you turn it on from the in-app **Settings** panel.

#### What it shares

When enabled, the desktop app sends the following to your local Discord desktop client only (never to MUDdown's servers):

- **Activity**: `Playing MUDdown`
- **Details (line 1)**: `Exploring <region-name>` — e.g. "Exploring Greenhaven"
- **State (line 2)**: The current room title — e.g. "Town Square"
- **Elapsed time**: Session start timestamp (Discord renders this as `MM:SS elapsed`)
- **Large image**: The MUDdown logo, hover tooltip "MUDdown — open Markdown MUD platform"
- **Buttons**: Two profile buttons linking to `muddown.com/play` and `muddown.com` (visible to your friends viewing your profile, not to you)

#### What it deliberately does not share

- Character names (privacy — characters can be RP-sensitive and you may not want friends to see your alts' names)
- Inventory or equipment
- Combat status
- Exact coordinates or room IDs
- Any account identifiers

#### How it works

The desktop app speaks the Discord RPC protocol directly to your **local** Discord desktop client over its IPC socket (`$XDG_RUNTIME_DIR/discord-ipc-N` on Linux/macOS, `\\.\pipe\discord-ipc-N` on Windows). No data passes through MUDdown's servers, no OAuth round-trip, and no extra runtime is installed. If Discord isn't running locally, the integration silently no-ops — it does not error or retry-spam. After a failed connect attempt the integration waits 30 seconds before trying again, so a closed Discord client never causes repeated reconnect attempts on every room transition.

Updates are debounced to **once every 15 seconds** at most (Discord's recommended RPC update floor). Toggling the setting **off** immediately clears any active presence so nothing lingers on your profile, and disconnecting from the game (close, displaced, manual quit) also clears the presence.

#### Multi-account caveat

If you have multiple Discord accounts logged into the desktop client at the same time, presence appears on whichever client opened the IPC slot first (typically your primary account). This is a Discord platform behaviour, not a MUDdown bug.

### Discord Rich Presence and Discord Bridge DM Sessions

The desktop `discord_rich_presence` setting and the [Discord bridge](Discord-Bridge) DM session flow can both be active for the same player at the same time. In that case, Discord may show both signals (desktop Rich Presence plus bot-mediated gameplay in DMs). This is expected behavior.

Recommended guidance: if you want one clear Discord activity signal while playing through bot DMs, disable `discord_rich_presence` in desktop settings before or during that play session; if you are comfortable with both signals, leave both enabled. For bridge-specific details, see [Discord Bridge](Discord-Bridge).

Maintainers: when this behavior changes, run the `wiki-sync` subagent from the main repo to confirm both `Desktop-App.md` and `Discord-Bridge.md` stay in sync.

## Feature Comparison

| Feature | Web | Desktop | Mobile | Terminal |
|---------|:---:|:-------:|:------:|:--------:|
| Play the game | ✓ | ✓ | ✓ | ✓ |
| Character creation | ✓ | ✓ | ✓ | — |
| Inventory & equipment | ✓ | ✓ | ✓ | ✓ |
| Command history | ✓ | ✓ | ✓ | ✓ |
| Clickable game links | ✓ | ✓ | ✓ | ✓ (osc8) |
| OAuth login | ✓ | ✓ | ✓ | ✓ (--token) |
| AI hints | ✓ | ✓ | ✓ | ✓ |
| Native menu bar | — | ✓ | — | — |
| System tray | — | ✓ | — | — |
| OS notifications | — | ✓ | ✓ | — |
| Persistent window state | — | ✓ | — | — |
| Auto-updates | — | ✓ | ✓ (store) | — |
| Offline install | — | ✓ | ✓ | — |
| Discord Rich Presence | — | ✓ (opt-in) | — | — |
| ANSI colors | — | — | — | ✓ |
| Numbered link shortcuts | — | — | — | ✓ |
| Keyboard shortcuts | ✓ | ✓ (native) | ✓ | ✓ |

## Connecting to a Server

By default the app connects to `localhost:3300` (for local development). To connect to the production server:

1. Enter `muddown.com` in the server URL field
2. Click **Connect** or press Enter

The app supports both `ws://` (local) and `wss://` (production) connections automatically based on the hostname.

## Troubleshooting

### macOS: "MUDdown can't be opened because Apple cannot check it for malicious software"

This can happen with unsigned development builds. Right-click the app → Open → Open. Production releases are Apple-notarized and should not trigger this warning.

### Linux: AppImage won't launch

Ensure the file has execute permissions: `chmod +x MUDdown_*.AppImage`. You may also need FUSE installed: `sudo apt install libfuse2`.

### Connection issues

If you can't connect, verify the game server is running and the URL is correct. The desktop app needs network access to the server on port 3300 (local) or 443 (production via WSS).

### Logged in from another location

If you launch a second MUDdown client (web, mobile, terminal, etc.) and authenticate as the same character, the desktop app's WebSocket is closed by the server and a player-facing notice appears with the OS-appropriate reload shortcut (`Cmd+R` on macOS, `Ctrl+R` on Windows/Linux). The tray icon tooltip switches to "Logged in elsewhere" and auto-reconnect is suppressed — reload to take the session back.
