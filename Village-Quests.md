# Village Quests

**Status:** In the build. The numbers will change once we've playtested.

Every quest a Village can offer, when it starts appearing, how much it asks for and what it pays. This page is made from the mod's code, so it's always up to date. How quests work in general is on [Villages and Raids](Villages-and-Raids).

## How quests work

- **The board** shows 6 fresh quests, swapped for new ones every real hour. When a quest is finished, a new one appears straight away. The board never shows more than 2 quests of one kind (gathering, crafting, fighting, exploring, animals), and from level 3 it always has 1 or 2 Nether or End quests, never more.
- **Anyone can work on any quest.** Up to 6 quests can be in progress at once.
- **Pay:** half of a quest's Emeralds are paid as you contribute (handing items in, kills, breeding). The other half is a bonus when the quest is finished, split by how much each person did. Your standing with the Village goes up by the same number.
- **Reroll:** don't like a quest? Anyone can swap any quest on the board for a new one for **2 Emeralds**. If people already worked on it, they keep what they were paid, but the finished-quest bonus is lost. A rerolled quest doesn't count toward the next level.
- **Visits** count once per person. The first player to stand in the place finishes the quest. The board only offers a visit if there's such a place within about 1,500 blocks of the bell (400 in the Nether), and the quest says roughly where ("About 700 blocks north-east of the bell"). For places in the Overworld, the Steward gives you a free map to it (an Abandoned Camp Map for the camp quest).
- **Kills** of zombies, skeletons and spiders count anywhere. **Hunt monsters at night** counts monsters anywhere on the surface at night. Outpost quests name an outpost, and kills within 48 blocks of it count.
- **Riding and fishing quests** count blocks ridden and fish caught. **Recently finished quests wait their turn:** the last 8 kinds finished aren't offered again straight away.
- **Server owners can change every number on this page** in `config/superawesomecraft/villages.json` (see [Playing the Test Build](Playing-the-Test-Build)). This page shows the defaults.

## Bigger villages ask for more

A quest starts appearing at its own level and keeps appearing at every level after. For each level the village is above the quest's own, the quest asks for **50% more** and pays 50% more, so the Emeralds you get per item stay the same. Visits are always one visit for the same pay. The tables below show the amount and pay at each village level.

## What levelling up needs

| To reach level | Villagers with a bed and a job | Quests finished | Of which | Raid |
| ---: | ---: | ---: | --- | --- |
| 2 | 5 | 5 |  | Raid Omen I, at most 3 waves |
| 3 | 10 | 15 |  | Raid Omen II, at most 5 waves |
| 4 | 16 | 25 | 6 Nether quests (marked below) | Raid Omen III |
| 5 | 24 | 35 | 6 End quests (marked below) | Raid Omen IV |

## Level 1: Passing through

**For:** things you could do in your first hours, or while exploring, with what's around a village.

| Quest | Type | At village level 1 | At village level 2 | At village level 3 | At village level 4 | At village level 5 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Bring Apples | Gathering | 6 for 3 | 9 for 5 | 12 for 6 | 15 for 8 | 18 for 9 |
| Bring Flint | Gathering | 8 for 3 | 12 for 5 | 16 for 6 | 20 for 8 | 24 for 9 |
| Bring wool | Gathering | 8 for 3 | 12 for 5 | 16 for 6 | 20 for 8 | 24 for 9 |
| Bring Bones | Gathering | 8 for 3 | 12 for 5 | 16 for 6 | 20 for 8 | 24 for 9 |
| Bring String | Gathering | 8 for 3 | 12 for 5 | 16 for 6 | 20 for 8 | 24 for 9 |
| Bring Feathers | Gathering | 8 for 3 | 12 for 5 | 16 for 6 | 20 for 8 | 24 for 9 |
| Bring Rotten Flesh | Gathering | 16 for 2 | 24 for 3 | 32 for 4 | 40 for 5 | 48 for 6 |
| Make Torches | Crafting | 32 for 2 | 48 for 3 | 64 for 4 | 80 for 5 | 96 for 6 |
| Bake Bread | Crafting | 6 for 3 | 9 for 5 | 12 for 6 | 15 for 8 | 18 for 9 |
| Cook Steak | Crafting | 6 for 3 | 9 for 5 | 12 for 6 | 15 for 8 | 18 for 9 |
| Make Beds | Crafting | 2 for 3 | 3 for 5 | 4 for 6 | 5 for 8 | 6 for 9 |
| Kill Zombies | Combat | 5 for 3 | 8 for 5 | 10 for 6 | 13 for 8 | 15 for 9 |
| Kill Skeletons | Combat | 4 for 3 | 6 for 5 | 8 for 6 | 10 for 8 | 12 for 9 |
| Kill Spiders | Combat | 4 for 3 | 6 for 5 | 8 for 6 | 10 for 8 | 12 for 9 |
| Make Composters | Crafting | 2 for 3 | 3 for 5 | 4 for 6 | 5 for 8 | 6 for 9 |
| Catch fish | Gathering | 5 for 4 | 8 for 6 | 10 for 8 | 13 for 10 | 15 for 12 |
| Tame an animal | Animals | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds |
| Visit an abandoned camp | Exploration | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds |
| Visit a forest | Exploration | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds |
| Visit a taiga | Exploration | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds |
| Visit a river | Exploration | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds |
| Visit a beach | Exploration | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds | 3 Emeralds |
| Visit a desert | Exploration | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds |
| Visit a savanna | Exploration | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds |
| Visit a swamp | Exploration | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds |
| Visit the snowy plains | Exploration | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds | 4 Emeralds |
| Breed Cows | Animals | 2 for 2 | 3 for 3 | 4 for 4 | 5 for 5 | 6 for 6 |
| Breed Sheep | Animals | 2 for 2 | 3 for 3 | 4 for 4 | 5 for 5 | 6 for 6 |
| Breed Pigs | Animals | 2 for 2 | 3 for 3 | 4 for 4 | 5 for 5 | 6 for 6 |
| Breed Chickens | Animals | 2 for 2 | 3 for 3 | 4 for 4 | 5 for 5 | 6 for 6 |

"16 for 3" means it asks for 16 and pays 3 Emeralds in total.

## Level 2: Settling in

**For:** some mining, a small base and a farm, a trip to a nearby structure.

| Quest | Type | At village level 2 | At village level 3 | At village level 4 | At village level 5 |
| --- | --- | ---: | ---: | ---: | ---: |
| Bring Wheat | Gathering | 32 for 4 | 48 for 6 | 64 for 8 | 80 for 10 |
| Bring Carrots | Gathering | 32 for 4 | 48 for 6 | 64 for 8 | 80 for 10 |
| Bring Sugar Cane | Gathering | 24 for 4 | 36 for 6 | 48 for 8 | 60 for 10 |
| Bring Cactus | Gathering | 16 for 3 | 24 for 5 | 32 for 6 | 40 for 8 |
| Bring Clay | Gathering | 16 for 4 | 24 for 6 | 32 for 8 | 40 for 10 |
| Bring Leather | Gathering | 8 for 5 | 12 for 8 | 16 for 10 | 20 for 13 |
| Bring Gunpowder | Gathering | 8 for 5 | 12 for 8 | 16 for 10 | 20 for 13 |
| Bring Honey Bottles | Gathering | 4 for 5 | 6 for 8 | 8 for 10 | 10 for 13 |
| Bake Potatoes | Crafting | 16 for 4 | 24 for 6 | 32 for 8 | 40 for 10 |
| Bake Pumpkin Pies | Crafting | 6 for 5 | 9 for 8 | 12 for 10 | 15 for 13 |
| Bake Cookies | Crafting | 16 for 4 | 24 for 6 | 32 for 8 | 40 for 10 |
| Bake Cakes | Crafting | 2 for 5 | 3 for 8 | 4 for 10 | 5 for 13 |
| Make Bookshelves | Crafting | 3 for 5 | 5 for 8 | 6 for 10 | 8 for 13 |
| Make Lanterns | Crafting | 4 for 5 | 6 for 8 | 8 for 10 | 10 for 13 |
| Kill Pillagers at X, Z | Combat, near a named outpost | 10 for 10 | 15 for 15 | 20 for 20 | 25 for 25 |
| Kill Creepers | Combat | 5 for 5 | 8 for 8 | 10 for 10 | 13 for 13 |
| Kill Witches | Combat | 2 for 6 | 3 for 9 | 4 for 12 | 5 for 15 |
| Visit a shipwreck | Exploration | 6 Emeralds | 6 Emeralds | 6 Emeralds | 6 Emeralds |
| Visit an ocean ruin | Exploration | 6 Emeralds | 6 Emeralds | 6 Emeralds | 6 Emeralds |
| Visit a ruined portal | Exploration | 5 Emeralds | 5 Emeralds | 5 Emeralds | 5 Emeralds |
| Visit a mineshaft | Exploration | 6 Emeralds | 6 Emeralds | 6 Emeralds | 6 Emeralds |
| Visit a desert pyramid | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit a jungle temple | Exploration | 10 Emeralds | 10 Emeralds | 10 Emeralds | 10 Emeralds |
| Visit an igloo | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit trail ruins | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit a jungle | Exploration | 6 Emeralds | 6 Emeralds | 6 Emeralds | 6 Emeralds |
| Visit the badlands | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit a mushroom island | Exploration | 10 Emeralds | 10 Emeralds | 10 Emeralds | 10 Emeralds |
| Breed Horses | Animals | 2 for 6 | 3 for 9 | 4 for 12 | 5 for 15 |
| Breed Rabbits | Animals | 3 for 5 | 5 for 8 | 6 for 10 | 8 for 13 |
| Breed Goats | Animals | 2 for 5 | 3 for 8 | 4 for 10 | 5 for 13 |
| Hunt monsters at night | Combat, on the surface at night | 12 for 6 | 18 for 9 | 24 for 12 | 30 for 15 |
| Kill Squid | Combat | 5 for 5 | 8 for 8 | 10 for 10 | 13 for 13 |
| Cure a Zombie Villager | Combat | 8 Emeralds | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Ride a horse | Animals | 500 for 4 | 750 for 6 | 1000 for 8 | 1250 for 10 |
| Bring Pottery Sherds | Gathering | 2 for 6 | 3 for 9 | 4 for 12 | 5 for 15 |
| Bring a Goat Horn | Gathering | 6 Emeralds | 6 Emeralds | 6 Emeralds | 6 Emeralds |
| Bring Honeycomb | Gathering | 6 for 5 | 9 for 8 | 12 for 10 | 15 for 13 |
| Make Copper Chests | Crafting | 2 for 4 | 3 for 6 | 4 for 8 | 5 for 10 |

## Level 3: The Nether

**For:** getting ready for the Nether and starting to explore it.

| Quest | Type | At village level 3 | At village level 4 | At village level 5 |
| --- | --- | ---: | ---: | ---: |
| Bring Nether Wart (counts toward level 4) | Gathering | 16 for 6 | 24 for 9 | 32 for 12 |
| Bring Shroomlights (counts toward level 4) | Gathering | 8 for 6 | 12 for 9 | 16 for 12 |
| Bring Weeping Vines (counts toward level 4) | Gathering | 16 for 6 | 24 for 9 | 32 for 12 |
| Bring Twisting Vines (counts toward level 4) | Gathering | 16 for 6 | 24 for 9 | 32 for 12 |
| Bring Magma Cream (counts toward level 4) | Gathering | 6 for 7 | 9 for 11 | 12 for 14 |
| Bring Ghast Tears (counts toward level 4) | Gathering | 3 for 8 | 5 for 13 | 6 for 16 |
| Brew potions (counts toward level 4) | Crafting | 4 for 10 | 6 for 15 | 8 for 20 |
| Kill Ghasts (counts toward level 4) | Combat | 3 for 10 | 5 for 17 | 6 for 20 |
| Kill Wither Skeletons (counts toward level 4) | Combat | 5 for 12 | 8 for 19 | 10 for 24 |
| Visit a Nether fortress (counts toward level 4) | Exploration | 12 Emeralds | 12 Emeralds | 12 Emeralds |
| Visit a bastion remnant (counts toward level 4) | Exploration | 15 Emeralds | 15 Emeralds | 15 Emeralds |
| Visit a crimson forest (counts toward level 4) | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit a warped forest (counts toward level 4) | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit a soul sand valley (counts toward level 4) | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Visit the basalt deltas (counts toward level 4) | Exploration | 8 Emeralds | 8 Emeralds | 8 Emeralds |
| Kill Pillagers at X, Z | Combat, near a named outpost | 20 for 16 | 30 for 24 | 40 for 32 |
| Visit a woodland mansion | Exploration | 20 Emeralds | 20 Emeralds | 20 Emeralds |
| Visit an ocean monument | Exploration | 15 Emeralds | 15 Emeralds | 15 Emeralds |
| Visit trial chambers | Exploration | 12 Emeralds | 12 Emeralds | 12 Emeralds |
| Bring Trial Keys | Gathering | 3 for 8 | 5 for 13 | 6 for 16 |
| Bring Breeze Rods | Gathering | 4 for 8 | 6 for 12 | 8 for 16 |
| Bring Echo Shards | Gathering | 2 for 10 | 3 for 15 | 4 for 20 |
| Bring Turtle Scutes | Gathering | 2 for 6 | 3 for 9 | 4 for 12 |
| Bring a Heart of the Sea | Gathering | 10 Emeralds | 10 Emeralds | 10 Emeralds |
| Make Soul Lanterns (counts toward level 4) | Crafting | 4 for 6 | 6 for 9 | 8 for 12 |
| Bring Gilded Blackstone (counts toward level 4) | Gathering | 2 for 8 | 3 for 12 | 4 for 16 |
| Kill Hoglins (counts toward level 4) | Combat | 5 for 8 | 8 for 13 | 10 for 16 |
| Kill Magma Cubes (counts toward level 4) | Combat | 5 for 8 | 8 for 13 | 10 for 16 |
| Ride a Strider (counts toward level 4) | Animals | 100 for 6 | 150 for 9 | 200 for 12 |
| Visit a Nether fossil (counts toward level 4) | Exploration | 6 Emeralds | 6 Emeralds | 6 Emeralds |

## Level 4: Getting ready for the End

**For:** Blaze Rods, Ender Pearls and finding a stronghold.

| Quest | Type | At village level 4 | At village level 5 |
| --- | --- | ---: | ---: |
| Kill Blazes (counts toward level 5) | Combat | 8 for 10 | 12 for 15 |
| Make Blaze Powder (counts toward level 5) | Crafting | 12 for 8 | 18 for 12 |
| Bring Ender Pearls (counts toward level 5) | Gathering | 12 for 10 | 18 for 15 |
| Make Eyes of Ender (counts toward level 5) | Crafting | 12 for 15 | 18 for 23 |
| Kill Endermen (counts toward level 5) | Combat | 10 for 10 | 15 for 15 |
| Find a stronghold (counts toward level 5) | Exploration | 15 Emeralds | 15 Emeralds |

## Level 5: After the dragon

**For:** the End's outer islands.

| Quest | Type | At village level 5 |
| --- | --- | ---: |
| Bring Chorus Fruit | Gathering | 32 for 8 |
| Bring Chorus Flowers | Gathering | 6 for 10 |
| Make Popped Chorus Fruit | Crafting | 16 for 8 |
| Kill Shulkers | Combat | 6 for 12 |
| Bring Shulker Shells | Gathering | 4 for 12 |
| Bring Dragon's Breath | Gathering | 3 for 12 |
| Visit an End city | Exploration | 20 Emeralds |
| Visit the End's outer islands | Exploration | 12 Emeralds |
