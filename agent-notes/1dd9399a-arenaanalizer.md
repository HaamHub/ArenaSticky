# ArenaAnalizer addon development

- Conversation: `1dd9399a-c9c4-457d-a221-2503f2f88019`
- Kind: local Cursor chat, already archived
- Workspace: ArenaAnalizer, not the ArenaSticky repo
- Dates: Apr 16–Jun 10, 2026 PT
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaAnalizer-workspace-code-workspace\agent-transcripts\1dd9399a-c9c4-457d-a221-2503f2f88019\1dd9399a-c9c4-457d-a221-2503f2f88019.jsonl`

## What it achieved

- Built ArenaAnalizer for Anniversary TBC: read ArenaReplay’s last match, send a prompt to a local LLM, show coaching text.
- Did not modify ArenaReplay. Used a button instead of hooking that addon.
- Dev tree `C:\Users\willi\dev\ArenaAnalizer` linked into the game AddOns folder.
- Local Ollama only. User asked that the agent not change env vars, registry, or install software without consent.
- WoW Lua cannot freely drive an external LLM, so the path became: in-game prompt / clipboard payload → desktop companion → Ollama.
- Replies shortened to exactly 3 sentences covering all teammates, not only the local player.

## What it learned

- ArenaAnalizer depends on ArenaReplay SavedVariables. ArenaSticky does not.
- Clipboard bridging is awkward but was the workable local path. `ollama serve` must already be running on `127.0.0.1:11434`.
- Companion needs PyQt6 for event-driven clipboard watch; otherwise it falls back.
- This sibling belongs with ArenaSticky Project notes. The addon tree is now `C:\dev\WOW\ArenaAnalizer`.
