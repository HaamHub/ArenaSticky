# Understanding workspaces functionality

- Conversation: `6686cda0-700b-42ee-830c-8b6dc5e55b7b`
- Kind: local Cursor chat, already archived
- Dates: Apr 17–Jun 10, 2026 PT
- Title is about workspaces. The body is ArenaSticky detection and editor wiring.
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaSticky-workspace-code-workspace\agent-transcripts\6686cda0-700b-42ee-830c-8b6dc5e55b7b\6686cda0-700b-42ee-830c-8b6dc5e55b7b.jsonl`

## What it achieved

- Added detection debug prints. Fixed class mix-ups (warrior read as RSham).
- Made detected comps actually fill the sticky instead of sitting on “waiting for arena comp”.
- Added stealth guesses: unseen stealth → rogue; Mark of the Wild → resto; Mark + LotP → feral; two stealth → rogue + druid.
- Added spec icons in dropdowns, saved comps, and kill/CC fields. Fixed Hunter and Shaman icons.
- Added a minimized sticky: Kill icon | CC icon.
- Push-to-team: teammates got the message but notes did not update. That bug was still live here.
- `/as edit` opens the last enemy comp, while class-note rows stay player + party.

## What it learned

- Detection can succeed while the sticky still fails to load notes. Those are separate paths.
- TBC stealth hides class. Guess rules are required for rogue/druid openers.
- `/as edit` must not reuse enemy-comp slots for “your team” note rows.
