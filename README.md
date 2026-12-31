# Emberpeak

![Lava pours down the volcano during an eruption, with a giant dragon awake on the crater](screenshots/06-eruption.jpg)

**A Roblox game where you run up an erupting volcano, dig up a dragon egg, and get it home before the lava catches you.**

The eggs hatch into dragons. Dragons earn Cash, and Cash gets you higher up the volcano, where the eggs are rarer and the run home is longer. The danger is the volcano, not other players: nobody can steal from you.

![A player runs downhill with an egg and a small red dragon while lava pours over the wall behind](screenshots/escape.gif)

I design and direct the game, and I build it with [Claude Code](https://claude.com/claude-code). I decide what the game is, how it should look and feel, and what is good enough. Claude Code writes most of the code and builds in Roblox Studio with me. I'm a first-year AI major, and this is my first Roblox game.

**Status:** in development, not released yet. It has been tested in Roblox Studio on a PC, and I played an earlier version on my own phone. Testing on more phones, with a gamepad and with friends is still to do.

## What's new

*December 30, 2026*

- **Six new dragons**, each with its own shape and way of fighting.
- **A partner dragon.** Pick one of your dragons and it follows you up the volcano and fights beside you.
- **Thick lava.** It rolls, piles up behind walls and spills over them.
- **A new look** for all four zones, the bases and the crater.
- **A faster start.** You reach your first egg much sooner.

The full story, day by day, is in the [devlog](DEVLOG.md).

### Before and after

Two weeks apart: December 17 on the left, December 30 on the right.

| | Before | After |
| --- | --- | --- |
| **The volcano** | ![The old volcano: a bare hill with a flat red sheet of lava](screenshots/2026-12-17/01-title-screen.jpg) | ![The new volcano: walls, windmills, crystals and a dragon on the crater](screenshots/after-volcano.jpg) |
| **The dragons** | ![An old dragon made of simple round shapes](screenshots/2026-12-17/05-inventory-dragons.jpg) | ![The new Ember Dragon on a stone stand](screenshots/after-dragons.jpg) |

## A tour of the volcano

**Foothills.** Tulip fields and windmills. Common eggs, and a short run home.

![Foothills](screenshots/02-foothills.jpg)

**Ash Forest.** Burnt trees, bells and fires behind the windows.

![Ash Forest](screenshots/03-ash-forest.jpg)

**Obsidian Caves.** Purple crystal behind a big gate. You need better gear to get in.

![Obsidian Caves](screenshots/04-obsidian-caves.jpg)

**Magma Rivers.** Forges and lava wheels, right under the crater dragon.

![Magma Rivers](screenshots/05-magma-rivers.jpg)

### Dig, hatch, collect

| Digging up an egg | Your base |
| --- | --- |
| ![Digging up a Rare egg](screenshots/07-digging-an-egg.jpg) | ![A base with eggs in nests and sleeping dragons](screenshots/12-base-with-dragons.jpg) |

![An egg cracks open and a Crater King appears](screenshots/hatch.gif)

### The dragons

From left to right: Ash, Ember, Obsidian, Magma, Crater King and Core Wyrm.

![All six dragons in a row](screenshots/09-dragons.jpg)

| A partner dragon in a fight | The enemies |
| --- | --- |
| ![An Ember Dragon breathes fire at three enemies](screenshots/10-partner-fight.jpg) | ![Pebble Crawler, Cinder Hopper, Shard Beetle and Molten Blob](screenshots/11-enemies.jpg) |

### The screens

| Title | Shop | Phone layout (simulated in Studio) |
| --- | --- | --- |
| ![Title screen](screenshots/01-title-screen.jpg) | ![Shop](screenshots/13-shop.jpg) | ![Phone layout](screenshots/14-phone-layout.jpg) |

## How it's built

- **Roblox Studio and Luau**, with Claude Code connected to Studio so it can build, run the game and take screenshots.
- **The server decides what matters**, such as Cash, eggs and damage. Your device draws the effects.
- **Dragons, zones and prices are rows in tables**, so most changes are a number and not new code.
- **One style guide for the world and one theme for the screens**, so everything looks like the same game.

There is a little more in [How Emberpeak is built](docs/ARCHITECTURE.md). The game's code is private.

## What I learned

- Being specific matters when you build with AI. "Make it look better" is a wish. A list of what finished looks like gets much better results.
- Play your own game. The tests passed, but when I recorded myself playing, I felt too slow and a pop-up covered my character for most of a minute.
- Looks aren't enough. I put a lot of work into the world before I checked how long a new player waits for their first dragon. Now that comes first.

## Roadmap

- **Next:** testing on more phones, with a gamepad and with friends, and reasons to come back every day.
- **Then:** new goals for players who have hatched everything, and more to do together.
- **Later:** release, and new places to explore.
