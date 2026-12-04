---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0037: R&A is built beside the task flow and replaces it in one cut

## Context

The task flow works and is covered by the four test levels. It is also what ADRs 0027 to 0029
replace: one `Task` aggregate, ten written states, the `plan` and `work` stages, the `task`, `plan`
and `work` commands, and spec chapters that describe all of it.

ADRs 0021 and 0023 (proposed, never accepted) planned to add kinds one at a time next to the task.
That no longer fits: the Task of R&A is not today's task. Today's task is a request, a plan and an
execution record; in R&A those are a Backlog item, a Task and a Patch, with a critique over each.
There is no new kind to add beside the old one without redefining the old one.

The Owner is not using Samba to build these steps, expects many of the earlier drafts to be
scrapped, and prefers a coherent design to a record of every past decision.

## Decision

The R&A kernel is built as new modules next to the task flow, which keeps working until the new
flow passes its own journeys; then the task flow is removed in one change.

- **The order of the build.** Each step leaves the base branch green.
  1. The domain kernel, pure: artifact, transaction, fold, state, moves, the process tables, and
     their scenario data (ADR 0035).
  2. The store: the repository port, its fake, the file adapter, the contract run against both (ADR
     0032).
  3. The seam: the request names a profile, cost and denials become optional, the tool rules move
     to the adapter (ADR 0036). The task flow is adapted to it and keeps passing.
  4. The use cases and their commands: append, create, the Owner's acts, the tick.
  5. The first journey: a small fix, from a Backlog item to the release merge, on Claude. It
     exercises an author and a critic, the Release report and both of the Owner's ends.
  6. The spine: Epic, Blueprint, Tasks, the DAG and the integration branch (ADR 0034).
  7. Spec delta, Fitness function, and triage in `samba explore`.
  8. The cut.
  9. The DSH adapter, at any point after step 5, once its facts are verified (ADR 0036).
- **While both exist** the two flows share the lock, the concurrency limit and the agent runner,
  and nothing else: tasks stay in `.samba/tasks/`, artifacts in `.samba/artifacts/`. How
  `samba run` serves both until the cut is the implementer's choice.
- **Tests while both exist.** The end-to-end level has a budget of 30 functions and uses 29. Until
  the cut the new flow is shown at the component level (scenarios over the fakes) and at the
  integration level (the adapters), with one end-to-end journey. The end-to-end journeys of the
  task flow are replaced at the cut, not added to.
- **The cut removes**: the `Task` aggregate, `State`, the transition table and `Machine`; the
  `task`, `plan` and `work` commands; the JSON outcome and the `plan` and `work` prompts; the
  markdown task store with its sidecar; the `claude:` and `planning:` config sections. In the same
  change the spec chapters that describe them are rewritten, the manual follows, the principles
  chapter stops calling `Task` the one aggregate, and `docs/glossary.md` is in place (ADR 0031).
- **No data is migrated.** Open tasks are finished or discarded before the cut. After it, Samba
  refuses to start while the old task folders hold open tasks, as it already does for the layout
  before stages. The files of finished tasks stay where they are, as history.
- **What carries over unchanged**: the git, validation, lock, journal, terminal, clock and id
  adapters and their ports; the ADR commands; `samba explore`; the retry and backoff policy; the
  dependency rule and the architecture checks; the four test levels.
- **The earlier ADRs.** When this ADR is accepted the Owner rejects ADRs 0021, 0022 and 0023: they
  are proposed precursors, and what holds of them is now in ADRs 0027 to 0029, 0033, 0035 and 0036.
  At the cut he supersedes ADR 0005 with ADR 0032. ADRs 0024, 0025 and 0026 stay deferred and are not
  touched by this plan.

## Consequences

- For a while the tree holds two flows. The old one is dead weight with an end date, and the new
  one is proven before anything is deleted.
- The cut is a large change, but a mechanical one: it deletes, and it rewrites documents whose new
  content already exists in accepted ADRs.
- The contract of a rewrite (ADR 0010) is the spec, the scenario data and the end-to-end suite. The
  cut rewrites all three together, so they never disagree on the base branch.
- Adding kinds one by one, as ADR 0023 wanted, is rejected for the reason in the Context. Its
  spirit survives inside the new flow: the small fix first, because it needs the fewest kinds.
- A project that uses Samba's task flow has to drain its queue before it upgrades across the cut.
  Samba's own repository is the only such project today.
- Proposed here without the Owner having said it: the cut instead of a kind-by-kind migration; the
  order of the build; no data migration; and where the DSH adapter comes in.
