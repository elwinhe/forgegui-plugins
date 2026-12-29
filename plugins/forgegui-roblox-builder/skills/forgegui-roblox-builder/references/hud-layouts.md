# HUD layouts: reserved zones and the 13 archetypes

Where every HUD piece goes, per genre. Pick one primary archetype (plus up to two add-ons) and
name it in the look-spec (`references/showcase-flow.md`) next to the UI style (`references/ui-styles.md`). Positions use
a 3×3 grid: TL, TC, TR / ML, C, MR / BL, BC, BR. Sizes are Scale of the screen at 1280 × 720
unless px are given; pixel sizes are px at 1280 × 720. The user's references win. Rank the next goal, the main action and its cost first; motion is in
`references/ui-motion.md` (`luau/Motion.luau`).

## Reserved zones (every archetype)

| Zone (Scale X × Y) | Who owns it | What you do |
|---|---|---|
| TL 0–0.22 × 0–0.08 | Roblox core buttons (menu, chat, mic) in a 58 px top bar | Start game UI below it: measure GuiService:GetGuiInset(); the reference returns (0, 58) |
| TR corner | Roblox player list and core health | Keep clear, or hide the list with SetCoreGuiEnabled(PlayerList, false) |
| BC bottom strip | Roblox backpack hotbar | Your own hotbar must replace it, never overlap it (below) |
| Phone BL 0–0.30 × 0.62–1.0 | Thumbstick | Nothing pressable; readouts sit above 0.62 |
| Phone BR 0.75–1.0 × 0.62–1.0 | Jump plus 1–3 action buttons | Only your action buttons, arced around jump |
| C 0.2–0.8 × 0.15–0.8 | The play | Clear except transient callouts (0.8–2 s) and prompts |
| ML, Y ≈ 0.55 | Safe on every device | The default home of currency |

- Replace the core hotbar from a LocalScript:
  `StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Backpack, false)`. It is client only; a server
  call does nothing.
- Core health is two bars. `Humanoid.HealthDisplayType` sets the one over each character
  (DisplayWhenDamaged in crowded games, AlwaysOff when you draw your own).
  `StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.Health, false)` from a LocalScript hides the one in
  the TR corner. When you draw your own health, do both, then take damage in Play and check that only
  your bar shows.
- Keep each ScreenGui inside the safe area: `ScreenInsets = Enum.ScreenInsets.CoreUISafeInsets`
  (clear of the top bar) or `DeviceSafeInsets` (notches only), with `ClipToDeviceSafeArea = true`;
  GetGuiInset reads the current top bar's size (58 px in the reference) when you place by hand.
- Currency: ML is the only spot clear of the top bar, the player list and the phone thumbstick.
  TC works as a second choice; never TL or TR.

## The 13 archetypes

Fonts are Font.new("rbxasset://fonts/families/<Name>.json") families or the Enum.Font names
listed. Each block lists the panels the genre needs, most important first.

### 1. Bottom-centre cluster (RPG, dungeon)

```
TL [core]        TC quest tracker / boss bar      TR 4 icon buttons + badge
                 (overhead: name, gold Lvl, thin HP pill)
BC   (Q)(1)(2)(3)(4)              Y ≈ 0.89
     [Health 1.1K][Mana 566]      Y ≈ 0.955
     XP 1.23K / 70K               Y ≈ 0.985
```
- Ability slots: circles 0.042 × 0.074 (≈ 53 px), navy #1E2538, 2 px ring whose colour is the
  type (blue skill, green potion), key bottom, stack count top-left, cooldown sweep at 0.6.
- Bars: pills 0.15 × 0.03, UICorner (1, 0), 2 px white UIStroke; health #E5312F, mana #2E7DE0;
  label left, value right.
- TR buttons 0.028 × 0.05, black at 0.5 transparency, UICorner 6, red count badge.
- Light variant (adventure): hearts TL under the bar, round minimap (stone or gold ring, N tick)
  TR on phone or BR on desktop, quest toast TC for 4 s.
- Fonts: BuilderSansBold, Montserrat Bold; FredokaOne for a friendlier game; Fondamento or
  Merriweather for titles only.
- Panels: inventory with paperdoll (head, torso, legs, feet, trinkets), quest journal with
  bookmark tabs, NPC dialogue, world map, skill tree, vendor, settings.

### 2. Corner-light sim (simulator, tycoon, pet sim)

```
TL [core]            TC 2 promo pills + event timer       TR boosts with timers
ML 2-col grid of 64 px icon buttons                       MR ≤ 2 offer cards
   (Shop, Pets, Index, Rebirth, Eggs, Gifts)
   currency stack under it, Y ≈ 0.55
BL key hints (desktop)  BC quest pill over XP / next-zone bar   BR event timer
```
- Currency pill 36–44 px tall, 140–200 px wide; icon 1.2× the pill height overlapping its left
  end; number at 70 % of the height in FredokaOne or LuckiestGuy; a "+" at the right end.
- Nav buttons 64–72 px desktop, 52–60 px phone, gap 6–8 px, stroked label under, red badge
  18–22 px on the top-right corner.
- Quest pill: "[DAILY] Mine 5 Coal (1/5)" in cyan #38B6FF on dark translucent, just above the
  hotbar. Hotbar slots 0.034 × 0.06 (44 px), UICorner 4, white 2 px stroke on the selected one.
- Gain numbers: "+N" tilted ±10°, LuckiestGuy with a 3–4 px dark stroke, colour escalating white
  → yellow → rainbow UIGradient with the size of the gain.
- Tycoon: thinnest HUD of all (8–12 % of the screen); money BL on desktop (ML on phone) with its
  income per second under it; TC holds 3 big mode buttons or the objective hint; a BillboardGui
  over each owned unit shows name, rarity and $/s, and a glowing Collect pad.
- Panels (pet sim): eggs (world BillboardGui with cost and odds, hatch overlay, Auto and Triple),
  pets inventory ("38/360 +", rarity chips, Equip Best, Unequip All, Multi-Delete), index
  (variant tabs, silhouettes, completion counter, milestone bar), shop (one hero offer), rebirth
  ("What you NEED / What you GET"), daily rewards (7 days, day 7 double size), trading, settings
  and codes. Tycoon: a world stall shop with restock timer, rebirth, index, upgrades (buy button
  and cost as one piece), codes.
- Stud variant (the default for a stud game with no user references; the Stud Slab entry in `references/ui-styles.md`
  has the construction): TC three wide studded action slabs (Sell lime, Base blue, Shop
  orange, about 188 × 55); TR a spin wheel with "Spin 0x"; TL under the top bar a dark product
  callout card; ML a two-column rail of 70 px hue-tinted studded tiles with a toggle slab under
  it; BL the currency as huge outlined text with its icon and a green "+" (ML on a phone); BR
  boost icons with ×2 / ×4 / ×8 and a timed potion (on a phone BR is only for jump and action
  buttons, so these go in a small row under the TR wheel, above 0.62). Quest and zone bars are role slabs, never
  dark pills.

### 3. Overhead and slanted bar (battlegrounds, fighting, boxing)

- Enemy health over each head, not in a corner: BillboardGui about 80 × 24 px, StudsOffset
  (0, 3.2, 0), AlwaysOnTop, white heavy "64%" with a 2 px black stroke.
- Own bar BC, about 0.2 × 0.05: a slanted black parallelogram with an avatar circle and rank
  diamond; segmented health #E8325A, a thin purple stamina line above, blue special #2EA6F0 under
  it to the right. The slant is the signature: a skewed 9-slice image, or a bar rotated −3° in a
  clipped frame.
- Move bar BC above it: 4–6 squares about 64 px, number key on each, cooldown sweep at 0.6.
- TL under the core bar: kill feed. TC: round timer and team score. C: ROUND 1 / FIGHT / K.O
  callouts for 0.8 s. Mirrored P1 ← VS → P2 bars at TC only for 1v1 duel modes.
- Fonts: Bangers, LuckiestGuy, Montserrat Heavy Italic.
- Panels: moveset or character select (diagonal split, P1 blue, P2 red), loadout, emotes,
  results with rank, skin shop.

### 4. Top strip (sci-fi PvE, raids, bosses)

- Side slates TL (under the inset) and TR: translucent #2A3440, 0.17 × 0.07, UICorner 0–2, a
  2 px cyan #3EC8E8 underline, small caps micro-label on top ("CARGO", "WEAPON RAID 4:30").
- Boss bar TC, 0.5 wide, with hex phase markers; under it a red banner: skull chip, "PRIORITY
  TARGET", boss name, "PHASE 1 / 3".
- Announcer callouts ("SWARMED!") heavy white italic with a dark stroke at left-centre, Y ≈ 0.2.
- Fonts: Oswald, Michroma, RobotoCondensed, SciFi; RobotoMono for timers.
- Panels: loadout (archetype 8), squad, mission select, results.

### 5. Diegetic minimal (horror, escape)

- Nothing at rest. One objective line that fades after 4 s; a stamina bar only while sprinting;
  health, if any, as a red screen-edge vignette.
- Hold prompt: #111 rounded rect 0.23 × 0.08, UICorner 8, a progress ring round the key glyph on
  the left, the verb in caps on the right. Build it as a custom ProximityPrompt.
- Noise meter: vertical bar at X 0.93, 0.01 × 0.32, UIGradient Rotation 90 green → yellow → red,
  mic icon under it.
- Camcorder variant: "● REC" TL, a RobotoMono time stamp, 4 white corner brackets, battery BR.
- Subtitles green monospace #6CFF6C, BL above the thumbstick zone.
- Palette black-green or charcoal, red only for danger. Fonts: SpecialElite, Code, Creepster for
  titles only.
- Panels: notes and documents as world objects first; inventory with Items, Key Items, Files.

### 6. Mobile action pad

- Movement: the Roblox thumbstick (about 18 % of screen height) or, for vehicles, a steering
  wheel BL.
- Actions: round 80–120 px buttons with thick white rings, arced around jump on the right edge,
  icon labels ("HIT", a fist).
- Vehicle: square black 60 px buttons, UICorner 8, white arrows: brake, a taller throttle, a
  diagonal drift.
- A portrait TL under the inset with a segmented arc meter (green → red) round it.

### 7. Lobby and mode select

- The HUD of a lobby the player already walks in, never a screen over the game at spawn: no
  full-screen backdrop, no PLAY or START to press first.
- A mode label strip at Y ≈ 0.85: #2A3EEA, 0.13 × 0.06, 2 px white stroke, with white "<" ">"
  chevrons about 50 px either side; where the game has a queue, its CTA (JOIN QUEUE) goes under it.
- CTA recipe: green pill #2FCB4C over a darker lip #1E9636, white BuilderSansExtraBold. The same
  recipe serves CLAIM.
- Obby and tower: the lobby leads straight onto the course; in play only the stage or floor counter TC, a coin counter,
  and a small ML grid (Skip, Shop, Settings with a mute toggle). Keep C and lower C clear.

### 8. Loadout and character select (full screen)

- Background navy #0E1626. TL an outlined "< BACK" and a thin caps title.
- Left: 2-wide portrait grid (≈ 56 px). Centre: a ViewportFrame preview with the CTA under it
  (orange #F07A1F, sharp corners, about 220 × 52 px).
- Right: tabs with a sliding underline, a category icon row, an item grid with "NEW" corner tags
  and a cyan check on the equipped item.

### 9. Inventory and collection grid

- Panel navy #263252: tab row (active blue), search field, Sort chip, red round close TR.
- UIGridLayout CellSize ≈ 64 px (84–104 px in a big panel), padding 6; "Lvl N" footer, "+N"
  upgrade badges; a featured card on a gold glow at the left.
- Rarity on the slot, not the item: grey, green, blue, purple, gold, animated rainbow; locked is
  a 60 % black overlay plus padlock with the silhouette still visible.

### 10. World-space enemy UI (tower defense, PvE)

- An HP BillboardGui over each enemy: about 90 × 14 px grunts, 180 × 14 px bosses; green #3BE040
  full, red #E23A3A low, dark track.
- A cyan "Unit" tag over your own units. Target: a Highlight with red OutlineColor and
  FillTransparency 1.
- Placement HUD: unit cards along BC with cost; wave counter and base HP TC.

### 11. Objective text

- Task list TL under the inset: a bold underlined header, bullet tasks, text stroke and no panel,
  plus a "M to close" hint on desktop.
- One-liner: "objective: RUN", a lower-case white word and a red keyword, TC.

### 12. Social and photo

- Camera mode: white X TL (under the inset), flip icon TR, a red 90 px shutter BC with a 6 px
  white stroke.
- Emoji chat bubbles in the world; overhead role tags with a verified tick.

### 13. Prompt and reward

- Interact pill: dark, a green "E" keycap circle and a white verb (ProximityPrompt, custom style).
- Reveal: rotating rays behind a framed card, 1–5 stars, confetti (timeline in
  `references/ui-motion.md`, "The reward reveal").
- Level badges: "LV 1" white; "MAX" with a yellow → orange UIGradient and a black stroke.

## Archetype by genre

This table is the only place a genre's archetype is set; `references/genres.md` names its rows. Take
the primary, then at most two of the add-ons.

| Genre | Primary | Add |
|---|---|---|
| RPG, dungeon, fantasy adventure | 1 | 9, 10, 11 for quests |
| simulator, training "+1", tycoon | 2 | 7, 13 |
| pet sim, RNG and collection | 2 | 9 for the index, 13 for reveals |
| throw for distance | 2, with the throw meter bottom centre | 13 for crate reveals |
| battlegrounds, fighting, boxing | 3 | 6, 8 |
| shooter, sci-fi PvE, raids | 4 | 8 |
| round-based minigames | 7 (lobby), 4 in rounds | - |
| sports | 4, with score and clock in the strip | - |
| retro, 2D | 4, with score, lives and stage in the strip | 11 |
| horror, escape | 5 | 11 |
| roleplay, town | 6, with a few small TR-side buttons below the list | 12 |
| obby, tower | 7 (lobby), counters only in play | 11, the stage as objective text |
| tower defense | 10 | 9, 13 |
| racing | 6 (vehicle) | 7 for results |
| survival | 5 with a hotbar | 11, 9 |
| cozy, farm | 2 (tycoon form) | 13 |

- Racing placement is convention, not observed in live games: put position "1st/8", lap "2/3"
  and race time in one cluster TC under the inset; speed (big italic number) and boost BC on
  desktop, above the throttle buttons on a phone; start lights in C at the start; results with
  a "YOU WIN!" ribbon, time, BEST, rewards row, CONTINUE and retry.
- Survival: objective card TL (red caps label, white title, grey detail), "Day N" TC, thin muted
  red health plus tan stamina and hunger BL (above 0.62 on phone), a 5–9 slot hotbar BC
  replacing the core one, a danger or noise meter BR; diegetic counters ("0/2" over a truck,
  door lamps) and a green translucent build ghost.
- Cozy, farm: 3 mode buttons TC (SEEDS, GARDEN, SELL), money BL desktop or ML phone, world
  stalls with restock timers, a weather or season chip under the TR corner, growth bars and a
  ripe sparkle as BillboardGuis over plots.

## Adventure and fantasy HUD pieces

For action, adventure and RPG games without a stud brief: thin frames, darker panels, readable
meters. The user's references win; a stud brief uses Stud Slab construction with these placements.

```
Hearts        Frame top left, UIListLayout horizontal, Padding 4: one ImageLabel per heart
              (full, half, empty images from one generated set), 36 to 44 px each
Stamina       Frame beside the character: a ring of 12 to 20 small segment Frames, shown up to
              the fraction, or two half-circle Frames with ClipsDescendants, each holding the
              ring image and a UIGradient with a hard Transparency stop at 0.5: Rotation sweeps
              one half, then the other (rotating a gradient on one whole ring only turns the
              gap); hidden at full, shown while draining or refilling
Compass       Frame top centre, ClipsDescendants: a wide strip of N, E, S, W and marker icons
              whose Position.X follows the camera's heading; the objective marker sits on it
BossBar       Frame top centre, 50 % of the screen wide: boss Name above, Track with a Fill
              and a lighter Lag Frame behind it that catches up after each hit
```

- The stamina wheel shrinks with use and turns red under 25 %; refill it with client tweens
  on its segments, and hide it two seconds after it is full.
- Hearts lose a heart with a short position shake and a red colour flash; gaining one uses
  Motion.pulse on the heart.
- The boss bar appears with the boss's name (Motion.reveal for the name, then the bar), and the Lag
  bar eases down 0.4 s after each hit so the damage reads.
- Keep these in the corners and the top centre: the centre of the screen belongs to the fight.

## Phone and console

- Detect and swap layouts, don't just scale: `UserInputService.TouchEnabled` (and
  `KeyboardEnabled` false) picks the phone layout. In agent playtests TouchEnabled is false, so
  also test the phone layout by forcing it.
- A 1280 × 720 layout on a phone (viewport about 800 × 360) shrinks to about 54 %. Height-relative
  layouts need a UIScale of about 1.5 when the viewport is under 500 px tall. Put it on each cluster
  (the rail, the currency, the hotbar), anchored to its own corner or edge, and update it from the
  current viewport size. Never put it on the full-screen HUD root: 1.5 makes an 800 px root 1200 px
  wide and pushes the right-hand controls off screen.
- Every touch target is at least 44 × 44 px: a UISizeConstraint with MinSize (44, 44).
- Phone moves: currency to ML under the nav grid; abilities into an arc round jump; key hints
  hidden; BC for the hotbar only. Portrait: the 5-slot hotbar becomes a 2 × 3 grid between stick
  and jump.
- Console: about 1.5× the phone sizes, everything inside the TV-safe inner 90 %, and a visible
  focus ring on every button (the gamepad moves GuiService.SelectedObject; ButtonA presses,
  ButtonB backs out).

## Coverage budget

| Device | HUD at rest |
|---|---|
| desktop | ≤ 18 % of the screen |
| phone | ≤ 25 % |
| tycoon, cozy, farm | 8–12 % |
| horror | ≈ 0 % (prompts only) |

Dense sims sit near 20 % on desktop; past the budget, move tiles behind a "More" tile or into the
world (stalls, BillboardGuis). Tappable HUD buttons at rest: at most 8 in a simulator, 5 elsewhere;
rail tiles at most 0.12 of the screen height on desktop. On a phone the 44 px minimum touch target wins
over that cap (0.12 of a 360 px screen is only 43 px): use the 52–60 px phone buttons and fewer tiles. With user references, the rail has about as many tiles
as theirs (flag more than their count + 2 in the visual review): merge extras into More or the hero tile.

## Checks

- Check two sizes: desktop (1920 × 1080, 16:9 like most references) and a landscape phone (about
  800 × 360). `screen_capture` has no device or size option: it photographs the Studio viewport as it
  is, so switch the device first, from `execute_luau` in Edit or on the Client in Play, with
  `StudioDeviceSimulatorService`: pick an id from `GetDeviceListAsync()` by its
  `GetDeviceInfoAsync(id)` size, call `SetDeviceAsync(id)` and
  `SetOrientationAsync(Enum.ScreenOrientation.LandscapeLeft)`, confirm
  `workspace.CurrentCamera.ViewportSize`, and call `StopSimulationAsync()` at the end. When the
  service is missing or errors, ask the user to pick a phone in Studio's Device Simulator toolbar; if
  nobody can switch it, report the phone layout as not tested.
- Nothing in a Studio capture marks Roblox's own areas. At each size, in Play, read `AbsolutePosition`
  and `AbsoluteSize` of every visible control and compare them with the reserved zones above and
  `GuiService:GetGuiInset()`: none in the TL top bar, TR list, BC backpack or the phone stick and
  jump zones, no two controls overlapping, and the centre 0.2–0.8 × 0.15–0.8 clear at rest.
- Run `luau/UiCheck.luau` on both layouts
  (`references/world-and-ui-checks.md`) for structural checks; manually assess coverage, safe zones
  and reference tile counts from captures. Compare references at matching aspect ratios, never a
  16:9 reference beside a phone capture.
- The look-spec names the archetype number(s) and the UI style.
- Currency reads at ML (or TC) on both captures and is the largest text; the player list is off
  when the game shows its own money; no touch target under 44 px on phone (a 90 px design tile is
  54 px there, 74 px the least).
- The core backpack is off if you draw a hotbar; if you draw health, `CoreGuiType.Health` is off and
  Humanoid.HealthDisplayType is AlwaysOff.
- HUD coverage is within the budget for the device.

## Sources

- https://create.roblox.com/docs/production/game-design/ui-ux-design
- https://create.roblox.com/docs/ui/position-and-size
- https://create.roblox.com/docs/reference/engine/classes/GuiService (GetGuiInset, SelectedObject)
- https://create.roblox.com/docs/reference/engine/classes/StarterGui (SetCoreGuiEnabled)
- https://create.roblox.com/docs/reference/engine/classes/Humanoid (HealthDisplayType)
- https://create.roblox.com/docs/production/publishing/cross-platform
- Studied for structure only, reference-only and never copied: a library of Roblox UI, map and effect screenshots (measured where numbers are given)
