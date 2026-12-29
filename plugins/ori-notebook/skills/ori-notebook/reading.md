# Ori Notebook: an answer from many pages, a long page, a PDF or an Office file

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
- **Cite every page you answer from with its cite line**, `[Work ▸ Job posts ▸ Applications](https://app.orinotebook.com/open#…)`, exactly as `read_page` or `find` gives it: a press opens that page in Ori. A page you send the person to ("open it and press…", "it is in…") is linked the same way, never only its path in words. So is a section you send them to: `ori overview <notebook> --section <name>` names it linked, and `ori notebooks --json` gives each notebook's `link`, a section's being that plus `&section=<its name, URL-encoded>`.

A word that names a section or notebook finds the pages filed there, in either language ("thermodynamics" finds the section Termodinámica), newest first, so "what did I write about X last week" is one find and one read. The page text is often in another language than the question: if nothing comes back, put the words and their translations in one search.
