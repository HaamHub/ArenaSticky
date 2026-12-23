# Removal of /AS import and export commands

- Conversation: `22da7405-c2ee-4791-91d2-5e5e603997a8`
- Kind: local Cursor chat, already archived
- Workspace: `c:\Users\willi\dev\ArenaSticky`
- Dates: Apr 20–21, 2026 PT
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaSticky\agent-transcripts\22da7405-c2ee-4791-91d2-5e5e603997a8\22da7405-c2ee-4791-91d2-5e5e603997a8.jsonl`

## What it achieved

- Friend installs: `/as show` “invalid argument”, slash commands failing after a zip install, stealth detect miss vs mage/rogue, 2v2 notes showing in 3v3.
- Dropped `/ar` because another addon already used it.
- Editor: enemy comp vs your team sections, default Class 1 to the spec you are playing.
- Strategy model: separate 2v2 and 3v3; kill/CC depend on your team comp, detected from classes, no extra “your team” picker.
- Bracket-scoped import/export and push-to-team: 2v2, 3v3, or all.
- Spec rename Resto → RDruid in addon and WTF. Notes 5–15 words. Kill ≠ CC. CC2 later renamed SWAP; SWAP ≠ Kill; SWAP may equal CC.
- Minimized and main sticky stack Kill/CC/SWAP vertically.
- Release 0.3.4 debug, then CurseForge packaging: game version 2.5.5, beta until 1.0.0. Commit `ebfc001`.

## What it learned

- A zip that shows the window can still have dead slash commands if packaging or TOC load order is wrong.
- Bracket detection must not fall back to 2v2 notes in a 3v3 game.
- Kill and CC cannot be the same enemy. Notes should not repeat the Kill/CC/SWAP header.
- CurseForge uploads need the Anniversary game version, not a generic retail flag.
