# Item Catalog

MUDdown has **32 item definitions**. Items can be picked up, dropped, equipped, used, or combined.

## Weapons

Equip with `equip <item>`. Only one weapon at a time.

| Item | Weight | Rarity | Notes |
|------|--------|--------|-------|
| **Dull Shortsword** | 1.5 | Common | Basic melee weapon |
| **Longbow** | 1.5 | Common | Found in the Guard Tower |
| **Crowbar** | 2.5 | Common | Also used in a combine recipe |
| **Rusty Hoe** | 2.0 | Common | Found at the Old Farm |
| **Fishing Rod** | 0.8 | Common | Equippable weapon; also usable (fish) |

## Armor

Equip with `equip <item>`. Only one armor piece at a time.

| Item | Weight | Rarity | Notes |
|------|--------|--------|-------|
| **Chipped Shield** | 3.0 | Common | Basic armor |
| **Tattered Cloak** | 1.0 | Common | Light armor |

## Accessories

Equip with `equip <item>`. Only one accessory at a time.

| Item | Weight | Rarity | Notes |
|------|--------|--------|-------|
| **Glass Bead Necklace** | 0.1 | Common | Simple jewelry |
| **Gold Ring** | 0.1 | Rare | Obtained from combining Crowbar + Locked Chest |
| **Silver Amulet** | 0.2 | Rare | Magical accessories |
| **Quiver of Arrows** | 1.0 | Common | Found with the Longbow |

## Consumables

Use with `use <item>`. Most are consumed on use.

| Item | Weight | Rarity | Effect | Notes |
|------|--------|--------|--------|-------|
| **Loaf of Bread** | 0.5 | Common | Eat | Found at the Bakery |
| **Basket of Eggs** | 0.8 | Common | Eat | Food item |
| **Bundle of Herbs** | 0.2 | Common | Eat | Herbal remedy |
| **Tallow Candle** | 0.2 | Common | Light | Illumination |
| **Glowing Mushroom** | 0.1 | Uncommon | Light | Bioluminescent |
| **Vial of Holy Water** | 0.3 | Uncommon | Bless | Divine blessing |

## Readable Items

Use with `use <item>` to read their contents.

| Item | Weight | Rarity | Notes |
|------|--------|--------|-------|
| **Prayer Book** | 0.5 | Uncommon | Found in the Temple |
| **Worn Logbook** | 0.5 | Common | Found at the Iron Gate |
| **Crumpled Handbill** | 0.1 | Common | Found at the Market Entrance |
| **Torn Map** | 0.1 | Uncommon | Found at the Ruins Entrance |
| **Dust-Covered Tome** | 2.0 | Rare | Ancient knowledge |
| **Notice Board** | 50.0 | Common | Fixed in Town Square (read in place) |

## Other Items

| Item | Weight | Rarity | Notes |
|------|--------|--------|-------|
| **Silver Coin** | 0.1 | Common | Currency |
| **Coil of Rope** | 2.0 | Common | Utility item |
| **Iron Tongs** | 1.5 | Common | Blacksmith's tool |
| **Jar of Lamp Oil** | 1.5 | Common | Used in a combine recipe |
| **Broken Lantern** | 0.8 | Common | Used in a combine recipe |

## Fixed Items

These items cannot be picked up — interact with them in place.

| Item | Location | Use Effect |
|------|----------|-----------|
| **Notice Board** | Town Square | Read |
| **Weathered Signpost** | North Road | — |
| **Locked Chest** | (various) | Used in combine recipe |
| **Brass Telescope** | Lighthouse | Look through |

## Combine Recipes

Use `combine <item> with <item>` to craft new items. Both items must be in your inventory (unless one is fixed in the room).

| Input 1 | Input 2 | Result | Description |
|---------|---------|--------|-------------|
| **Crowbar** | **Locked Chest** | **Gold Ring** | Pry open the chest to find a gold ring inside |
| **Broken Lantern** | **Jar of Lamp Oil** | **Tallow Candle** | Salvage the wick and oil to make a candle |
