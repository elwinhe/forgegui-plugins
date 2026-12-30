# UI styles: a named look per game

Pick one named style per game and write it into the look-spec (`references/showcase-flow.md`)
with a HUD archetype (`references/hud-layouts.md`), palette and two fonts; never reuse the last
game's style by accident. The user's references win. A style is 8 colours, a motif, a radius,
a stroke, a font pair, a lip depth and one or two signature details. Store the style name,
archetype, eight role hexes, font pair and signature in the look-spec and a `decisions` entry with
topic `style`, and use them only in GUI prompts. Never put them in `art_direction`, which goes into
model and material prompts too; colour meaning is in `references/ui-palettes.md`, art in
`references/gui-art.md`.

Sizes are px at 1280 × 720. "Lip": the darker bottom band of a face gradient. Gradient hexes are the
colours to show, so the face under a UIGradient is white (`references/ui-palettes.md`). Build native
primitives with Frames, UICorner, UIGradient, UIPadding, UIShadow and UIStroke with
ApplyStrokeMode Border for edges or Contextual for text. Shadows, rims and glows belong to the
style's edge, applied once per element. Chamfers and slants use a 9-slice ImageLabel
(ScaleType.Slice, SliceCenter) placed with `luau/GuiArt.luau`, or a rotated Frame in a clipping
parent. Studs and halftone use an owned or generated tiled ImageLabel (ScaleType.Tile, TileSize);
never invent asset ids. For generated framed panel or button art, the art carries the signature
rim: no extra UIStroke, border or visible background (`references/ui-pass.md`).
Use `luau/Motion.luau` (`references/ui-motion.md`) for reveals, presses, counters and modals;
custom signature motion uses client tweens on a separate UIScale or visual child, with cancellation.

## Catalog

### Chunky Sim
- Build: UICorner 10 to 14; 3 px dark-tint stroke; gradient top +12 %, bottom -10 %; lip 8 px; gloss strip 28 % at 0.8; header dots at 0.85.
- Palette: header #2F8BE6 → #1F6FD0, outline #13325E, body #F4F8FF, buy #3DDC5A → #1FA83A (lip #167A2B), close #F0473A, coins #FFC928, gems #4FD8FF, text stroke #1A1A2E.
- Fonts: FredokaOne or LuckiestGuy / BuilderSansBold; big currency numbers Montserrat Heavy Italic with a gold gradient.
- Signature: 3D icons overhanging every nav tile and pill; title ribbon and rotated close button breaking the frame; rarity-tinted tiles.
- Motion: pop 0.8 → 1.05 → 1 in 0.25 s, rows stagger 0.04 s.
- Bland: flat fills, icons kept inside their frames.

### Stud Slab
- Every stud game's style (stud, brick, blocky or classic Roblox), any genre; construction below; layout: `references/hud-layouts.md`. User references first.
- Build: style every slab, tile, header, card and price button with the construction below. Near-square corners (4 px, panels 6); owned or generated tiled studs image, 16 px pitch on bodies (TileSize 64), 48 on slabs, at about 0.8; vertical two-colour header and tile gradients, 10 % lip; 3 px dark outline, 1.5 px white inner rim; body opaque slate #4B5C74.
- Palette: shared swatches: lime #BAFE3F → #67F420 (outline #0A524A), blue #00E8EA → #02A2EE (#1D4E9D), orange #FFA205 → #FF7E02 (#604228), purple #8D54DE, gold #F5D671 → #E9B249, close #E90337, money #54E703; one rainbow hero.
- Fonts: FredokaOne or LuckiestGuy, white, 3 px outline and hard 3 px text shadow; BuilderSansBold small print.
- Signature: a two-column grid of tiles with stickers poking out, offers on sunbursts, huge outlined money bottom-left.
- Motion: press drops the slab by its lip; gains fly, count up and punch; windows with Motion.modal.
- Bland: a dark pill for a counter or bar; tiny tiles; flat fills; unstroked text.

#### The slab (construction)

| Part | Build |
|---|---|
| Face | Frame, BackgroundColor3 = white (`Color3.new(1, 1, 1)`): the gradient multiplies it, so a coloured face darkens both stops |
| Gradient | UIGradient Rotation 90, top about +20 % lighter, bottom the base: lime #BAFE3F → #67F420, blue #00E8EA → #02A2EE, orange #FFA205 → #FF7E02 |
| Studs | ImageLabel with an owned or generated studs texture, Size (1, 0, 1, 0), ScaleType Tile, TileSize 48 × 48 (12 px a stud, 4 to 5 up a 55 px slab), ImageColor3 a darker tint of the base, ImageTransparency 0.75 to 0.85; on a dark panel a lighter tint at 0.9 |
| Outline | UIStroke 3 px (Border, ZIndex 1), a very dark tint of the base, never black: lime #0A524A, blue #1D4E9D, orange #604228 (about 2 px at 720p on the reference) |
| Rim | a second Border UIStroke, Inner, white 1 to 1.5 px (rim thickness 1.5), fading down the face: a bright line under the top edge only |
| Corners | nearly square: UICorner 4 px on slabs and tiles, 6 px on panels and cards (the reference: 2 to 4 px); no round pills |
| Lip | the Face gradient's darker bottom band, 10 % of the height by default (about 7 % on the reference, never over 12 %); pressed, the slab drops by it |
| Label | FredokaOne or LuckiestGuy, white, 55 to 60 % of the slab height, UIStroke 3 px in the outline colour (Contextual, LineJoinMode Round) plus a hard 3 px text shadow straight down (UIShadow Mode = Text, BlurRadius 0) in that colour |
| Icon | a generated 3D icon with its own navy outline (`references/gui-art.md`), 1.3 × the slab height on wide slabs, Rotation -8, overhanging the left end and top |
| Shadow | UIShadow 4 px down, BlurRadius 6, ink at about 0.55 |

`UiCheck` reads a ScaleType Tile image that covers the face as its texture, not an icon or a frame; it
may stop above the bottom lip. An icon laid on that studded face is a sticker, so brick buttons need no
`UiCheckIgnore`. A stretched studs image does not count: use Tile.

Set these instance properties in Studio Edit mode, then clone the styled slab for other hues
and sizes. Every slab, rail tile, header, card and price button uses this construction once.
Colours, gradients, rims, studs and shadows must already be visible in the saved place and on
the first frame; LocalScripts add motion and live state only. Verify both Edit and Play captures.

### Clean Cartoony
- Stud Slab's softer twin: same builders, layout, 3 px dark outlines, white heavy text with a dark stroke and hard shadow, saturated swatches.
- Build: White body #FAFAFA, soft drop shadow, faint halftone dots; corners 6 to 8 px; no studs; header and tile gradients crossed by a diagonal shine band.
- Palette: shared swatches (gold, orange, red, green, blue, cyan, purple, pink, slate); day 7 gold, not rainbow.
- Signature: white sheets under bright headers, tilted stickers over the corners, sunbursts behind every reward.
- Bland: a white panel with flat buttons and thin outlines.

### Front-page Cartoony
- Build: White sheet panel, dashed inner border inset 8 to 10 px; cards with a two-colour gradient, 2 px ink stroke plus a 3 to 4 px white Outer stroke above it, halftone top-right, faint diagonal stripes; buttons with two sheen bars and dots; corners 8 to 14 % of H; lip 12 %; a bubble-shaped 9-slice for gloss.
- Palette: sheet #FFFFFF with dashes #D6DCE8, ink #1E2340, cards sky #4FC3FF → #2A7BFF, pink #FF6FB1 → #E2338A, lime #9BE84A → #4DBA22, buy #FFD23F → #FF9F1C, close #F0473A.
- Fonts: FredokaOne or LuckiestGuy, 3 px stroke and hard text shadow / BuilderSansBold.
- Signature: a header tab over the top-left corner, a red close square over the top-right; card icons poke above their cards.
- Motion: cards pop 0.9 → 1.05 → 1, stagger 0.04 s; the sheen sweeps the hero button.
- Bland: a white panel with flat cards, one outline and no texture.

### Anime Slant
- Build: Parallelogram 9-slice plates (ImageLabel with ScaleType.Slice and measured SliceCenter) for buttons and headers; a thin bright ring and a soft glow (Outer UIStroke at 0.6 or UIShadow with Spread) on the hero; checker or halftone texture at 0.88; sharp 2 px corners; sheen at -20°; lip 8 %.
- Palette: ink #12131C, panel #1C1E2E at 0.1, accent magenta #FF3D7F, cyan #3DE1FF, gold #FFD166, text #FFFFFF.
- Fonts: Bangers or Montserrat Heavy Italic / BuilderSansBold.
- Signature: everything leans the same way; speed lines or a checker strip behind titles.
- Motion: plates slide in along their slant 0.15 s; callouts slam 1.4 → 1.
- Bland: upright rounded rectangles in an anime game.

### Candy Tab
- Build: cream body, 5 px tan border, inner 2 px lighter rim Frame, radius 10; header pill tab straddling the top edge by 50 %; buttons with a 4 to 8 px lip.
- Palette: body #F3E3C3, border #C9A77A, tabs orange #FF8A1F, teal #3BB9D6, red #F0473A; slot #7A5232 with a dark price strip (bottom 22 %); confirm #FFC928 with dark text, OK #39D353; text #4A2F1C.
- Fonts: FredokaOne / BuilderSansBold.
- Signature: the tab breaks the frame; every button has a lip.
- Motion: tab bounces 1 → 1.08 → 1 when its panel opens.
- Bland: tabs tucked inside the panel.

### Glossy Bubble
- Build: one hue in three shades; highlight band on the top 45 % at white 0.8; radius 10 to 12; ribbon tab on the top edge, darker.
- Palette (red build): #C62828 → #E53935 panel, #EF5350 light, rows #F8D7D3 with dark red text, cream #FFF1EE, gold #FFC107, green #43A047. Swap the hue per game.
- Fonts: FredokaOne / BuilderSansBold caps.
- Signature: three gold stars over results, middle one 20 % bigger and raised; the strong gloss band (only this style uses it).
- Motion: stars stamp in 1.6 → 1 in 0.12 s each; panel drops in with overshoot.
- Bland: several hues with gloss, which reads as plastic toys.

### Garden Craft
- Build: header with light stud dots, dirt or wood body with a faint dot texture, inset rows darker; radius 8.
- Palette: header #5DBB3A, body #6B3A1E, rows #4E2A14, restock pill #F7D23C with dark text, close #D7261E, price #3BE23B, body text tan #E6CFA8.
- Fonts: FredokaOne or DenkOne / BuilderSansBold; names white with a 2 px stroke.
- Signature: UI made of the world's material; a restock countdown in the header; shops are stalls in the world that open the panel.
- Motion: restock timer pulses at 10 s left.
- Bland: a grey shop list with no timer.

### Timber Frame
- Build: wood plank border (9-slice art) with steel bolt caps at the joints; round buttons = 4 px white ring + wood disc + white glyph; Play pill with metal end caps. The disc, medallion or ring is the button's own face, one visual unit, not a plate behind a standalone icon.
- Palette: wood #8B5A2B / #5E3A1A, steel #D9DDE2, title #FFD21F, outline #2A1608, grass #7CC242, sky #7FD3F7.
- Fonts: LuckiestGuy / FredokaOne; title stroke 4 to 6 px plus a 6 px hard text shadow.
- Signature: the material frame is the screen border, not a box; leaf sprites tucked behind corners.
- Motion: buttons bounce 1 → 1.08 → 1; logo bobs.
- Bland: wood-coloured Frames with no grain or bolts.

### Gothic Gold
- Build: radius 2 to 6; 2 px gold lines; round medallion buttons; ring frames for portrait and minimap; bars with filigree end caps. The disc, medallion or ring is the button's own face, one visual unit, not a plate behind a standalone icon.
- Palette: stone #6E6E6E, gold #C8902E, dark wood #4A2F1C, parchment #E9D3A2, close #A31F1F with a gold rim, text gold #E6C27A on dark.
- Fonts: Fondamento / Merriweather.
- Signature: ornate bar end caps and a stone ring minimap with a gold compass star.
- Motion: slow; bars ease over 0.3 s; the compass turns.
- Bland: gold borders on every box.

### Parchment Scroll
- Build: torn-edge parchment 9-slice, 2 px dark brown outline, 1 px inner shade; bookmark tabs with notched ends on the right edge.
- Palette: parchment #E3C48E, outline #3B2414, tabs #D98B3A and #3E7A3A, contrast panel #1C2333 with corner brackets, title #8B2A1A, body #4A2F1C.
- Fonts: GrenzeGotisch or Fondamento / Merriweather.
- Signature: the panel reads as an object; a maroon name plate with a gold rim overlaps the dialogue box's top-left edge.
- Motion: unroll (Size Y 0 → 1 over 0.3 s).
- Bland: a straight-edged beige rectangle.

### Painterly Minimal
- Build: panel #22201C at 0.25, 1 px double-line border with 4 px square knots at the corners; text with a 1 px stroke at 0.5, no thick strokes.
- Palette: ink #F4EFE3, shadow #1B1A17 at 0.6, one accent teal #5FE0D6 or amber #F2B84B, hearts #E2574C, stamina #9BD35A (empty #3A3A2E), parchment #E9D8B4 with ink #4A3626.
- Fonts: Nunito or SourceSansPro / Fondamento or Merriweather Bold titles.
- Signature: location banner (small caps over a large serif place name between thin rules); HUD fades after 6 s idle; stamina ring only while draining.
- Motion: banner fades in 0.6 s, holds 2.5 s, fades out.
- Bland: chunky slabs over a painted world, or a HUD that never fades.

### Neon Outline
- Build: no fills on near-black; 2 px strokes, chamfered corners, border gaps where a label sits; glow = an Outer UIStroke 4 px at 0.7 or a UIShadow with Spread.
- Palette: bg #14151A, magenta #FF2BD6, cyan #2BE3F0, values #FFE14A, text #E8F6FF.
- Fonts: Michroma or Sarpanch / TitilliumWeb; Arcade for numbers.
- Signature: two neon complements plus yellow numbers; nested double frames on the pause menu.
- Motion: flicker on appear, transparency 1 → 0 → 0.6 → 0 over 0.15 s; scanline sweep.
- Bland: a neon box with no ticks, labels or hierarchy.

### Holo Instrument
- Build: chamfered slate panels, double edge lines with tick marks and tiny labels; segmented bars (one Frame per cell) in a hex-ended capsule; ring gauges; corner brackets instead of full borders.
- Palette: #0E1A24 panel, cyan #36C8F5 edge, energy #39FF14, warning #FFB020, text #DFF6FF.
- Fonts: Oswald or Michroma / TitilliumWeb, small tracked caps.
- Signature: ticks and micro-labels make it an instrument.
- Motion: gauges sweep 0.4 s; values roll.
- Bland: no ticks, labels or hierarchy.

### Dark Pro
- Build: radius 4; 2 px border lighter than the fill; hard UIShadow offset 4 px, BlurRadius 0; title in its own inset header.
- Palette: panel #2B2F3A on #1E2129, border #3A4152, blue #3498DB, green #2ECC71, red #E74C3C, text #E8ECF4; premium variant navy #0D1B2A with cyan #3FE0F0.
- Fonts: Montserrat Heavy Italic titles / BuilderSans.
- Signature: settings rows with a coloured label, square − / + and a green fill bar; big flat white icons.
- Motion: 0.15 s fades, no bounce.
- Bland: every surface one grey.

### Slant Fighter
- Build: parallelograms (rotated Frame in a clipping parent); diagonal V split on select screens; radius 0 to 3.
- Palette: P1 #2F7CF6, P2 #E5343A, white #FFFFFF, ink #10121A, callouts #FFE36A → #FF8C14 with a dark outline, defeat blue #3A6BFF.
- Fonts: Montserrat Heavy Italic or Bangers / BuilderSansExtraBold.
- Signature: mirrored symmetry (P1 left, P2 right), "VS" centre, /// chevrons under titles.
- Motion: callouts slam 1.6 → 1 in 0.12 s plus a 0.1 s shake.
- Bland: square cards in a row.

### Broadcast Sport
- Build: radius 2; mode cards with their own 2 to 3 px neon border on a fill of the same hue at 8 to 12 % brightness; tag badges straddling the top edge.
- Palette: bg #0E1B3D → #071029 with 45° stripes #0D1A3B / #182544 (30 px), cards #FFFFFF / #DFE6F5 with text #0B1226, team red #E63946 and blue #3A86FF; mode borders #4DFF05, #00D5FF, #C800FF, #FF4600.
- Fonts: Oswald or RobotoCondensed bold / TitilliumWeb.
- Signature: numbers everywhere (OVR, W-L, ELO); event ticker with a countdown.
- Motion: cards slide 0.2 s; tickers scroll.
- Bland: studs or rainbow gradients (never in this style).

### Cartoon Racing
- Build: outlined cartoon gauges (speed centre and largest, a red zone); results panel with inset rows and a 1 px lighter top bevel line; chevron-ended buttons.
- Palette: gauge face #9FE3E0, outline #1E4D50 (3 px), results #2A2F5A, rows #1E2246, win #FFD21F, continue #39D353, retry #E5343A.
- Fonts: Montserrat Heavy Italic or Bangers, 3 px stroke / RobotoCondensed.
- Signature: italic everywhere; traffic lights with a soft glow disc; checker and red/white kerb stripes.
- Motion: GO! stamps 1.6 → 1; needle eases 0.15 s.
- Bland: a plain number for speed.

### Survival Grit
- Build: radius 0 to 2; scratched-metal chamfer 9-slice; a faint red edge glow (UIShadow, Inset, red); thin bars bottom-left.
- Palette: #1A1A1C panel, glow #8E1B1B, health #B23A3A, stamina #A08A55, text #E4EADB; forest variant: sage hairline #8AA07A, amber #D89C3C, leaf #7FB069.
- Fonts: Montserrat Bold (wide-tracked caps) / BuilderSans.
- Signature: objective card top-left (red small-caps label, white bold title, two grey lines); "[E] INTERACT" bar.
- Motion: none idle; danger text blinks 1 Hz.
- Bland: saturated colour on calm elements (colour only means state here).

### Terminal Tape
- Build: 1 px outlines, no radius, no fills beyond black-green; typed note cards.
- Palette: #0B1410 bg, mint text #8FE3A8, dim #4E7A5C, danger and locked #E04848, paper #E8E0C8.
- Fonts: RobotoMono or Inconsolata / SpecialElite on notes.
- Signature: "[F] HOLD TO INSPECT" prompts with the hold bar inside; every button shows all five states.
- Motion: text types in 30 chars/s; flicker on appear.
- Bland: a dark screen with nothing interactive marked.

### Pastel Soft
- Build: radius 12 to 16 (pills up to 23); white 2 to 3 px rims; soft UIShadows.
- Palette: #F7C6CF, #F49AB0, white #FFFFFF, text maroon #6B2737, butter #FFD66B, mint #A8E07A, baby blue #D6E4FF.
- Fonts: FredokaOne (white, pink offset text shadow) / Nunito.
- Signature: glossy gem and coin icons; rims the same pink as the accent.
- Motion: gentle 1 → 1.04 bounces, 0.2 s.
- Bland: pastel text on pastel (keep maroon, ≥ 4.5:1).

### Pixel Retro
- Build: radius 0; 2 px borders plus a 2 px dark offset; integer pixel scale (2× or 3×); 9-slice frames with a 1 px highlight bevel.
- Palette: #1F3D8C panels, border #E8A22B, header brick #B23A2A, navy #1B1B3A, red #FF5252, gold #FFD93D, text #FFFFFF.
- Fonts: Arcade (PressStart2P) / Arcade or RobotoMono.
- Signature: JRPG dialogue box with a maroon name plate overlapping its edge; emote bubbles over speakers.
- Motion: steps, not eases (Linear, 2 to 4 frames).
- Bland: pixel font on smooth rounded panels.

### Brass Gear
- Build: round brass buttons with a gear-tooth ImageLabel ring behind; rivet dots (2 px Frames); bars with gear end caps. The disc, medallion or ring is the button's own face, one visual unit, not a plate behind a standalone icon.
- Palette: brass #D9A520, bronze #8C5A2B, cream glyph #F3E6C4, wood #5E3A1A, silver #C9CED6, gauge red #C8402F, cyan #3FA7B5.
- Fonts: Merriweather / RomanAntique (Enum.Font.Antique).
- Signature: gear silhouettes and a wood-plank title with silver letters.
- Motion: the gear ring turns 30°/s on hover.
- Bland: brown boxes without gears or rivets.

### Glass Vivid
- Build: panel white at 0.8 to 0.85 transparency, UIStroke 1.5 px white at 0.4, radius 16 to 24; rounded-square glass icon buttons.
- Palette: backdrop #FF3CAC → #784BA0 → #2B86C5, title pill #FF4FA3 → #FF7AB8, text #FFFFFF or #232A55 on light glass, accent #5B7CFF.
- Fonts: Montserrat / Nunito.
- Caveat: a GUI can't blur what's behind it: a BlurEffect while a menu is open, or a pre-blurred backdrop.
- Bland: glass over a dark flat background.

## Styles by genre

This table is the only place a genre's styles are set; `references/genres.md` names its rows. Intake
offers the first choice and the first two alternatives.

| Genre | First choice | Alternatives |
|---|---|---|
| any genre in the stud style | Stud Slab (construction above) | its variations, Clean Cartoony |
| pet and collect sim | Chunky Sim | Stud Slab, Clean Cartoony, Front-page Cartoony, Pastel Soft |
| training "+1", obby | Candy Tab | Stud Slab, Glossy Bubble |
| tycoon, farm, cozy | Garden Craft | Timber Frame, Chunky Sim |
| RNG and collection | Chunky Sim | Front-page Cartoony, Glossy Bubble, Neon Outline |
| fantasy RPG, adventure | Gothic Gold | Parchment Scroll, Painterly Minimal |
| fighting, battlegrounds | Slant Fighter | Anime Slant, Dark Pro, Neon Outline |
| shooter, sci-fi | Holo Instrument | Neon Outline, Dark Pro |
| survival | Survival Grit | Timber Frame, Brass Gear |
| horror | Terminal Tape | Survival Grit |
| racing | Cartoon Racing | Broadcast Sport, Neon Outline |
| sports | Broadcast Sport | Slant Fighter |
| roleplay, town, cute | Pastel Soft | Clean Cartoony, Glass Vivid, Candy Tab |
| retro, 2D | Pixel Retro | - |
| throw for distance | Chunky Sim | Clean Cartoony, Front-page Cartoony, Candy Tab |
| round-based minigames | Glossy Bubble | Front-page Cartoony, Candy Tab, Chunky Sim |
| anime | Anime Slant | Slant Fighter, Front-page Cartoony |

Dark Pro fits any settings screen; a stud brief picks the stud row; user references beat
every row.

## Make it differ

- Same genre as a recent game: take another style from its row, or change at least palette, fonts
  and signature; write style, archetype, eight hexes, fonts and signature into the look-spec first.
- Borrow parts, never base tokens: one radius, one stroke weight, one font pair per game.
- Check: every panel shows its signature, every button its states; fonts are bundled (no Gotham).

## Sources

- https://create.roblox.com/docs/ui/appearance-modifiers; engine classes UIStroke, UIShadow, Font, ScaleType
- Studied for structure or technique only, never copied: Roblox UI screenshots (measured), internal
  stud and clean cartoony references, ui-resources.com tutorials. Never use ui-resources CDN art
  (no licence); do not use texture sources that ban AI use
