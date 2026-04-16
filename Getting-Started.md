# Getting Started

Welcome to **MUDdown** — a modern text-based adventure set in the fantasy world of Northkeep.

## How to Connect

### Web Browser (Recommended)
1. Visit [muddown.com/play](https://muddown.com/play)
2. You'll connect automatically and land in the Town Square

> **Prerequisites (Mobile & Terminal):** [Node.js 18+](https://nodejs.org/) and npm are required. Mobile also requires **Expo Go** on your phone.

### Mobile App
1. Install **Expo Go** ([iOS](https://apps.apple.com/app/expo-go/id982107779) / [Android](https://play.google.com/store/apps/details?id=host.exp.exponent))
2. Clone the repo and run `cd apps/mobile && npm start`
3. Scan the QR code with Expo Go to launch
4. See [Mobile App](Mobile-App) for details and troubleshooting

### Terminal
1. Clone the [MUDdown repository](https://github.com/MUDdown/MUDdown) and from the repo root run `npm install && npx turbo run build --filter=@muddown/terminal...`
2. `cd apps/terminal && npm start` to connect to the production server, or `npm start -- --server ws://localhost:3300/ws` for a local dev server
3. See [Terminal App](Terminal-App) for CLI options and link modes

## Creating an Account

You can play as a guest, but logging in lets you save your progress:

1. Click **Log In** on the play page
2. Sign in with **GitHub**, **Google**, **Microsoft**, or **Discord**
3. Create a character with a name and class

## Character Classes

| Class | Strengths | Playstyle |
|-------|-----------|-----------|
| **Warrior** | High HP, strong melee attacks | Frontline fighter, heavy armor |
| **Mage** | Powerful abilities, lower HP | Ranged damage, utility |
| **Rogue** | High agility, critical hits | Stealth, precision strikes |
| **Cleric** | Healing, good defense | Support, divine abilities |

## Your First Steps

Once you're in the Town Square:

1. **Look around** — Type `look` or click the room description to see where you are
2. **Read the exits** — Clickable links show you which directions you can go
3. **Talk to NPCs** — Type `talk crier` to chat with the Town Crier
4. **Pick up items** — Type `get bread` if you see something on the ground
5. **Explore** — Use `go north` or just type `north` (or `n`) to move

## Basic Commands

| Command | What It Does |
|---------|-------------|
| `look` | See the current room |
| `go north` (or just `n`) | Move in a direction |
| `talk <npc>` | Talk to someone |
| `get <item>` | Pick something up |
| `inventory` | Check what you're carrying |
| `help` | See all commands |
| `hint` | Get a suggestion for what to do next |

## Tips

- **Click links** — Most things in the game are clickable (exits, items, NPCs)
- **Use the up arrow** — Recall previous commands with ↑/↓ arrow keys
- **Check your inventory** — The inventory panel shows your items and equipment
- **Save often** — Your progress saves automatically if you're logged in
- **Ask for help** — Type `lore <question>` to ask about the game world

See the [Command Reference](Command-Reference) for a complete list of everything you can do.
