# Emberpeak

*Hatch 'Em If You Can*

A Roblox collect-and-hatch simulator with an escape twist. Players dig dragon eggs out of an erupting volcano, carry them home before the lava arrives, and hatch dragons that earn Cash every second. Cash buys the speed to climb higher, where the eggs are rarer and the escape window is shorter.

This repository is a public devlog: documentation and progress notes for a game in active development. The game itself is built in Roblox Studio and is not published here.

## What is built

- **World:** a terrain-sculpted volcano island with height-based zones, eight base plots around the foot, zone signposts and a barrier ring that gates the upper zones.
- **Eruptions:** a timed cycle of calm, warning countdown, lava rivers pouring down fairly chosen sides, and cooling. Lava hits are checked on the server and send players back to their base. An event framework supports variants such as Lava Rush and Ash Storm.
- **Digging and carrying:** hold to dig buried eggs, with dig time set by rarity and shovel tier. One egg is carried at a time, and the carry slows the player.
- **Nests, hatching and income:** nests with hatch timers, a hatch reveal sequence, part-built placeholder dragons, Cash income per second and offline earnings.
- **Interface:** HUD, inventory, settings panel, loading screen and title screen, all from one theme system and laid out for phone, PC and console.
- **Audio and atmosphere:** music that follows the eruption phase, plus per-zone lighting, fog and ambient particles that blend smoothly across zone borders.
- **Feel:** sprint, a cartoon lava death, camera shake and a soft dust cloud on jumps.
- **Saving:** DataStore saving with a session lock, autosave, retries and a safe no-save mode.

## How it is built

- **Roblox Studio and Luau.** Scripts are organised into server services, client controllers and shared modules.
- **Server-authoritative design.** The server owns Cash, eggs, dragons, digging and lava hits. Clients only draw effects and send small requests, which the server validates for distance, ownership and cooldowns. Digging, for example, has no "finished" message a client could fake.
- **Data-driven content.** Zones, dragons, rarities, shovels and events are rows in config tables, so new content does not need new code.
- **DataStore saving with session locking.** One service owns all player data. It writes with `UpdateAsync`, uses a compact versioned save format with migrations, and takes a lock on each record so two servers cannot overwrite each other. A stale lock from a crashed server expires, loads retry with backoff, and a failed load puts the player in a no-save mode instead of risking their data. Load failures log a plain reason.
- **UI theme system.** Every screen is built from one theme module: dark basalt panels, ember and gold highlights, one font family, one icon style, shared press and hover feedback, and automatic scaling and gamepad selection.
- **Effects stay light.** Effects run on the client, scale with an Effects Quality setting and are capped for phones.

Full details are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and the build log with test notes is in [docs/PROGRESS.md](docs/PROGRESS.md).

## Roadmap

- **Next:** upgrade shop (speed, jump, carry capacity, luck), all rarities with Obsidian Caves and Magma Rivers, and live-tunable config.
- **Hooks:** Dragon Index collection book, daily login rewards and a daily Super Eruption, rebirth, a squad bonus for friends who escape together, and fusing duplicate dragons.
- **Launch prep:** ground-arrow tutorial with a guaranteed early Rare egg, game passes and developer products, sound and screen-shake polish, and testing with a small group of players.
- **After launch:** the Crater Rim zone, then one new mythical creature every two to three weeks, starting with the Phoenix, with new zones, eruption types and limited events in between.

## Built with

Roblox Studio, Luau and Claude Code.

## Screenshots

Work in progress, captured in Roblox Studio. More coming as the game develops.

![Title screen](screenshots/01-title-screen.jpg)

![Gameplay HUD](screenshots/03-gameplay-hud.jpg)

![Inventory, eggs](screenshots/04-inventory-eggs.jpg)

![Inventory, dragons](screenshots/05-inventory-dragons.jpg)

![Settings](screenshots/02-settings.jpg)
