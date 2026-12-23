# Catch-up worker

- Agent: `bc-2203e0d3-db77-5cb9-8766-f2251912552a`
- Role: ARE-1 catch-up, then WoW-move recheck
- Parent Project: ArenaSticky `bc-4a59f4cc-13d1-493f-bfff-ecee3346ab4d`
- Dates: Dec 22, 2026 PT
- Mode: read-only. Nothing edited, committed, or pushed.

## What it achieved

Inspected ArenaSticky and ArenaAnalizer and wrote:

- Worker store: `internal/arena-catchup.md`
- Project store: `docs/arena-catchup.md`, `internal/arena-catchup.md`, `internal/wow-move.md`

First pass used `C:\dev\ArenaSticky` and `C:\dev\ArenaAnalizer`. Second pass confirmed those paths were gone and the trees now live at `C:\dev\WOW\ArenaSticky` and `C:\dev\WOW\ArenaAnalizer`, with a matching copy at `D:\dev\WOW`.

## What it learned

### ArenaSticky

- TBC Anniversary arena notes addon. Interface `20505`, version 0.3.5.
- Slash: `/as`, `/arenasticky`, `/asticky`, `/asdebug`. SavedVariables `ArenaStickyDB`. Prefix `ARENASTICKY1`.
- Git: `main`, HEAD `9770762`, remote `https://github.com/HaamHub/ArenaSticky.git`, clean tree, tags `v0.3.1` `v0.3.2` `v0.3.4` `v0.3.5`.
- Last addon change Apr 21, 2026 evening PT: slower poll, comp lock, PvP sensors.
- `DEFAULT_STRATEGIES` has 35 comps. Live token `RDRUID`; defaults still use `RESTO`.
- Gitignored `tools/` mines ArenaReplay SavedVariables. Live Lua does not read ArenaReplay.

### ArenaAnalizer

- Version 0.2.0. Slash `/aa`, `/arenaanalizer`. Reads `ArenaReplayDB`, builds a coach prompt, companion calls local Ollama `qwen2.5:14b-instruct`.
- Six files, no git, no README. Last source write `Prompt.lua` Apr 16, 2026.

### Shared

- Sibling addons. Neither Lua tree imports the other. Both revolve around ArenaReplay.
- Anniversary AddOns junctions still pointed at missing `C:\Users\willi\dev\...`.
- ArenaReplay stayed installed in the game AddOns folder and was not moved into `C:\dev\WOW`.
- Sticky SavedVariables last written May 25, 2026, so the addon was used after the repo froze.
