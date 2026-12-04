---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0033: The first review protocol is rounds with a fresh critic, a cap, and no contests

## Context

ADR 0027 made review the critical lens: a different agent of the same role, always fresh. ADR 0028
gave it `finding`, `resolved` and `approve`. ADR 0029 left the fine structure open: rounds, settled
findings, contests, escalation. The Owner said he has not explored this enough, and that a simple
one-round review is acceptable to start with, to be refined once there are real logs to look at. His
two fears are a ping-pong between author and critic that burns tokens, and a log that turns into a
conversation only a model can fold.

Tracing one critique through the kernel also shows three holes. Nothing says "this revision is
ready for the critic", although ADR 0028 names the critic as a possible target and no transaction
uses it. An `approve` does not say what it approved, so an edit made after it is invisible: when an
Architect edits an approved Task to answer an Engineer's `finding` (down), the Task's own log shows
nothing and the Task stays approved. And a `question` can be asked but not closed.

## Decision

A critique runs in rounds: the author submits a revision, a fresh critic answers with an approval
or with findings, and after a fixed number of rounds without approval the artifact waits for the
Owner.

### Three additions to the transaction table

ADR 0028 lets a concrete process add a type that earns an emitter, a target and a state effect.
None of these adds a routing rule.

| type | payload | emitter | target | effect |
|---|---|---|---|---|
| `submit` | `{ revision }` | the author | critic | opens a round on that revision |
| `approve` | `{ revision }` (replaces the unused `critically`) | the critic | none | approves that revision and no other |
| `answer` | `{ to: transaction-id, text }` | the Owner | author | closes a `question`, or a `finding` (down) whose target is the Owner |

- An artifact is **approved** when its last `approve` names the revision its document has now, and
  no blocker or major finding is open. Any edit after an approval ends it. So a parent that is edited
  to answer a child goes back to its own critic, with no extra transaction.
- For a delta, a `submit` takes effect only if validation passes (ADR 0008). Samba runs it after the
  author's turn. When it fails, nothing is appended and the author's next turn starts from the
  failure.
- A `question` is emitted by an artifact's author. A critic that lacks knowledge raises a finding
  instead: it never resumes, so it cannot wait for an answer. The author who receives an `answer`
  writes what it changes into its document, so later readers find it there and not in the log.

### A round

1. The author appends `submit`.
2. Samba fills the critic slot with a new agent of the kind's critic role. It is never the author
   and never the critic of an earlier round.
3. The critic is given: the document at that revision and what changed since the last submitted
   one; the parent artifact it must conform to; the review criteria of the kind; the findings
   already on the log, open and settled, with their ids; and what Samba measured (the validation
   result, and for a delta the diff). It is not given the author's session, summary or reasoning.
4. The critic appends its findings and ends the round with a verdict: an `approve`, or at least
   one blocker or major finding. Samba refuses an `approve` while a blocker or major finding is open.
   Nits may accompany either verdict.
5. The author answers in its resumed session (this settles the item ADR 0027 left open): it edits
   the document, appends `resolved` for each finding it addressed, and submits again.

### Severity

- **Blocker**: the document violates an accepted ADR, a fitness function or an acceptance test (ADR
  0029). It cites which.
- **Major**: the document fails a review criterion of its kind, or departs from its parent. It cites
  the criterion or the passage.
- **Nit**: anything else. It needs no cite and holds nothing.
- The severity is the critic's to set. The author does not change it.

### Settled stays settled

A finding that is resolved or dismissed is settled, and in the fold of ADR 0028 a dismissed finding
counts as superseded. A later critic sees the settled findings and does not raise them again. It
reopens one only with a new finding that cites the settled one and says what in the current revision
breaks it again.

### No contest, and one escalation

- There is no transaction for disagreeing. An author that believes a finding is wrong makes the
  document carry the reason (the decision and why it stands), appends `resolved`, and the next
  critic, who is fresh, judges the document with the reason in it. This keeps prose out of the log.
- **The cap.** After `review.max_rounds` rounds without an approval (default 3), the artifact waits
  for the Owner: Samba appends a `question` that names the open findings. The Owner may `dismiss`
  findings (the next round goes on without them), `answer` with guidance, or discard the artifact.
  The count starts again. This is the only escalation, on purpose.
- A document that contradicts an accepted ADR never passes: that is a blocker. An author who thinks
  it is the ADR that should change asks the Owner with a `question`.

### The Owner as critic

On a Release report the Owner is the critic: there is no cap and no fresh agent, and his verdicts
are the three of ADR 0029 (`approve`, a `finding` up for missing evidence, a `finding` down with
reason `symptom`). On an ADR nothing changes: accept, reject and supersede are his commands.

### Triage

- Scars hold nothing and wait on their artifact's log. The Release report lists the scars of its
  Epic, so the Owner sees them at delivery.
- Triage is a topic of the interactive Explorer session (`samba explore`), with the Owner present.
  The Explorer reads the open scars and, for each, files a proposed Backlog item whose source is the
  finding, or appends `dismiss`. The Explorer dismisses only nits.
- A scar is triaged when it is dismissed or when a Backlog item has it as its source. The second is
  read from the links; it needs no transaction.
- There is no "defer" in this first protocol. A scar nobody has triaged simply stays open, and it
  costs the Owner nothing until he asks for it.

### The evaluative lens

It stays a candidate (ADR 0027). In this protocol the check of the input is the first step of every
authorial session: before it writes, the author judges whether its parent gives it enough, and if
not it appends a `finding` (down) with its role's one reason. It runs with the authorial profile.

## Consequences

- The fold stays over ids and hashes: open or settled, the last submitted revision, the last
  approved one. No model reads a log to find a state.
- A wrong critic costs at most the cap in rounds, and then one question to the Owner. That is the
  price of having no contest. If the logs show it is paid often, a contest transaction is the next
  refinement.
- Every round pays for a fresh critic that reads the whole document again. The list of settled
  findings and the changes since the last revision are what keep that reading short.
- The Owner can be interrupted between his two gates by three things only: a `question` from an
  author, the cap, and a failure Samba cannot retry (ADR 0035).
- Triage needs no new kind of agent run: `samba explore` exists.
- Deliberately not decided, until there are logs: contests; an advisory period in which the Owner
  still confirms what critics approve; critical lenses that cross roles; unattended triage and
  "defer"; the evaluative lens as a lens of its own; the right value of the cap.
- Proposed here without the Owner having said it: `submit`, `answer` and the revision in `approve`;
  what makes a finding major; a new critic agent every round; the cap and what the Owner can do at
  it; that only an author asks questions; triage inside `samba explore`; dropping "defer" for now.
