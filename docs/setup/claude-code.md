# Claude Code

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.claude/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Start Claude Code in the project. Enter `/` and look for `human`.
3. Invoke `/human` with the draft: `Please make this direct and keep Thursday, 4 pm, and Room 12: We are delighted to announce that the club will convene on Thursday at 4 pm in Room 12.`

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. To make the skill available across local projects, use `~/.claude/skills/human/` instead. If you already imported it in Claude chat, check for a synced copy before installing a duplicate.

[![Open official documentation for Claude Code](../assets/badges/official-guide.svg)](https://code.claude.com/docs/en/skills)
