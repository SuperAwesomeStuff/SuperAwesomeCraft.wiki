# Day and Night

**Status:** In the build (0.9.0). The numbers will change once we've playtested.

## What's different

- **Sleeping doesn't skip the night.** You can still sleep in a bed to set where you respawn, but the night carries on. **Phantoms are turned off**, so you don't need to sleep at all.
- **The day is half again as long.** Daytime lasts 15 minutes instead of 10. The night stays 10 minutes. That's close to Terraria, where the day is 15 minutes and the night 9.
- **Villages run on the longer day.** The amount a village wants to buy each day resets every 25 minutes, one whole day and night.
- **There's a reason to go out at night.** The village quest **Hunt monsters at night** only counts monsters you kill outside, under the sky, at night.

## Why

In the first playtest, sleeping skipped every night, so the surface was never dangerous and armour hardly mattered. Taking sleep away on its own would make nights a chore, so the day got longer to give you more time to build and explore, and the night quest makes going out worth it.

If you run a server and want nights skippable again, set the vanilla `players_sleeping_percentage` game rule back to 100 or less. For Phantoms, turn the `spawn_phantoms` game rule back on. The day length is in `config/superawesomecraft/day-and-night.json`.
