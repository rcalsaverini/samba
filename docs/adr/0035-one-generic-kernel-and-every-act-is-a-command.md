---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0035: One generic kernel runs the process, the process is data, and every act is a command

## Context

ADR 0028 asks for one generic kernel: append a transaction, fold the log, derive the state, find
who may react. ADR 0023 (proposed, never accepted) had left open whether there would be one machine
parameterized by a table or one per kind. The Owner's requirement is that changing the process is
easy: first what a process is, then the concrete one, as data.

Today the core is shaped for one kind. `Task` is the one aggregate, `State` is a closed set of ten
strings, there is one transition table, and `Machine.fire` is the only path that moves a task. The
agent tells Samba what happened at the end of a turn, through a JSON outcome that Claude enforces
with `--json-schema`. DeepSeek Harness has no such schema (ADR 0030), so the outcome would have to
be parsed out of prose.

Agents already use Samba commands: they consult ADRs with `samba adr show` (ADR 0003), and the
Explorer creates tasks with `samba task new` under an allow list that excludes every accepting
command (ADR 0004).

## Decision

Samba has one kernel for every artifact kind, driven by tables that are plain data in the domain,
and the only way anyone changes an artifact's log, the Owner or an agent, is a Samba command that
appends one transaction.

### The kernel

- **In the domain, pure:** the artifact (kind, id, links, slots, log), the transaction, the fold of
  a log (findings open or settled, questions open, the last submitted and the last approved
  revision), the derivation of the state from the fold and the links, the moves (who may act now),
  and the validity of a transaction (its type, its emitter, the payload rules of ADR 0028). No I/O;
  the instant comes in as a value (ADR 0017).
- **The process is tables:** the kinds (author role, critic, parent link, other links, the state
  names over the facts of the fold, the review criteria), the transaction types (payload, who may
  emit, target), the admissible down-reasons, and the creation rules (ADR 0029, "Who creates
  what"). They are one module of plain data, as the transition table is today. `samba dev process`
  prints them, the spec embeds the output, and a check keeps the two equal, as is done for
  `samba dev transitions`.
- **No class per kind and no kind name in the loop.** Changing the process is editing the tables
  and their scenario data (ADR 0012).
- **The tables ship with Samba.** They are not configurable per project: the Owner wants one
  opinionated process, not packs of them.
- **One use case appends.** It is the successor of `Machine.fire`: load the artifact, check that
  the transaction is valid, append under the repository lock, journal. A rule that spans artifacts
  is derived on read and never written into a second artifact (the rule of ADR 0023, kept).
- **The tick** derives the moves of the open artifacts, creates the artifacts the creation rules
  call for, fills empty slots, starts turns up to `max_concurrent`, and merges approved deltas (ADR
  0034). Every step is safe to repeat: the facts are in the logs, so a crash loses none.

### Every act is a command

- The Owner and the agents reach the same use cases through the command line (ADR 0013). An agent
  appends a transaction by running a Samba command during its turn. Samba validates it at once; a
  refusal is the command's output, and the agent can correct itself in the same turn.
- **The end of a turn carries no decision.** Samba reads what a turn did from the logs. A turn that
  appended nothing decisive is followed by another, within the caps, as `continue` is today.
- **Identity.** Samba starts each turn with the turn's identity in the environment of the harness
  process: which agent, role, lens and artifact. The command reads it; no argument chooses the
  emitter. The guard is the one ADR 0004 already uses: the profile of a slot allows only the
  commands that slot may run, and the Owner's commands are in no agent's profile.
- An agent still writes its document with its file tools and commits in its workspace. `submit` is
  a command; for a delta, Samba runs validation after the turn before it appends it (ADR 0033).
- Creating an artifact is a command too, checked against the creation rules.
- The JSON outcome and the `plan` or `work` kind of the request go away with the task flow.

### Samba as an emitter

Samba appends transactions for facts it measures, and for nothing else: a blocker finding when a
merge conflicts or its validation fails (ADR 0034), and a `question` to the Owner when a cap is
reached (rounds, turns, cost) or a turn keeps failing after its retries. The emitter is `samba`. It
is not a role and it judges nothing. What is the `stuck` state today becomes an open question from
Samba to the Owner.

### The Owner's acts

| The Owner | Transaction |
|---|---|
| files a Backlog item | creation |
| accepts or drops a Backlog item | `promote`, `dismiss` |
| answers a question | `answer` |
| approves a Release report | `approve`, then the release merge |
| asks the report for evidence | `finding` (up) |
| sends the work back | `finding` (down, `symptom`) |
| waives a finding | `dismiss` naming the finding |
| discards an artifact | `dismiss` on the artifact; what derives from it stops |
| accepts, rejects or supersedes an ADR | the ADR commands, unchanged |
| stops a running turn | not a transaction: it stops the runtime, and no state changes |

The names of the commands belong to the `cli` chapter of the spec, when they are built.

### Sessions and children

A session is keyed by (agent, artifact) (ADR 0027). An author that creates the children of its
artifact (the PM its Epic, the Architect its Tasks, Spec deltas and Fitness functions) is their
author and may write their first draft in the session of the parent. A later turn on a child runs
in the child's own session, which starts from the documents.

## Consequences

- The open question of ADR 0023 is answered: one kernel. The rest of 0023 is already in ADRs 0027
  and 0028.
- A harness is adoptable only if its agent can run a shell command under a tool policy (ADR 0036
  adds this to the bar of ADR 0030). In exchange no harness has to return structured output, and
  Samba never parses a decision out of prose.
- There is one prompt per (role, lens, kind), in the domain, naming no file, folder or branch: the
  adapters still supply those words (ADR 0020).
- An agent that never runs a command ends its turns with nothing appended and runs into the caps.
  That is a question to the Owner, as a task that makes no progress is `stuck` today.
- An agent's command waits a moment for the repository lock instead of refusing, since the tick
  holds it briefly.
- The fake `claude` of the tests scripts command calls instead of a final JSON.
- `tests/checks/test_architecture.py` learns the new domain and app modules, and the rule that the
  domain names no storage stays.
- Proposed here without the Owner having said it: commands instead of a structured result at the
  end of a turn; Samba as an emitter of measured facts; `stuck` as a question; discarding with
  `dismiss`; that the tables are not configurable per project (his stated leaning, taken as a
  decision); and the first draft of a child in the session of its parent.
