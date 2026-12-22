# Cline

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.cline/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Open the project in Cline and start a new conversation so it can discover the new skill.
3. Ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.” The agent should load `human` when it matches the request.

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. Check the active workspace if it is not discovered. The user-wide alternative is `~/.cline/skills/human/`.

[![Open official documentation for Cline](../assets/badges/official-guide.svg)](https://docs.cline.bot/customization/skills)
