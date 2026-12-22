# Gemini CLI

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.gemini/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Start Gemini CLI from the project and run `/skills list`. If you copied the files during a session, run `/skills reload` first.
3. Ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.” Approve skill activation if the CLI prompts you and you trust the package.

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. For the Gemini web app, which is a separate surface, use [the Gem instructions](prompt-only.md#gemini-web).

[![Open official documentation for Gemini CLI](../assets/badges/official-guide.svg)](https://geminicli.com/docs/cli/skills/)
