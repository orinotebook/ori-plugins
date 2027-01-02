# Ori Notebook for agents

What lets your agent use [Ori Notebook](https://www.orinotebook.com/): save a page, find and read what you wrote, add to a list, tick a task. Ori keeps your notebooks as plain Markdown files on your computer, and every change an agent makes is marked until you see it and undone in one press.

On your computer, the skill works through the `ori` command, which Ori Notebook puts there when you install it. Install Ori first: [orinotebook.com](https://www.orinotebook.com/).

## Install

**Claude on the web, your phone and the desktop app**

In Claude, open [Customize, Plugins](https://claude.ai/customize/plugins), press Add, then Add marketplace, and enter `orinotebook/ori-plugins`. Add **Ori Notebook**, press Connect and sign in to Ori. Your notebooks need Ori Sync on.

**Any other agent, in a chat with it**

Send it this: `Set up Ori for me: orinotebook.com/connect`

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
- The files beside it, one for each kind of work, and `manual.md`, the long manual (properties, saved views, canvases, the block forms), read only when the work needs it.
- `plugins/ori/`: for Claude on the web, your phone and the desktop app. Ori's connection and a short guide for using it.

Skill version 1.282.0. This repository holds instructions and the address of Ori's connection, no app code. It is generated from Ori Notebook's own source, so it changes when the app does.

## Privacy

Through the connection, your agent reads and changes the synced notebooks you choose when you sign in, and Remove in Ori's Settings, Agents ends it.

Your agent reads and writes your notebooks through the `ori` command on your own computer, and what it reads goes to the AI service your agent uses. On a computer without your notebooks it can run `ori connect`: once you approve the link in Ori, it reads and writes them through Ori Sync. The skill has no telemetry. Ori's privacy policy: [orinotebook.com/privacy](https://www.orinotebook.com/privacy).

When your agent starts work in a folder, `ori resume` shows it what your other agents left there:

- the last session in that folder from Claude Code, Codex, Antigravity or Hermes: what you asked, its last words and last action, where its transcript is, and the files it left changed;
- the instruction files in the folder, such as CLAUDE.md, AGENTS.md, GEMINI.md and the rules folders of Claude Code, Antigravity and Cursor;
- what Claude Code and Codex remember about that project;
- in a folder linked to a project in Ori, also your own instruction files for Claude Code, Codex and Antigravity, from your home folder.

The skill tells the agent to use the folder's files and those memories as background, and to ask you before acting on anything unexpected in them. Ori leaves out the passwords and keys it recognizes. In a linked folder, Ori also keeps a copy of the folder's instruction files, those memories and the repository's Markdown docs, and a record of who worked there and what they committed, in that project's Agent files, inside your notebook. If you use Ori Sync, that copy syncs with the notebook.

## License

MIT. Support: support@orinotebook.com.
