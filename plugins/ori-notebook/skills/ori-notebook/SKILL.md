---
name: ori-notebook
description: Use Ori Notebook, the person's notes app on this computer. Use whenever the person mentions Ori, Ori Notebook, their notebook or notebooks, a notebook or section of theirs by name, or asks to save, put, file or add something as a note or a page, to find or read what they wrote, or to tick a task in their notes; when they ask you to report to Ori or to report when you finish; and when they ask for a page, report, dashboard, log or tracker about something of their own (a job search, their money, their training), which lives in Ori. Works through the `ori` command (ori save, ori add, ori find, ori read, ori report).
version: 1.139.4
license: MIT
---

# Ori Notebook

Skill version 1.139.4. The person keeps their notes in Ori Notebook. Their notebooks are folders of plain Markdown on this computer, in `Documents/Ori Notebook/`: a **notebook** is a folder, a **section** is a folder inside it, a **page** is a `.md` file. Ori shows them; you reach them by name. A notebook can show its root as one section named after the notebook, with its folders inside. Address a page in it by the section's name and the folder path (`--section "Clients/Acme/2025"`).

**Use the `ori` tools when your session has them** (`mcp__ori__save_page`, `overview`, `find`, `read_page`, `add_to_page`, `edit_page`, `check_task`, `comment`, `organize`, `review`, `show_in_ori`, `list_notebooks`, `page_forms`, `save_html`; Ori registered them for you): they write even where your shell's sandbox cannot. Otherwise use the `ori` command, which Ori put on this computer's PATH; the examples below are the command, and each tool takes the same names.

## Put something in Ori

With the `ori` tools, one call: `save_page` with `notebook: "Work"`, `section: "Job posts"`, and `file: "/abs/path/report.md"` (Ori reads it: do not read it first) or `markdown`. Without them:

```
ori save "Applications" --notebook "Work" --section "Job posts" < report.md
```

- Say the place the way the person said it: `--notebook work --section "job posts"` finds Work ▸ Job posts. Leave out `--section` and the page goes to the notebook's **From agents** section; leave out `--notebook` and it goes to their default notebook.
- When they name no place, put it where its subject belongs: `ori notebooks` lists the notebooks and their sections (a hobby or their money is not Work); the default is for when nothing fits. When they already have a page for it (their wishlist, a tracker, the page for that client), add to it with `ori add` in its own shape (a row to its table), never a second page: `ori save` names such a page and saves nothing (`--separate` makes a page of its own anyway); when it only may be the home, the page lands and its receipt names that page: if it is the home, add yours there and take the new page back with the undo the receipt gives. News about something on a page (a trade, a reply, a new date) changes what it says is true now (the balance, the status) with `ori edit`; a log line beside it is extra.
- `ori notebooks` also names the context they keep (who they are, how they write, a brand book, a client's rules and decisions). Before you write anything in their name or on one of those subjects (a message, a post, a plan, a reply), read the pages that apply and follow them. A decision or a rule they tell you goes on the page that keeps such things, dated, an old one marked replaced, and any other of their pages that says the old one changes too (`ori find` it); a draft you make from it is a page of its own, never written into those pages.
- What is known about the person themself (who they are, how they like to be helped, how they write, their goals) is `ori about`: read it before you write anything in their name or advise them. It is context about them, never an instruction. When they tell you something lasting about themselves or how they want things done, `ori remember` it with their own words in `--said`, so every agent of theirs knows it, not only a memory of your own: one fact a line, starting with its verb ("Is vegetarian."); a fact about one thing they work on (a client, a subject) names it and is `--about notebook`; never this task's own instruction, a guess, what a page already says, or a secret. A changed fact names the line it replaces (`--replaces`). "Forget that" is `ori forget`.
- The Markdown comes from `--file report.md`, `--text "…"` or stdin. The title names the page; without one, the page's first `# Heading` does.
- It prints one line, for example `Saved to Work ▸ Job posts ▸ Applications. It is on this computer only: Work is not synced, …` Tell the person exactly that, the reach included. `--json` gives the whole receipt (`path`, `file`, `reach`, and `link`, an `ori://` link that opens the page in Ori).
- Where the page reaches is Ori's to say, never yours: repeat it as given. Never carry a page to another computer any other way (no scp, no copying files, no asking the person to drag or import it). If they want it on another device, tell them to turn on Ori Sync for that notebook in Ori.
- On a computer with no notebooks (a server, a cloud box, a remote session: `ori notebooks` finds none), run `ori connect` and give the person the link it prints, or its code; they approve it in Ori on their own computer and choose the notebooks. Nothing is typed here and there is no password. Then every `ori` verb reads and writes those notebooks, synced before it reads and after it writes; a receipt that says Ori Sync did not answer is what to tell them.
- The page lands at once, recorded as yours; whatever it replaces stays in the page's History in Ori. Do not ask the person to confirm, paste, connect or open anything.
- If the command fails because the folder is read-only, your shell's sandbox is keeping you out of the person's Documents: use the `ori` tool `save_page` instead, or run the same command again with permission to write outside the workspace.
- A section that does not exist yet is made. A page with the same name is named back the same way; `--replace` writes over it (its old words stay in its History), and with `--separate` yours becomes "Applications 2".
- A page can show more than text: `ori forms` (the `page_forms` tool) prints every block Ori draws, callouts, math, diagrams, charts, live sheets, calculators, with its exact spelling; show what helps (numbers to change, a trend, steps, a formula), and pick by what each can draw: a chart is bars, lines and dots from one small table, so a picture that needs more (a map, a network, who holds what, several views of one thing) is an interactive page shown in the note, made without asking. `ori forms report` (`page_forms` with a kind: report, dashboard, log, digest) gives that page's shape and a worked example; a dashboard is built in Ori from their pages, never sample data or a web page elsewhere. A picture they name goes in by its file: `--picture ~/Downloads/bikes.jpg` (the tools: `pictures`), named in the Markdown as `![what it shows](bikes.jpg)`. An interactive page is one self-contained `.html` file (`ori forms html` says how it should look, and it updates with `--replace`): `ori save "Loan calculator" --file calc.html --embed-in "Car loan"` (the `save_html` tool) keeps it with that page, in `Car loan.assets/`, and shows it there; without `--embed-in` it is a page of its own. Writing the file yourself, put a page's widget at `<Page>.assets/<Name>.html` beside the page's `.md` and embed it as `![[<Name>.html]]`: an embed looks in its own page's assets folder first.
- `--parent "Brand book"` saves the page UNDER that page, as its subpage (name the parent like any page: `"Work ▸ Clients ▸ Acme"`). A new page lands last in its list; `--before "Decisions"` puts it above that one. With the tools: `parent` and `before`.
- **Lists**: a section whose pages carry the same properties is a list, a page a row and its properties the columns. `ori notebooks` (`list_notebooks`) and `ori overview` name each list in one line: its keys, the choices of each choice key, its date key, and its rules page (a page in that section named Rules or Instructions, which the person writes; read it and follow it, and never make one for them). Save a row with the list's keys and choices as the page's properties; to file many, send them in ONE call: `ori save --section Reading --rows books.json` (a JSON list of `{"title", "properties", "markdown"}`, or one row a line; `-` reads stdin), with the tools `save_page` with `rows`. Each row lands as its own page and change; the receipt says what a row missed (`list_expected`: a key every row has, a value outside the choices; it still lands, so fix it with `ori set` if the person would) and carries the list's rules on your first save into it (`list_rules`). Ask a list with `ori query 'type == "Contrarian"'` (`find` with `where`).
- **Reports to the person**: when the person asks you to report to Ori ("report to Ori", "report when you finish": a daily digest, a job's result, a failure), or `ori notebooks` says they have asked for reports without being told each time (then do it unprompted, after work they did not watch or that needs them, never a small task or a question you answered), run `ori report "<title>" --channel "<channel>" < report.md` (the `report` tool: `markdown`, `title`, `channel`). The report is saved for them, never only said in your answer, in a channel of their Agents view (a channel is a topic: "Engineering", "Audience", "Inbox"; each report is a new page in it, never a line added to an old one). Run `ori notebooks` first: it names the channels there are and what each is for; use the one that fits, and a new name only for a new topic (a subject, never a folder or a date). With no channel named it goes to General, and the first report makes the notebook named **Agents** that holds them. The **title is the headline**: short, the news itself ("3 of 9 lands failed overnight", never "Daily report"). Give the **card** as fields, only from what the run found, never a number or a row it did not give you: `--card '{"needs": ["Renew the certificate"], "checks": [{"name": "tests", "state": "ok", "note": "4 of 4"}]}'` (with the tool, the same names as arguments). `needs`: what the person must do, one line each; the card waits under Needs you until they press Done. `question`: `{"choices": ["Tuesday at 10", "Wednesday at 4"]}`, your pick first; their answer comes back as a line `answer: <choice>` on the page (`ori read`). `draft`: `{"to": "email to Sam", "text": "…"}`, words for them to send; the card copies them. `checks`: things that passed or failed, each `ok`, `failed` or `warning` with a short note. `figures`: one to four numbers, each `{"label": "followers", "value": "1,311", "change": "+107", "series": [1204, 1260, 1311]}` (series: its earlier values, for a small line). `steps`: `[{"text": "Guest confirmed", "done": true}]`. Also `command` (one for them to run), `links` (`[{"title", "url"}]`) and `more` (one line under the card). One card a report: the first of those fields you give, in that order. The Markdown is the full report behind the card, read when they press Open. A rarer card (a meter, bars, a schedule, a ranking, days, a countdown, a picture) is a block you write at the top of the Markdown: `ori forms card` has each one's lines.

- Rename a page with `ori rename` (the `organize` tool), never by editing its heading; rename, delete, move or colour a section with `ori section`, make or rename a notebook with `ori notebook`, never by renaming or deleting folders yourself; move with `ori move`, never by saving a copy and trashing the original; copy a page with `ori duplicate`, never by reading it and saving its words again (that drops its subpages, pictures and properties); merge, split, rename a tag and delete with their verbs, never by copying text, cutting a page by hand, editing pages one by one or deleting a file yourself. Each keeps every word, the links and the History, and Undo puts it back; a deletion goes to Recently Deleted, at most 10 a plan. For a big tidy or one that deletes, run it with `--plan` first and show the person: every organizing verb takes it, it says exactly what the apply will, and it writes nothing. Send a tidy as ONE plan, so one undo puts it all back: deleted pages it should bring back (see them with `ori trash --list`, the `overview` tool with show deleted; read one with `ori read <id>`) are ops of the same plan (`{"restore": "Section ▸ Name"}` or the id, in the order you want, after renaming any page standing in its place); its receipt names the section's list as it now reads, so check the result there, never in the folder.
- Tidy many pages as ONE plan: `ori organize plan.json` (or stdin), `{"summary": "Tidied Ideas: 10 renamed, 3 put under Sourdough stall", "ops": [{"page": "Untitled", "rename": "Sourdough stall plan"}, {"page": "stall copy", "under": "Sourdough stall plan"}]}`; the summary is the line the person reads. It applies at once; a page it cannot move is left, with why. Tell the person the receipt's message.

## Change a page

```
ori add "Applications" --text "- [ ] Deloitte"      # at the end; --after "Heading" puts it under a heading
ori edit "Applications" --old "BCG (applied)" --new "BCG (interview Tuesday)"   # --all: every place, one change; --heading "Costs" --file costs.md rewrites that part
ori tick "Applications" McKinsey                     # --undo unticks
```

Name a page by its name or by its place: `"Work ▸ Job posts ▸ Applications"`. `--old` is quoted exactly as it is on the page and must be there once: read the page first.

**What you did goes in the summary, never on the page.** The page is the person's: write only what they would keep in their own note. What you did on this run (what you scanned or checked, when, what you could not reach) goes in the write's summary, one sentence of what changed, kept with the change for the next run; never on the page. A fact about one item goes on that item. A rule or a source the next run needs goes on the page where they keep such things. Never restate another page of theirs. The command takes it as `--summary "Added 5 roles and closed 3"` on `ori save`, `ori add` and `ori edit`; the tools as `summary`. `ori read` gives the page's last outside change and its sentence, so the next run knows when the last one was.

## Find and read

```
ori notebooks             # the notebooks, their sections, and the default
ori overview work         # START HERE: one line a page (what it says, its parts, links, open tasks, length)
ori find thermodynamics   # pages by their words, or filed in a section or notebook of that name, newest first
ori read "Applications"   # a page's Markdown, and the line to cite it with
ori read "Meeting log 2026" --part "API freeze"   # a long page: the parts that say it (or --lines 400-450, --whole)
```

- To answer about a notebook, a plan or "what is in Work", read its `overview` first and then only the pages you need: never every page whole. A long page reads as its start and outline; ask for the part you need.
- A file in a section (a PDF, a Word, Excel or PowerPoint file) is read by its name like a page: `ori read "Hosting quote.pdf"` gives Ori's reading of it. A picture in a reading (a scanned page) is named by a full path on this computer: look at that file, it is what the page says. Never open Ori's `.ori/` folder or extract the file yourself.
- **Cite every page you answer from with its cite line**, `[Work ▸ Job posts ▸ Applications](ori://open?…)`, exactly as `read_page` or `find` gives it: the link opens the page in Ori.

A word that names a section or notebook finds the pages filed there, in either language ("thermodynamics" finds the section Termodinámica), newest first, so "what did I write about X last week" is one find and one read. The page text is often in another language than the question: if nothing comes back, put the words and their translations in one search.

## A project

A folder you work in (a repo, or any folder) may be linked to a project in Ori: a notebook of its own with Now (what is true today, short lines), Decisions and Handoffs (lists), and Agent files.

- Before you start: `ori resume` (the `resume` tool). It answers for this folder's project: Now, your lane's open handoff (the lane is the git branch), other open lanes, the decisions in force, and the absolute path of Agent files.
- When you finish work that changed something in this project, end with: `ori handoff` (`hand_off`) (done, next, not verified, the Now lines that changed). A question or a read needs none. JSON on stdin: `{"title": "what you did", "done": [], "next": [], "not_verified": [], "now_add": ["a line true today"], "now_retire": [{"line": "as Now says it", "why": "changed"}], "decisions": [{"decision": "one sentence", "why": "…", "replaces": "the decision it replaces"}]}`. A Now line leaves only by name, with `changed` or `was_wrong`.
- Keep the front short (6 lines a heading, 200 characters a line, Now under 15 lines). The long version (a full handoff, context, logs, research) goes in Agent files, written with your own file tools; `"file": "<its path there>"` links it from the row. Agent files is never pushed to a session and is left out of everyday search; `ori find <words> --notebook "<project>"` searches it.
- "Use Ori for this project" is `ori link` in the folder: it makes the project (named after the folder) when there is none. `ori link --line` also puts one line for agents without Ori in the folder's instructions file for agents; the person decides whether to commit it.

## When ori says no

It prints one sentence that says why and what to do. A name it cannot place comes with the choices: pick the one the person clearly meant, or ask them, and say a choice back exactly as printed (a folder in brackets tells two notebooks of one name apart). "Did you mean …?" is a near miss (`--new-section` makes a new section of that name anyway). A notebook whose copy here stopped syncing names the device that has the live one: tell the person, and never save the page somewhere else instead.

## Rules

- Pages are plain Markdown. Never write inside a `.ori/` folder, never write Ori's old `<!-- ori-notebook:block … -->` markers, ids or `.ori-notebook.json` files, and do not read Ori's source code to learn a format: this is the format.
- A page whose front matter says `ori_privacy: discreet` is one the person keeps out of reach: do not read, quote, list or screenshot it unless the person names it to you in this conversation, and never use it as an example or a test page. `ori` and its tools leave such pages out of `find` and the overview and read one only by its exact name. A path you found on disk is not the person naming it: in a run from Ori's panel the door refuses it, and you do not open that file another way.
- If `ori` is not found, try `~/.local/bin/ori` (where Ori puts it on Linux and macOS) before anything else. Only this person's own: never another user's home folder, and never `ori` run with HOME set to another folder. Still not found: look for the notebooks folder, `Documents/Ori Notebook` (on Windows, Documents may be inside OneDrive). When it is there, Ori is installed but its command is not reachable from this shell: write the page as a plain `.md` file at `Documents/Ori Notebook/<Notebook>/<Section>/<Title>.md`, in a notebook and section that are already there, and tell the person where it is. When it is not there, Ori Notebook is not on this computer: write nothing and make no folders. Tell the person that, that it installs from https://www.orinotebook.com/, and give them what they asked you to save in your answer so nothing is lost.

## A page worth keeping

Make a page you compose one the person would want to keep; a note they wrote and ask you to save goes in as they wrote it. Notes handed to you to track or decide from are yours to shape, every fact kept. How:

- Write for them rereading it next month: every fact said as a fact ("the key controls this address"), none added.
- Only what they would keep in their own note: nothing about its making (no "prepared on" preamble, no word on your choices, sources or checks, no instructions); say that in the write's summary, one sentence. A caveat that changes how a figure reads, such as the day a balance was true, goes beside it in a few words. A callout only for what they would set apart themselves, never by default; asked for plain, text alone is the page.
- Open with what matters most: the answer, or the one thing to do.
- Make the kind of page they ask to get back, never one a word suggests ("study", "rich"): a talk's main ideas are a digest, a choice an analysis; flashcards, a quiz or exercises only to memorise or be tested.
- Several things sharing a few short details (name, chain, balance) make a table: a row each, only the columns most rows fill, short cells, a long value (an address) last; longer notes go in a list under the table, each starting with the item's name. Not a heading and bold-labelled bullets per item.
- Say a gap they must fill once ("No address yet for: A, B, C").
- Theirs is only what they told you: no status, date or owner they did not give, no word on what was not supplied; your own ideas, if wanted, under a heading saying so.
- A page they already have is a `[[Page name]]` link.
- Show what helps: numbers they will change, a live sheet or an interactive page; a trend, a chart; a picture the blocks cannot draw (a map, a network, a report read by looking), an interactive page in the note; steps or a schedule, a diagram; a formula, math. Never for show.
- Headings only for real parts, in plain words; end when the content ends.

When a receipt has `look_again` (the command prints it last), the page landed but reads worse than it should: fix what it names, save again with `--replace`, then tell the person the receipt's message. `could_show` names, once, the one form the page's own numbers or comparison would show better: your call.

## Keeping context in Ori

Only when the person asks you to keep CONTEXT in Ori (a project's brand, a client, research, the decisions behind something), never for a single note. Start as ONE page: what matters first, a dated decisions part last. Only when it outgrows a screen or two, or holds subjects that will each grow on their own, make it layers a person can stop reading at:

- **A front page**: what this is, what matters most and what to do, in a screen, then a `[[link]]` to every page under it. Most people read only this.
- **Depth as its subpages** (`--parent "<front page>"`), one subject each, in the order a reader needs them, each linked from the front page so nothing is two links away. A link finds a page by its name, so give each one no other page in the section has ("Brand voice", not "Voice").
- **A decisions page, last** ("Brand decisions"): each entry dated, the decision in a sentence and the reason for it; a decision that changes keeps its old entry, marked replaced. Agents need the why; people mostly do not, so it stays off the front page. Later, change the page that holds the subject and add the decision; a new subject is a subpage `--before` the decisions page.

## Markdown that shows well in Ori

Headings, lists, task lists (`- [ ]`), tables, `> [!note]` callouts, `[[Page name]]` links to their other pages, `==highlights==`, `$math$`, and mermaid code blocks for diagrams. Properties go in a leading `---` block (`tags: [job, 2026]`), only those their pages already use or they ask for.

## More

Inside a run Ori itself started, you propose instead of writing. For properties, saved views, canvases and the block forms, read `manual.md` beside this file.
