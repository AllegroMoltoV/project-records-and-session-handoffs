---
name: start-here
description: List or set up Project Records and Session Handoffs, including partial migration from retired Team Habits v1.3. Never edit instructions for a listing request.
---

# Set up the selected packs

For a listing, return the available skills and stop. For local installs use native discovery and skip this setup. For authorized Agensi setup, use `get_skill` with the current pack slug and no path. Select only requested skills in that listing. Load each exact slug and path and check the returned skill name before editing. If a lookup fails, leave that route alone and report it. Never fetch the retired Team Habits listing.

Use existing active instructions, including Claude Code rules. Ask before creating a file. Inspect existing blocks before editing. Stop without changes on duplicate, nested or unmatched markers. A selected, unchanged v1.3 row is expected during migration. If an edited or ambiguous rule already covers the selected skill, skip that skill and report the conflict. Reuse the block for this pack or add it once when at least one selected route loads. Replace PACK with the first column below. Insert only the selected Situation and Call cells before the end marker, filling the placeholders. Leave matching rows alone. Preserve other packs, unselected rows and custom text. Never overwrite a manual change.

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

## Migrate selected v1.3 routes

For a requested migration, compare the original rows between `<!-- team-habits:start -->` and `<!-- team-habits:end -->` with the table above. A generated row must match the entire original Situation and Call, including the retired slug `team-habits-for-coding-agents` and the exact original path for the same skill. The v1.3 path is `skills/<skill-name>/SKILL.md`. If uncertain, show the proposed change for review and leave the row intact.

After checking each installed call with `get_skill`, remove only its corresponding unchanged generated row. If verification fails, keep the original and undo only your new insertion for that route, including any newly created empty block. Never delete a pre-existing block. Show the diff, results and any remaining retired calls, including unselected or edited rows and skills without a replacement such as `plan-refutation`. Flag these as unavailable. Do not assign a substitute.
