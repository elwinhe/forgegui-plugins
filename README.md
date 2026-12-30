# ForgeGUI MCP for Claude Code

Install ID: `mcp@forgegui`. Version **1.9.8** targets ForgeGUI production at `azyjlkhpdgafuobyxoax.supabase.co`. Use a production ForgeGUI MCP API key. Release metadata is declared in [`release/channels.json`](release/channels.json).

This version adds genre build guides, 24 named UI styles, 13 HUD archetypes and role palettes to game planning, intake and GUI art prompts, using native Roblox Studio construction. It keeps the publishing guidance for Roblox sign-in publishing: a Personal connection comes from linking or reconnecting the Roblox account in ForgeGUI and approving asset access, ForgeGUI accepts no new publishing keys, an existing key connection keeps working until the same Roblox user signs in (it then lists as `disabled` with `replaced_by_oauth`), and group OAuth is unavailable. The skill still publishes the maximal-fidelity starter prompt below in the user's own words and keeps round one: the skill records what the prompt settles and asks only what it leaves open. A likeness claim is read in only when reference images are attached; with nothing attached, the skill asks for the game and four shots first and builds the brief from the answers. Uncapped paid generation is the default, and a cap exists only when the user names one. Reuse still starts with the free `generation_list` tool before paying for a new generation or asking for job IDs, and when a result carries `error_code: insufficient_credits` or an `upgrade_url`, the skill stops paid calls, tells the user their ForgeGUI account is out of credits and gives them https://forgegui.com/plans to upgrade. It keeps the capability-gated [publishing connections guidance](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/publishing-connections.md) for selecting the intended creator before paid work. Connection requests match pinned backend contract 1.9.0; deployment acceptance remains pending. Roblox publishing credentials (Roblox sign-in, or a legacy key) stay in authenticated ForgeGUI settings, never agent chat, MCP arguments, commands or the ledger. When the deployed backend advertises Audio support, prefer integrated publish delivery for new audio, or publish existing owned MP3 artifacts through ForgeGUI and keep Studio insertion/playback verification in the caller. See [audio publication](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/audio-publication.md). Backend deployment, selected-creator experience access and audible playback remain separate acceptance checks; installing the plugin does not establish them.

This repository is a Claude Code marketplace. It targets the production ForgeGUI endpoint recorded in `plugins/forgegui-roblox-builder/.mcp.json`. It asks for a production ForgeGUI MCP API key as sensitive user configuration. Create the key using your production account at https://forgegui.com; staging keys do not authenticate production requests. Generation uses your production account and credit balance. Read the [shared setup checklist](./SETUP.md) for key scopes, the exact Studio Quick Connect flow, free verification, the bounded end-to-end checklist, limitations, and rollback.

Create the key in production ForgeGUI **Profile → MCP API keys**. Use `library:read` for free discovery, add `generation:read` only to inspect account-owned jobs, and add `generation:write` only when paid generation is intended and authorized. Generation requires sufficient ForgeGUI credits. The key is separate from the Claude subscription and from the Roblox Studio connection.

## Claude Desktop

The separate [Desktop extension](desktop/README.md) builds `forgegui.mcpb` with a masked production API-key setting. Download the installer from the Desktop extension CI artifact after review. Studio remains a separate connection; Claude Code skills and local scripts are not included. Desktop installation acceptance is still pending.

## Install

Remove or disable any existing manual ForgeGUI MCP entry first, while keeping a rollback copy of its settings.

```bash
claude plugin marketplace add elwinhe/forgegui-plugins
claude plugin install mcp@forgegui
```

Start Claude Code and run `/plugin configure mcp@forgegui`, then enter `forgegui_api_key` in the masked sensitive field. Do not pass the key as a command argument.

Start a new Claude Code session. Use `/mcp` to confirm one bundled ForgeGUI connection, then ask Claude to list ForgeGUI tools and call free `library_search` before any paid request. Successful loading alone is not evidence that the key authenticated.

Invoke the workflow with the namespaced skill shown by Claude Code, for example:

```text
/mcp:forgegui-roblox-builder Build a small prop, checking Studio import support before paid generation.
```

To start a game, open a fresh project directory with the prompt below: put the game idea (and a link, if helpful) in the quotes and attach at least four reference images covering builds and GUI. Claude reads it as your decisions on the reference, the finish and the fidelity pass, then asks only the intake questions it leaves open (which features, players, and the interface tone when no attached image shows the HUD; "no cap on generations" is the default, so it never asks for a number), plays back a short brief and starts building. Send it without images, or with the placeholder still in, and Claude asks for the game and the references first (four shots: a wide shot, the HUD, a menu, the sky or VFX), builds the brief from your answers, and only claims a likeness once it has something to compare against. How each phrase is read is in [the intake reference](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/intake.md#the-opening-prompt).

```text
/mcp:forgegui-roblox-builder I want you to make the game exactly like "<put the exact game idea and game link if helpful here, and provide minimum 4 image references for builds and GUI if you want a specific style>", no cap on generations, do as much as needed on all ends to make it exactly like the references I provided in VFX, build style, skybox, and GUI style down to the tiniest detail, take as long as you need. Spam fidelity passes until it is perfect, triple-A style quality like the references. Search up as many pictures and videos as needed to make everything 1 to 1 perfect for the game, so get the references.
```

Enable the separate official Roblox Studio MCP server with the exact Quick Connect steps in [SETUP.md](./SETUP.md), then restart the session. This package does not configure Studio.

Before a manual paid end-to-end test, select the intended Studio place, confirm a bounded asset count and budget, and verify an import route for the expected format. Generate one asset with a stable `request_id`, retain its `job_id`, poll `generation_status` to a terminal result, and never automatically retry `outcome_unknown`. Verify the artifact before import, then record the imported asset ID or instance path and inspect the saved Edit-mode result. The bundled skill distinguishes reported import routes from tools actually exposed by the connected server; do not claim generation proves import or gameplay.

## Codex production support

Local Codex uses the same production MCP endpoint and shared generation and
publishing skill as Claude. Build with `python3 release/openai_package.py build --mode codex`
and follow [the Codex setup guide](release/openai/CODEX.md). Authentication uses
`FORGEGUI_API_KEY` through Codex's native bearer-token configuration; no OAuth
or backend deployment is needed. Studio remains a separate local connection.
Live Studio import and playback require the documented acceptance checks.
The packaged `codex-config.toml` table sends the package version and
`X-ForgeGUI-Plugin-Client: codex`, so ForgeGUI tells Codex when the package is
behind; the guide's Update section lists the steps. A server added with
`codex mcp add` sends neither header and gets no update notices.

## OpenAI release preview

The separate OpenAI skills + remote MCP artifact is built with
`python3 release/openai_package.py build` and verified with
`python3 release/openai_package.py check`. Output is
`dist/openai/forgegui-roblox-builder`; pass `--output /chosen/path/forgegui-roblox-builder`
to either command for another destination. Shared source copies are generated,
not maintained independently. See [OpenAI packaging guidance](release/openai/README.md)
for drift handling, runtime boundaries and release gates. This is staging only:
production/submission fail closed and OpenAI OAuth readiness is unverified.
This builder does not change or install the Claude package.

## Claude release channels

`release/release_channel.py set <channel> --version <semver>` rewrites the bundled endpoint, both manifest versions and both descriptions together, and refuses a channel marked unavailable. Staging releases use `X.Y.Z-beta.N` and the `Staging beta:` description prefix; production releases use plain `X.Y.Z` and must never point at the staging host. `check` also audits the installed package for caches, machine-specific paths and links that escape the plugin directory. CI runs it with `claude plugin validate` on every pull request.

Release steps: bump through `set`, update the root and installed READMEs with the selected version, channel, endpoint and key guidance, and record the change in [CHANGELOG.md](CHANGELOG.md). `set` also writes the `X-ForgeGUI-Plugin-Version` and `X-ForgeGUI-Plugin-Client: claude-code` headers in `.mcp.json`, and `check` fails when either drifts. The Codex package takes the same version from `plugin.json` and sends `X-ForgeGUI-Plugin-Client: codex`. After review and merge, tag the merged commit with `claude plugin tag plugins/forgegui-roblox-builder --push`, verify the remote tag and a fresh-profile install, then set `FORGEGUI_MCP_PLUGIN_LATEST_VERSION` to the new version on the channel's Supabase project (production: `azyjlkhpdgafuobyxoax`; staging: `vzzqjekupwutoaasswwd`). Older Claude and Codex installs then get ForgeGUI's update notice, and until the secret is set they get none. Announce the release after that.

## Update or uninstall

```bash
claude plugin marketplace update forgegui
claude plugin update mcp@forgegui
```

Claude Code leaves auto-update off for third-party marketplaces. To receive releases automatically, open `/plugin`, go to the **Marketplaces** tab, select `forgegui` and choose **Enable auto-update**. Without it, ForgeGUI tells Claude when your installed plugin is behind the latest release, and Claude recommends running the commands above.

When upgrading from `1.9.0-beta.1` or an earlier staging install, run the two update commands above, then `/plugin configure mcp@forgegui` and replace the saved staging key with a production key from https://forgegui.com (**Profile → MCP API keys**). Staging keys and balances do not transfer. Start a new session and verify free discovery before generating. Users pinned to another branch or tag must first select this repository’s `release/claude-mcp-v1` release branch.

To uninstall, run `claude plugin uninstall mcp@forgegui`. Restart after update/uninstall. If rolling back, restore the previously recorded manual ForgeGUI MCP entry only after the bundled copy is gone. Revoke the ForgeGUI key in **Profile → MCP API keys** when it is no longer needed or may have been exposed.

## Prepared asset installation

The plugin now prefers generate/reuse → prepare → publish → Studio install → verify → record in run. See [the preparation contract](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/preparation-installation.md) and [offline request fixtures](tests/preparation-requests.json). This is contract-backed caller guidance, not hosted or Studio acceptance evidence. Supported server alpha/resize and model transforms are not repeated locally. New image content bounds, padding and authored installation metadata still require backend work.

Offline validation: install `tests/requirements.txt`, then run `python3 tests/test_publishing_connections.py`, `python3 tests/test_preparation_contract.py` and `bash tests/fidelity-pass-hook.sh`. The request test uses a pinned subset of the backend export; it neither contacts staging nor spends generation credits.

## Combined lighting stack

The [combined setup](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/unified-lighting.md) installs light transport and post-processing together with one shared Lighting compositor. Offline runtime coverage: `lune run tests/unified-lighting.luau`. Studio rendering and performance verification remain separate checks.

## Place-aware conversations (rollout pending)

The installed Claude skill now includes [place-context guidance](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/place-context.md): read the selected Edit-mode Studio place, create separate session runs, preserve old operation bindings, and display backend-returned conversation IDs/links after success. Input fields match a pinned backend export; conversation response support must be checked live. The executable local-identity helper persists a per-place UUID attribute in Edit mode, with offline Luau lifecycle and backend request-contract coverage. Live Studio acceptance remains unverified. Capable backends group unpublished places; save `.rbxl`/`.rbxlx` to retain identity after close. Old servers require the disclosed legacy unbound flow. Private history grants no Roblox authority, and publication does not prove insertion.

Run `python3 tests/test_place_context.py` for offline request-shape checks. The reference includes the remaining installed-Claude/Studio acceptance matrix; no paid or live calls were made for these checks.

Stable local identity rollout is backend-first; see [place context](plugins/forgegui-roblox-builder/skills/forgegui-roblox-builder/references/place-context.md). Keep UUIDs after publication; copied files inherit identity until explicitly forked. No release/version bump, deployment, or installed-client acceptance is implied.
