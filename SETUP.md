# Set up HumaniseSkill

[README](README.md) · [Writing examples](EXAMPLES.md) · [Download `human.skill`](human.skill)

Choose the guide for the **app you use**, not the model behind it. No API key or background service is required.

| Client | Setup |
| --- | --- |
| ChatGPT | [Step-by-step guide](docs/setup/chatgpt.md) |
| OpenAI Codex | [Step-by-step guide](docs/setup/codex.md) |
| Claude chat and Cowork | [Step-by-step guide](docs/setup/claude.md) |
| Claude Code | [Step-by-step guide](docs/setup/claude-code.md) |
| GitHub Copilot in VS Code | [Step-by-step guide](docs/setup/copilot.md) |
| Gemini CLI | [Step-by-step guide](docs/setup/gemini-cli.md) |
| Grok Build and Cursor | [Step-by-step guide](docs/setup/grok-build.md) |
| Devin Local and legacy Windsurf | [Step-by-step guide](docs/setup/devin-local.md) |
| OpenCode | [Step-by-step guide](docs/setup/opencode.md) |
| Cline | [Step-by-step guide](docs/setup/cline.md) |
| Any chat: copy-and-paste setup | [Step-by-step guide](docs/setup/prompt-only.md) |

## Extract the bundle

For clients that load a folder, prepare the package once:

1. On the [`human.skill` file page](human.skill), download the original file while signed into GitHub. This repository is private.
2. Make a copy named `human.zip`. On Windows, turn on **View → Show → File name extensions** in File Explorer so you don't accidentally name it `human.zip.skill`. Right-click the ZIP and choose **Extract All**. On macOS or Linux, open the ZIP with your normal archive app.
3. Open the extracted directory and find the inner `human` folder shown below. Move or copy **that folder** as directed by your app's guide. Avoid `human/human/SKILL.md`.

```text
human/
  SKILL.md
  references/
    patterns.md
```

If a user-wide copy already exists, check which copy your client is loading before adding another. Restart or refresh the client after changing files if the skill is not discovered.

## Check your first edit

Ask the client to revise a sentence while keeping **Thursday**, **4 pm**, and **Room 12**. A valid result might be: “The club meets Thursday at 4 pm in Room 12.” If the client can show which skill it loaded, verify that `human` was selected. Output quality alone does not prove the native skill ran. The guides follow vendor documentation; install and test in your own client and workspace.

## Other skill-compatible agents

If your agent supports the [Agent Skills standard](https://agentskills.io/specification), check its documented discovery directory, then put the whole `human` folder inside it. If it can't register a native skill, use [the one-off prompt](docs/setup/prompt-only.md). `/human` is not a universal slash command.
