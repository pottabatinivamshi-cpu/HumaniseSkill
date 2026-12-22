# Any chat: copy-and-paste setup

[![Setup: All apps](../assets/badges/all-apps.svg)](../../SETUP.md) [![Examples: Before and after](../assets/badges/examples.svg)](../../EXAMPLES.md)

Use this if the client has no skill uploader, or if you want a one-off edit. It applies the same basic writing approach without registering a native skill.

1. Copy the prompt below into a new chat. Append your draft under **Draft**. Use a synthetic draft if you are just testing.
2. If your chat client offers a private assistant, Gem, or project instructions, you can save the text there and provide the draft per conversation. You can also extract [`human.skill`](../../human.skill) and paste the body of `human/SKILL.md` for the longer checklist; attach or paste the reference separately if you need it. A chat cannot open the archive's relative files just because their names appear in the prompt.
3. Review the revision against the original. Confirm names, dates, numbers, links, and promises survived the edit.

```text
Revise my draft in plain language and keep my voice. Cut filler and vague praise.
Keep the meaning, facts, names, dates, numbers, links, and commitments unchanged.
Use only details I provided. If an essential detail is missing, flag it instead of inventing it.
Return the revised text first. Add a note only if I need to clarify something.

Draft:
[Paste your draft here.]
```

## Gemini web

1. In the Gemini web app, choose **Explore Gems → New Gem**.
2. Name it `HumaniseSkill`, paste the prompt into the instructions without the draft field, and save it privately if the interface offers a sharing choice.
3. Open the Gem and send a test draft. This is a Gem configuration, not a `.skill` import. See [Google's Gem guide](https://support.google.com/gemini/answer/15146780).

For Microsoft Copilot web, Perplexity, DeepSeek, or other chats with no verified import route here, start with the same one-off prompt. A model name alone does not tell you whether its app supports native skills.

