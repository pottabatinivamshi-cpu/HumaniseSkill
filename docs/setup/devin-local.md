# Devin Local and legacy Windsurf

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.devin/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Open the project in Devin Desktop, choose Devin Local, and confirm `human` appears in **Customize → Skills**. If you are still on a legacy Windsurf build with Cascade Skills, put the same folder under `.windsurf/skills/` instead.
3. Ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.”

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. This is local setup. Do not assume the skill synchronizes to Devin Cloud.

[![Open official documentation for Devin Local and legacy Windsurf](../assets/badges/official-guide.svg)](https://docs.devin.ai/desktop/devin-local/customizations)
