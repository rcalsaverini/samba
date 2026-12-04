---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0031: One glossary for the work and for the agents that do it

## Context

Principle 10 ("One word, one meaning") points at a project glossary that does not exist. Meanwhile
the words drifted. "Plan" is a stage, a section of a task file, a state and the old TEP. "Task" is a
request, a plan and an execution record at once. "Review" is a state, a role and two things the Owner
does. "Patch" is the Engineer's artifact and also any delta. "Backlog" is a spec chapter and an
artifact kind. "Approve" and "accept" are used for the same act and for different ones.

ADRs 0027 to 0029 introduced the vocabulary of the Roles and Artifacts model, and ADR 0030 the
vocabulary of the agents that run it (harness, runtime, session). The Owner asked for one language
for both, in one place, before any of it is typed into code.

## Decision

The terms below are Samba's ubiquitous language: each is defined once, in `docs/glossary.md`, and
the spec, the ADRs, the prompts, the tests and the names in the code use these words and no synonym.

### Three contexts

A term has one meaning inside its context. Samba has three:

- **Work**: how work is organized, judged and approved. Roles, artifacts, links, transactions, the
  process. This is the core.
- **Agent execution**: how an agent is run. Harness, runtime, session, turn, profile.
- **Delivery**: how a change reaches the base branch. Deltas, the DAG, workspaces, validation, merge.

### Work

| Term | Meaning |
|---|---|
| Owner | The human using Samba. There is one. |
| role | A function in the process: Owner, Explorer, PM, Architect, Engineer. Data, not code, not a person. |
| agent | One instance of a role, with an id. It fills a slot of an artifact. |
| lens | The stance an agent takes on an artifact. Known so far: authorial (creates, resumes its session) and critical (judges, always fresh). The set is open. |
| artifact | The durable record of one piece of work. An aggregate: a kind, an id, a document, a log, links and two slots. |
| kind | What sort of artifact: ADR, Backlog item, Epic, Blueprint, Task, Patch, Spec delta, Fitness function, Release report. |
| document | The content of an artifact. Edited in place, by its author only. |
| revision | One version of a document: what a critic read. |
| log | The append-only list of transactions about one artifact. |
| transaction | One typed act appended to a log. The only event of a process. |
| finding | The transaction that says a document falls short. It has a direction (`up` from the critic, `down` from whoever refuses its input), a severity, a reason, what it cites and what is missing. |
| blocker, major, nit | The severities of a finding. Blocker and major hold the work; a nit does not. |
| scar | A finding that does not hold the work, waiting for triage. |
| slot | A place on an artifact that an agent fills: the author slot and the critic slot. |
| author | The agent in the author slot. The only one who edits the document. |
| critic | The agent in the critic slot. Same role as the author, critical lens, never the author. |
| critique | What a critic does: judge one revision of one artifact. |
| link | A typed, directed relation between two artifacts, stored once, at its source. |
| parent | The artifact at the other end of a kind's parent link. A finding with direction `down` goes to its author. |
| state | A fact about one artifact, derived from its log and its links. Never written. |
| process | The tables that say how work moves: kinds, links, transaction types, who may emit each and whom it targets, the admissible reasons. |
| kernel | The mechanism that runs any process: append, fold, derive the state, find who may act. |
| spine | The chain of kinds from intent to the base branch: ADR, Backlog item, Epic, Blueprint, Task, Patch, Release report. |
| level | One row of the mesh: intent, shaping, design, build, release. |
| gate | A point where the Owner is the critic: the ADR and the Release report. |
| accept | The Owner says yes to intent: to an ADR (the `adr accept` command) or to a Backlog item (the `promote` transaction). Only the Owner accepts. |
| approve | A critic passes one revision of an artifact (the `approve` transaction). |
| triage | The Explorer's sorting of scars: file a Backlog item, or dismiss. |
| small fix | A Backlog item that needs no decision and no change to the spec, so it goes straight to an Engineer. |
| evidence | What a decision declares when it is accepted: a fitness function or a review criterion. |
| decision | What an ADR records. An architecture decision changes the model of the software; a process decision changes how the work is done. Two categories, one kind. |
| living spec | `docs/spec/`: the software as it is, read as one whole, kept current by Spec deltas. |
| landed | Said of an ADR whose deltas are merged. Derived, not a state. |

### Agent execution

| Term | Meaning |
|---|---|
| harness | A coding-agent program Samba drives: Claude Code, DeepSeek Harness. |
| runtime | One running process of a harness. |
| session | The context one agent accumulates for one artifact, keyed by (agent, artifact). A value the agent owns, not an identity. |
| turn | One prompt handed to a session, from the moment it starts until the harness is idle. What Samba counts, times and budgets. |
| report | What a turn hands back to Samba: a summary, the cost and the denials when the harness knows them, a failure if there was one. |
| profile | What the pair (role, lens) selects for a turn: the harness, the model, the tool rules, the caps. |

### Delivery

| Term | Meaning |
|---|---|
| delta | A change to the repository that merges through the DAG. Three kinds are deltas: Patch, Spec delta, Fitness function. |
| Patch | The Engineer's delta: a change to the code. Never the generic word. |
| DAG | The deltas of one Epic and the `depends-on` edges among them. |
| accumulated patch | The deltas of an Epic merged so far, in the order of the DAG. Derived, with no author. |
| workspace | The place an agent works in: a checkout of its own. |
| validation | The command Samba runs itself to check a change (ADR 0008). Fitness functions run inside it. |
| merge | A delta joins the accumulated patch, or the accumulated patch joins the base branch. |

### Words that change or go

- **plan**: no artifact, state or stage is called a plan. The plan of an Epic is its Blueprint.
- **task** (lowercase, today's): the legacy unit, until the task flow is removed. A **Task** is only
  the Architect's statement of one slice of a Blueprint. The request is a Backlog item; the execution
  is a Patch.
- **review**, **reviewer**: the act is a critique and the agent is a critic. "Review" is not a role.
  `under review` stays as a state name.
- **approve** and **accept**: as defined above, never interchanged.
- **spec**: only the living spec. An Epic has requirements and acceptance criteria, and a Task is not
  called a spec.
- **backlog**: the set of Backlog items. The spec chapter of that name holds unbuilt ideas for Samba
  itself and is renamed when the Backlog item kind is built.
- **stage**, **phase**: gone. An artifact has a state; the mesh has levels.
- **wave**: gone (ADR 0027).
- **patch** as a generic word, **patch DAG**: delta, the DAG.
- **delta** said of an ADR: an ADR records a decision. "Delta" is kept for repository changes.
- **TEP**, **Designer**, **Implementer**, **Reviewer**: Blueprint, Architect, Engineer, critic.
- **backend**: harness.
- **request_change**, **refuse**, **reject** (of work): a finding, with its direction.

## Consequences

- `docs/glossary.md` is created from these tables when this ADR is accepted. From then on the
  glossary is the source and this ADR is the record of its first version. A term is added or changed
  in the glossary, with the Owner, in the change that needs it (principle 10).
- Principle 10 and the strategic-design section of the principles chapter point at something that
  exists.
- The code follows when the R&A model is built: `Task`, `Stage` and the `plan-*` and `work-*` states
  have no place in this language and go with the task flow (ADR 0037).
- ADRs 0027 to 0029 use "reviewer", "patch DAG" and "delta over a living model" in places. They are
  read with this glossary; they are not reworded again.
- The notes in `.claude/handoff/` and the diagrams in `docs/diagrams/` use the old words. They are
  history and are not updated.
- Proposed here without the Owner having said it: the three contexts and their names; the words
  "profile", "critique", "slot", "level", "gate" and "revision"; "decision" for what an ADR records;
  and the split between "accept" (the Owner, on intent) and "approve" (a critic, on a revision).
