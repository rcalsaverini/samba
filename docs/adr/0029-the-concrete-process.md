---
status: accepted
date: 2026-11-28
supersedes: []
---

# 0029: The concrete process

Amended on 2026-12-02. The process is the same one. The changes remove contradictions with ADRs
0027 and 0028 and add the choreography ADR 0027 had left to this document:

- `promote` is the Owner's intent judgement on a Backlog item (ADR 0028). The small-fix recovery is
  the PM editing the item, with no `promote`. The table had the PM emitting it at an Epic.
- `resolved` is emitted by the finding's target, and `question` targets the Owner (ADR 0028).
- The Owner has one admissible down-reason, `symptom`, on a Release report. The table said "none"
  while the reject loop had him emit one. The send-back is routed by the direction he chooses, not by
  what the report claims.
- Blocker, major and nit are aligned with ADR 0028: blocker and major hold the level, a nit is a scar.
- The Release report's author is an Engineer new to the Epic (ADR 0027).
- Added: who creates each artifact and fills its author slot, the Spec delta and the Fitness function
  in the spine and the mesh, the links of a small fix, and the Owner's intent judgement next to his
  two gates.
- The kernel is one generic kernel (ADR 0028), not a `Machine` per kind.
- The diagram follows these changes, and the em-dashes are gone (repository convention).

## Scope

ADR 0027 fixed the roles, artifacts and agents; ADR 0028 fixed what a process is (typed transactions,
routed over artifact links). This ADR instantiates that kernel: the concrete process Samba runs, as
tables of transaction types, emitters, targets and the blocker-vs-scar policy. It is the first
concrete process, not the final one; the point of the kernel is that this can be refined as data.

## Context

The Owner wants to move from senior developer to product owner: he owns intent (backlog, ADRs, Epics)
and the final release decision; agents own everything in between. The concrete process must keep the
Owner at exactly two gates (the ADR and the Release report), run every other level on the author/critic
symmetry, and give the Engineer an escape hatch (refuse a task that under-specifies) without letting
the token-dance loop. The process is the spines and the mesh drawn in the design conversation.

## Decision

### The spine

Intent becomes code through a chain of typed links, each from one role's product to the next's input:

```
Exploration -> ADR -> Backlog item -> Epic -> Blueprint -> Task -> Patch -> Release report -> main
```

- **Exploration -> ADR**: Owner and Explorer decide; the ADR is authored by Owner+Explorer, critiqued by
  the Owner (sovereign).
- **ADR -> Backlog item**: an accepted ADR spawns the backlog items its enforcement requires. A filed
  item is `proposed` until the Owner promotes or dismisses it.
- **Backlog item -> Epic**: the PM refines a large item into an Epic; the PM's critical peer gaps it.
- **Epic -> Blueprint**: once an Epic is `ready`, the Architect writes the Blueprint.
- **Blueprint -> Task**: the Architect slices the Blueprint into Tasks. In the same slicing it plans
  the Spec deltas and the Fitness functions the Epic needs, and the `depends-on` edges among all of
  them.
- **Task -> Patch**: the Engineer implements a Task as a Patch.
- **Patch -> Release report**: the accumulated patch (the Patches, Spec deltas and Fitness functions
  of the Epic) is the subject of the Release report.
- **Release report -> main**: the Owner critiquing the report is the merge gate.

The small-fix shortcut branches the spine at the Backlog item: a small or urgent item goes **directly
to the Engineer**, skipping Epic, Blueprint and Task. Its Patch `implements` the Backlog item, and its
Release report derives from the item. A small fix needs no decision and no change to the spec;
otherwise it is not small. The Engineer judges smallness; if the work turns out not to be small, the
Engineer's `finding(down)` (`under-specified`) routes to the item's author, the PM, who edits the
item, refines it into an Epic and appends `resolved`; the small-fix Patch is dropped. So the shortcut
and the spine share one recovery edge, and it is the ordinary one.

### Who creates what

An artifact comes to exist at one point of the spine, and its author slot is filled then:

| Artifact | Comes to exist when | Author slot |
|---|---|---|
| ADR | the Owner and the Explorer write it | Owner + Explorer |
| Backlog item | the Owner or the Explorer files it, recording its source (an ADR, a finding, or none) | a PM, assigned when the Owner promotes it |
| Epic | the item's PM refines the item | that PM |
| Blueprint | the Epic is approved (`ready`) | a new Architect |
| Task, Spec delta, Fitness function | the Architect slices the approved Blueprint | that Architect |
| Patch | its Task is approved (small fix: the Backlog item is approved) | a new Engineer |
| Release report | every delta of the Epic has merged into the accumulated patch | a new Engineer |

The Explorer files and never promotes (ADR 0004: an agent proposes, the human accepts). The text an
item is filed with is its first document; from promotion on, the PM is its author. When a delta may
start, and how deltas merge, is the later ADR on dependencies and merge.

### Spec deltas

A Blueprint that changes behavior the spec describes, or that lands an ADR, plans a Spec delta: the
Architect's change to the living spec, merged in the same DAG as the code it describes. An Engineer
does not edit the spec. Work an ADR requires arrives like any other work: the ADR spawns a Backlog
item, and the Blueprint of its Epic plans the Spec delta that `implements` the ADR and the Fitness
functions that `guard` it. The ADR has landed when those deltas are merged and the item is done (ADR
0027).

### The mesh (author and critic at every level)

At every level of the spine, one agent of the role authors and a different agent of the same role
critiques, in the critical lens (fresh context, its own model):

| Level | Author (authorial lens) | Critic (critical lens) |
|---|---|---|
| ADR | Owner + Explorer | Owner (sovereign) |
| Backlog item, Epic | PM | PM |
| Blueprint, Task, Spec delta, Fitness function | Architect | Architect |
| Patch | Engineer | Engineer |
| Release report | Engineer (author of no Patch of the Epic) | Owner (sovereign) |

Same-role review is mandatory. Cross-role review may be added on specific relationships (an Architect
lens across the patches of one Blueprint to catch plan drift) and never replaces it.

### The transactions (the concrete closed set)

From the ADR 0028 kernel, the concrete types and who emits them:

| type | emitted by | target (derived) | purpose |
|---|---|---|---|
| `finding` (direction up) | the critic | author | withhold approval, name a reason, severity and cite |
| `finding` (direction down) | the author refusing its input (and the Owner, on a Release report), with its one admissible reason | parent-author | the work handed to me forces a decision above my boundary |
| `resolved` | the finding's target (via a document edit) | none | close a finding by editing the document, a pointer to the id |
| `approve` | the critic | none | pass the artifact to the next level |
| `log` | any role | none | record information, no target |
| `question` | any role | owner | ask for a decision the emitter must not make |
| `promote` | Owner | author (the PM of the Backlog item) | accept a backlog item: it is worth building |
| `dismiss` | Owner or Explorer (triage) | none | drop a triaged note or a backlog item |
| `supersede` | Owner | the superseded ADR | replace an accepted ADR |

`refuse` and `request_change` are the one `finding` type with a direction, per ADR 0028. The two
directions share the closed-and-substantive rule: a `blocker` or `major` finding without a `cites` is
invalid, and a down finding whose `missing` names no concrete gap is invalid.

### The per-role admissible reasons

Each role may `finding(down)` only for its one reason, which is what keeps the autonomy boundary from
collapsing into "I disagree":

| Role | admissible down-reason |
|---|---|
| Engineer | `under-specified` (the task forces a decision above the Engineer's boundary) |
| Architect | `not-ready` (the Epic does not decouple enough to Blueprint) |
| PM | `un-scopeable` (the backlog item cannot be sized or made unambiguous) |
| Owner | `symptom` (on a Release report he critiques: the delivered result misbehaves; stated at the product boundary, never as a root cause) |

The Engineer's down finding is the one the process leans on most: a Task is admissible to the Engineer
only if it leaves zero architectural decisions, and "under-specified" names the gaps (`missing`) the
Architect must next resolve. A Backlog item has no parent, so the PM's down finding reaches the Owner.
The Owner refuses nothing handed to him: his one down finding is the send-back below.

### The blocker-vs-scar line and the reject loop

A finding is a **blocker** when it violates an accepted ADR, a fitness function, or an acceptance test.
A **major** finding is the critic's judgement that the artifact fails its bar without breaking one of
those. Both stop the level until they are resolved (ADR 0028). A **nit** stops nothing: it is a
**scar**. Scars do not stop work; the Explorer triages them, and the ones worth doing become backlog
items.

The Owner's reject loop over a Release report has three outcomes, all expressed in existing
transactions:

- **merge**: the Release report reaches `delivered` and the Owner merges.
- **merge-with-scars**: merge, and file backlog items for the scars the report revealed.
- **send-back**: the Owner appends a `finding` to the Release report, stated as a *symptom* at the
  product boundary, never a root cause, and gives it a direction. `up` when the report does not show
  the evidence he needs: it targets the report's author, who sources it. `down` (reason `symptom`) when
  the delivered result is wrong: it targets the parent's author, the Architect of the Blueprint (for a
  small fix, the PM of the item), because a result that came out wrong means the plan was wrong until
  shown otherwise. Routing stays mechanical: type, direction and links. The Architect is the only role
  that root-causes, splitting a plan failure from a conformance failure, and plans the fix.

### The fitness function, cross-cutting

A fitness function is the executable evidence of a decision (ADR 0027). It is **proposed either at the
ADR** (the decision's own evidence) **or later by the Architect** (when a Blueprint shows a check is
needed), and it is **authored by an Architect and critiqued by an Architect** wherever proposed. Either
way it is planned in a Blueprint, like a Task and a Spec delta. Once present, it guards every patch:
validation runs it on the accumulated patch and each future patch, which is why a machine-checkable
decision survives rot when a critic is not looking.

### The two Owner gates

The Owner is a critic exactly twice: the ADR (intent) and the Release report (delivery). Every other
level runs on the mesh without the Owner. An intermediate Owner sign-off happens only if an Epic names
a product decision worth interrupting for.

Before the mesh starts, the Owner makes one intent judgement on each Backlog item: `promote` or
`dismiss` (ADR 0027). It is a yes or no on whether to build, not a critique, and it is the last time
he is asked before delivery, unless an agent appends a `question`.

## Consequences

- The process is a set of tables (spine, creation, mesh, transactions, reasons, blocker-vs-scar).
  Refining it (adding a role, changing a review, reordering a gate) edits the tables, not the kernel of
  ADR 0028.
- Samba implements one generic kernel once, and this process is the first data over it. Implementing
  the R&A model becomes: the tables of each kind, one transaction appender, one routing resolver, and
  this process's tables. There is no `Machine` per kind: ADR 0028 asks for one generic kernel.
- The reject loop, the small-fix recovery, and the fitness-function proposal points all reduce to
  `finding`/`resolved` with target relations; nothing here adds a routing rule, which confirms the
  kernel.
- Open, and isolated: the exact round conventions of the review protocol (how many `finding`/`resolved`
  rounds before escalation, whether settled findings stay settled, contest rules) are a later ADR (the
  review protocol). Dependencies and merge order across patches are also a later ADR. This ADR fixes
  the process, not the review protocol's fine structure.

## Diagram

The five levels (intent, shaping, design, build, release) map one-to-one onto the spine's links and the
mesh's rows.

```mermaid
flowchart TD
    subgraph INTENT["Level 0 · Intent (Owner + Explorer)"]
        E["Exploration (Owner ↔ Explorer)"] --> ADR["ADR"]
        ADR -->|spawns| BL["Backlog item"]
        OWN0["Owner"] -.critiques.-> ADR
        OWN0 -. "promote / dismiss" .-> BL
        ADR -. "may propose" .-> FF["Fitness function"]
    end

    subgraph SHAPING["Level 1 · Shaping (PM)"]
        BL -->|refines-into| EP["Epic"]
        PM_A["PM (authorial)"] -.authors.-> EP
        PM_C["PM (critical)"] -.critiques.-> EP
        EP -->|ready| BP["Blueprint"]
    end

    subgraph DESIGN["Level 2 · Design (Architect)"]
        BP -->|derives| TSK["Task (spec)"]
        BP -->|derives| SD["Spec delta"]
        ARC_A["Architect (authorial)"] -.authors.-> BP
        ARC_A -.authors.-> TSK
        ARC_A -.authors.-> SD
        ARC_A -. "may propose" .-> FF
        ARC_C["Architect (critical)"] -.critiques.-> BP
        ARC_C -.critiques.-> TSK
        ARC_C -.critiques.-> SD
    end

    subgraph BUILD["Level 3 · Build (Engineer)"]
        TSK -->|implemented-by| P["Patch"]
        ENG_A["Engineer (authorial)"] -.authors.-> P
        ENG_C["Engineer (critical)"] -.critiques.-> P
        P -->|depends-on| P2["Patch"]
        P2 -->|accumulated| ACC["Accumulated patch (derived Value)"]
        SD -->|accumulated| ACC
    end

    subgraph RELEASE["Level 4 · Release (Engineer + Owner)"]
        ACC -->|produces| RR["Release Report"]
        ENG_R["Engineer (new to the Epic)"] -.authors.-> RR
        OWN1["Owner"] -.critiques.-> RR
        RR -->|merge| M["Merge to main"]
    end

    BL -->|"small fix (direct to Engineer)"| SF["Small-fix work"]
    SF -->|done| P
    SF -. "finding(down): not actually small" .-> PM_A
    PM_A -. "refines into an Epic" .-> EP

    OWN1 -. "finding(up): evidence missing" .-> ENG_R
    OWN1 -. "finding(down): symptom, plan wrong" .-> ARC_A

    FF -. "guards (runs on every patch)" .-> P
    FF -. "guards" .-> P2
```

The fitness function is cross-cutting: proposed at the ADR or by the Architect, but authored and
critiqued by the Architect wherever proposed, and guarding every patch once present. Like the Spec
delta, it merges into the accumulated patch.
