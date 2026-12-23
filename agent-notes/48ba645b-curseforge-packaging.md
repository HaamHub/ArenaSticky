# WoW addons packaging for CurseForge

- Conversation: `48ba645b-ba6d-41c9-bc0a-839488971d62`
- Kind: local Cursor chat, already archived
- Workspace: `c:\Users\willi\dev\ArenaSticky`
- Dates: Apr 20, 2026 PT
- Transcript: `C:\Users\willi\.cursor\projects\c-Users-willi-dev-ArenaSticky\agent-transcripts\48ba645b-ba6d-41c9-bc0a-839488971d62\48ba645b-ba6d-41c9-bc0a-839488971d62.jsonl`

## What it achieved

- Checked that GitHub automation still meets CurseForge zip rules: root folder, zip only.
- Confirmed BigWigs packager, `.pkgmeta` `package-as: ArenaSticky`, TOC files, and icon path.
- Confirmed gitignored local folders would not ship.
- Release is tag `v*` or manual dispatch, not every push.

## What it learned

- GitHub sync does not skip CurseForge packaging rules. The packager step is what builds the zip.
- `CURSEFORGE_PROJECT_ID` and `CF_API_TOKEN` still have to be set on the GitHub repo.
