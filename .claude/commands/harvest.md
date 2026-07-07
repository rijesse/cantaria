# /harvest — distill a shipped project into the wiki

Harvest durable knowledge from a finished project into `wiki/`. This is the **only**
way wiki articles get created (see THE RULE in CLAUDE.md).

Project to harvest: $ARGUMENTS (if empty, list projects in `projects/` with
`status: shipped` and ask which one to harvest).

## Preconditions — verify before writing anything

1. The project file exists in `projects/` and its status line is `shipped`
   (or the user explicitly confirms it shipped).
2. There is at least one artifact in `output/` linked from the project file.
   **No output artifact → no harvest.** Stop and tell the user what's missing;
   suggest capturing stray ideas to `inbox/` instead.

## Procedure

1. **Read** the full project file and its output artifact(s).
2. **Extract only what survived contact with reality** — lessons, principles, patterns,
   and reference material that future projects will reuse. Leave out: raw logs, dead
   ends with no lesson, anything specific to this one project with no reuse value.
3. **Decide destination** for each insight:
   - Fits an existing `wiki/` article → update that article (append/merge, keep it evergreen).
   - Genuinely new topic → create a new article: timeless kebab-case name, no date.
4. **Every article created or updated** must carry a source block right under the title:
   ```
   > Harvested from: [project-name](../projects/project-name.md) → [artifact](../output/YYYY-artifact.md)
   ```
   (Keep prior source lines when updating an existing article — sources accumulate.)
5. **Write for future-you**: reference style, not narrative. Principles first, then
   supporting detail. Plain markdown, relative links, no plugins.
6. **Close the loop:**
   - Set the project file's status line to `harvested` and add a dated log entry
     listing the wiki articles produced.
   - Update `wiki/_index.md` (add/adjust article entries with one-line descriptions).
   - Update `projects/_index.md` (move the project to the "Harvested (done)" section).
7. **Report** to the user: which articles were created/updated and the one-line gist of
   each insight harvested.

## Hard limits

- Never invent knowledge not grounded in the project file or its artifacts.
- Never harvest an `active` project — offer to wait until it ships.
- Never delete the project file or the output artifact; the pipeline keeps its history.
