# Devlog

Newest first. Dates follow the project's git history. Pictures come from December 30 unless the caption says otherwise.

## December 30, 2026: six dragons and a partner

The placeholder dragons are gone. There are now six sculpted ones, and you can pick one to follow you, fight beside you and use a special attack. Before this, dragons only sat at home and earned Cash; now they come along on the climb. The first minutes were also too slow: a scripted new player on a PC needed 97 seconds to get their first egg. Faster movement and a clearer path to the first egg brought that down to 16 seconds in the same kind of test.

![An Ember Dragon breathes fire at three enemies](screenshots/10-partner-fight.jpg)

## December 30, 2026: thick lava and three restyled zones

Lava used to be a flat red sheet. Now each river is one thick body that rolls, piles up behind walls and spills over, and glowing cracks show where it is heading. Ash Forest, Obsidian Caves and Magma Rivers also got new walls, gates and landmarks. The problem: one night of building took the game file from 13.5 to 48 MB, nearly all of it from shapes that had been joined together. Cutting that down brought the file to 19 MB.

![Lava pouring down the volcano](screenshots/06-eruption.jpg)

## December 29, 2026: running past the chutes

Chutes are slides that take you down the volcano quickly. There are 80 of them, and players running along a wall could get caught on the exits. In the first check, a real character got past in only 56 of 75 runs. The ground beside the exits was reshaped so it guides you around them. After that, the character ran past all 80 exits in both directions without stopping.

![A walled path in Ash Forest](screenshots/03-ash-forest.jpg)

## December 28, 2026: lighter and clearer on phones

I played the game on my own phone that day, and what I noticed led to these fixes. The first view drew 993,000 triangles, which is a lot for a phone, so distant details were simplified until it was 702,000. The phone screen got slimmer too, with small icon buttons and one pop-up at a time. Enemies got their own sounds, and the paths now line up with their gates. The fixes themselves were checked with the phone layout in Studio.

![The phone layout, simulated in Studio](screenshots/14-phone-layout.jpg)

## December 25, 2026: a dragon on the crater

A giant dragon now sleeps around the top of the volcano, and it wakes up and roars when an eruption starts. It gives you something to look at from anywhere on the map. The bases became dragon hatcheries, and the Foothills became a valley of windmills and tulips. All that detail made the first view from a base too heavy, at 2.27 million triangles. Simpler shapes for faraway things brought it down to 985,000.

![Foothills, with the crater dragon above](screenshots/02-foothills.jpg)

## December 24, 2026: finding the art style

Until now each part of the world had its own look. I settled on one style: blocky, colorful and mechanical, with gears, roofs and dragon faces. It is written down as a guide, with a kit of building pieces to go with it. The first try looked gray and foggy, with trim that glowed like neon. I asked for clear, sunny light when the volcano is calm, and a deep red sky only during eruptions. The camera now also pulls back as you climb, so the view opens up near the top.

![The Obsidian Caves gate, the first thing built in the new style](screenshots/04-obsidian-caves.jpg)

## December 23, 2026: enemies that hit back

Enemies got full attack animations, and players got a health bar. If your health runs out you are knocked out and lose only the eggs you are carrying. Each enemy causes its own cartoon reaction, to keep it light. One problem was that a good stomp sometimes did not count when the connection was slow. That was fixed, and one fall now always gives one stomp.

![Digging in Obsidian Caves, where enemies can interrupt you](screenshots/07-digging-an-egg.jpg)

## December 22, 2026: four enemies

The climb needed something to dodge, so four enemies moved in: Pebble Crawler, Cinder Hopper, Shard Beetle and Molten Blob. You beat them by jumping on their heads, and the blob splits in two. The problem was new players, who had enough to learn already. Enemies in the Foothills now leave you alone until you hatch your first egg.

![The four enemies](screenshots/11-enemies.jpg)

## December 18, 2026: paths that really work

The volcano is a ring of long, winding routes, and some of them had spots that Roblox's pathfinding could not get through. Checking the routes step by step showed 8 failures out of 212 steps in Magma Rivers and 2 out of 185 in Obsidian Caves. Some landmarks were standing in gaps in the walls, and a few steep slopes broke the walkable surface. The landmarks moved, and flat strips of paving fixed the slopes. After that, every step on all eight routes passed.

![Magma Rivers](screenshots/05-magma-rivers.jpg)

## December 17, 2026: a shop and a real climb

Cash finally had a use: better shovels, faster running, higher jumps and room for more than one egg. The straight walk up became long routes with gates, ledges and slides, and Obsidian Caves and Magma Rivers opened for the first time. Placing the slides was harder than it sounds, because the first ones sat too close to the path. A small planning tool now picks places that keep clear of the trail, and it placed all 80.

![The game on December 17](screenshots/2026-12-17/03-gameplay-hud.jpg)
*The game on December 17, 2026.*
