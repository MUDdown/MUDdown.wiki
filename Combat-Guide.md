# Combat Guide

MUDdown features a **turn-based combat system** against hostile NPCs. Combat is straightforward but dangerous — come prepared.

## Starting Combat

Type `attack <npc>` to engage a hostile NPC. Not all NPCs can be fought — only those with combat stats (currently the **Grey Wolf** and **Skeletal Guardian**).

## Combat Flow

1. **You attack** — Your damage is calculated based on your stats and equipment
2. **The NPC counterattacks** — The NPC hits back (if still alive)
3. **Results displayed** — A `:::combat` block shows what happened, HP remaining
4. **Repeat** — Continue attacking or choose to flee

Each round is displayed in a combat block with damage dealt, damage received, and current HP for both sides.

## Stats

Your character's effectiveness in combat depends on your **class** and **equipment**:

| Class | Base HP | Strengths |
|-------|---------|-----------|
| **Warrior** | High | Strong melee damage, high HP |
| **Mage** | Low | Powerful abilities |
| **Rogue** | Medium | High agility, critical hits |
| **Cleric** | Medium | Healing, good defense |

Equipment in the **weapon** slot affects your attack power. **Armor** affects damage reduction.

## Hostile NPCs

| NPC | Location | HP | AC | Difficulty |
|-----|----------|----|----|------------|
| **Grey Wolf** | Deep Forest | 12 | 13 | Moderate |
| **Skeletal Guardian** | Ruins Hall | 18 | 14 | Hard |

> **Tip**: The wolf is a good first combat encounter. The skeleton is tougher — bring equipment and food.

## Fleeing

Type `flee` to escape combat. When you flee:

- The NPC gets **one free attack** on you
- You're moved to a random connected room
- Combat ends

Fleeing is always an option — don't be ashamed to run if you're low on HP.

## Death & Recovery

If your HP reaches zero, you're defeated. Your character respawns in the Town Square. Items and equipment are preserved.

## NPC Respawns

Defeated NPCs respawn after **20 minutes**:
- They return to their home room
- Their HP is fully restored
- Defeat tracking is shared — if another player defeats an NPC, it's gone for everyone until it respawns

## Tips

- **Equip a weapon** before fighting — unarmed combat is much weaker
- **Bring food** (bread, eggs, herbs) to heal with `use` between fights
- **Check your HP** with `inventory` — don't start a fight at low health
- **The wolf blocks the path** to the ruins — you may need to defeat it to explore deeper
- **Flee early** if a fight is going badly — surviving is better than losing
