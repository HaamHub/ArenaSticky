# /as show command issue

- Conversation: `e7aa40ae-f927-4c4f-a017-70de6fb2033b`
- Kind: local Cursor chat, already archived
- Dates: Apr 16–Jun 10, 2026 PT
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaSticky-workspace-code-workspace\agent-transcripts\e7aa40ae-f927-4c4f-a017-70de6fb2033b\e7aa40ae-f927-4c4f-a017-70de6fb2033b.jsonl`

## What it achieved

- Debugged `/as show` with slash-command prints.
- Removed player-role auto show/hide. User never wanted the window to appear or disappear just from entering or leaving arena.
- Made show/hide remember position. Added resize.
- Made `/as test` preview the sticky for a comp. After the Disc rename, `wld` aliases had to follow spec tokens.
- Cleaned `/as help`. Removed extra aliases. Left `/as test rmp` as the preview.
- Pushed `c9f240c` “Refine sticky window behavior and test preview.” Workspace files stay gitignored.

## What it learned

- `/as show` failures were often frame-state or spec-token mismatches, not the slash alias itself.
- SavedVariables window position breaks easily when show/hide and test paths fight each other.
- After renaming Druid notes to Resto/RDRUID, old test aliases stop resolving.
