# UI palettes: role colours, rarity ladders and themes

Which colours a HUD uses and why. Every button and card colour means one thing in every game; the
theme changes the surfaces, the fonts and the mood around them. Record the chosen theme in the look-spec, the manifest's `palette` and its `decisions` entry with topic `style`;
keep roles, rarity, fonts and panel colours in one shared local token table, and apply them to
Studio instances in Edit mode. Full per-style palettes are in `references/ui-styles.md`. The
user's references win. Sizes are px at 1280 × 720.

The selected style's explicit edge and shade choices take precedence over family defaults below;
keep each action's meaning consistent within the game and label it in words as well as colour.

## Colour semantics

- Buy, confirm, claim: green. Close, destructive, danger: red.
- Each currency has its own colour everywhere it appears: cash green (#3CDC3C, stroke #0B5A12),
  coins gold (#FFC828), gems cyan or blue (#4FD8FF), energy cyan, rebirths pink (keep currency colours in the shared token table).
- Each tab or category gets its own hue, kept on its rail tile, panel header and cards.
- Hue budget per screen: 1 neutral + 1 brand + 3 to 5 semantic (buy, close, currency, rarity).
  The best panels show 4 to 6 hues with fixed jobs; a bland panel is one grey.
- Never meaning by colour alone: write the rarity name, add a glyph per team or state.

## Role palette (bright, cartoon and simulator games)

Each role is a gradient from top to bottom with a near-black outline in the same hue. Set the face's
BackgroundColor3 to white, UIGradient Color and Rotation 90 for the gradient, and UIStroke with
ApplyStrokeMode Border for the outline. A UIGradient multiplies the colour under it, so a coloured
face tints both stops twice (#00E8EA → #02A2EE on a #02A2EE face shows as #0093DA → #0067DE); only a
flat role puts its colour in BackgroundColor3. Gradient text needs a white TextColor3 and gradient
images a white ImageColor3 for the same reason. For framed generated art, put the edge in the art and add no extra UIStroke
(`references/gui-art.md`).

| Role | Means | Top | Bottom | Outline |
|---|---|---|---|---|
| primary | buy with soft currency, confirm, go | #9BFF5C | #2DBA3C | #0F4A16 |
| premium | the best offer, unlock, claim all | #FFE76A | #FFA51F | #6B3A00 |
| special | rebirth, rare and paid things | #D59BFF | #8A3CFF | #2E0F5C |
| secondary | information, travel, navigation | #7FDBFF | #1F7CFF | #0A2B66 |
| close | close, danger | #FF7A7A | #E8263B | #5C0A12 |
| locked | can't yet (add a padlock image) | #FF7878 | #C42C3C | #500C16 |
| done | owned, equipped, maxed | flat #5AD278 | (no gradient) | none |

- Two-hue gradients beat one hue in two shades: top about +12 % lightness, bottom -10 %, and let
  the hue shift (cyan #19E0FF → violet #A05CFF for potions and boosts, amber #FFC000 → orange
  #FF7000 for passes, cyan #00E8FF → blue #00A7FF for rewards).
- Window bodies are darker than anything pressable on them: a dark slate (#1C2230 to #283044) at
  0.15 to 0.3 transparency, or a light sheet (#F4F6FA) for a bright game, with the header in the
  menu's signature colour.
- Text on a role face is white with an outline in that role's outline colour (3 px).
- Rainbow is for the rarest things only (the top one or two rarities, the very best offer).

## Rarity ladder

Grey → green → blue → purple → gold/orange → red → rainbow, the same order in every game. The slot
shows the rarity, not a repainted item. Keep the order and slot gradients in the
shared token table; apply the slot's UIGradient on a white face and a matching rarity label. Keep them in
every game; shift a rarity only when the game's palette needs it, never reorder the ladder.

| Rarity | Slot gradient (top → bottom) | Extra |
|---|---|---|
| Common | #E8EEF7, stroke #B8C2D6 | none |
| Uncommon | #7CF06A → #2EB82E | none |
| Rare | #5FC8FF → #1E6FE0 | none |
| Epic | #C48BFF → #7A2BE0 | none |
| Legendary | #FFE56A → #FF9F1A | rays behind the art (a rotating rays ImageLabel), a slow shine |
| Mythic | red #FF5A5A → #D81E3A | rays behind the art (a rotating rays ImageLabel) |
| Secret, Divine | animated rainbow UIGradient (6 to 7 keypoints) | rays and rainbow |
| Locked | 60 % black overlay + padlock, silhouette still visible | - |

The same colour means the same rarity on the card, the hatch reveal, the index, the world drop's
light and its particles. `ParticleEmitter.Color` takes the slot's ColorSequence; `PointLight.Color`
takes one Color3, so give the light one stop (`sequence.Keypoints[1].Value`) or tween its Color3.

## Themes as token sets

A theme is a token set: 8 colours (bg, bg2, panel, panel2, stroke, accent, accent2, text), a
background motif (rays, studs, stripes, snow; menus and loading only, never the gameplay HUD), a
corner radius, a stroke, a font pair and a lip depth.

- Radius tracks mood: 0 to 3 px edgy, military, horror, sport; 5 to 9 sim, studs, tycoon; 12 to 23
  cute.
- Light themes (white or cream panels) use a dark tinted stroke, never black. Dark themes use a
  coloured 1 to 2 px hairline in the accent instead.

| Theme family | Named styles | Surfaces | Accent and text | Fonts (display / body) | Shapes |
|---|---|---|---|---|---|
| bright sim | Chunky Sim, Stud Slab, Candy Tab, Glossy Bubble | role slabs, stud overlay; dark slate or light sheet bodies | white text, dark tinted outlines | FredokaOne or LuckiestGuy / BuilderSansBold or Nunito | radius 8 to 14, 3 px outlines, lips |
| material | Garden Craft, Timber Frame, Brass Gear | dirt, wood, brass | warm text, green price | FredokaOne or DenkOne / BuilderSansBold | radius 5 to 9 |
| adventure, fantasy | Gothic Gold, Parchment Scroll, Painterly Minimal | parchment (#EFE2C2) or forest and night (#14231C, #1A1B2A) | antique gold (#C9A45C), ember red health (#C8402F), sky teal magic (#3FA7B5), ivory text (#F5EEDC) | Fondamento or GrenzeGotisch / Merriweather | radius 2 to 6, 1.5 to 2 px lines, ornament at corners |
| sci-fi | Holo Instrument, Neon Outline, Dark Pro | dark glass (#0B1220 at 0.2) | one neon (cyan #34E3FF or lime #A6FF3A), white text | Michroma, Sarpanch or Zekton / TitilliumWeb | chamfered or square, 1 to 2 px bright strokes |
| action | Slant Fighter, Broadcast Sport, Cartoon Racing | navy, white cards, neon borders | team red and blue, yellow numbers | Montserrat Heavy Italic, Bangers or Oswald / RobotoCondensed | radius 0 to 3, slants |
| horror, survival | Terminal Tape, Survival Grit | almost none: black at 0.4 | bone (#E6E1D3), dried red (#8E1B1B) for danger | SpecialElite or Creepster (titles only) / RobotoCondensed or RobotoMono | no rounding, no lips, no glow |
| cozy, cute | Pastel Soft, Glass Vivid | cream (#FFF6E6), mint #BFEBD3, peach #FFD3B8, lilac #D9CCF5 | maroon or warm brown text (#6B2737, #5A3A2A) | PatrickHand or FredokaOne / Nunito | radius 12 to 24, 2 px soft outlines |
| retro | Pixel Retro | royal blue, navy | gold border, white text | Arcade / Arcade | square, integer pixels |

- A non-sim theme keeps the role meanings; its theme picks the shade: muted for fantasy and
  horror, neon for sci-fi, pastel for cozy.
- One display font and one body font per game, from the bundled families (no Gotham, which is gone
  from Roblox: use BuilderSans or Montserrat through Font.new).

## Contrast

- Body text against its fill ≥ 4.5:1; large stroked titles ≥ 3:1 (the stroke counts).
- Pastels need maroon text, never white on cream.
- Dark themes: ivory or white on panels darker than #303030.

## Checks

- Check every generated GUI image against the recorded palette before placing it, using
  `references/tools/palette_check.py` and a visual comparison. Pass the shared token table's role,
  currency and rarity hexes as well: `--project forgegui-project.json --palette "<those hexes>"` adds
  them to the project palette. Without them the check flags a green buy button in a blue and gold
  theme, and `--fix` repaints it. Keep the originals.
- Screenshot the HUD over the brightest and darkest part of the map: every label still readable.
- No two roles share a colour; no gradient runs dark at the top; one screen stays within its hue
  budget.

## Sources

- https://create.roblox.com/docs/ui/appearance-modifiers (UIGradient Color and Rotation)
- https://create.roblox.com/docs/reference/engine/datatypes/Font (Font.new, families)
- https://create.roblox.com/docs/reference/engine/enums/Font
- https://create.roblox.com/docs/production/game-design/ui-ux-design
- Internal role, rarity and currency colour tokens
- Our own palette research on popular simulators (role gradients, outline tints, rainbow only at the
  top rarity); reference-only and never copied: community UI packs, simulator UI style notes
  and the feature list of a stud simulator UI pack
- Studied for structure only, reference-only and never copied: a library of Roblox UI, map and effect screenshots (measured where numbers are given)
