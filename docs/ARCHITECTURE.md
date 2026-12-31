# How Emberpeak is built

A short overview. The game's code is private.

## Three groups of code

- **Server:** runs the rules. It keeps track of the eruption, eggs, dragons, Cash, enemies and saving.
- **Client:** runs on each player's device. It handles the camera, menus, sound and effects.
- **Shared:** used by both, such as prices, dragon stats and the shape of the lava.

A device asks the server to do something, and the server decides what happens.

## Content lives in tables

Zones, dragons, eggs, shovels and enemies are rows in tables. Changing how fast a dragon earns or what a shovel costs means changing a number in one place.

## The eruption

The volcano moves through calm, warning, eruption and cooling. When it erupts, the server picks which sides the lava takes. The lava you see and the lava that hurts you use the same shape, so what looks safe is safe.

## The world

The walls, gates and towers are made from a small kit of building pieces, following a written style guide with colors and sizes for each zone. Each area also has a budget for how much detail it may draw, so the game has a fair chance on phones.

## Moving things

Dragons, enemies and windmills are animated on each player's device. Things far away move with less detail, which saves work.

## Saving

Progress saves automatically. Saves have a version number, so a save from an older build still loads after an update.

## How we test

Claude Code starts the game in Roblox Studio, plays through a situation with scripts, reads the results and looks at screenshots. I play it myself and decide whether it feels right. I have also played an earlier version on my own phone. More phones, a gamepad and playing with friends are still on the list.
