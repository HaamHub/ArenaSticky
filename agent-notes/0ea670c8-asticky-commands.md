# Command changes for asticky feature

- Conversation: `0ea670c8-4d90-4e70-a471-980acab3dc47`
- Kind: local Cursor chat, already archived
- Dates: Apr 15–Jun 10, 2026 PT
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaSticky-workspace-code-workspace\agent-transcripts\0ea670c8-4d90-4e70-a471-980acab3dc47\0ea670c8-4d90-4e70-a471-980acab3dc47.jsonl`

## What it achieved

- Moved slash commands toward `/asticky help` and `/asticky test wld`, then later `/as`.
- Set up `C:\Users\willi\dev\ArenaSticky`, symlink into the game AddOns folder, and GitHub repo `HaamHub/ArenaSticky`.
- Used GitHub noreply email so the personal address stayed private. Asked that commits not mention Cursor.
- Editor work: class dropdowns, 2v2 vs 3v3 note editing, spec tokens (Ret/HPal, RSham/Ele/Enhance, Disc/Shadow, Resto/Boomy/Feral) with fallbacks.
- Auto-filled Class 1 from the player spec, with party fallbacks. Never assume the player is in a party.
- Shortened strategy notes. Added more 3v3 comps.

## What it learned

- Edit in a git checkout, then junction/symlink into WoW so `/reload` still works.
- Spec detection in TBC is weak. Fallbacks matter: priest → Disc, and similar.
- Removing class names from dropdowns broke `/as edit` until some of that change was undone.
- `/as show` was already fragile at the end of this chat.
