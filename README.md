# Prompt Coach

Prompt Coach is a Codex skill that turns a rough idea into a prompt you can use in a new chat. It keeps your language, facts, and constraints, makes the goal explicit, and adds a way to check the result.

**Prompt Coach edits the prompt without carrying out the task.** You decide when to run it and which suggested skills to use.

## Install

Run this command in PowerShell, Bash, or Zsh to make the skill available across your projects.

```sh
git clone https://github.com/Kaian070/prompt-coach.git "$HOME/.agents/skills/prompt-coach"
```

For a single project, clone into `.agents/skills/prompt-coach` at the project root instead. If the skill doesn’t appear, restart Codex. See [OpenAI’s guide to local skills](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) for details.

## Choose a mode

Type `$prompt-coach` on its own to choose a mode, or include your draft in the same message.

| Mode | When to use it | What to type |
| --- | --- | --- |
| **Auto** (default) | Get a rewrite now. Missing essentials appear as placeholders. | `$prompt-coach Improve my draft.` |
| **Ask** | Decide important details one question at a time. | `$prompt-coach Ask me first.` |
| **Teach** | Learn why one change makes the prompt stronger. | `$prompt-coach Rewrite and explain.` |

In Ask mode, say `use what you have` to move straight to the rewrite.

## Try it

Paste this into Codex to try Teach mode.

```text
$prompt-coach Rewrite and explain this draft.

Summarize the meeting notes for teammates who missed the call.
Keep it under 150 words and make it clear who owns each task.
```

An excerpt from the rewritten prompt might look like this.

```text
Write a recap of fewer than 150 words for teammates who missed the call.
Start with decisions, then list each action and its owner.
If the notes don’t name an owner, write “Unassigned”.
Check that every action in the notes appears exactly once.

Meeting notes
[Paste the notes here]
```

The instruction to write “Unassigned” keeps a missing owner visible without guessing who is responsible.

## Use the result

Copy the **Enhanced Prompt** into a new chat and fill in any placeholders. **Recommended Skills** appears separately so you can choose which installed skills to mention.

- 🔴 **Call required** — Mention the skill by name to use it.
- 🟡 **Call recommended** — Mention the skill to help Codex select it.
- 🟢 **Automatic** — Codex may select the skill on its own.

Teach mode also includes a short **Explanation**. For feedback alone, ask `$prompt-coach What’s missing from this draft? Don’t rewrite it.` and paste your draft underneath.

[Read the skill instructions](SKILL.md) · [View the skill suggestion hints](references/skill-hints.md)
