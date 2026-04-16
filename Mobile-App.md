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

- **Development**: Connects to `localhost:3300` (iOS) or `10.0.2.2:3300` (Android emulator) automatically
- **Production**: Connects to `muddown.com` (configured in `app.json`)

## Troubleshooting

### Can't connect in Expo Go

Make sure your phone and development machine are on the same Wi-Fi network. The app connects to `localhost` which resolves to your dev machine only over LAN.

### OAuth login doesn't redirect back

The app uses `muddown://auth` as its deep link scheme. If the redirect fails, try closing the browser and re-launching the app — your session may have been saved.

### App crashes on launch

Clear the Expo Go cache: shake your phone → "Reload" or restart Expo Go entirely.
