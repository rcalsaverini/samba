# ADR work list (tracking, not decisions)

This file tracks the ADRs we still need to write and the decisions still to make. It is a TODO list,
not an ADR and not part of the spec. The ADRs themselves are the source of truth; this file only says
what is left to do and in what order. Check items off when the ADR is written and accepted.

## Done

- **R&A model (strategic and tactical).** ADR 0027 (`docs/adr/0027-roles-artifacts-and-agents.md`),
  accepted. Roles (Owner, Explorer, PM, Architect, Engineer), artifacts (ADR, Backlog item, Epic,
  Blueprint, Task, Patch, Spec delta, Fitness function, Release report), agents, lenses (authorial,
  critical — the set is open, evaluative is a candidate), the author/critic symmetry, the artifact test,
  sessions, the decision boundary, typed links, evidence/living-spec/triage.

- **What a process is.** ADR 0028 (`docs/adr/0028-what-a-process-is.md`), proposed. Typed transactions
  routed over artifact links, the document/log/projection split (the determinism fix), the
  `finding`/`resolved` fold, routing as type + target-relation.

- **The concrete process.** ADR 0029 (`docs/adr/0029-the-concrete-process.md`), proposed. The spine
  (including the small-fix shortcut and its recovery edge), the author/critic mesh, the transaction
  table, the per-role admissible refusal reasons, the blocker-vs-scar reject loop, the cross-cutting
  fitness function, and the two Owner gates.

## The next ADRs (in order)

1. **Why migrate to R&A before adding harnesses.** The argument that Samba adopts the R&A model
   first, and only then adds backends beyond Claude. Includes the harness policy: support as many
   harnesses as we can, but for now Claude (historical) and DeepSeek Harness (DSH), because what limits
   the work is access to models.

2. **The ubiquitous language (agentic backends + R&A together).** The frozen glossary: artifact, role,
   agent, session, runtime, lens, turn, plus the two delta kinds (architecture delta, process delta).
   Artifacts as aggregates is in 0027; this is the dictionary and the glossary.md placement.

3. **The artifact store (physical implementation).** Where each artifact lives: file or folder, the
   layout, how several kinds share the folder state model (ADR 0005). Whether the store keeps the full
   immutable history or the fold-plus-log of ADR 0028. The "Epic is one file or a folder" question is
   also here.

4. **The review protocol.** Rounds, contests, severities, settled findings, escalation, the
   advisor-to-gate path, and the contest rules (a comprehension gap cannot be contested; evidence must
   be citable). Partly sketched in handoff file 06. Also settles the evaluative lens (see Open threads).

5. **Dependencies and merge.** What remains after ADR 0029 fixed the spine: cascading rework when an
   upstream patch changes (the patch DAG is already in 0027/0029, with `depends-on`), and staggered
   merge. Note: the "wave" machinery was dropped; this is a DAG plus a review criterion.

Once 1 through 5 are accepted, implement R&A and the DSH integration.

## Open threads (do not forget)

- **The evaluative lens.** Observed but not yet settled as a first-class lens. It is the posture of a
  downstream author judging whether its input artifact is sufficient to act on: the Engineer reading a
  Task to decide whether it is buildable, before any authoring or criticizing happens. The intuition
  that surfaced it: an agent's prompts/skills/permissions/model are keyed by Role + Lens, and
  "engineering when consuming an upstream spec" looks different from both "engineering when writing
  code" (authorial) and "engineering when reviewing a patch" (critical). It is the likely home of the
  `finding(down)` refusal, which would make the refusal a *posture* rather than a quirk of "any role".
  Decide, in the review-protocol or process ADR: is evaluative a third lens, and what are its
  prompts/skills/permissions/model per role? Keep the lens space open in the meantime.

## Process discussions decided but still loose ends (fold into a later ADR)

Most of the process is now written in ADR 0028 and ADR 0029. What remains open is narrow:

- **The release report's author.** ADR 0029 says "the Engineer's critical agent, or the Explorer", still
  undecided. Decide in the review-protocol ADR or a small follow-up.
- **The evaluative lens as a first-class lens.** See Open threads; it changes how `finding(down)` is
  described if adopted.

## Deferred (do not work on now)

- ADRs 0024 (document kinds), 0025 (method packs) and 0026 (finished task markdown).
- The `ddd-hexagonal` default question: the owner is leaning very opinionated and probably will not
  implement other method packs.
- The "pool of agents" vs "one runtime per worker" vs "one runtime per run" question. The runtime is
  below the model (ADR 0027, Sessions), decided with the harness policy.

## After the R&A ADRs are done

- Consolidate the ADR history: rewrite early decisions into a coherent, current design rather than a
  raw record of past decisions. Do this carefully, in its own step, after the R&A system is accepted.