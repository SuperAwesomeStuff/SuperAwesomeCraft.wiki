# Playing the Test Build

**Status:** Decided. This is how to play the current test build.

Every test build is on the [Releases page](https://github.com/SuperAwesomeStuff/SuperAwesomeCraft/releases). Each release has two downloads:

- **`SuperAwesomeCraft-<version>.mrpack`**: the modpack, for playing.
- **`SuperAwesomeCraft-<version>-server.zip`**: everything you need to host a server.

## Playing

1. Install [Prism Launcher](https://prismlauncher.org/) or the [Modrinth App](https://modrinth.com/app).
2. Download the `.mrpack` from the latest release.
3. **Prism:** Add Instance → Import → pick the `.mrpack`. **Modrinth App:** the `+` button → From File → pick the `.mrpack`.
4. Launch it. Singleplayer works too, if you want to try things on your own.

When a new build comes out, import the new `.mrpack` the same way.

## Hosting a server

1. Install **Java 25** (for example from [Adoptium](https://adoptium.net/)).
2. Download the `-server.zip` and unzip it into an empty folder.
3. Read the [Minecraft EULA](https://aka.ms/MinecraftEULA). If you agree, open `eula.txt` and change `eula=false` to `eula=true`.
4. Run `start.bat` on Windows, or `start.sh` on Mac or Linux.
5. The server uses port 25565. The zip's `README.txt` has the details.

## Settings files

The mod's settings are in `config/superawesomecraft/`, one file per system: `enchanting.json`, `villages.json`, `graves.json`, `beacons.json`, `minecarts.json`, `day-and-night.json` and `playtest-log.json`. Each one appears the first time the server (or a singleplayer world) starts. Edit it and run `/reload` (or restart); delete it to get the defaults back.

**Updating to a new build:** your files are kept, so you keep any changes you made. If a new build changes a setting, its release notes say which file and what to do. If they don't mention settings, nothing changed and you can leave your files alone.

## Changing the enchanting costs

All enchanting costs are in `config/superawesomecraft/enchanting.json`. Edit it and run `/reload`; players see the new costs straight away.

## Changing village settings

Village numbers are in `config/superawesomecraft/villages.json`, which works the same way. You can change:

- **The Builder:** `builder.enabled` turns him, his bench and blueprints on or off (on by default). While he's off, his bench and blueprints can't be crafted, villagers won't take the bench as a job, and any Builder loses the job. `builder.work_range` is how close to a building he has to be to work on it, and `builder.max_blueprint_size` the longest side of a copied build.
- **Levelling up:** how many villagers and quests each level needs, the raid's Raid Omen level, and the most waves it can have (0 means a normal raid).
- **The quest board:** how many quests it offers, how many can be in progress, how often it refreshes, the reroll fee, and how much quests grow in bigger villages.
- **Every quest:** its amount, pay and the level it starts at, or `"enabled": false` to stop offering it.
- **Standing bands, crowding, Hero of the Village's discount** (on or off) and **free Charters** per Wandering Trader.

If the file has a mistake, the server keeps the old settings and says so in the log. Turning the Builder on or off needs a `/reload` (or restart) for the recipe to appear or go.

## Changing grave settings

Grave settings are in `config/superawesomecraft/graves.json`, which works the same way. You can change:

- `enabled`: turn graves off, so things drop on the ground as in normal Minecraft.
- `owner_only`: whether only the owner can open or mine a grave (on by default). Creative players always can, so admins can clear graves.
- `restore_slots`: whether sneak-right-clicking puts things back in the slots they came from.
- `location_in_chat`: whether you're told where your grave is when you die.
- `search_distance`: how far from where you died the game looks for room for the grave.
- `protect_void_deaths` and `protect_lava_deaths`: whether falling into the void or dying in lava leaves a grave.

## What the server writes down

To learn how the new systems get played, a server running the mod keeps a log in `world/superawesomecraft/playtest/`. It records:

- when you join and leave
- what you enchant, remove and upgrade at the table, and what it cost
- when your gear hits 0 durability, and when you repair it
- when you combine books at the anvil, move enchantments to a new item, or put together or take apart an Armored Elytra
- where and how you die, and when you change dimension
- every 5 minutes: where you are, your health, and the gear you're carrying
- how much you use enchantments like Excavating, Felling and Magnetism, and how long you spend riding horses, minecarts and boats
- when villages start, move or end, when a villager becomes a Steward, and when villagers take other jobs
- what you do for village quests: what you hand in, finish or reroll, and what it paid
- when a village's level-up raid starts, and whether it's won or lost
- the standing you earn with a village by being there, and when you reach a new discount
- when you get or use a Villager Charter
- when you start a Builder's job, and when he finishes
- what you buy from and sell to villagers, and for how much
- when you breed a horse, donkey or mule, and how good the foal is
- when you drink a Potion of Teleportation, and where it took you
- when you place a beacon, change its effects, or its pyramid's power changes
- when you beat the piglin necromancer
- when you die and leave a grave, and when you collect or mine it (and how long it took)
- which graves are still waiting to be picked up when the server stops

It doesn't record chat or anything outside the game. It stays on the server; we only read it to see what to change. Singleplayer worlds don't keep it. To turn it off on your own server, set `"enabled": false` in `config/superawesomecraft/playtest-log.json` and restart.

## Changing minecart speed

The top speed of normal minecarts is `max_speed` in `config/superawesomecraft/minecarts.json`, in blocks a second (1 to 1000, starting at 1000, so in practice the track decides). Classic copper minecarts always keep vanilla's 8. Edit it and run `/reload`, or restart the server.

## Changing beacon settings

Beacon numbers are in `config/superawesomecraft/beacons.json`: how much power each pyramid block gives (`block_power`), the range with no power left over (`base_range`, 20), what each extra effect or level costs (`step_cost`, 100) and the most pyramid layers counted (`max_layers`, 6). Edit it and run `/reload`, or restart the server. See [Beacons](Beacons).
