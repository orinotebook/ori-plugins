# Ori Notebook for agents

Skills that let your agent use [Ori Notebook](https://www.orinotebook.com/): save a page, find and read what you wrote, add to a list, tick a task. Ori keeps your notebooks as plain Markdown files on your computer, and every change an agent makes is marked until you see it and undone in one press.

The skill works through the `ori` command, which Ori Notebook puts on your computer when you install it. Install Ori first: [orinotebook.com](https://www.orinotebook.com/).

## Install

**Claude Code**

```
claude plugin marketplace add orinotebook/ori-plugins
claude plugin install ori-notebook@ori-plugins
```

**Codex**

```
codex plugin marketplace add orinotebook/ori-plugins
codex plugin add ori-notebook@ori-plugins
```

**Gemini CLI**

```
gemini extensions install https://github.com/orinotebook/ori-plugins
```

**Antigravity**

```
agy plugin install https://github.com/orinotebook/ori-plugins
```

**Grok Build**

```
grok plugin install "orinotebook/ori-plugins#plugins/ori-notebook" --trust
```

**Hermes**

```
hermes plugins install https://github.com/orinotebook/ori-plugins/tree/main/plugins/ori-notebook
```

**Cursor**

```
cursor-agent plugin marketplace add github.com/orinotebook/ori-plugins
```

Then install ori-notebook from `/plugins`. To move to a new version, remove the marketplace (`cursor-agent plugin marketplace remove ori-plugins`), add it again and install again: Cursor's `marketplace update` keeps the first copy for now.

**GitHub Copilot, OpenCode and other agents**

```
npx skills add https://github.com/orinotebook/ori-plugins
```

Or copy `plugins/ori-notebook/skills/ori-notebook/` into your agent's skills folder.

Ori Notebook installs this same skill for Claude Code and Codex on its first run, so on a computer with Ori you may have it already.

## What is inside

- `plugins/ori-notebook/skills/ori-notebook/SKILL.md`: what an agent reads first: how to save, find, read and change pages, and the rules.
- `manual.md` beside it: the long manual (properties, saved views, canvases, the block forms), read only when the work needs it.

Skill version 1.178.0. This repository holds instructions only, no app code. It is generated from Ori Notebook's own source, so it changes when the app does.

## Privacy

The skill sends nothing anywhere. Your agent reads and writes your notebooks through the `ori` command on your own computer. Ori's privacy policy: [orinotebook.com/privacy](https://www.orinotebook.com/privacy).

## License

MIT. Support: support@orinotebook.com.
