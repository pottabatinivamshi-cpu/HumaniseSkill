# GitHub Copilot in VS Code

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use the extracted folder, not the archive. Follow [the extraction steps](../../SETUP.md#extract-the-bundle) first.

1. In the project you want to use, copy the entire `human` folder to `.github/skills/human/`. Keep `references/patterns.md` next to the main instructions, inside `references/`.
2. Open that folder in VS Code with GitHub Copilot enabled. Run **Chat: Open Customizations** from the Command Palette and look under **Skills** for `human`.
3. Open Copilot Chat, type `/` and select the skill if listed, or ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.”

**Quick check:** The edit should still say Thursday, 4 pm, and Room 12. This guide is for the VS Code agent, not GitHub.com chat.

[![Open official documentation for GitHub Copilot in VS Code](../assets/badges/official-guide.svg)](https://code.visualstudio.com/docs/agent-customization/agent-skills)
