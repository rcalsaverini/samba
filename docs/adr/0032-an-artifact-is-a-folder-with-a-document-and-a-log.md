---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0032: An artifact is a folder with a document and an append-only log, at a path that never changes

## Context

ADR 0005 made a task one markdown file whose state is the folder it sits in, steered by moving the
file by hand. That fit one kind with ten written states. ADR 0028 changes the ground under it: an
artifact is a document its author edits in place plus an append-only log, and its state is derived
from the open findings and the links, "not written as flags". A folder per state is a written flag,
and a hand move is a state change with no transaction behind it.

The task file of today also mixes two writers. The agent writes the body and the plan; Samba writes
`## Log`, `## Questions` and a sidecar JSON. Keeping them apart costs the store a merge of stale
saves, a queue of held log lines while an agent runs, and the observation of hand moves.

The R&A model has nine kinds, linked by id, and three of them (Patch, Spec delta, Fitness function)
have a branch as their content. The Owner asked where each artifact lives, whether it is a file or a
folder, and said he does not know whether a full immutable history is worth keeping.

## Decision

An artifact is a folder named by its id, at a path that does not change during its life, holding
the author's document and Samba's append-only log; its state is never stored.

- The layout:

  ```
  .samba/artifacts/<kind>/<id>/
    document.md      the document: written by the author and by no one else
    log.jsonl        the log: one transaction per line, appended by Samba only
    meta.json        what is fixed at creation or set by Samba: kind, id, title, links, slots
    run.json         runtime facts that are not the process: session references, attempts, cost
    revisions/       a copy of each submitted revision of the document
    files/           other files the author owns (the evidence of a Release report, a diagram)
  ```

- **Every artifact is a folder**, never a single file, because the document and the log have
  different writers and must not share a file. An Epic's folder does not contain its Blueprint or
  its Tasks: they are artifacts with folders of their own, linked by id. The tree of an Epic is a
  view, computed from the links.
- **A link is stored once**, in the `meta.json` of the artifact it points out from, when that
  artifact is created, and it does not change afterwards. The reverse direction is computed.
- **The document of a delta is its branch.** A Patch, a Spec delta and a Fitness function have no
  `document.md`: their content is the commits on their branch, in a workspace outside the repository
  (ADR 0007, one per delta). Their folder holds the log and the metadata.
- **A revision** is the content hash of `document.md`, or, for a delta, the head commit of its
  branch. Transactions that speak about a version name it (ADR 0033).
- **Who writes what.** An agent writes its document, its `files/` and its workspace. It never writes
  `log.jsonl`, `meta.json` or `run.json`. Samba appends to the log while holding the repository lock
  (`.samba/lock`). One appender, append-only: there is nothing to merge.
- **The state is computed when it is read**, from the log, the links and, for a delta, whether its
  branch has merged. It is not a folder and not a field. The Owner steers with commands that append
  transactions, not by moving files.
- **What is visible without Samba.** Samba rewrites `.samba/board.md` after every append: the open
  artifacts, the state of each, whose move it is, and what waits for the Owner. It is a view;
  deleting it loses nothing.
- **History.** The log is the complete history of what was done to an artifact. Of the document,
  Samba keeps the revisions that were submitted for critique (`revisions/<revision>.md`), so a
  critic can read what changed since the last round and the Owner can read what was approved. Drafts
  between submissions are not kept. A delta's history is in git.
- **ADRs stay where they are and as they are** (ADR 0001): one file in `docs/adr/`, the status in
  the front matter, changed only by the Owner's three commands. The ADR is the one kind whose state
  is written, because its only transitions are the Owner's own acts. Other artifacts point at an ADR
  by its number.
- **Nothing here is tracked in git.** `.samba/artifacts/` is local, like the rest of `.samba/`.
  Whether finished artifacts are committed as history is the question of ADR 0026 and stays deferred
  with it.
- The store sits behind a repository port (create, get, list by kind, append), so another store can
  replace the files later, as ADR 0005 already wanted.

## Consequences

- ADR 0005 is superseded by this one when the task flow is removed (ADR 0037); until then tasks keep
  their folders. What survives of it: plain files, no database, everything readable with ordinary
  tools, the store behind a port, restart recovery from the files alone.
- The Owner loses steering by moving files, and the answer to "what state is this in" is no longer
  the output of `ls`. He gains a log that cannot disagree with the state, because the state is
  computed from it. The board and the list commands are what he looks at.
- The merge of stale saves, the held log lines and the observation of hand moves are not needed for
  artifacts: an agent and Samba never write the same file.
- A reader has to fold a log to know a state. The fold is over ids and is cheap (ADR 0028), and it
  is the same function for the board, the commands and the tick.
- An agent reads other artifacts by path, and the paths are stable, so a prompt can name them once.
- The question "one file or a folder for an Epic" is answered: a folder for every artifact, and
  none inside another.
- Open: whether finished artifacts are tracked in git (with ADR 0026); how ids are formed (readable
  slugs, unique within a kind, as task ids are today, is the starting point).
- Proposed here without the Owner having said it: dropping state folders and hand moves; the board
  file; keeping submitted revisions and nothing else of a document's history; leaving the ADR store
  untouched.
