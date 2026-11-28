---
status: proposed
date: 2026-11-28
supersedes: []
---

# 0028: A process is typed transactions routed over artifact links

## Scope

ADR 0027 settled what roles, artifacts and agents are. This ADR settles what a **process** is, as the
primitives a concrete process is made of, before Samba commits to any one concrete process. The
concrete process ("THE process", with its specific transaction types and who emits them) is the next
step and is deliberately not decided here. Like ADR 0027, this is an umbrella document; the one-decision
rule of ADR 0001 is relaxed on purpose, with the same consolidation plan later.

## Context

The R&A model gives us roles and artifacts, but not how work moves between them. The Owner wants the
process to be *changeable*: to add a role, reorder a review, or change how work fails and comes back,
without rewriting Samba. That is the same requirement that made Role and Artifact first-class in ADR
0027: the abstraction must come before the concrete instance, so the concrete instance is data, not
code.

Three traps to avoid, from the earlier design conversation:

1. Do not turn the process into a flowchart of roles. A hardcoded graph of "then the Architect, then
   the Engineer" is exactly what must stay soft.
2. Do not turn the process into "everything is a transaction" with no structure, where the process
   dissolves into an empty slogan.
3. Do not let the transaction log turn into a conversation whose fold needs a language model. The
   current state of an artifact must be readable without re-deriving it from prose.

## Decision

### What a process is

A process is:

> a set of **transaction types**, each with an emitter and a target, appended to the **transaction
> logs of artifacts**, where an artifact's current value is its **document** as last edited by its
> author, its state is **derived from the open findings**, and **routing** is a function of a
> transaction's type and the artifact's links.

Work moves because someone appends a typed transaction and the routing says who may read it next.
Nothing else happens.

### The primitives

A process is made of three primitives. Two are reused from ADR 0027; one is new.

- **Role** (reused, unchanged): the emitter and the reader of transactions.
- **Artifact** (reused, unchanged): the durable record, with a document (edited only by its author) and
  a state machine. The artifact owns what its states mean.
- **Transaction** (new): the typed, append-only speech act. It is the only event of a process.

### The document, the log, and the projection

This is the correction that makes the process deterministic. The two things must not be conflated:

- The **document** is the artifact's content (the plan, the TEP, the code). It has one author, and it is
  **edited in place** by that author. It is *not* a fold of anything.
- The **log** is the record of findings and acceptances *about* the document. It is append-only.
- The **projection** — "what is the current plan meant to be?" — is just the document, plus the derived
  set of **open findings** ("which findings are not yet resolved and not superseded").

An author does not answer a critique into the log as prose. The author **edits the document** to
incorporate the change and appends a *pointer* (`resolved`, naming the finding id), not an explanation.
The critic then re-reads the document. So the current state is **never rebuilt by reading a model over
prose**; it is the document itself, which is current by construction. The log is only ever folded by
cheap, deterministic functions over ids — "open or resolved", "superseded or not" — never by a language
model over sentences.

An artifact's **state** is a derived, boolean fact of that kind: "under review" means "has an open
blocker or major finding and no later approval"; "done" means "its patch is merged." These are
computed from the open-findings set and the typed links, not written as flags and not read from prose.

### The transaction

A transaction has:

- a **type** from a closed set;
- a **payload** whose shape the type fixes;
- an **emitter** (an agent, in a role and lens), constrained by the type;
- a **target relation**, the one relationship over the artifact's links that names who may react:
  the author, the critic, the parent's author, or no one (`log`, which has no target).

A transaction is always **actionable by someone**: it has a single clear target, except the `log` type,
whose only job is to record information without pointing at anyone.

### The transaction payloads

A transaction is a record with a fixed preamble and a type-specific payload. The fields that enforce
the process rules are finite unions, not strings; the fields that carry substance are keyed by the
closed field, and a finding is invalid if it closes the kind without naming the substance.

The preamble (every transaction):

```
transaction {
  id        # unique, monotonic — the log order
  type      # from the closed set
  emitter   # agent id + role + lens
  artifact  # the artifact id it is appended to
  at        # the instant it was appended
  target    # derived, never written: author | critic | parent-author | none
}
```

The payloads, per type:

| type | payload | emitter | derived target |
|---|---|---|---|
| `approve` | `{ critically: bool }` (empty when approval is always critical) | the artifact's critic | none — advances the state |
| `finding` | `{ direction: down \| up, severity: blocker \| major \| nit, reason: string, cites: artifact-id[], missing?: string[] }` | critic (up), or any role refusing (down) | author (up) or parent-author (down) |
| `log` | `{ text: string }` | any role | none |
| `question` | `{ text: string, context: string }` | any role | whoever owns the knowledge |
| `promote` | `{ target_kind: epic \| task }` | Owner (or Explorer on behalf) | PM |
| `dismiss` | `{ reason?: string }` | Owner / Explorer (triage) | none |
| `supersede` | `{ superseded_by: adr-id }` | Owner | the superseded ADR |
| `resolved` | `{ finding: finding-id }` | the finding's author (or the author, by editing the document) | none — closes the finding |

`refuse` and `request_change` are **one type, `finding`, with a direction**. A `finding` with
`direction: down` is the old `refuse` (the work handed to me is not good enough, so it bounces one
boundary up, to the parent's author). A `finding` with `direction: up` is the old `request_change`
(the thing I judged fails its bar, so it bounces back to its author). One type, one payload, fewer
emitter rules.

The two directions share the closed-and-substantive rule:

- `severity` is the `blocker | major | nit` scale, the blocker-vs-scar line made a type.
- `cites` names the artifact or decision the finding rests on; a `blocker` or `major` without a cite is
  invalid, because a severity is a kind and the kind must be backed by the substance it names.
- `missing` carries the specifics that make a refusal actionable. A `down` finding whose `missing`
  names no concrete gap is indistinguishable from disagreement and is invalid, so each refusal advances
  by naming the gaps the author must resolve.

`resolved` is what makes the loop terminate and the fold deterministic: it is a pointer to a finding,
not prose, so "which findings are open" is computable from ids alone.

### Routing: always type + target-relation, never a bespoke rule

Routing is a function of a transaction's type and the artifact's links, and nothing else:

- `finding` (up) targets the artifact's **author**.
- `finding` (down) targets the **parent's author**, one boundary up through `derives-from` / `refines`
  / `implements`.
- `approve` targets no one; it advances the state.
- `question` targets whoever owns the missing knowledge.
- `log` targets no one.

There is **no "route to a specific agent" and no bespoke routing rule.** If a process needs a specific
person to react, it is achieved by *assigning that agent to the author or critic slot of the artifact*,
never by adding a routing rule. This keeps the process a DSL, not a general workflow engine.

### The open/closed axis, one level down

ADR 0027 said the artifact space is open and the role space is closed. The process has the same axis:

- The **transaction space is open**: a concrete process may add a transaction type when it earns an
  emitter, a target relation and a state effect.
- The **routing mechanism is closed**: it is always "type + target relation over the artifact's
  links." A new transaction type uses the same mechanism; it never adds a new kind of routing.

### The boundary between artifact state and process reaction

The one line that must stay sharp:

- The **artifact** owns the document and what its states mean.
- The **process** owns which transactions cross a state boundary (an `approve` with no newer open
  `finding` crosses to `approved`).
- **Neither** owns the hand-off sequence of roles; it is derived from type + links.

## Consequences

- A concrete process is a table: the transaction types, who may emit each, and the target relation each
  follows. Refining the process edits that table; it does not touch the mechanism. This is the "DSL of
  processes" the R&A ADR implied.
- Samba implements one generic kernel: append a transaction, fold the log into the open-findings set
  (ids only), derive the artifact's state from that set and its links, and present the next readable
  transactions to the agents that may react. The projection — the document — is never re-derived from
  prose, so a check costs one document read, not a model pass over a conversation.
- The process ADR that follows this one fixes the concrete set of transaction types, their per-type
  emitters, the per-role admissible reasons, and the blocker-vs-scar policy (merge / merge-with-scars /
  send-back). Those are tables over this kernel, not new mechanisms.
- The reject loop from the design conversation (Owner states a symptom, the report's evidence decides
  critic-vs-Architect routing, the Architect alone roots-causes) is expressed in this kernel as a set of
  `finding` and `resolved` transactions with their target relations; it needs no new routing.
- Open, and isolated (not blocking this model): the exact closed transaction-type set; whether the
  fold's open-findings set needs a total or a partial order (it does not need a total order — open and
  resolved and superseded are enough — but this is recorded for the implementation); and whether `log`
  is an unlimited free-text sink or is itself constrained.