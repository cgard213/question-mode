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

There are two paths, depending on what you're running. **Claude Code** (the CLI
and IDE extension) loads `SKILL.md` as a real, invocable skill. **Chat assistants**
(Claude.ai, ChatGPT, Gemini, and similar) have no skills directory — there you use
the contents of `SKILL.md` as instructions instead.

### For Claude Code (installs as a skill)

This repo is also a Claude Code plugin marketplace, so the cleanest install is two
commands inside Claude Code:

```
/plugin marketplace add cgard213/question-mode
/plugin install question-mode@cgard213
```

The skill then loads automatically in every session, namespaced as
`/question-mode:question-mode`. Update later with `/plugin marketplace update cgard213`.

**Alternative — install by prompt.** Paste this into Claude Code and it will place
the skill file for you:

```
Install the question-mode skill from https://github.com/cgard213/question-mode.
Clone (or download SKILL.md from) that repo into ~/.claude/skills/question-mode/,
so the file lands at ~/.claude/skills/question-mode/SKILL.md. Create the directory
if it doesn't exist, then confirm the skill is discoverable by running
`/question-mode`.
```

**Alternative — install manually.** Copy `SKILL.md` into your Claude Code skills
directory:

```bash
mkdir -p ~/.claude/skills/question-mode
cp SKILL.md ~/.claude/skills/question-mode/SKILL.md
```

Or clone this repo directly into place:

```bash
git clone https://github.com/cgard213/question-mode.git ~/.claude/skills/question-mode
```

Installed as a standalone skill (either alternative), invoke it with
`/question-mode` (see [Usage](#usage) below).

### For Claude.ai, ChatGPT, Gemini, and other chat assistants

These tools don't read a skills directory, so there's nothing to install. Instead,
give the assistant the instructions from `SKILL.md`:

- **Claude.ai** — create a Project and paste the body of `SKILL.md` (everything
  below the `---` frontmatter) into the project's custom instructions.
- **ChatGPT** — create a Custom GPT (or a Project) and paste that same body into
  its instructions, or paste it once at the top of a chat.
- **Gemini** — create a Gem and paste the body into its instructions, or paste it
  once at the start of a conversation.

The YAML frontmatter at the top of `SKILL.md` (`name`, `description`,
`argument-hint`, etc.) is Claude Code metadata — skip it for chat assistants and
paste only the instruction body. To start a review, tell the assistant what you'd
like reviewed.

## Usage

In Claude Code, invoke the skill with:

```
/question-mode [content or topic to review]
```

If no content is provided, it will ask you what you'd like reviewed.

## License

[MIT](LICENSE)
