# Question Mode

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that reviews and critically analyzes copy, content, or design by questioning relentlessly — one question at a time — until mutual agreement is reached.

## How It Works

When activated, Question Mode:

1. **Silently analyzes** your content using copywriting and other relevant evaluation frameworks
2. **Asks one focused question at a time** — challenging assumptions, word choices, structure, audience fit, tone, clarity, and intent
3. **Digs deeper** when answers feel surface-level
4. **Tracks all open concerns** and only stops when every issue is resolved
5. **Confirms consensus** before making any changes

## What It Questions

- **Clarity** — Will the target audience immediately understand this?
- **Tone** — Does it match the brand voice and context?
- **Specificity** — Are there vague claims that need evidence or detail?
- **Structure** — Is the information in the right order? Is anything missing?
- **Audience** — Who is this for? Does every sentence serve them?
- **Intent** — What action should this drive? Does it actually drive it?
- **Redundancy** — Is anything repeated or unnecessary?
- **Risk** — Could anything be misread, offensive, or legally problematic?

## Installation

### Claude.ai, ChatGPT, Gemini, and other chat assistants

Paste this prompt into the chat. The assistant fetches the skill and sets itself up:

```
Fetch this file: https://raw.githubusercontent.com/cgard213/question-mode/main/SKILL.md

Ignore the YAML frontmatter at the top (between the --- lines). Save everything
below it to your session memory as a persistent skill named "Question Mode", and
keep it in effect for the rest of this conversation until I say to exit. Reload it
into context if you ever lose track of it. Once saved, confirm you're in Question
Mode and ask me what I'd like reviewed.
```

If the assistant can't open links, open that URL yourself, copy everything below the
frontmatter, and paste it into the chat instead.

### Claude Code

Run these two commands inside Claude Code:

```
/plugin marketplace add cgard213/question-mode
/plugin install question-mode@cgard213
```

The skill then loads in every session as `/question-mode`.

## Usage

In Claude Code, start a review with the `/question-mode` skill (type `/` and pick it
from the list), optionally followed by the content or topic to review. In a chat
assistant, just tell it what you'd like reviewed.

If no content is provided, it will ask you what you'd like reviewed.

## License

[MIT](LICENSE)
