# Mobile App

MUDdown has a **mobile app** for iOS and Android, built with [Expo](https://expo.dev/) and React Native. It provides the full game experience with touch-optimized controls and native authentication.

## How to Play

### Expo Go (Development)

1. Install **Expo Go** on your phone ([iOS](https://apps.apple.com/app/expo-go/id982107779) / [Android](https://play.google.com/store/apps/details?id=host.exp.exponent))
2. Clone the MUDdown repo and start the dev server:
   ```bash
   cd apps/mobile && npm start
   ```
3. Scan the QR code with Expo Go to launch the app

### App Store / Google Play

App store submissions are planned but not yet available. See [PROJECT_PLAN.md](https://github.com/MUDdown/MUDdown/blob/main/PROJECT_PLAN.md) for status.

## Screens

### Login Screen

The first screen you see when launching the app.

- **Log In** — Opens a browser window for OAuth authentication (GitHub, Google, Microsoft, or Discord)
- **Play as Guest** — Jump straight in with an auto-generated name (no progress saving)
- If you have a saved session, the app auto-resumes without re-login

### Character Screen

After logging in, you can manage your characters:

- View existing characters (name, class, HP, XP)
- Create a new character with a name and class
- Select a character to play

### Game Screen

The main gameplay screen:

- Full MUDdown rendering with styled text, headings, lists, and interactive links
- Tap game links (exits, items, NPCs) to send commands
- Command input bar with send button and history (up/down arrows)
- Connection status indicator (green = connected, red = disconnected)
- Auto-reconnect on connection loss
- Displacement notice when the same character logs in from another device — the status pill switches to "Logged in elsewhere" and auto-reconnect is suppressed

## Character Classes

| Class | HP | Strengths |
|-------|----|-----------|
| **Warrior** | High | Strong melee, heavy armor |
| **Mage** | Lower | Powerful abilities, ranged damage |
| **Rogue** | Medium | High agility, critical hits |
| **Cleric** | Medium | Healing, divine abilities |

## Authentication

The mobile app uses **bearer token authentication**:

1. Tap **Log In** — a system browser opens for OAuth
2. After authenticating, the browser redirects back to the app with a token
3. Your token is stored securely on-device (Expo SecureStore)
4. Sessions persist across app restarts — no need to re-login each time

Guest mode requires no login but does not save progress.

## Feature Comparison

| Feature | Web | Desktop | Mobile | Terminal |
|---------|:---:|:-------:|:------:|:--------:|
| Play the game | ✓ | ✓ | ✓ | ✓ |
| Character creation | ✓ | ✓ | ✓ | — |
| Inventory & equipment | ✓ | ✓ | ✓ | ✓ |
| Command history | ✓ | ✓ | ✓ | ✓ |
| Clickable game links | ✓ | ✓ | ✓ | ✓ (osc8) |
| OAuth login | ✓ | ✓ | ✓ | via `--token` |
| AI hints | ✓ | ✓ | ✓ | ✓ |
| Touch-optimized UI | — | — | ✓ | — |
| Secure token storage | cookie | Tauri store | SecureStore | — |
| Auto-reconnect | ✓ | ✓ | ✓ | ✓ |

## Connecting to a Server

- **Development (iOS Simulator)**: Connects to `localhost:3300` automatically
- **Development (physical iPhone)**: `localhost` won't work — you must update `DEV_HOST` in `apps/mobile/src/constants.ts` to your machine's LAN IP (e.g., `192.168.1.42`). Both devices must be on the same Wi-Fi network
- **Development (Android emulator)**: Connects to `10.0.2.2:3300` automatically (the emulator's gateway to the host machine)
- **Production**: Connects to `muddown.com` (configured via `extra.serverUrl` in `app.json`)

## Troubleshooting

### Can't connect in Expo Go

On a physical phone, `localhost` / `127.0.0.1` refers to the phone itself, not your development machine. You must update `DEV_HOST` in `apps/mobile/src/constants.ts` to your machine's LAN IP (e.g., `192.168.1.5`) and ensure both your phone and dev machine are on the same Wi-Fi network. Find your LAN IP with `ipconfig getifaddr en0` (macOS) or `hostname -I` (Linux).

### OAuth login doesn't redirect back

The app uses `muddown://auth` as its deep link scheme. If the redirect fails, try closing the browser and re-launching the app — your session may have been saved.

### App crashes on launch

Clear the Expo Go cache: shake your phone → "Reload" or restart Expo Go entirely.
