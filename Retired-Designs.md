# Retired Designs

**Status:** Retired. None of these are happening (for now). They're here so you can see what we tried and why we moved on. What's in the mod is on [In the Test Build](In-the-Test-Build).

## Grapple (dropped in 0.4.4)

We tried a **Grapple** enchantment for fishing rods in test builds 0.4.0 to 0.4.3, and took it out in 0.4.4. If you have a rod with it, it now shows as "Grapple (removed)" and does nothing.

What we tried:

- **0.4.0:** the hook stuck to blocks and using the rod again **threw you to it**. Way too strong.
- **0.4.1:** a **rope** instead: you hung from it and swung, held right-click to winch up slowly, and jumped to let go. Swinging along the Nether's ceiling was basically flying.
- **0.4.2:** the same rope, but it cast like a normal fishing rod, and you could hop over the edge when close to the hook. Still too easy to get to the Nether's roof and swing anywhere.
- **0.4.3:** you could only cast with your feet on something, so one swing at a time. It still made climbing too easy.

Every version was a lot of fun, but each one made getting up cliffs and around caves trivial. It might come back somewhere free movement is the point, like an arena or minigame.

## Augments (dropped)

The first plan for raw stats like mining speed, damage and protection: parts you fit into gear at the smithing table. After trying the mod they came from, they felt like a second enchanting system with extra steps, and you couldn't work out how to make them without looking it up. Other options are on [Coming Later](Coming-Later#gear).

## A glider (dropped for now)

A glider between horses and Elytra. Dropped in December 2026: horses and fast minecarts cover the gap.

## The gold rail and travel cart (dropped)

A faster gold rail and a special "travel cart". Replaced by giving every normal minecart the fast new physics.

## Shield parries (dropped)

Shields used to block only half of a hit up close, unless you raised yours just before it landed (a **parry**). The timing was mostly guesswork, and it was hard to notice you'd been hurt. We also tried a shield that got tired and could shove mobs away. Neither felt good, so shields work like vanilla again.

## Earlier Shulker boxes (dropped)

Getting Shulker boxes around the Nether. Dropped in December 2026: Shulker boxes stay in the End, but every Shulker drops two shells instead (see [Small Tweaks](Small-Tweaks)).

## Dungeons you can't cheese (dropped)

Dungeon walls you couldn't dig through, sealed doors, and no building or teleporting in fights. Dropped in December 2026: it's still Minecraft, and the Dragon fight has none of that.

## Other Nether Strongholds (dropped)

We tried a fort around one huge shaft, forts laid out in rings or in one long line, and a second style with a keep on a lava lake. You could skip the shaft with a water bucket, and the rest looked worse than the one we kept. Its hallways did make it into the [Nether Stronghold](Nether-Stronghold).

## Soul fire against the necromancer (dropped)

The Nether arena was going to have big cold braziers. Lighting them would have stopped the piglin necromancer from raising the dead nearby. They got in the way and blocked stairs, and piglins stay away from soul fire, so they never came close enough for it to matter. Now you break his shield by killing his worshippers (see [Coming Later](Coming-Later)).

## Old enchanting designs

Enchanting went through four designs before the slot system. First came three candidates, written side by side so we could compare them. Parts of them were merged into the library design, which was then replaced by slots.

### The library

**The idea:** books are never used up. You build a library of Chiseled Bookshelves around your enchanting table, and you can put any enchantment from a shelved book onto your gear. Writing books costs lots of materials, and found books fill the library faster. Friends could pool books into one big shared library.

**Why we dropped it:** looking back at last server, the library mostly helped with *shared progress*, and enchanting doesn't need to do that job. It also did nothing about the biggest problem: everyone ending up with the same gear. A few parts of it (a library tab, chipping in on someone else's book, spare copies) are kept as ideas in case shared progress needs a boost later.

### Catalysts and Capacity

**The idea:** each weapon and armour piece has a *Capacity* number, a points budget. Each enchantment level costs points and a fixed recipe. Levels above II stay locked until someone finds a book for that enchantment in the world and registers it. Rare materials from far away raise an item's Capacity.

**Biggest risk we saw:** a fast player finishes their items and is done. Its fixed recipes per level live on in the current design.

### The Archive

**The idea:** every enchantment is known at level I from day one. Higher levels are *researched* by the whole server: anyone can drop materials into a shared bill, and when it fills, everyone's gear gets the upgrade. The world also researches base stats like "world Sharpness".

**Biggest risk we saw:** players who care most about their gear feel their effort gets diluted into the group's. Its few slots per item became the slot system.

### Runes

**The idea:** every power enchantment is a *rune* you carve and keep. Gear has *sockets*, and you slot runes in and out freely, so you can swap Sharpness for Smite before a boss fight. The top rank of a rune needs a *Gilded* socket made with rare materials. Comfort enchantments need no socket.

**Biggest risk we saw:** the collection stops growing once everyone has their runes.

### What we kept

- **Everything happens at the table, with no random rolls.** Every design agreed on this.
- **A limited budget per item** (Capacity, slots, sockets) became the slot system.
- **Comfort is cheap, power is earned.** Every design kept fast mining and Silk Touch cheap and early.
- **Found books matter.** In the current design they pay for levels.
