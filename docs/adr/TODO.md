# ADR work list (tracking, not decisions)

This file tracks what is left to close the design of the Roles and Artifacts (R&A) model and to
build it. It is a list, not an ADR and not part of the spec: the ADRs are the source of truth.
Updated on 2026-12-02.

## Where the design stands

| ADR | Subject | Status |
|---|---|---|
| 0027 | Roles, artifacts, agents, lenses | accepted, amended 2026-12-02 |
| 0028 | What a process is (the kernel) | accepted, amended 2026-12-02 |
| 0029 | The concrete process | accepted, amended 2026-12-02 |
| 0030 | R&A before harnesses, the harness policy | proposed |
| 0031 | The glossary | proposed |
| 0032 | The artifact store | proposed |
| 0033 | The first review protocol | proposed |
| 0034 | Dependencies and merge | proposed |
| 0035 | The kernel in code, every act a command | proposed |
| 0036 | The runtime lifecycle and profiles | proposed |
| 0037 | The build order and the cut | proposed |

The Owner's list of 2026-11-19 is covered: the model (0027), the reason and the harness policy
(0030), the language (0031), the store (0032), the review protocol (0033), dependencies and merge
(0034). Three ADRs were added because the build cannot start without them: 0035, 0036 and 0037.

## To close the design (the Owner)

- [ ] Read the "Amended on 2026-12-02" note at the top of ADRs 0027, 0028 and 0029. Each lists what
      changed. The decisions in them that were not yours are under "Calls to check" below.
- [ ] Decide on ADRs 0030 to 0037: `samba adr accept N` or `samba adr reject N`. ADR 0030 was
      drafted on 2026-11-28 and not yet reviewed; it now points at 0035 and 0036 for what it had
      deferred. ADRs 0031 to 0037 each end their Consequences with the list of what they propose
      that you had not said yourself.
- [ ] Reject ADRs 0021, 0022 and 0023 (`samba adr reject 21`, and so on). They are proposed
      precursors; what holds of them is in 0027 to 0029, 0033, 0035 and 0036 (ADR 0037).
- [ ] Decide what to do with ADRs 0025 and 0026: both are still `proposed`, and both are already in
      the code (`samba init` and the packs; the `.gitignore` rule for finished task files). Deferring
      them leaves the code ahead of its decision. ADR 0024 is deferred and not built.
- [ ] At the cut (ADR 0037), supersede ADR 0005 with ADR 0032: `samba adr supersede 5 32`.

## Calls to check

These were decided by the assistant from the positions the Owner took in the design sessions. They
are the places where a different answer is most plausible.

In the amendments (accepted ADRs):

- The Release report is authored by an Engineer who wrote no Patch of the Epic. The alternatives
  were the Explorer, or a new role.
- A small fix has no Task: its Patch implements the Backlog item. "Small" means no decision and no
  change to the spec.
- `promote` is the Owner's only, on a Backlog item. The Explorer files items and never promotes.
- `question` always targets the Owner. What one agent needs from another's artifact is a `finding`
  (down), so the answer lands in a document.
- A `finding` (down) lives on the log of the artifact whose input is refused, and the parent's
  author closes it.
- The Owner's send-back: he chooses the direction. Up goes to the report's author (evidence is
  missing); down, with reason `symptom`, goes to the Architect (the plan is assumed wrong).
- Blocker and major hold the work; a nit is a scar.
- Spec deltas and Fitness functions are planned in the Blueprint, like Tasks. An Engineer does not
  edit the spec.

In the proposed ADRs:

- 0031: three contexts; "accept" is the Owner's and "approve" is a critic's; "delta" is kept for
  repository changes; the new words profile, critique, slot, level, gate, revision.
- 0032: no state folders and no hand moves; a board file instead; only submitted revisions of a
  document are kept.
- 0033: the new transactions `submit` and `answer`, and the revision inside `approve`; a new critic
  every round; a cap of 3 rounds, then a question to the Owner; no contests; triage inside
  `samba explore`; no "defer".
- 0034: an integration branch per Epic; a delta starts only when what it depends on has merged; a
  merged delta is never edited; a small fix passes the same delivery gate.
- 0035: agents act through Samba commands, and the end of a turn carries no decision; Samba emits
  findings and questions for facts it measures; the process tables are not configurable per project.
- 0036: one process per turn for DSH as well, no pool; cost and denials are optional in the report;
  tool rules in each harness's own syntax.
- 0037: one cut instead of a migration kind by kind; no data migration.

## To build (once the ADRs are accepted)

The order is in ADR 0037. In short:

1. The domain kernel, pure, with its scenario data. It needs no decision beyond ADRs 0028, 0029,
   0033 and 0035 and can start first.
2. The store (0032).
3. The neutral seam (0036), with the task flow still passing.
4. The use cases, the commands and the tick (0035).
5. The first journey: a small fix, end to end, on Claude.
6. The spine: Epic, Blueprint, Tasks, the DAG, the integration branch (0034).
7. Spec delta, Fitness function, triage.
8. The cut: remove the task flow, rewrite the spec chapters, create `docs/glossary.md` (0031).
9. The DSH adapter, after step 5. Before writing it, verify the four facts listed in ADR 0036.

## Open threads (do not forget, none blocks the build)

- **The evaluative lens.** Still a candidate (ADR 0027). In the first protocol the check of the
  input is the first step of an authorial session (ADR 0033). Decide after there are logs whether
  it earns a profile of its own.
- **Contests.** The first protocol has none. If the cap is reached often because critics are wrong,
  add a contest transaction.
- **An advisory period.** Whether the Owner confirms what critics approve for a while, before they
  become the gate (ADR 0022 had this).
- **Cross-role lenses.** For example an Architect lens across the Patches of one Blueprint.
- **Triage.** "Defer", and an unattended triage pass.
- **Conflicts between parallel deltas.** Predict them from the files each Task names.
- **Epics in parallel.** Bring an integration branch up to the base branch automatically.
- **Runtimes.** Keep a runtime alive between turns if start-up cost matters. Hermes fact-finding.
- **History.** Whether finished artifacts are committed to git (with ADR 0026).
- **The `backlog` spec chapter.** Rename it when the Backlog item kind is built (ADR 0031).
- **The process per project.** The tables ship with Samba. Packs and the `ddd-hexagonal` default
  stay deferred; the Owner leans towards one opinionated process.

## Housekeeping

- `tests/checks/test_spec_docs.py` fails on the base branch, in two tests
  (`test_no_references_to_the_dissolved_chapters`, `test_no_stale_references_outside_the_adrs`),
  reproduced on 2026-12-02. The cause is ADR 0026: the tracked files under `.samba/tasks/done/` and
  `.samba/tasks/discarded/` mention the old single-file spec and the dissolved chapters, and the two
  scans skip only `docs/adr/`. The fix is to skip the finished task files too, since they are
  history like the ADRs. It is a separate change, and it depends on what is decided for ADR 0026.
- `.claude/handoff/` and `docs/diagrams/` use the vocabulary from before ADR 0027 (Designer,
  Implementer, Reviewer, TEP, waves). They are history; the ADRs are current.
- The principles chapter still calls `Task` the one aggregate. It changes at the cut.

## After the R&A ADRs are accepted

- Consolidate the ADR history: rewrite the early decisions into one coherent, current design instead
  of a raw record. Carefully, as its own step.
