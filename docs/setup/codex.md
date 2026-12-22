# OpenAI Codex

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.agents/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Start Codex in that project. Use the skill picker or type `$human` to select the skill explicitly.
3. After selecting it, ask: “Rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.”

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. If the skill is missing, confirm the path is `.agents/skills/human/SKILL.md` and reopen the session. For user-wide use on that machine, Codex also reads `$HOME/.agents/skills/`.

[![Open official documentation for OpenAI Codex](../assets/badges/official-guide.svg)](https://learn.chatgpt.com/docs/build-skills)
