# ADR work list (tracking, not decisions)

This file tracks the ADRs we still need to write and the decisions still to make. It is a TODO list,
not an ADR and not part of the spec. The ADRs themselves are the source of truth; this file only says
what is left to do and in what order. Check items off when the ADR is written and accepted.

## Done

- **R&A model (strategic and tactical).** Written and accepted as ADR 0027 (`docs/adr/0027-roles-artifacts-and-agents.md`).
  Roles (Owner, Explorer, PM, Architect, Engineer), artifacts (ADR, Backlog item, Epic, Blueprint,
  Task, Patch, Spec delta, Fitness function, Release report), agents, lenses (authorial, critical —
  the set is open), the author/critic symmetry, the artifact test, sessions, the decision boundary,
  typed links, and the evidence/living-spec/triage sections.

## The next ADRs (in order)

1. **The process ADR.**
   This is the big one that follows 0027. Everything listed under "Process discussions to recover"
   below lands here. It decides how role instances are orchestrated over artifacts: which role emits
   which delta in which order, and how work fails and comes back.

2. **Why migrate to R&A before adding harnesses.** The argument that Samba adopts the R&A model
   first, and only then adds backends beyond Claude. Includes the harness policy: support as many
   harnesses as we can, but for now Claude (historical) and DeepSeek Harness (DSH), because what limits
   the work is access to models.

3. **The ubiquitous language (agentic backends + R&A together).** The frozen glossary: artifact, role,
   agent, session, runtime, lens, turn, plus the two delta kinds (architecture delta, process delta).
   Artifacts as aggregates is in 0027; this is the dictionary and the glossary.md placement.

4. **The artifact store (physical implementation).** Where each artifact lives: file or folder, the
   layout, how several kinds share the folder state model (ADR 0005). Whether the store keeps the full
   immutable history or a fold-plus-log. The "Epic is one file or a folder" question is also here.

5. **The review protocol.** Rounds, contests, severities, settled findings, escalation, the
   advisor-to-gate path, and the contest rules (a comprehension gap cannot be contested; evidence must
   be citable). Partly sketched in handoff file 06.

6. **Dependencies and merge.** The patch DAG, cascading rework when an upstream patch changes,
   staggered merge, and the "does this Blueprint decouple the tasks enough" review criterion. Note:
   we moved away from the "wave" machinery; this is now a DAG plus a review criterion.

Once 1 through 6 are accepted, implement R&A and the DSH integration.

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

## Process discussions to recover (into ADR 1, the process ADR)

These were decided in conversation but not yet written anywhere as decisions. The process ADR must
recover them, not lose them.

- **The process kernel.** The orchestration is not a flowchart; it is typed links plus two speech acts:
  **refuse** ("the thing handed to me is not good enough for my job") and **request_change** ("the
  thing I reviewed fails its own bar"). Each role has a finite set of admissible reasons for each.
  The process is a routing table over the typed links plus these two speech acts, and state is derived
  from the transaction log, never written.
- **Refusal as a boundary signal.** A refusal always means "this input forces me to make a decision
  that belongs to a role one boundary higher." The Engineer refuses the Task when it under-specifies
  (forces a Blueprint/ADR decision); the Architect refuses the Epic when it is not ready; the critic
  withholds approval, it does not refuse. There is one admissible refusal reason per role.
- **The reject loop (how work fails and comes back).** The Owner has three outcomes over a Release
  report: merge; merge-with-scars (accept and log the problems as backlog items); send-back. The
  Owner always states a *symptom at the product boundary*, never a root cause. Routing: if the report
  claimed evidence for that facet, route to the Architect (amend the plan); if the report did not claim
  the evidence, route to the critic (source more evidence and re-draft). The Architect is the only role
  that does root cause: it splits a plan failure (amend the Blueprint, re-slice, re-review) from a
  conformance failure (forward to the Engineer on the specific Patch). The Owner never inspects
  patches, never benchmarks, never roots-causes.
- **Blocker vs scar.** A blocker is a defect that violates an accepted ADR, a fitness function, or an
  acceptance test, and it routes back (send-back). A scar is everything else: merge anyway and log a
  backlog item. This line is partly mechanically checkable.
- **The Owner's two gates.** The Owner appears as a critic exactly twice: on the ADR (intent) and on
  the Release report (delivery). Between those, the author/critic symmetry runs without the Owner.
  Intermediate Owner sign-offs happen only when an Epic names a product decision worth interrupting
  for.
- **Cross-role review.** Same-role review is mandatory. Cross-role review may be added on specific
  relationships (an Architect lens across the patches of one Blueprint to catch plan drift); it never
  replaces the mandatory same-role review.
- **The release report's author.** Open: the Engineer's critical agent, or the Explorer. Decided in the
  process ADR.

## Deferred (do not work on now)

- ADRs 0024 (document kinds), 0025 (method packs) and 0026 (finished task markdown).
- The `ddd-hexagonal` default question: the owner is leaning very opinionated and probably will not
  implement other method packs.
- The "pool of agents" vs "one runtime per worker" vs "one runtime per run" question. The runtime is
  below the model (ADR 0027, Sessions), decided with the harness policy.

## After the R&A ADRs are done

- Consolidate the ADR history: rewrite early decisions into a coherent, current design rather than a
  raw record of past decisions. Do this carefully, in its own step, after the R&A system is accepted.