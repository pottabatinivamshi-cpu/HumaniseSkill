# Grok Build and Cursor

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.cursor/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Open the project in the Grok Build Agents Window, or in a Cursor build with Agent Skills. In Agent chat type `/` and look for `human`.
3. Select `human`, or ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.”

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. For the Grok Build Terminal UI, use `.grok/skills/human/` instead and ask for the skill by name. The project folders for the two surfaces are not interchangeable. Ordinary Grok chat users can use the [copy-and-paste version](prompt-only.md).

[![Open official documentation for Grok Build and Cursor](../assets/badges/official-guide.svg)](https://docs.grok.com/build/agents-window/skills)
