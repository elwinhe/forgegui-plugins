# Intake: asking what the user actually wants

Two moments, and only two: **once at the start of a project**, and **at the start of a later prompt
when that prompt opens a decision nobody has made yet**. Everything else is building.

This exists because guessing is expensive. On the project these notes come from, the first build was
rejected as "AI-looking", the second because "it does not match at all what I wanted", and a third
round was spent adding things the user had always assumed were coming: a level system,
a loadout, a results screen, an admin panel. Each of those was one question. None
was asked, because the request read as complete ("build the entire base game, AAA look") and the
intake covered budget and scope but not taste or expectations.

## The rule for whether to ask

Ask when **all three** are true:

1. The answer changes what gets built, how it looks, or what gets spent.
2. It is not settled by the prompt, by an earlier answer, or by `decisions` in
   `forgegui-project.json`.
3. You cannot find it out yourself (Studio state, connected tools, files and the ledger are yours
   to check, never the user's to recite).

If any one is false, do not ask. State the assumption in one line and build.

## Round one: the start of a project

At most **five** questions, plus a fidelity pass question asked conditionally when reference availability is not yet known. Five is a
ceiling. Pick the ones still open after reading the request, most consequential first. Use the
client's structured question tool when it has one (`AskUserQuestion` in Claude Code); otherwise the
numbered format in `SKILL.md`. Every question carries likely options and your recommended answer, so
"defaults" is a complete reply.

| # | Question | Ask it when | Why it earns a slot |
| --- | --- | --- | --- |
| 1 | **Reference.** A game, a video, screenshots to match? For a whole game, ask for four shots: a wide shot of the play area or build, one with the HUD visible, the lobby or a menu, and a sky or VFX moment | No reference was given, or the prompt names a game or an idea with nothing attached | Decides the look more than any adjective, and it is the one slot the builder cannot fill itself: references come from the user (`reference-capture.md`). Prefer extracting frames from supplied videos or links with `scripts/reference_frames.py`; ask for screenshots only if extraction is unavailable or fails. Retain the selected capture path in the ledger |
| 2 | **UI style.** Offer the genre's first-choice named style and two alternatives from `references/ui-styles.md` ("Styles by genre"), with the first choice ticked as the recommendation; free answer: "name a game whose menus you like" | The genre and the user's references do not already settle the look | The stock panel and button prompts produce ornate gold rims. On a grounded game that is what users call "AI-looking", and it costs a full regeneration to undo |
| 3 | **What is in the game.** Offer a checklist for the genre rather than an open question (below) | The request names a genre, not a feature list | Users assume features. A checklist turns an assumption into a decision in one reply |
| 4 | **Players.** Solo against bots, multiplayer, or multiplayer with bots filling empty slots? | Not stated | Changes the server architecture, not just content |
| 5 | **Spend.** Is paid generation authorized, and does the user want a cap? | The prompt does not already authorize paid generation | Uncapped is the default and the recommended answer, so "defaults" authorizes paid generation with no cap. Never ask for a number: the plan sizes itself to the build (one generation for each distinct object the player will see, plus the main surface materials, follow-ups and fidelity-pass work) and the brief states the count as notice. Record a cap only when the user names one. Recommend 0 only when the user has already declined paid generation |
| 6 | **Finish.** Playable prototype, or a polished build that is checked screen by screen? | Not stated | Sets how much verification and iteration to plan |
| 7 | **Fidelity pass.** | Ask plainly with a supplied reference; otherwise ask "if you have a reference, do you want a fidelity pass against it?" in the same round. A "none" reference answer also settles this as inapplicable; never fold it into "finish" or add a second intake round | See `fidelity-pass.md` |

### Style choice (question 2)

The user's references win, and question 1 stays first. Use the matching genre row: its first choice
and first two alternatives. When it has fewer than two, offer all it lists rather than inventing more. For a theme-led genre
such as tower defense, choose the row for its theme. For example, an obby offers:

- [x] Candy Tab (recommended)
- [ ] Stud Slab
- [ ] Glossy Bubble

Keep "name a game whose menus you like" as the free answer. When the prompt names no genre yet, the row
is unknown, so offer "the usual style for the genre you pick" as the recommended choice in the same
round. Once the answer names the genre, use that row's first choice and say which style it is in the
brief; do not ask a second time. If the reference already settles the
look, record that choice without asking again. Resolve the HUD archetype from
`references/hud-layouts.md` ("Archetype by genre") for the selected loop and devices. Record the style name, HUD
archetype, eight hexes by role (bg, bg2, panel, panel2, stroke, accent, accent2, text), font pair and
signature in the look-spec; the hexes also go in `palette`. Keep all of it out of `art_direction`:
that describes the world and goes into model and material prompts, which must not ask for a HUD.
Append an existing-format `decisions` record with `asked`, `topic: "style"`, `answer` containing
those choices, and `by` identifying the source (`user` or accepted `defaults`). Do not add
manifest fields or record an unaccepted recommendation as a user answer.

### Feature checklists (question 3)

Multi-select. Lead with your recommended set already ticked. Shooter:

- Lobby / matchmaking screen, loadout screen, settings, how-to-play
- HUD beyond health and ammo: minimap or sensor, damage direction and screen feedback, kill feed,
  scoreboard
- Progression: levels, ranks, unlocks, a results screen that shows what the match earned
- Bots
- Admin or debug panel for the owner
- Mobile layout

Read `references/genres.md` for every genre, including tycoon, simulator and obby: turn its UI
and Ladder lines into the multi-select checklist, using the Loop and World lines where a Ladder
line is absent. Cover the brief-table genres too (fighting, shooter, survival, fantasy adventure,
sports, roleplay, tower defense and retro); derive their screens from the cited HUD archetype in
`references/hud-layouts.md` and their progression from that table's Loop and ladder column. Keep the shooter
checklist above as its supplement. Do not silently add features beyond the selected checklist.

**How the game starts is not a checklist item.** A game shows at most a short loading screen, then
the player stands in its lobby or start area, in control. Never offer, tick or recommend a title
screen, a PLAY screen or a startup sequence, in any genre: build one only when the user asks for one
in their own words, or their reference shows a deploy screen. "Defaults" is not asking for one.

Anything unticked is **out**, and you say so in the brief, so its absence later is a decision the
user made rather than something you forgot.

## The opening prompt

Users who want a maximal-fidelity build open with the prompt below; it is the starter prompt in the
root README and the Codex guide. It is written in the user's words rather than one line per slot,
and it does not skip round one. Read it against the question bank, record what it settles in
`decisions` with `by: "user"`, and ask only the questions it leaves open.

```text
I want you to make the game exactly like "<put the exact game idea and game link if helpful here, and provide minimum 4 image references for builds and GUI if you want a specific style>", no cap on generations, do as much as needed on all ends to make it exactly like the references I provided in VFX, build style, skybox, and GUI style down to the tiniest detail, take as long as you need. Spam fidelity passes until it is perfect, triple-A style quality like the references. Search up as many pictures and videos as needed to make everything 1 to 1 perfect for the game, so get the references.
```

The prompt makes a likeness claim, and a likeness claim exists only when there is something to
compare against. So the reading splits on one fact: **were references attached?**

### With references attached

Read each phrase as the slot it belongs to, and take the slot's rule rather than the literal
instruction:

| Phrase | Slot | Reading |
| --- | --- | --- |
| "exactly like <game>" | 1 Reference | Supplied. The attached images are the reference the likeness claim is measured against and the stills the fidelity pass compares (`reference-capture.md`). Run `scripts/reference_frames.py` on a linked clip only after the user confirms they own it |
| "search up as many pictures and videos as needed" | 1 Reference | Not an instruction to fetch footage: the builder never goes looking (`reference-capture.md`). It points at the images the user attached |
| "no cap on generations" | 5 Spend | Paid generation authorized, uncapped, which is the default anyway. Settled outright: record `authorized, no cap` and do not ask question 5. The plan still states its count (one generation per distinct object, the surface materials, planned follow-ups, fidelity-pass work) as notice in the brief, and nothing waits on it: the user has said they would rather spend than stop |
| "down to the tiniest detail", "take as long as you need", "triple-A quality" | 6 Finish | Polished build, checked screen by screen |
| "spam fidelity passes until it is perfect" | 7 Fidelity pass | Opt-in: with a supplied reference, write `opted_in` to `.forgegui-fidelity`. One consented pass already loops compare, fix the biggest gaps, compare again; another pass is a new request after the report, not a standing order |

Still open, asked in the same round, most consequential first: **features** (question 3, the genre
checklist with the named game's set already ticked, because "exactly like X" names the game, not
its screens), **players** (question 4), and **UI style** (question 2) only when no attached
image shows the HUD or a menu. That is two or three questions, inside the ceiling; spend and the
fidelity pass are settled and are not asked again.

Fewer images than the prompt asks for, or images that cover only part of the game (GUI but no
world, world but no sky), are still a supplied reference: use them, do not ask for more, and let
the uncovered surfaces fall to UI style and the style words. The fidelity pass measures only
what the reference shows; the brief says which surfaces that is, so a GUI-only reference does not
imply a world likeness claim.

### With nothing attached, or the placeholder still in the quotes

There is no likeness claim yet, only a vague prompt. "Exactly like", "1 to 1 perfect" and "like
the references" cannot be read as a target, because nothing can be compared; read them as the
finish (polished, checked screen by screen) and as spend authorization, and treat the reference as
the first open question. Round one is how a vague prompt gets built up to the full shape above:
probe for what is missing, then construct the brief from the answers.

- **Question 1 first, in the shape the placeholder stands for:** the game idea or link, and the
  four shots (a wide shot of the play area, one with the HUD visible, the lobby or a menu, a sky
  or VFX moment). Say why in one sentence: without them, likeness can only be guessed, not
  measured. If the prompt names no game or genre at all, the idea is part of this question, because
  the feature checklist (question 3) cannot be offered until a genre exists.
- **Then the rest of the round:** features, players, and UI style (nothing attached shows
  the HUD; with no genre yet, offer the genre-neutral choice from "Style choice"). Spend is settled: the prompt authorizes it and uncapped is the default. That is four,
  inside the ceiling; ask them in one round, not two.
- **Do not write `.forgegui-fidelity` yet.** The prompt opts in, the reference is pending. Write
  `opted_in` when the reference arrives in the answer; a "none" answer settles the pass as
  inapplicable (question 7).
- **Construct the brief from the answers.** The brief after round one is the completed prompt: the
  game and its reference from question 1, features from question 3, players from question 4, and
  spend (authorized, no cap), finish and fidelity pass as the prompt settled them. Record each
  slot in `decisions` with its source (`by: "user"` for the prompt's own phrases and the answers,
  `by: "defaults"` for accepted recommendations), then play it back. A likeness claim appears in
  the brief only once a reference is in hand.
- **If the user declines a reference,** build to the style words, record
  `"reference": { "supplied": false }`, make no likeness claim and report no likeness percentage
  (`reference-capture.md`). The user asked for a polished build and gets one, measured against the
  brief rather than against a game.

Either way this is an opening prompt for a directory with no `forgegui-project.json`. On an
existing project the same text is a later round: a line that explicitly changes a recorded decision
supersedes it, and only an ambiguous contradiction earns a question.

## Later rounds: the start of a prompt

Before acting on each new user message, read it against what is already decided and apply the rule
above. Most prompts need **no** question. When one does, ask at most **three**, in the same format,
then build. Never stack a check-in on top of a brief or a go-ahead: one interruption per prompt.

Ask when the prompt:

- **Names a new system or screen without saying what it does or where it shows.** "Add a level
  system": what earns experience, is it saved, where is the level displayed? "Add an admin panel":
  who counts as an admin, and which commands?
- **Complains about the look without giving a target.** "It doesn't look right", "not what I wanted",
  "make it AAA". Do not guess again. Ask which screen is furthest off and what it should resemble,
  and ask for a reference if there still is none. A second guess costs a rebuild; the question costs
  a line.
- **Is a wholesale redo.** "Redo everything": what must survive, what is the single biggest miss?
- **Needs more paid generation than a cap the user set.** Say the new number and what it buys. With
  no cap, which is the default, there is nothing to ask: keep building.
- **Ambiguously contradicts an earlier decision.** Clarify only what is ambiguous. An explicit change supersedes the prior decision immediately; record it and proceed.

Do not ask when the prompt is a bug report, a specified tweak ("make the buttons flat dark bars"),
"continue", or anything whose answer is already in `decisions`. Do not ask about taste you can
resolve from the recorded UI style and reference. Do not ask the same question twice in a
project, in any wording.

## Record the answers

Write answers to `decisions` in `forgegui-project.json` (see `project-manifest.md`). Record each resolved answer with its topic, date and source. When the user accepts "defaults", store the concrete recommendation they accepted (including explicit spending authorization with any cap the user set, and selected/excluded features for the relevant topics), with `by: "defaults"`; never store only the word "defaults" or invent an unoffered recommendation. Append changes to preserve history; the latest entry in array order for a topic supersedes earlier entries. An explicit user change is the new decision: record it with `by: "user"` and proceed without redundant confirmation. Ask only when the change is ambiguous. A later session, a resumed job,
or a context compaction then has the decision without the conversation. Read `decisions` at the
start of every prompt, before deciding whether to ask anything.

## After the answers

Play back a brief of three to five lines: what you will build, what is explicitly out, the
reference and UI style, and the planned generation count. The brief is notice, not a second
gate, when spend was authorized; spend is uncapped by default, so only a cap the user set and the
plan exceeds turns it into a question.
