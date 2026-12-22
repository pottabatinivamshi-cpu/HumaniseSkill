# Claude chat and Cowork

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

1. Download [`human.skill`](../../human.skill). Make a copy named `human.zip` without changing its contents. It already contains the `human/` folder, so don't wrap it in a second ZIP.
2. In Claude, use the route that matches your sidebar: **Plugins → Add → Upload plugin**, or **Customize → Skills → + → Create skill → Upload a skill**. Select `human.zip`. Look for it under **Your plugins** or your personal Skills list, and enable it if it is off.
3. Start a new chat or Cowork session and ask: “Use the human skill to rewrite this in plain language. Keep Thursday, 4 pm, and Room 12 unchanged: Our organization is pleased to announce that the club will convene on Thursday at 4 pm in Room 12.” Check that the three details are unchanged.

If upload is not available, check whether file creation and code execution are enabled and whether your organization allows custom skills. Otherwise use the [copy-and-paste version](prompt-only.md).

[![Open official documentation for Claude chat and Cowork](../assets/badges/official-guide.svg)](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
