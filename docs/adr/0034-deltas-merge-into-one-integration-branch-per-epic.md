---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0034: Deltas merge into one integration branch per Epic, in DAG order, and a merged delta never changes

## Context

ADR 0027 says deltas form a dependency DAG, that the merge order is its topological order, that the
accumulated patch is a derived value with no author, and that the "wave" machinery is not needed:
a good Blueprint, a DAG and the review criterion "does this Blueprint decouple the tasks enough?"
are. It left open the questions the Owner asked while dropping the waves: does a task have to wait
for its dependencies before it starts, and what must always be green, each patch or each accumulated
patch? He also said a Patch is a diff against a previous state of the code, and that he was not sure
that state is the main branch.

Today every task has a branch cut from the base branch, `work accept` merges it into the base branch
and validates the merge before committing it, and `depends_on` holds a task until the tasks it names
are done. Those three pieces are sound and are reused.

## Decision

The deltas of an Epic merge, in the order of their DAG, into one integration branch for that Epic;
every merge is validated; and a delta that has merged is never edited again.

- **The DAG is declared in the Blueprint.** The Blueprint names its Tasks, Spec deltas and Fitness
  functions and the `depends-on` edges among them. There is one Patch per Task, and it takes its
  Task's edges. The Blueprint's critic judges the DAG with the criterion of ADR 0027: few edges,
  because every edge is work that cannot run in parallel.
- **`depends-on` means "is built on top of".** A delta depends on another when it needs the other's
  change in its base to be written and validated. It does not mean "is related to".
- **The integration branch** is created from the base branch when the Blueprint is approved. It is
  the accumulated patch made concrete: the deltas merged so far, in DAG order. It has no author, is
  not an artifact, and can be rebuilt from the deltas.
- **When a delta starts.** A delta starts when every delta it depends on has merged into the
  integration branch, and its branch is cut from the integration branch at that moment. Deltas with
  nothing left to wait for run in parallel, up to `max_concurrent`. So a task waits only where the
  plan says it must.
- **When a delta merges.** Once its critic approves it, Samba merges it into the integration branch
  and runs validation on the result (ADR 0008). Green: it is merged. A conflict or a red validation:
  the merge is undone and Samba appends a blocker finding to the delta, citing the validation output
  or the conflicting files (ADR 0035 says what Samba itself may emit). The author brings its branch up to the integration branch, fixes it and
  submits a new revision, which is critiqued again because the approval was for another revision
  (ADR 0033).
- **What must be green.** The integration branch after every merge, and the base branch after the
  release merge. A delta alone does not have to be green against the base branch: it is a diff
  against the integration branch.
- **Merged is final.** A merged delta is never edited, and a Task whose Patch has merged is done
  and is not edited either. A fix is a new Task and a new Patch on top. So there is no cascading
  rework: nothing that merged changes, and nothing that has not merged has dependents that started.
- **Rework.** When a `finding` (down) or the Owner's send-back reaches the Architect after work has
  merged, the Architect amends the Blueprint by adding Tasks on top of the DAG. The Blueprint is
  approved again, the new deltas are built and merged, and the Release report is drafted again.
- **The Release report** is created when every delta of the Epic has merged. Its author works in a
  workspace on the head of the integration branch: it reads and runs, and commits nothing. The
  report records the head it describes, and the Owner's approval merges that head and no other.
- **The release merge.** When the Owner approves the report, Samba merges the integration branch
  into the base branch with the sequence `work accept` uses today: preflight, merge without commit,
  validation, commit. If the base branch has moved and the merge conflicts or validation fails,
  nothing is merged and the Owner is told. His recourse is the send-back: a `finding` (down) whose
  symptom is the failed merge, for which the Architect plans a Task that brings the integration
  branch up to the base branch.
- **A small fix** has one delta. Its branch is cut from the base branch and is its own integration
  branch; everything else is the same.
- **Workspaces.** One per delta (ADR 0007, per delta instead of per task), removed once the delta
  has merged. A delta's critic reads it in the author's workspace, with a read-only profile, while
  the author is idle. Authors of documents read the code in a read-only workspace.

## Consequences

- The two open questions have an answer. A delta waits only for what it is built on. What is always
  green is each prefix of the accumulated patch, which is what "a Patch is a diff against a previous
  state" comes to: the previous state is the integration branch, not the base branch.
- Parallelism is the width of the DAG, and the Architect controls it. A Blueprint that is one long
  chain is a finding for its critic.
- The alternative of starting every delta at once and using the DAG only to order merges is
  rejected: an Engineer cannot validate against code that does not exist yet, and every change
  upstream would have to be redone downstream. That cascade is what "merged is final" and "start
  after your dependencies" remove.
- Two deltas with no edge between them can still touch the same lines. The second to merge pays one
  more round. Predicting it from the files each Task names is a later refinement.
- Two Epics that touch the same code meet at the release merge, and the second pays through the
  send-back. One Epic at a time is always safe. Bringing an integration branch up to the base branch
  automatically is a later refinement.
- The `depends_on` evaluation of today carries over: "done" becomes "merged into the integration
  branch". The `Vcs` port gains the integration branch: create it, merge into it with the same
  begin, validate, commit or abort steps the release merge has.
- History on the base branch is one merge per Epic, with one merge per delta inside it.
- Proposed here without the Owner having said it: the integration branch; that a delta starts only
  after its dependencies have merged; one Patch per Task; that merged deltas and done Tasks are
  never edited; that a failed release merge goes back through the send-back; and that a small fix
  passes the same delivery gate.
