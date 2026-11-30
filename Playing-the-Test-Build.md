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

## Changing the enchanting costs

All enchanting costs are in `config/superawesomecraft/enchanting.json`. It appears the first time the server (or a singleplayer world) starts. Edit it and run `/reload`; players see the new costs straight away. Delete the file to get the defaults back. After installing a new build, delete it once so you get that build's costs.

## What the server writes down

To learn how the new systems get played, a server running the mod keeps a log in `world/superawesomecraft/playtest/`. It records:

- when you join and leave
- what you enchant, remove and upgrade at the table, and what it cost
- when your gear hits 0 durability, and when you repair it
- when you combine books at the anvil
- where and how you die, and when you change dimension
- every 5 minutes: where you are, your health, and the gear you're carrying
- how much you use enchantments like Excavating, Felling and Magnetism
- when villages start, move or end, and when a villager becomes a Steward
- what you do for village quests: what you hand in, finish or drop, and what it paid
- when a village's level-up raid starts, and whether it's won or lost
- the standing you earn with a village by being there, and when you reach a new discount
- when you get or use a Villager Charter
- when you start a Builder's job, and when he finishes
- what you sell to villagers, and for how much

It doesn't record chat or anything outside the game. It stays on the server; we only read it to see what to change. Singleplayer worlds don't keep it. To turn it off on your own server, set `"enabled": false` in `config/superawesomecraft/playtest-log.json` and restart.
