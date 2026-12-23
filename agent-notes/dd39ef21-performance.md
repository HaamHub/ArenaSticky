# Addon performance issues

- Conversation: `dd39ef21-a319-4f89-8858-743db49814c3`
- Kind: local Cursor chat, already archived
- Workspace: `c:\Users\willi\dev\ArenaSticky`
- Dates: Apr 21, 2026 PT
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaSticky\agent-transcripts\dd39ef21-a319-4f89-8858-743db49814c3\dd39ef21-a319-4f89-8858-743db49814c3.jsonl`

## What it achieved

- Diagnosed in-game lag from ArenaSticky polling and always-on sensors.
- First performance push: 0.3.4 → 0.3.5 (`407ce65`).
- Second pass: slower poll, lock the enemy comp after detect, enable combat-log and aura sensors only in arena (`e24e32b`).
- CurseForge game version 2.5.5. Upload used WotLK packager flag (`fa67176`).
- CurseForge file label `ArenaSticky-{version}` via packager `-n` (`9770762`). Spaces in that flag break the GitHub Action.

## What it learned

- After the enemy comp is known, detection can stop. Constant polling is what made the client hitch.
- Combat log and `UNIT_AURA` should register only while arena PvP sensors are on.
- This chat is the last addon feature work. Repo HEAD is still `9770762`.
