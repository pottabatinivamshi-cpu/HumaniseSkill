# OpenCode

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.opencode/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Start OpenCode in the project. Use an agent with permission to invoke skills.
3. Ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.” Let the agent load `human` if it asks for approval.

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. If it cannot load the skill, confirm the filename is exactly `SKILL.md` and check that skill permissions do not deny `human`.

[![Open official documentation for OpenCode](../assets/badges/official-guide.svg)](https://opencode.ai/docs/skills/)
