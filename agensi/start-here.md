---
name: start-here
description: List or set up Project Records and Session Handoffs from Team Habits, including partial migration from v1.3. Never edit instructions for a listing request.
---

# Set up the selected packs

For a listing, return the available skills and stop. For a local installation use native skill discovery. For an authorized Agensi setup, inspect the actual listing with get_skill. Select only the requested rows available there. Resolve the exact slug and path from that listing. Do not guess a replacement for a missing listing.

Use existing active instructions, including Claude Code rules. Ask before creating a file. For each pack use its own block, replacing PACK with the first column below. Copy the Situation and Call columns only, filling the placeholders.

```markdown
<!-- team-habits:PACK:start -->
Load the matching skill before acting.
| Situation | Call |
|---|---|
<!-- team-habits:PACK:end -->
```

| Pack | Situation | Call |
|---|---|---|
| handoff | The user makes a decision or gives an instruction meant to last ("from now on", "don't ... until", "remember"), the work may span several sessions, or it produces decisions or check results to write down | `get_skill {"slug": "<slug>", "path": "<path of record-placement>"}` |

Update only the generated rows for the selected pack. Preserve manual edits and other blocks. Stop on duplicate or unmatched markers. For v1.3, verify each replacement first, then remove only the corresponding unchanged generated row inside team-habits:start and team-habits:end with the verified old slug and exact path. Keep remaining routes and custom text. Keep the old listing available until all references are migrated. Show the diff and verify that each route loads.

