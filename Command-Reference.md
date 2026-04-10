# Command Reference

All commands you can use in MUDdown. Commands are case-insensitive.

## Movement

| Command | Aliases | Syntax | Description |
|---------|---------|--------|-------------|
| `go` | — | `go <direction>` | Move in a direction |
| `north` | `n` | `north` | Go north |
| `south` | `s` | `south` | Go south |
| `east` | `e` | `east` | Go east |
| `west` | `w` | `west` | Go west |
| `up` | `u` | `up` | Go up |
| `down` | `d` | `down` | Go down |
| `northeast` | `ne` | `northeast` | Go northeast |
| `northwest` | `nw` | `northwest` | Go northwest |
| `southeast` | `se` | `southeast` | Go southeast |
| `southwest` | `sw` | `southwest` | Go southwest |

## Looking & Information

| Command | Aliases | Syntax | Description |
|---------|---------|--------|-------------|
| `look` | `l` | `look` | View the current room |
| `examine` | — | `examine <target>` | Examine an item or NPC in detail |
| `who` | — | `who` | List all online players and their locations |
| `help` | — | `help [command]` | Show all commands, or details for a specific command |
| `hint` | — | `hint` | Get an AI-generated suggestion for what to do next |
| `lore` | `ask` | `lore <question>` | Ask about the game world (e.g., `lore who is the priestess?`) |

## Items & Inventory

| Command | Aliases | Syntax | Description |
|---------|---------|--------|-------------|
| `get` | `take` | `get <item>` | Pick up an item from the room |
| `drop` | — | `drop <item>` | Drop an item from your inventory |
| `inventory` | `inv`, `i` | `inventory` | View your items and equipment |
| `equip` | — | `equip <item>` | Equip a weapon, armor, or accessory |
| `unequip` | — | `unequip <slot\|item>` | Remove an equipped item (by slot or name) |
| `use` | — | `use <item>` | Use a consumable item |
| `combine` | — | `combine <item> with <item>` | Combine two items using a recipe |

### Equipment Slots

| Slot | Description | Example Items |
|------|-------------|---------------|
| **Weapon** | Your held weapon | Dull Shortsword, Longbow, Crowbar, Fishing Rod |
| **Armor** | Body protection | Chipped Shield, Tattered Cloak |
| **Accessory** | Rings, necklaces, quivers | Glass Bead Necklace, Gold Ring, Silver Amulet, Quiver of Arrows |

### Use Effects

| Effect | What Happens | Example Items |
|--------|-------------|---------------|
| `eat` | Consume food | Loaf of Bread, Basket of Eggs, Bundle of Herbs |
| `read` | Read text content | Prayer Book, Worn Logbook, Torn Map, Notice Board |
| `light` | Illuminate the area | Tallow Candle, Glowing Mushroom |
| `bless` | Receive a blessing | Vial of Holy Water |
| `fish` | Cast a line and fish | Fishing Rod |
| `look-through` | Look through an object | Brass Telescope |

## Communication

| Command | Aliases | Syntax | Description |
|---------|---------|--------|-------------|
| `say` | — | `say <message>` | Broadcast a message to everyone in the room |
| `talk` | — | `talk <npc>` | Start or continue a conversation with an NPC |

## Combat

| Command | Aliases | Syntax | Description |
|---------|---------|--------|-------------|
| `attack` | — | `attack <npc>` | Initiate combat with a hostile NPC |
| `flee` | — | `flee` | Escape from combat (the NPC gets a free attack) |

See the [Combat Guide](Combat-Guide) for detailed mechanics.
