# Progress

Running log of what is built, how it was tested and what comes next. (PROGRESS.md did not exist before Dec 15; it starts here. Earlier steps are summarised from ARCHITECTURE.md and the approvals in chat.)

## Done

- **Step 1: world and eruptions.** Island, terrain, 8 base plots, lava rivers and eruption cycle, lava hit checks, zone labels and signposts, barrier ring. Details in ARCHITECTURE.md sections 3 and 4.
- **Zone readability and labels pass (approved Dec 15).** Cooler/darker zone colours, zone tag and popup (`ZoneController`), zone signposts, locked-zone signs. Cosmetic follow-ups were added to POLISH.md (dark upper zones and low-contrast signs, steep-slope triangle pattern, flat obsidian crystals, blotchy Ash Forest patches).
- **Step 2: digging and carrying (Dec 15).**
  - Eggs are buried with a glowing tip. Hold to dig (E, gamepad X, big DIG button on touch). Dig time depends on egg rarity and shovel tier; the server times every dig.
  - Shovel tiers in `Config.Shovels` (Wooden, Iron, Obsidian, Magma, Dragonbone): faster digging and a small chance of a rarer egg. Every player has Wooden for now; the shop is Week 2.
  - 48 eggs in play at most (26 Foothills, 22 Ash Forest), spread out, kept off steep ground, rocks and lava rivers; replacements are buried 10 s after an egg is delivered.
  - Carrying: one egg, glowing on the player's back, slows walking (rarer = a bit slower). Lava, death or leaving buries it again in its zone. Walking into your own base delivers it (counted only; nests come in Step 3).
  - Placeholder sounds (scrape loop, unearth, delivered, dropped) in `Config.Sounds`.
- **Step 2 visual pass (Dec 15).**
  - Shovel in hand per tier (`ShovelModels`, part-built placeholders, five distinct looks), equipped while digging and put away after. Procedural wind-up / stab / lean / recovery swing for R15 and R6 (`ShovelController`), speeding up with progress; dust, dirt chunks, thud and a tiny camera nudge per stab.
  - Carried egg is now drawn on each client (`EggCarryController`, `EggVisual`): squash-and-stretch pop with shockwave ring and sparks, celebrate hop, then bobbing orbit with rarity glow, light, sparkle trail, halo rings for Legendary and Mythic (Mythic hue drift). Dropped eggs fall, bounce and fade; delivered eggs shrink away. The server only publishes attributes (`CarryRarity`, `CarryZone`, `CarryEnd`, `DigStartedAt`, `DigDuration`, `DigTarget`).
  - Inventory (`InventoryUI` + `InventoryController`): HUD button, key I, gamepad Y; tabs Eggs, Shovels, Dragons (empty), Cosmetics (empty). Reads only server attributes.
  - Bug fixed: `SoundFX` wrote a restricted property, so no sound had ever played; it now uses an `AudioListener` on the camera.

## Polish pass: shovel, eggs, unearthing, death, shake, movement, sprint (Dec 15)

Status per section ("built" = code is in the place, "verified" = seen working in a playtest):

- **A. Shovel visibility:** done. Bigger blades (held at 1.3x via `ShovelModels.HAND_SCALE`), pale metal heads, bright handles, rim plate plus soft halo in the tier colour. The first screenshot (Wooden shovel raised, against lava) bloomed too white, so the halo is now fainter and the glow tints warmer; that retune was not looked at again. Only the Wooden shovel was seen in play.
- **B. Egg design:** done and seen. All six rarities were built side by side and screenshotted: speckles, scales, rarity bands, glowing seams; Legendary gold, Mythic shifting. 170 detail parts across the six eggs, all welded to one shell.
- **C. Unearthing moment:** built. A real keyboard dig ran (egg carried afterwards). The rarity banner, FOV punch and light beams were not looked at in a live screenshot and a Rare+ unearth was not driven.
- **D. Cartoon lava death:** done, tested once. Real lava death: shake and FOV punch at the catch, iris closes from 0.72 s, black at 1.22 s, new character at about 1.96 s, iris opens from the respawn spot, fully open at about 2.5 s; character anchored throughout. Respawn lands later than the 1.62 s plan because `LoadCharacter` takes time, so the black hold is nearer 0.8 s than 0.4 s. The player carried no egg in this run (egg drop was tested in the earlier visual pass). **Found and fixed:** the client input lock never ran, because this project has its own `StarterPlayer.PlayerModule` (the lookup now checks there too); the server anchor is the real lock. No screenshot of the iris mid-close; two quick deaths and R6 not tried.
- **E. Camera shake:** done. Eruption rumble, jolt at the start, then decay (applied offset about 0.2 down to 0.04 over 14 s). HUD is screen UI so it never moves. The 0 multiplier and the bomb distance falloff were not run.
- **F. Movement animation and effects:** built (`MovementAnimController`), not verified visually. It loads without errors, builds the foot emitters and speed streak, and detects ground. Walk, sprint, jump and landing looks were not screenshotted; R6 not run.
- **G. Sprint:** done on server and client. Tested: request true gives 20.8 (16 x 1.3), false returns to 16, bogus values ignored, a burst of 20 requests does not stick; real Left Shift gives server `Sprinting = true`; while digging the speed is 16 and `Sprinting` false; after the dig with Shift held and an egg carried the speed is 16.928 (the expected value). Not tested: touch button on a phone viewport, gamepad, stamina bar (off by default).


## Tested (Studio playtest, one player)

- Dig by keyboard (E): ring fills, egg comes up after the full time (2.0 s Common), egg shown on the player's back, walking speed 16 to 14.72, carry chip shown.
- Dig by the on-screen touch button (clicked with the mouse while forced visible): dig starts and the button ring fills.
- Server authority: a request from far away is denied; bogus ids (strings, nil, unknown numbers) are ignored; repeating the start request 6 times in 1.2 s neither restarted nor sped up the dig (egg still buried at 1.4 s, done at 2.06 s); there is no "finished" message a client could send.
- Cancels: letting go, walking 30 studs away, and lava catching the player mid-dig all cancel cleanly and free the egg.
- Carry loop: dig, walk home with character navigation, delivered counter went up, replacement buried about 10 s later (48 in play again). Lava catch while carrying: egg dropped, buried again in Foothills, in-play count stayed 48, player respawned at base at normal speed.
- Hands full: a second dig while carrying is denied.
- Shovel: Dragonbone (set temporarily) gave a 0.625 s Common dig and a luck bump; rules checked in bulk (luck rates match config within noise; dig times for all tiers). Default put back to Wooden.
- Spread: 48 eggs, nearest-egg spacing at least 104 studs (limit is 40), 26 and 22 per zone.
- Screenshots checked: buried egg with bare earth patch and clumps (Foothills and Ash Forest), prompt, progress ring, touch button, carry chip.

- Step 2 visual pass: real keyboard dig with shovel and orbiting egg; Common, Rare, Epic, Legendary and Mythic carried eggs (set through server attributes); drop ending (falls, fades) and fake unearth burst with ring and sparks (Epic); inventory opened with I on PC and on a simulated iPhone 17 Pro (sim viewport 750x381): fits, no overlap with banner, zone tag, carry chip or touch controls; Eggs, Shovels and Dragons tabs rendered in the edit-mode preview; console clean.

## Known issues

- **Not tested in the visual pass:** R6 rig (swing code handles it, never run); the delivered ending; a real lava drop while carrying (attribute path only); a real tap on the HUD button (opened by key); gamepad Y; Cosmetics tab render; Shovels tab in live play (preview only); portrait phones. The simulated phone still shows the "I" key cap because the simulator does not report touch input.
- **No settings screen exists** in the game, so there was nothing to check; `VFX.quality` is ready to be driven by one.

- **Not tested:** real phone and gamepad hardware (gamepad X binding and touch layout only checked through mouse clicks and screenshots); more than one player; Character Controller Library (walking speed still goes through `Humanoid.WalkSpeed` in `MovementService` until the user switches the place to it; only `apply` there needs to change).
- Eggs that were buried before an eruption can end up inside the lava rivers picked at Warning (11 of 48 in one test). Only new and returned eggs avoid river paths. That is by design for now: the player sees the glowing river sides during Warning.
- Eggs are far apart (about 155 studs on average, a 10 s run). Tune counts or add a few near the base trails when the tutorial is built.
- Touch button position is a guess beside the jump button; check it in the Device Simulator.
- Dust and the sounds were not seen or heard in captures (dust is light); judge by ear and eye next time.
- BillboardGuis do not show in the capture tool, so world-following UI is drawn as ScreenGui widgets (positioned from the egg each frame).
- Optional: set `Workspace.PlayerScriptsUseInputActionSystem` to Enabled in Studio (scripts cannot) so the default controls use the same input system; digging works without it.

## Step 3, Part 1: nests, dragons, income, HUD (Dec 15): DONE and verified in play

The style sample step was taken as already approved (the request said "the approved UI style").

- **Nests (`NestService`):** 2 of 6 nest slots unlocked (`Config.Nests.START_SLOTS`). The client only asks (`NestRequest "place", slot`). The server checks the slot, the owner, that the player is alive and carrying an egg, that the nest is unlocked and empty, distance (9 studs) and a cooldown. Hatch timer by rarity (10 s to 180 s). Hatches run on the server even when the owner is far away. Walking home no longer auto-delivers; you place eggs in a nest.
- **Hatch roll (`HatchRules`):** usually the egg's rarity, with a 6% chance of one tier higher, plus half the shovel's luck, capped at 20%. Checked over 20,000 rolls each: Common/Wooden 5.7%, Rare 6.1%, Legendary 6.0%, Mythic 0%, Common/Dragonbone 10.7% (expected 11%).
- **Hatch reveal (`HatchRevealController`):** egg shakes, then cracks with glowing seams, then a rarity burst with camera shake, then the dragon pops out with squash-and-stretch and a "RARITY NAME" banner. A lucky hatch adds gold rays, a sting and "LUCKY HATCH!". Tap to skip (tested: ends in 0.16 s, nothing left behind). Everyone nearby sees the world burst at the nest. Waits for the Welcome back panel to close.
- **Dragons (`DragonModels`, `DragonService`, `DragonController`):** chibi part-built placeholders. Each of the six types differs in size, colours, horns, wings, spikes and glow, with cartoon faces. They breathe, sway their tails, toddle about, hop and glance at nearby players. The newest 12 dragons are shown on the base; a new one pops from its nest and walks to its spot.
- **Income (`IncomeService`):** Cash per second from `Config.Dragons`, paid straight into server-owned Cash every second (no collector in Week 1). +Cash popup at the base every 4 s. Offline earnings at 50% for up to 8 h, with a Welcome back panel. Verified: 3 h away at 13/s gave 70,200 exactly.
- **HUD (`HUDController`):** Cash counter (counts up, coin icon drawn from frames), nests strip with live timers, zone tag, INVENTORY button, toasts. On PC it sits left-centre; on phones top-left with the zone tag top-right, clear of the thumbstick, RUN, jump and DIG/NEST buttons (checked on a simulated iPhone 14 in landscape). Fixes the POLISH.md items about the zone tag position, toast and chip overlap, and the inventory button crowding the thumbstick.
- **Inventory Dragons tab:** nest tiles with live "Hatches in" countdowns, then dragons grouped by rarity with counts, Cash per second and a 3D preview.
- **Save structure:** `nests`, `dragons`, `lastSeen` and `settings` in the profile, shaped for PlayerData_v1. Nothing is saved to DataStores yet (Week 2).

**Tested in play:**
- Real keyboard dig, walk home, place with E, nest timer counts down, real hatch and reveal, Ash Dragon appears, Cash rises at +1/s.
- All nests full: occupied, locked and bad slots are refused, the egg stays carried, and a "nests full" toast shows.
- Hatch while 334 studs away.
- Lava while carrying: egg dropped, player respawned.
- Offline reload, with an egg that hatched while away.
- Lucky reveal screenshot and skip.
- Phone HUD and NEST button.
- Inventory Dragons tab opened with I and a mouse click.
- Console clean.

**Bugs found and fixed during testing:**
- The nests strip was stretched by its texture.
- Dragon spots were outside the base floor.
- Dragons faced away from the base.
- The place prompt text was clipped.
- The reveal stacked on the Welcome panel.
- The eruption banner covered the Welcome panel.

**Not tested:** a real finger tap or gamepad; more than one player watching another's hatch; R6.


## Step 3, Part 2: smooth zone transitions (Dec 15): DONE and verified in play

- **Zone moods (`Config.ZoneMoods`, `Shared.ZoneBlend`, `ZoneMoodController`):** each zone has its own lighting.
  - Lowlands: the original dusk look.
  - Foothills: golden.
  - Ash Forest: gray and hazy.
  - Obsidian Caves: violet.
  - Magma Rivers: red-hot.
  - Crater Rim: smoky.
  - The Core: the hottest.

  Each mood covers ambient, fog colour, density and haze (which also tints the sky), colour grade, light shafts and bloom. The moods blend by the player's position across a soft band at each border: 56 studs, narrower at the steep upper borders, about 3.5 to 4 s of walking. The applied mood trails by 0.35 s so falls never pop. The upper zones get more exposure, so the ground, eggs and signs stay readable. `ZoneMoodController` replaces `AmbienceController` (its camera ash and Ash Storm haze moved here).
- **Ambient particles per zone,** blended the same way, scaled by Effects Quality and 0.6x on phones, capped at 90 per second in total:
  - Foothills: pollen and seeds.
  - Ash Forest: falling ash.
  - Obsidian Caves: glints.
  - Magma Rivers: embers and heat shimmer.
  - Crater Rim: ash gusts and sparks.
- **Eruption and event layers** fade in over 2.5 s on top of the zone mood: Warning, Erupting, Cooling, plus Lava Rush, Ash Storm, Meteor Shower, Mythic Hour and Super Eruption. Colours lean toward the layer's colour; numbers are added, so each zone keeps its character. The mood returns to the zone's own look afterwards.
- **Zone tag and popup:** change only 22 studs past a border, held for 0.35 s (`ENTER_DEPTH`, `ENTER_HOLD`). After a respawn or teleport they change right away.
- **Respawns and teleports:** a move of more than 60 studs in one frame makes the mood catch up in about 0.5 s instead of trailing.
- **Terrain seams:** a new material picker with a dithered gradient band and a "bridge" material at every border. Applied with `VolcanoTerrain.repaintMountain()`, which repaints only voxels that still hold the old picker's material. 72,544 voxels changed; shape, boulders and the map untouched.
- **Props:** `MapBuilder.buildEdgeScatter()` sprinkles the next zone's props into the top of the zone below, thinning downhill, clear of trails and signposts: 26 dead trees, 12 obsidian clusters, 10 magma seeps, 12 small spires.
- **Music hook:** `ZoneMoods.moods[id].music` (nil for now), plus `ZoneMoodController.getMusicVariant()` and `onDominantChanged()`.

**Tested in play:**
- Real walk from the base to Ash Forest: bands of 3.7 s and 4.1 s.
- Sprint-speed run down through two borders: bands of 2.6 s and 3.1 s, largest step per 0.1 s 0.009 density and 0.010 exposure (no pops).
- Screenshots at the start, middle and end of all five borders: popups only past the border.
- Rocking ±15 studs across a border for 6 s: no tag flicker.
- Teleport from Foothills to Magma Rivers: tag at once, mood caught up in about 0.5 s.
- Respawn from Magma Rivers: quick blend home.
- A forced Ash Storm eruption while standing on a border: the layers stacked and faded back.
- Console clean.

**Bug found and fixed:** after a teleport onto a border from far away, the tag kept the old, non-adjacent zone.

**Not tested:** The Core mood (it can only be reached in a Super Eruption); a real phone's particle load.

## Step 3, Part 3: Music and settings (Dec 15) - DONE

- **`Config.Music`** (ReplicatedStorage.Shared.Config): one entry per slot with `id`, `name`, `volume`, `loop`, `source`. It also holds which track each phase plays (`PHASE`), the fallback chain (`FALLBACK`), `CROSSFADE = 2` s, `LOAD_TIMEOUT`, the duck levels (hatch 0.45, death 0.35) and `DEATH_DUCK_TIME`. An empty `id` is a marked placeholder. All slots currently have real, tested tracks.
- **`MusicController`** (client, audio only):
  - It follows the server's Volcano attributes: Calm and Cooling play Exploration, Warning plays Warning, Erupting plays Eruption, or the event's own track when one is set.
  - Each change crossfades over 2 s. If a new change comes mid-fade, the older track stops at once, so no more than two play together (measured).
  - The event's track loads during Warning, so it starts the moment the lava comes.
  - `duck(key, level?)`, `unduck(key)` and `playSting(name)` are used by the hatch reveal. A lava catch (`LavaCaughtAt`) or a Humanoid death ducks the music.
  - Each ID is checked inside `pcall` (`GetProductInfo` must say Audio), then loaded with an 8 s timeout. A bad slot falls back along `FALLBACK`, then to silence, with no output.
  - Per-zone variants: set `ZoneMoods.moods[zone].music = "ExplorationHigh"` (or any `Config.Music.tracks` key). That track is tested but not yet assigned to a zone.
- **Settings panel (`SettingsController`, new `UITheme.settingRow / slider / choices`):**
  - A SETTINGS button next to INVENTORY. It also opens with the new Input Action `Settings` (O key; gamepad View/Select).
  - Controls: Music Volume slider, Music On/Muted, Screen Shake slider, Effects Low/Medium/High.
  - Changes apply on the client at once and are sent through `SaveSettings` after 0.4 s of quiet; `PlayerDataService` validates them.
  - Screen Shake sets `ShakeIntensity` for `CameraShake`. Effects sets `VFX.quality` (0.4 / 0.7 / 1).
  - Settings live in the profile's `settings` table, so they will be saved once DataStores arrive in Week 2.

**Tracks** (all from the Creator Store; each one loaded and played in a playtest):

| Slot | Track |
| --- | --- |
| Exploration | Animal Magic |
| Warning | Raise The Pressure |
| Eruption | Twisted Beyond Recognition (END) |
| Lava Rush | Silly Chase |
| Ash Storm | Darkness Distilled (b) |
| Meteor Shower | Apocalypse Soon 1Min |
| Mythic Hour | Star Chasing |
| Super Eruption | Last Man Standing |
| Hatch reveal sting | Spinning Around (b) (5.4 s) |
| Zone variant (spare) | Lightly Magical |

**Tested in play:**
- Load: all 10 tracks reported `IsReady` with a real length; a bogus ID did not load.
- Full natural cycle: Warning → Eruption (2 s fade) → Cooling back to Exploration → Calm. At most 2 tracks playing at once.
- Each event forced in turn (Lava Rush, Ash Storm, Meteor Shower, Mythic Hour, Super Eruption): its own track during Erupting, Exploration in Cooling, all statuses `ok`. With the preload, Mythic Hour switched 0.03 s after Erupting began.
- Hatch reveal: music ducked to 45% within 0.2 s, the sting played, then the music came back.
- Lava catch: ducked to 35%, back after about 2.6 s.
- Fallback: Eruption pointed at a bad ID → Warning track played instead. Placeholder sting → skipped. Console empty.
- Settings: volume 0.3 halves the music, mute → 0, Shake 0.25 → `ShakeIntensity` 0.25, Effects Medium/Low → `VFX.quality` 0.7/0.4. The server attributes matched. A bad payload (volume 7, effects "Ultra", NaN shake) was clamped or ignored. Gamepad: every control is selectable, and the Right key on the selected slider stepped 60% → 80% and saved.
- Screenshots of the panel and of the HUD buttons (portrait viewport).

**Not tested:** a real phone, a real gamepad (keyboard arrows used), and a drag with a real finger on the slider. Mouse drag uses the same code path but was not driven. Also, "No hazard registered for Meteors" is printed by EruptionService when Meteor Shower is forced. It is not enabled yet and is not part of this step.

## Next step

Step 3 (Parts 1 to 3) is finished. Saving is finished (see "Saving player data" below). The rest of Week 2 (upgrade shop, rarities and zones) is not started.

## Follow-up pass (Dec 15)

1. **Death timing: done.** `Config.Death` now has `ARRIVES = 1.6` and `LOAD_LATENCY = 0.35`; the server calls `LoadCharacter` at `ARRIVES - LOAD_LATENCY`. Iris starts closing at 0.6 s and closes in 0.45 s. Measured: black at about 1.07 s, new character at 1.58 s, iris fully open by about 2.0 s. Black hold about 0.5 s. Close and open stay smooth (radius eases, no jumps).
2. **Input lock: fixed and verified.** The old lookup (`GetControls`) never worked in this project. `DeathController` now sets `PlayerModule.ControlModule.Enabled`. With W held, `MoveDirection` was 0 for the whole death and movement worked again after (re-pressing W). Note: a key held through the lock does not resume until it is pressed again. Also tested: two deaths in a row (iris restarts from its current radius, both respawn, WalkSpeed back to 16, no errors); a death while carrying a Rare egg (egg dropped and reburied, toast shown, carry cleared); an R6 character (death ran, respawned, no errors; the R6 hop pose itself was not screenshotted).
3. **Screenshots:** shocked face with puffs at the catch; iris mid-close (crisp black circle, so the large-UIStroke approach works); real dug Rare egg (Foothills set to Rare for the test, restored): banner "RARE EGG", egg risen above the head with halo, cyan light beam; Rare egg in orbit; Wooden shovel raised near lava, gold rim, not blown out. The Rare beam looked heavy up close, so its radius went 1.0 to 0.7 (Epic 1.3 to 1.0). Movement: sprint pose (forward lean, arms out) and the speed streak seen; footstep dust, ember sparks and the ash trail were not clearly visible in any capture (tall grass hides the feet on the lowlands, dim rock elsewhere), so I made them larger and brighter (spark rate 7 to 18, bigger and less light-dimmed puffs, `WALK_DUST` 1 to 2) without being able to confirm the result. Jump was caught in the air once (arms up); the landing puff was not seen.
4. **Shake multiplier: verified.** `EruptionJolt` peaks at 0.42 offset normally, 0 with player attribute `ShakeIntensity = 0` (also 0 for `SuperJolt`), back to 0.37 once cleared. **Touch layout: checked** on Samsung Galaxy A06 (705x338) and iPhone 17 Pro (750x381): DIG, RUN and jump no longer crowd each other. RUN moved down to sit just above the jump button (`UDim2.new(1, -44, 1, -172)`). The simulator does not deliver mouse clicks, so the tap was tested in the simulator: tap on gives `Sprinting = true` at 20.7; tap again turns it off. A real finger tap and gamepad were not tested.

Screenshot timing note: screenshots arrive 4 to 5 s after the call, so short effects (banner, beam, iris) can only be caught by stretching their timings temporarily. I did that for the banner, beam, iris and safety timeout and restored all of them (checked in the config).

Not done: a Legendary or Mythic dig (sting, big beam), Epic, and the bomb-distance shake falloff.
## Saving player data (Dec 16): DONE and tested in Studio (one player)

All 11 items built. Everything is server-authoritative; tunables are in `ReplicatedStorage.Shared.Config.Saving`.

- [x] 1. **`PlayerDataService`** rewritten: DataStore `PlayerData_v1`, key `User_<UserId>`, `UpdateAsync` only (with `{UserId}`), no libraries.
- [x] 2. **What is saved** (compact short keys, `v` schema version, `MIGRATIONS` table + `migrate()`): Cash and lifetime Cash, shovel and owned shovels, nests (rarity, zone, absolute `hatchAt`), dragons (uid, type, rarity, mutation, level), settings, `lastSeen`, tutorial-done flag, stats (eggs dug, eggs hatched, deaths, escapes). A carried egg is never saved. Loading validates every field and falls back to defaults; a nest time later than a fresh egg of that rarity is clamped.
- [x] 3. **Loading:** 5 tries with 1/2/4/8 s backoff, defaults for new players, eggs that finished while away hatch as soon as the base loads (the reveal waits for the Welcome back panel), offline Cash 8 h at 50% through the existing `IncomeService` and Welcome back panel.
- [x] 4. **Session lock** inside `UpdateAsync` (server id + time). A fresh foreign lock cancels the claim and the join waits up to 25 s; a lock older than 150 s is taken over; every save refreshes it, the leave save clears it. A rejoin on the same server waits for the old session's last save. If a save finds the lock taken, saving stops and the player is kicked.
- [x] 5. **Saving:** autosave every 60 s, save on leave (3 rounds), `BindToClose` saves everyone with a 24 s limit. One save at a time per player, 7 s minimum gap per key, waits for the UpdateAsync request budget. Saves never come from a client request (`SaveSettings` only changes memory).
- [x] 6. **Failure safety:** a failed load gives a no-save session (default data, never written, notice with REJOIN / KEEP PLAYING). A failed save retries, keeps the data in memory and tries again after 15 s; the warning shows after 2 failed saves in a row. Logging is rate-limited (the same problem prints at most once a minute).
- [x] 8. **Wiring:** Cash, nests, dragons, income, inventory, settings and shovels already read and wrote through `PlayerDataService`, so they save and load with no change. New: `addStat`, eggs dug (`DigService`), deaths (`LavaHitService`), `ownsShovel`, `saveSoon`.
- [x] 9. **Tests:** see below.
- [x] 10. **Studio store:** playtests use `PlayerData_v1_Studio`; live servers use `PlayerData_v1`.
- [x] 11. **Saved indicator** (`UITheme.saveIndicator`, `SaveStatusController`): a small dot and "Saved" under the HUD buttons that fades in after each save; "Save failing" while saves keep failing; "Not saving" in a no-save session. It ignores input and never blocks anything.

**Tested in a Studio playtest (real DataStore, Studio store):**
- Round: real keyboard dig (eggsDug 1), place in a nest, real hatch (Ash Dragon), Cash rising, settings changed. Stopped play (leave save, lock cleared), restarted: Cash, dragons, stats and settings all came back.
- Eggs hatching while away: a Common egg (30 s) finished while I was out and hatched on return; a Rare egg's timer kept running. Offline earnings: 1:30 away gave the Welcome back panel with 44 (screenshot).
- New player: clean defaults.
- Simulated load failure (every load fails): after 5 tries the player is in a no-save session with the notice (screenshot); a save attempt is refused; the stored record (Cash 1306, rev 6) was unchanged; rejoining with the fault cleared loaded it.
- Simulated save failure: 2 failed saves gave the warning, one quiet log line, Cash kept rising in memory; two overlapping save calls ran one after the other; once the fault was cleared the next save worked and the warning went away.
- Quick leave and rejoin (also twice in a row): the rejoin waited for the old save (about 8 s because of the write gap) and loaded the newest Cash exactly.
- Session lock (fake user ids and a real join): fresh foreign lock respected (gave up after about 27 s; a real join ended as a no-save session with reason `locked`), expired lock taken over, a save from a newer version refused and untouched, a junk save sanitised (bad shovel, bad nest slots, bad rarity, out-of-range settings, far-future nest time). A foreign lock appearing while active: saving stopped, nothing overwritten, player kicked with a message.
- Autosave happened by itself at 60 s (rev and lock refreshed). Console clean apart from the one expected "no-save session" line.

**Not tested:** two clients in Studio's Local Server test (the tools here cannot start it; the lock logic was exercised with fake ids and a fake second server instead, please try it once); the REJOIN teleport (Studio refuses teleports; it now uses `TeleportAsync`, check it in a live server); a real shutdown with many players; the DataStore request budget under load. `RemoveAsync` and edit-mode writes are refused for this place, so test data is reset by overwriting with an empty record.

**Decisions to confirm:**
- Offline earnings still use the existing **Welcome back panel** (approved in Step 3, click to collect) instead of a short toast. Say if you want a toast.
- Offline earnings count only the dragons owned at load; dragons that hatch while you are away start earning after you return.
- `lastSeen` is the time of the last save, so a crash costs at most one autosave interval of offline time.
- A saved nest time is clamped to the rarity's hatch time (Rare is 40 s in `Config.Rarities`), so a hand-edited far-future time cannot lock a nest.

## Next step

Saving is finished. The Week 2 shop and upgrades are not started.

---

# Step: loading screen, title screen, "in menu" safety, panel keys (Dec 16)

## Built (all in Studio; nothing is in git, the folder has no repo)
- **`ReplicatedFirst.LoadingScreen`** (LocalScript): Hatch 'Em If You Can over the EMBERPEAK wordmark, slim ember bar with a gold head, rotating tips (10, `Config.Title.TIPS`). Real progress, weighted: world (game loaded, Volcano, 8 plots, own Plot attribute, character) 30%, player data (`DataState` ready or nosave) 35%, assets (icons, panel texture, sounds, sky faces via `ContentProvider:PreloadAsync`) 35%. Minimum 1.5 s, 20 s timeout then a message with RETRY. Sets client attributes `TitleActive` (true) and `LoadingState` (loading, done, gone).
- **`Controllers.TitleController`**: orbit camera (Scriptable, one render step, removed after PLAY), embers and ash on an invisible part riding in front of the camera, ColorCorrection + Bloom + DepthOfField (DOF only at Effects Medium and up; parented to the Camera, not Lighting, so `ZoneMoodController` never grabs them), vignette, flares from the crater every 15 to 28 s with a rumble, entrance (fade from black, wordmark slam, sparks, short shake, buttons stagger in; any input skips), menu (PLAY, SETTINGS, CREDITS), welcome-back line, PLAY transition. SETTINGS opens the existing settings panel through `PanelController`; CREDITS is a small panel.
- **`UITheme.MenuKit`** (child of UITheme): `stage`, `wordmark`, `subtitle`, `menuButton`, `eggMascot`, `vignette`, `welcomeLine`, `creditsPanel`, `loadingScreen`. UITheme also got `Motion` entries (Hover, PanelOpen, PanelClose, Slide, Fade, FadeSlow, Slam, Breathe, EaseCamera), `bindHover` (all `UITheme.button`s now glow on hover or focus), `fadeTree`, `fadeReset`, `panelOpen`, `panelClose`.
- **`Config.Title`**: every timing, tip, word, size and colour. `Config.Sounds` (placeholders UIThud, UIHover, UIOpen, TitleSlam, TitleRumble, EggTap), `Config.CameraShake` (TitleSlam, TitleRumble).
- **Server `MenuService`** + RemoteEvent `Remotes.StartGame`: player attribute `InMenu` is true from join until PLAY. While true: speed 0 and sprint blocked (`MovementService`), jump zeroed, invisible ForceField, `LavaHitService` skips the player, `DigService.checkStart` returns "menu". `requestStart` is rate-limited and refused while `DataState` is "loading". It also publishes `SavedCash`, `SavedDragons`, `MenuReturning` from the loaded profile (read only; the saving system is untouched).
- **`Controllers.PanelController`** (the I/O fix, see below), used by Inventory, Settings, Credits, and ready for the Shop key (P).
- Smooth open/close added to Settings, Inventory, the Welcome back panel and the save notice (no more snapping). `MusicController.setTitleMode` plays Exploration at 55% on the title and hands back to the normal rules on PLAY. `HUDController.showWelcome` and `HatchRevealController` wait for `TitleActive` to clear. The save notice sits low on the title so PLAY stays visible.

## The I and O key bug
**I could not reproduce it.** Real keyboard input in Studio opened and closed Inventory (I) and Settings (O) correctly before any change. Candidate causes: (1) the Input Action System route is the only path, so anything that disables or sinks `PlayContext` kills both keys; (2) no mutual exclusion, so the two panels stacked and a second press looked like "nothing"; (3) Escape only closed through `GuiService.MenuOpened`; (4) a focused text box or the title screen could swallow keys with no rule for it. `PanelController` fixes all four: every panel registers once (`register(name, {action, keys, isOpen, open, close})`), a key press arrives by the action AND a plain `UserInputService.InputBegan` fallback (de-duplicated within 0.15 s), keys are ignored while a text box is focused or the title shows, opening one panel closes the others, Escape and the Roblox menu close everything. The on-screen buttons call `toggle` directly. Tested with real keys after PLAY: I opens, O swaps to Settings, O closes, I then Escape closes; keys do nothing on the title. If it still happens on your machine, tell me what you were doing (title still showing? chat box focused?) and read `PanelController.getState().log` on the client.

## Tested (Studio, real input where noted)
- Loading screen built and shown (screenshot of a preview instance with 62% progress and a tip). Console clean.
- Title: entrance, idle (egg peeked with eyes, glow breathing), welcome-back line (set via attributes: 12.5K, 4 dragons), SETTINGS opened the real panel and closed, CREDITS opened (needed a width fix, now clamped to the screen), no-save notice shown low over the title, nothing but the title visible (HUD hidden), I and O blocked on the title.
- PLAY (Enter key): flare and flash, menu fade, camera eased to behind the character, HUD faded in, `InMenu` false, walk speed back to 16, camera Custom FOV 70, title guis destroyed, controls back. The final camera offset after the default camera took over was 4.3 up and 12.2 behind, matching the old view.
- Layouts checked: portrait (the Studio viewport is 472x1124) and a forced 472x266 landscape shape (compact left stack).

## Not verified
- A real phone, a gamepad (selection logic is written: PLAY is selected when the preferred input is gamepad, and selection returns to PLAY if lost), touch tap-to-skip.
- The 20 s loading stall and RETRY on screen (not captured). Preview of the stall panel not captured.
- The wide desktop look of the volcano: the Studio viewport is tall, so the 16:9 framing of the cone is untested. Check `Config.Title.CAMERA` (RADIUS 1120, HEIGHT 70, TARGET y 205, FOV 62) on a wide window.
- Death then respawn: the title is destroyed on PLAY and `TitleController` does not run again, so respawn cannot bring it back; not driven through a death in this pass.
- Frame cost on a low-end phone (embers are scaled by Effects Quality and 55% on touch devices).

## Left to do
- Second and third visual refine passes on a wide window; tune the camera and the wordmark heat.
- Test the 20 s stall with RETRY.
- Wire a final sound for UIThud, TitleRumble and TitleSlam (see POLISH.md).

---

# Fixes: title no-save notice, jump dust, Studio save recovery (Dec 16)

## 1. Stray rectangles after PLAY: fixed
- **Cause:** not title glow or selection frames. The two rounded rectangles were the buttons of the "Progress won't be saved" notice (REJOIN orange, KEEP PLAYING gray). `SaveStatusController` shows that notice over the title in a no-save session and nothing closed it when PLAY finished. The title's own guis (`TitleBackdrop`, `TitleUI`, `TitleFade`) were already destroyed correctly.
- **Fix:** a notice that appeared over the title now closes when `TitleActive` turns false (pressing PLAY counts as KEEP PLAYING). The "Not saving" indicator stays in the HUD. A notice that appears after the title is unchanged.
- **Tested:** PLAY with the mouse (button path) and with Enter: no `Title*` or `SaveNotice` gui left, `GuiService.SelectedObject` nil, HUD only in the screenshot. **Not tested:** gamepad (no way to send controller input here).

## 2. Jump dust: replaced
- The flat white ring (`VFX.shockwave`) is gone from jump and landing. New `VFX.dustCloud(position, normal, tint, scale)`: big puffs out and up, small low puffs overlapping them, and a quick low ring of dust at the start. One anchored part with 3 ParticleEmitters, eased (drag, growth keyframes, fade-in then smooth fade-out), 0.5 to 0.8 s, warm cream mixed with the ground tint (never pure white). At most `MAX_ALIVE` (6) clouds at once, removed by `Debris`. Counts go through `VFX.count`, so Effects Quality Low gives fewer particles.
- All numbers are in `Config.Movement.FX.JUMP_DUST`. Hard landings scale the cloud by fall strength (`LAND_SCALE_MIN`..`MAX`). There is no double jump in the game; pass a larger `scale` when one exists.
- `MovementAnimController`: takeoff and strong landings call `dustCloud`; the landing foot dust and sparks are unchanged. `VFX.shockwave` is still used by the dig effects.
- **Checked:** a real jump creates the cloud; frozen frames (emitter `TimeScale = 0`) at 0.1 to 0.3 s from a few angles show soft cream-tan puffs. **Not verified:** the fade-out timing live (screenshots are stills), Low quality counts, a phone. In the orange dusk the cloud is subtle by design; if you want it more visible raise `ALPHA` toward 0.2 or `PUFF_SIZE_END`.

## 3. "Not saving" in Studio: root cause and fix
- **Cause found (Output + probe):** `PlaceId = 0`; `GetAsync` and `UpdateAsync` failed with "You must publish this place to the web to access DataStore". The window was an unpublished local file. Not a stale lock, throttling or back-to-back playtests. After publishing loads work.
- **Messages:** load and save failures now say why (`describeError` in `PlayerDataService`): place not published, Studio API access off (names the setting), throttled, DataStore unavailable, other DataStore error; a lock block says who holds it and how old it is; the no-save line gives the reason in words. Unpublished and API-off stop retrying at once (retries cannot fix them).
- **Lock handling:** release on leave, on `BindToClose` and on Studio stop already existed and was verified (see below). New: locks now carry `studio = true`; in **Studio only** a lock from another session older than `Config.Saving.STUDIO_STALE_LOCK` (8 s) is taken over with a clear warning ("took over a stale save lock ... No data was changed"). Live servers still wait for `LOCK_TIMEOUT` (150 s) and keep the two-server protection; saves still refuse and kick if the lock was taken. No data is deleted or reset.
- **Tested (Studio, real DataStore, one player):** fresh playtest loads (`DataState ready`); a save gives `SaveCount 1` and the "Saved" indicator after PLAY (screenshot); settings (shake 0.5, effects Low) persisted across Stop and replay; normal Stop releases the lock (next start loads at once, no takeover); a fake 3 s-old foreign lock (a crashed session) was taken over on the next start with the warning, data intact; 3 back-to-back playtests all loaded in 0 s of waiting.
- **Not verified:** the live published game; two real players or two servers at once (a real second server with a fresh lock still blocks, by the unchanged code path); the exact wording of the "API access off" message (the real error text was not available to trigger); a real abrupt Studio kill (simulated with a fake lock, because the tools stop play cleanly); the other two Studio windows that were open earlier were not touched.
