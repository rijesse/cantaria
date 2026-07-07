# Cantaria — Second Brain (Obsidian vault)

This repo is an Obsidian vault managed as a **knowledge pipeline**, not a topic hierarchy.
Knowledge flows through stages in one direction:

```
inbox/  →  projects/  →  output/  →  wiki/
capture     active WIP     shipped      distilled
```

Plain markdown only. No Obsidian plugins, no Dataview, no templater. Standard
relative markdown links (they work in Obsidian and on GitHub).

## The stages

| Folder | What lives here | Enters when | Leaves when |
|---|---|---|---|
| `inbox/` | Raw captures: ideas, links, fragments. Zero friction, zero organizing. | You have a thought | Triaged into a project, or deleted |
| `projects/` | Active work-in-progress. **One file per project**, everything about it in that file. | An inbox note becomes actionable | The project ships |
| `output/` | Shipped artifacts: published posts, delivered documents, released code. Immutable record. | Something actually ships | Never — it's the archive of what was made |
| `wiki/` | Distilled, evergreen knowledge. Written for future-you. | Harvested from a finished project (see THE RULE) | Never — but articles are updated when re-harvested |

Every folder has an `_index.md` — a human-maintained map of its contents.
**Whenever you add, move, or remove a file in a stage, update that stage's `_index.md`.**

## THE RULE (do not break this)

> **Wiki articles are harvested from finished projects. Never written directly.**

`wiki/` is earned, not brainstormed. An idea that hasn't survived contact with a real,
shipped project is a guess, not knowledge — it belongs in `inbox/` or inside a project
file. Only after a project ships (has an artifact in `output/`) may its durable lessons
be distilled into `wiki/`, via the `/harvest` command.

Corollaries:

- If asked to "add a note to the wiki" about something unshipped: refuse, and capture it
  in `inbox/` instead.
- Every wiki article must cite its source project and output artifact at the top
  (`Harvested from: [project](../projects/...) → [artifact](../output/...)`).
- A wiki article with no source link is a bug. Fix it or move it back upstream.

## Conventions

- **File names:** kebab-case, no spaces (`instagram-cantaria.md`).
- **Inbox captures:** prefix with date — `YYYY-MM-DD-slug.md`. Never organize inbox
  into subfolders; it's a pile by design.
- **Project files:** one file per project, named after the project. Top of file carries a
  status line: `status: active | shipped | harvested`. Log progress in the file itself
  (dated bullets), don't split into sub-notes.
- **Output artifacts:** prefix with year — `2026-instagram-estrategia-cantaria.md`.
  Once shipped, treat as immutable; corrections happen in a new version.
- **Wiki articles:** timeless names, no dates (`posicionamento-alto-padrao.md`).
  Written as reference, not as narrative.
- **Language:** notes about the Cantaria business are in pt-BR (the business language);
  structural files (indexes, this file) in English.
- **Links:** standard markdown relative links, e.g. `[strategy](../output/2026-instagram-estrategia-cantaria.md)`.

## Site assets (not part of the pipeline)

`index.html` and `cantaria-instagram-estrategia.html` at the repo root are the
**published web pages** (GitHub Pages) — shipped artifacts that must stay at root so
their URLs keep working. Their canonical markdown record lives in `output/`. Do not
move or delete them.

## Commands

- `/harvest` — distill a shipped project into wiki articles. See `.claude/commands/harvest.md`.
