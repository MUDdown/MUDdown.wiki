# FAQ

## General

**What is MUDdown?**
MUDdown is a modern text-based multiplayer game (MUD) that uses an extended Markdown format for all game output. It's playable in a web browser, on mobile, via a native desktop app, and from the terminal.

**Is it free?**
Yes. MUDdown is MIT-licensed open source software. Playing is free, and contributing is welcome.

**Do I need an account?**
No — you can play as a guest with an auto-generated name. Logging in (via GitHub, Google, Microsoft, or Discord) lets you create a named character and save your progress.

## Gameplay

**Where do I start?**
Everyone starts in the **Town Square** of Northkeep. Type `look` to see where you are, and explore from there. See [Getting Started](Getting-Started) for a walkthrough.

**How do I save my progress?**
Log in with an OAuth provider (GitHub, Google, etc.) and create a character. Your room, inventory, equipment, and HP are saved automatically.

**How do I heal?**
Use food items with `use bread`, `use eggs`, or `use herbs`. Some NPCs may offer blessings.

**I'm stuck — what should I do?**
Type `hint` for an AI-generated suggestion, or `lore <question>` to ask about the game world. You can also type `help` for a command list.

**Can I talk to NPCs?**
Yes! Type `talk <npc name>` to start a conversation. Some NPCs have AI-enhanced dialogue and will respond dynamically. Others have fixed dialogue trees with choices.

**How does combat work?**
Type `attack <npc>` to fight hostile NPCs. Combat is turn-based. Type `flee` to escape. See the [Combat Guide](Combat-Guide) for details.

**Can other players see me?**
Yes. Type `who` to see who's online. Players in the same room can see each other's arrival/departure and chat with `say`.

**Can I PvP (fight other players)?**
Not currently. Combat is only against NPCs.

## Technical

**What browser do I need?**
Any modern browser with WebSocket support (Chrome, Firefox, Safari, Edge). The client auto-reconnects if the connection drops.

**How do I use the mobile app?**
The mobile app is built with Expo/React Native. Currently available through Expo Go for development. App Store and Google Play submissions are planned.

**Can I use a screenreader?**
Yes. MUDdown is designed with accessibility as a core principle. All game output uses semantic Markdown with ARIA role mappings. The web client applies proper ARIA attributes to rooms, system messages, combat logs, and dialogue.

**The game feels slow / I'm getting disconnected.**
The server has rate limiting (20 commands burst, 5/second refill). If you hit the limit, wait a moment. Disconnections auto-reconnect after a short delay.

**What happens if I log in from a second device?**
The newer connection wins. As soon as the second client authenticates as the same character, the older session sees a one-shot notice ("You have been logged in from another location.") and is disconnected. The older client will not auto-reconnect — close it or use its reload action to claim the session back. Guest sessions are exempt: multiple anonymous players can play simultaneously.

## Contributing

**How can I contribute?**
See the [Contributing](Contributing) wiki page and the [CONTRIBUTING.md](https://github.com/MUDdown/MUDdown/blob/main/CONTRIBUTING.md) in the repository. All commits require a DCO sign-off.

**Can I add rooms, items, or NPCs?**
Absolutely! See [Adding Content](Adding-Content) for how to create new game content.

**What's the tech stack?**
TypeScript, Node.js, WebSocket (`ws`), Astro, Expo/React Native, Tauri v2, SQLite, chalk, and Vercel AI SDK with Claude. See [Architecture Overview](Architecture-Overview) for the full breakdown.
