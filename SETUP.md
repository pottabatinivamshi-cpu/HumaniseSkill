# Setup

[Back to the README](README.md) · [Try an example](EXAMPLES.md)

## Import the bundle

Download [human.skill](human.skill) and import it using your client's skill manager if it accepts `.skill` files. If the manager expects a folder, extract the bundle as ZIP and select the extracted `human` folder. Keep its `references` folder alongside `SKILL.md`.

## Use it in a Codex project

1. Download `human.skill`. If your archive app does not recognize the extension, make a copy named `human.zip` and extract it.
2. In your project, put the extracted `human` folder under `.agents/skills/`. Check that it ends up as `.agents/skills/human/SKILL.md`, not `.agents/skills/human/human/SKILL.md`.
3. Start a fresh Codex session in that project. Select the skill in the skill picker or mention `$human` with a short editing task. The bundle also recognizes `/human` as a text cue, but that is not a built-in command in every client.

See [OpenAI's guide to building skills](https://developers.openai.com/plugins/build/skills) for the package layout.

## Check the package

This is what you should see after extraction:

```text
human/
  SKILL.md
  references/
    patterns.md
```

If the skill is not listed, check the folder name and placement, then reopen the project. A useful first check is to supply a date or number and confirm the edit leaves it unchanged.
