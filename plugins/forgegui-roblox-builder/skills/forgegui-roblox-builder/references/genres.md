# Genres: what a first build must have

For each common genre: the first 30 seconds, the core loop, the progression ladder, the UI it
needs, its juice moments and what you build for it. Use the brief and the look-spec
(`references/showcase-flow.md`) to plan before building, then build the smallest playable loop
in that order. Every game's world and systems are built for it; reusable modules are tools,
never a template, and the user's references win. Restyle, re-icon and rename reused UI for this
game; maps are always built for the game. Games are described by their patterns only: no game
names, logos or branded UI. **World:** lines give the map pattern. **Look:** lines give UI style
choices from `references/ui-styles.md` (first choice, then alternatives) and the HUD archetype
number from `references/hud-layouts.md`. They are the fallback when the brief and the user's
references find nothing usable; the user's references win.

## Simulator (collect, sell, upgrade, rebirth)

Build: your own currency, collect, backpack, sell and upgrade modules, then
areas, rebirth and pets; a map of themed areas from the look-spec's layout; a rail-and-readouts HUD in this game's theme.

- **First 30 s:** spawn facing glowing collectibles; one press or touch fills the backpack bar a
  little and pays a pop and a sound; the objective says what to collect.
- **Loop:** collect until the backpack is full → sell (pad or Sell button) → spend on a bigger
  backpack or stronger collecting → collect faster.
- **Ladder:** upgrades (many small, growth 1.1 to 1.5) → areas behind gates (3 at least, each
  several times richer) → rebirth (a reset for a permanent multiplier) → pets that multiply. In a
  pet simulator pets come first, not last: the spawn's egg stands sell a cheap first egg the
  player can afford within about 2 minutes, and its hatch is the first big moment.
- **UI:** currency and backpack readouts, the main Collect button, rail with Shop, Upgrades, Areas,
  Rebirth, Sell; objective line; backpack-full alert.
- **Juice:** collect pop with a rising streak, sell coin burst and count-up, upgrade level-up
  burst, unlock and rebirth as large moments.
- **World:** spawn hub with egg stands in an arc facing spawn, zones behind gates labelled with
  their cost, colour-coded green → orange → purple → rainbow; one zone built from the collectible;
  a beamed or neon landmark beyond the first gate.
- **Look:** Chunky Sim (or Stud Slab, Pastel Soft); HUD 2, corner-light, currency mid-left.
- **Read:** area gates with prices and safe arrivals; a sell destination that empties the backpack;
  rebirth with a growing price, a reset and a permanent multiplier; pets with shown egg odds and equip limits.

## Training simulator ("+1" stat, treadmills, lifting)

- **First 30 s:** spawn next to the first training station; using it shows "+1" popups and the stat
  climbing.
- **Loop:** train a stat → it makes the player faster or stronger → that opens better stations
  and harder challenges (races, lifts, boss doors with stat requirements) → which pay more.
- **Ladder:** stations by required stat (a row of tiers), zones by required stat, rebirth.
- **UI:** the stat big and central-left, the next station's requirement, a training multiplier.
- **Juice:** "+N" popups per tick, tier-coloured station effects, a big moment on each new tier.
- **World:** a row of stations rising in tier colour toward a tall landmark; studs only as a
  colour-blocked surface, never a bare studded baseplate.
- **Look:** Candy Tab (or Stud Slab, Glossy Bubble); HUD 2.
- **Read:** training ticks and station requirements; rebirth with a growing price, a reset and a
  permanent multiplier; rarity-coloured effects from `references/ui-palettes.md`.

## Obby (obstacle course)

Build: stages, checkpoints and a stage counter; movers
and hazards; a slim HUD: stage, progress, skip.

- **First 30 s:** the first jumps are easy and wide, visible from spawn, with the first
  checkpoint within 20 s.
- **Loop:** attempt a stage → fail back to the checkpoint quickly → pass → checkpoint and a stage
  counter tick up.
- **Ladder:** stages that introduce one obstacle at a time (gaps, moving platforms, spinners,
  lava), then combine them; difficulty in waves (hard stage, easy stage) rather than a straight
  ramp; optional skips or a stage select for returning players.
- **UI:** stage number, a progress bar of the course, a respawn-at-checkpoint button, a run timer
  with the saved personal best beside it; after several deaths on one stage, offer a hint or the
  skip.
- **Juice:** checkpoint touch (sound, burst, colour change of the pad), a "Stage N" banner, a
  satisfying fall reset (quick fade, not a long death), "New best!" when a run beats the record, a
  finish celebration.
- **Fair hazards:** one kill colour across the whole game, a warning before anything vanishes or
  moves into the player, and a conveyor's direction drawn on its surface.
- **World:** vertical, one colour per section, checkpoints on wide coloured pads, a goal beam into
  the sky visible from the lobby; height 0 to 150+ studs.
- **Look:** Candy Tab (or Stud Slab, Glossy Bubble); HUD 2 with 11 (stage as objective text).
- **Read:** sightlines, fall recovery, and moving obstacles with predictable warning and timing.

## Tycoon (build a base that earns)

Build: plots, a claim pad, droppers, conveyors, collectors and buy buttons; plots around a plaza in this game's setting; a cash readout and in-world prices.

- **First 30 s:** the player claims a plot (a big glowing pad) and the first button costs nothing
  or almost nothing, building the first machine at once.
- **Loop:** machines earn into a collector → walk to it (or auto-collect) → buy buttons that build
  the next machine, wall or upgrade, each button revealed as the previous is bought.
- **Ladder:** a chain of buttons (cheap and fast first, then pricier), floors or wings, an
  automation upgrade, a rebirth that rebuilds faster.
- **UI:** cash and income per second, the next button's price shown on the button in the world,
  a collect prompt; few menus.
- **Juice:** each build pops in (parts rise or scale in with Back Out, a dust burst), cash
  count-up on collect, a big moment when a floor completes.
- **World:** identical plots in a grid along a road, each with a collect pad, a cash terminal and
  buy pads named on the wall above; the shared hub holds the shop and leaderboards filled from real
  scores.
- **Look:** Garden Craft (or Timber Frame, Chunky Sim); HUD 2.
- **Numbers:** price growth per button 1.15 to 1.4; each machine pays back its price in 30 to
  90 s of income early on, longer later.

## RNG and collection (rolls, eggs, auras, cards)

- **First 30 s:** a free roll or egg right away, with a reveal that takes 1 to 2 s and ends on
  something good enough to equip.
- **Loop:** earn rolls (time, currency, playing) → roll → equip the best → it raises earnings or
  luck → roll more.
- **Ladder:** rarity tiers with rising odds denominators (1 in 2 up to 1 in thousands), luck
  boosts, an index of everything collectible with completion rewards.
- **UI:** the roll button big and central, the current best item, luck multiplier, index tile,
  odds visible for every roll source.
- **Juice:** reveals scaled to rarity (the rarity ladder in `references/ui-palettes.md`), a server-wide toast for very
  rare results, auras on the character for the best items.
- **World:** the roll altar or egg arc is the spawn's spectacle object, emissive, with odds
  boards beside it; zones as in Simulator.
- **Look:** Chunky Sim (or Glossy Bubble, Neon Outline); HUD 2, with 9 for the index and 13 for
  reveals.
- **Rules:** odds shown before any paid roll and rolled on the server from the same list.

## Round-based (minigames, survival, elimination)

Build: a round state machine on the server (lobby, countdown, round, results), arenas and a
lobby in this game's setting, a timer-and-state HUD; fights need server-owned damage, hit validation and enemy behaviour.

- **First 30 s:** a lobby with the countdown visible; the next round starts within 30 s of
  joining, or the player is placed in the running one.
- **Loop:** lobby → round (one clear goal, 1 to 3 minutes) → results → lobby.
- **Ladder:** wins and currency per round, cosmetics or perks bought between rounds.
- **UI:** round timer and state at the top, alive count, results screen with the winner.
- **Juice:** countdown ticks with a final distinct beep, elimination and win moments, a winner
  spotlight in the lobby.
- **World:** a lobby with the leaderboard and a portal per mode; arenas symmetric for teams, high
  ground in the middle, a few large cover pieces, neutral floors so effects own the colour.
- **Look:** Glossy Bubble (or Candy Tab, Chunky Sim); HUD 7 in the lobby, 4 in rounds.

## Horror

Build: an objective chain, item pickups and the threat's behaviour as server modules (its sight, chase and return), rooms that branch and loop back, almost no HUD.

- **First 30 s:** a safe, lit start area that already hints at the threat (a sound, a shadow);
  the objective is concrete ("Find the fuse").
- **Loop:** explore → find items or clues → avoid or escape the threat → progress the objective.
- **Ladder:** chapters or floors; each adds one new threat behaviour or mechanic.
- **UI:** minimal: objective line, item slots, a stamina or light meter; no rail of menus.
- **Juice:** sound carries it: ambience, stingers on reveals, silence before scares; flashes and
  shakes only on real scares (and honour the comfort settings).
- **World:** one light per room, a strict palette per area plus one accent light, corridors 8 to
  12 studs with a sightline breaker every 15 to 25, a landmark room every 3 to 5 corridors; colour
  only for danger or exit.
- **Look:** Terminal Tape (or Survival Grit); HUD 5, diegetic minimal.

## Racing

Build: a vehicle, checkpoints in order, laps and a results screen as server modules; a track with a clear
racing line; a speed, position and lap HUD.

- **First 30 s:** the player is in a vehicle on a start line with a countdown.
- **Loop:** race → place → earn → upgrade or unlock vehicles → race harder tracks.
- **UI:** speed, position, lap, a minimap or checkpoint arrow, results.
- **Juice:** countdown, boost trails, overtakes, a finish line burst; camera FOV rising with
  speed.
- **World:** repeating verticals (lamps every 30 to 40 studs, guardrails, a tree wall) toward a
  hazy vanishing point; tyre marks and debris stay on the track.
- **Look:** Cartoon Racing (or Broadcast Sport, Neon Outline); HUD 4 for position and lap, 6 on
  phones.

## Throw for distance ("throw a ___", launch for distance)

Build: a charge meter, a server-owned launch, flight, rest check, distance and pay by landing zone; one long runway; meter, distance and best on the HUD.
Not a collect-and-sell simulator: the throw is the whole loop.

- **First 30 s:** spawn beside the launcher facing down the runway and its far landmark; "HOLD TO
  THROW" pulses; the first throw flies, the camera follows it, a full meter rests about 160 studs
  out and pays for the first Power upgrade.
- **Loop:** charge → throw → watch it fly and land → paid by distance × zone → upgrade → farther.
- **Ladder:** Power (25, growth 1.15, +10 % power, which is +10 % distance), Bounce (100, growth
  1.35, +0.05 elasticity to 0.8), Accuracy (75, growth 1.3, less sideways spread); each new zone
  pays more per stud (×1 to ×5); throwables as the collection, common ×1 → uncommon ×1.25 → rare
  ×1.6 → epic ×2.2 → legendary ×3, from crates with shown odds; rebirth at 10,000 cash (growth
  1.8, +25 % cash each, throwables kept).
- **UI:** the power meter big at bottom centre with the hold button, the live distance top
  centre during flight, best distance and cash, a rail with Upgrades, Throwables, Rebirth, Shop.
- **Juice:** meter colour from red to green as it fills, trail and FOV kick on launch, touchdown
  dust and shake, "+$X" over the landing spot, "NEW BEST!" banner, a zone banner on entering a
  richer zone.
- **World:** one long runway (100 to 140 wide, 2,000 to 3,000 long at first) from a raised
  launcher; a sign every 100 studs and an arch every 500; themed sections (meadow, beach, desert,
  snow, space) each with its multiplier on a sign; props beside the runway only; a 150 to 200
  stud landmark past the end, seen from the launcher; a hub board of best distances.
- **Look:** Chunky Sim (or Front-page Cartoony, Candy Tab); HUD 2 with the meter bottom centre, 13
  for crate reveals.
- **Shop:** 2× Power pass, Auto-Throw pass, Lucky pass (rare throwables twice as likely), a timed
  2× Cash product, crates.
- **Read:** a server-owned throw and landing reward; a best-distance leaderboard (a best, not a
  total: send only the rise over the last best sent); saved progression; rebirth with a growing
  price, a reset and a permanent multiplier.

## More genres in brief

| Genre | World | Look |
|---|---|---|
| Fighting, battlegrounds | grey or tan plaza 400 to 600 studs in a 60 to 120 stud cliff bowl; landmarks on the rim, middle open; destruction is the scenery | Slant Fighter (or Dark Pro, Neon Outline); HUD 3 |
| Shooter, sci-fi | rooms facing one spectacle object (10 to 40× character height), neon strips leading to it, wall screens showing state; neutral cover | Holo Instrument (or Neon Outline, Dark Pro); HUD 4 |
| Survival | base in a clearing ringed by 60 to 80 stud trees, mountains behind; warm interior `#FFB15C` against cool exterior `#A9C4E0`; a colour grade per biome | Survival Grit (or Timber Frame, Brass Gear); HUD 1 |
| Fantasy adventure | town hub with every service in one 120° view, roads to biomes with their own sky and fog; castle, waterfall or giant tree landmarks | Gothic Gold (or Parchment Scroll, Painterly Minimal); HUD 1, 11 for quests |
| Sports | hub hall with several courts; dark venue, spotlit field, crowd tiers, a backdrop that names the place | Broadcast Sport (or Slant Fighter); HUD 4 |
| Roleplay, town | the road network is the skeleton, a skyline at the end of the main road, 1 prop per 8 to 10 studs of kerb, wires or bunting overhead | Pastel Soft (or Glass Vivid, Candy Tab); HUD 12 |
| Tower defense | a winding path 8 to 14 studs wide, a glowing red frame on the enemy spawn, a landmark base at the far end | the style of its theme (cartoon: Chunky Sim); HUD 10 |
| Retro, 2D | flat colour-blocked stages, one hue per level | Pixel Retro |

## Every genre

- One currency at the start; a second only when a second loop exists.
- The smallest playable loop first (the loop above, played and checked), then the ladder, then
  juice and dressing. Verify with `references/world-and-ui-checks.md` and the play checks in
  `references/showcase-flow.md`.
- Every first build needs a working first action, a readable next goal, saved progression where
  promised, and a tested return from failure.

## Sources

- https://create.roblox.com/docs/production/game-design/core-loops
- https://create.roblox.com/docs/production/game-design/onboarding
- https://create.roblox.com/docs/production/game-design/ui-ux-design
- Our own build research across these genres and our play checks
- Studied for structure only, reference-only and never copied: a library of Roblox UI, map and effect screenshots (measured where numbers are given)
