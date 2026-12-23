# Gear and Comfort

**Status:** In the build. No XP, durability, enchanting and stacking potions are all in the [test build](Playing-the-Test-Build). The numbers are a first guess the playtest will tune.

Not built yet: [Coming Later](Coming-Later). Tried and dropped: [Retired Designs](Retired-Designs).

Gear is split into two kinds.

| 🛠️ Comfort | ⚔️ Power |
| --- | --- |
| Fast mining, Silk Touch, builder tools, storage, getting around, bulk building blocks | Damage, protection, extra hearts, gear for specific fights |
| **Cheap, early, no fighting needed** | **Earned by clearing [Eras](Eras)** |

## Why

Last server, the comfiest tools (unbreakable, instant mining) were at the very top of the combat ladder, so even builders had to grind to the top. Now **a builder should have their full comfort kit within the first few sessions** and never have to touch the combat path.

That also makes combat gear about being **strong**, not just comfortable.

## No more XP

XP is gone. No XP bar, no orbs, nothing costs levels. No more AFK-ing at an XP farm just so you can enchant. The anvil is free now, and only does three things: renaming, combining two enchanted books (two level I books make a level II), and moving enchantments onto a new item.

## Durability, but it's never a big deal

Tools, weapons and armor **wear out but never break**. At zero they just stop working until you fix them, so you never lose anything. You hear the usual "breaking" sound when it happens, and a broken item has a red tint and a red bar in your hotbar and inventory, so you can't miss it.

- **Fixing is easy.** Put the item in a crafting grid with the material it's made of. Each one fixes half. Netherite gear uses diamonds. The item's tooltip tells you what repairs it (bows use string, tridents prismarine shards, shields iron, elytra phantom membrane, which you can craft from leather and chorus fruit). Free, no XP, no anvil.
- **Or use a spare.** Put an enchanted tool and a plain one of the same kind in the crafting grid: you get the enchanted one back with the spare's durability added, enchantments kept. (Two enchanted tools won't combine, so you can't lose enchantments by accident.)
- **Unbreaking is back**, so you repair less often.
- **No Mending.** Repairs are cheap enough that you won't miss it.

## Enchanting

![The enchanting table: pick an enchantment, then put its materials or a book in the slots](images/enchanting.png)

Enchanting is how you **shape your gear to how you play**. It's built on what went wrong last time: everyone maxed out in a few hours, everyone ended up with the same gear, and you could just buy it all from Villagers.

- **It starts early.** The enchanting table is the normal recipe with amethyst blocks instead of obsidian and lapis instead of diamonds.
- **Everything happens at the table.** Put your item in, pick an enchantment from the list, put its materials in the two slots, and press Enchant. No random rolls.
- **Every enchantment takes one slot**, whatever its level. Better materials have more slots:

  | Material | Slots |
  | --- | --- |
  | Wood, stone, gold, leather | 1 |
  | Copper, iron, chainmail, bow, crossbow, shield, fishing rod, turtle shell | 2 |
  | Diamond, trident, mace | 3 |
  | Netherite | 4 |

  A diamond pick fits Efficiency, Unbreaking, and then your choice: Silk Touch, Fortune or 3×3 digging?
- **Each enchantment has one material, and each level costs more** ([full list](Enchanting-Recipes)). Level I is 16, level II is 32, level III is 48, and so on (redstone for Efficiency, amethyst for Sharpness, lapis for Fortune, copper for Unbreaking). A few rare ones cost 4 per level instead (blaze rods for Fire Aspect, TNT for 3×3 digging).
- **Levels IV and V also need 4 Blaze Rods each**, so the very best levels wait for the Nether. Efficiency doesn't, so fast mining never waits on the Nether.
- **Fortune III is all Overworld:** 96 lapis in total.
- **Three upgrades add a slot each**, once per item: a Diamond Block with a Gold Block, a Wither Skeleton Skull from the Nether, and 4 Shulker Shells from the End.
- **Changed your mind?** Take an enchantment off at the table to free the slot. You lose what you paid for it.
- **Upgrading keeps your enchantments.** Found diamonds? Put a new diamond pickaxe on the left of an anvil and your enchanted iron one on the right, and the enchantments (and any slot upgrades) move over for free. The old pickaxe is used up. It works for any material of the same kind of item, as long as the enchantments fit the new item's slots and it has no enchantments yet. So enchant early: it's never wasted.
- **Mix and match.** Sharpness, Smite and the other damage enchantments can go on the same sword, and the different Protections on the same armour, as long as you have the slots.
- **Villagers can sell the basics**, but never Blaze Rods, Wither Skeleton Skulls, Shulker Shells, combat or loot books, or enchanted gear.
- **Found books are shortcuts.** Put an enchanted book in a material slot and it takes that enchantment straight up to the book's level, for free. A Sharpness III book takes your sword to Sharpness III in one go. It only helps if the book is a higher level than your gear, and levels IV and V still need their Blaze Rods.
- **New enchantments**, each doing something no old one does:
  - **Excavating** digs 3×3 (a bit slower, unless you're fast enough to mine instantly anyway) and **Felling** chops a whole tree (crouch to break just one block). Felling only works on real trees with leaves on them, so it won't knock down a log house.
  - **Reach** on chestplates (place and break blocks further away; doesn't help in fights), **Magnetism** (what you mine or kill goes straight into your inventory), **Smelting** (sand comes out as glass), **Harvesting** (your hoe works 3×3: it mines hay, leaves and moss 3×3, tills 3×3, and right-clicking ripe crops harvests and replants the 3×3), **Step Assist** (walk up blocks).
  - **Beheading** (a better chance of mob heads, for every mob that has one), **Bane of Illagers**, **Frost Aspect** (freezes instead of burns, like powder snow: slower and slower, then it hurts, and it hurts Blazes and Magma Cubes most), **Rebounding** (armour that knocks attackers away) and **Bulwark** (shields: less knockback, more time to parry, and every parry disarms the attacker for 5 seconds). See [Shields](#shields).
- **Old names where it's the same thing.** Breach, the mace's armour piercing, can go on swords and axes too.

Enchanting went through several designs before this one. See [Retired Designs](Retired-Designs#old-enchanting-designs) for what we tried.

### Picking an enchantment

Click an enchantment in the list and its materials jump from your inventory into the slots, ready to go. Anything else in the slots goes back to your inventory (enchanted books stay).

### Bookshelves

Bookshelves around the table matter again (from 0.7.0). Each bookshelf adds power, the vanilla way, up to 15:

- **The first level of the common enchantments needs none**, like vanilla: Efficiency I, Unbreaking I, Sharpness I, Protection I and Power I work on a bare table.
- **Better enchantments need more bookshelves.** Efficiency II needs 6, Silk Touch 8, Unbreaking III 11, Fortune II 12.
- **The top levels need all 15** (like Efficiency V, Protection IV and Fortune III), and so do enchantments you'd normally only find as loot.
- **Our new enchantments** like Excavating and Felling need 5.
- **A found enchanted book doesn't need any bookshelves.**
- If you don't have enough, the Enchant button is greyed out and tells you how many you need.

## Potions

- **Identical potions stack up to 16** (drinkable, splash and lingering). The brewing stand works exactly like vanilla.

## Shields

Shields work a bit differently, so holding right-click isn't the answer to everything.

- **Arrows, other projectiles and explosions** are still blocked completely.
- **A hit from a mob or player up close is only half blocked**, unless you **parry** it.
- **To parry,** raise your shield just as the hit comes: within about a third of a second of the shield going up. A parry blocks the whole hit and knocks the attacker back with a clang. Too early and you only block half.
- **Bulwark** gives you a bit more time to parry, and every parry with it disarms the attacker for 5 seconds.
- Axes still knock your shield down, like vanilla.
