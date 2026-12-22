# Ori Notebook

This plugin lets Claude use your notes in [Ori Notebook](https://www.orinotebook.com/), a notes app that keeps your notebooks as Markdown files on your computer. Claude can find and read pages, save a new page, add to a page, change words on it, tick a task, and delete a page when you ask.

## What you need

Ori Notebook installed on the same computer. It includes the `ori` command this plugin uses. Without it, Claude tells you so and changes nothing.

## Try it

- "What did I write about the quarterly plan last week?"
- "Save a summary of this conversation in my Work notebook."
- "Tick 'book the dentist' off my Home tasks."

## What it runs, reads and sends

- **Contents:** one skill, a text file of instructions. No scripts, hooks, MCP servers or packages.
- **Runs:** only the `ori` command already on your computer.
- **Reads:** the pages Claude opens to do what you asked. Those pages become part of your conversation with Claude.
- **Changes:** pages in your notebooks. Each change is marked in Ori as Claude's and can be undone there. A deleted page goes to Recently Deleted.
- **Sends:** the plugin itself sends nothing. If you turned on Ori Sync in the app, Ori syncs these pages to your other devices as it does with your own edits.

## If something goes wrong

- **Claude says `ori` is not found:** install or open Ori Notebook, then start a new session.
- **Claude says a page was not saved:** the message gives the reason, and the text is in Claude's answer.

[Privacy](https://www.orinotebook.com/privacy) · [Terms](https://www.orinotebook.com/terms) · [Support](https://www.orinotebook.com/support)
