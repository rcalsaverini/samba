---
status: accepted
date: 2026-11-28
supersedes: []
---

# 0029: The concrete process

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
- **ADR -> Backlog item**: an accepted ADR spawns the backlog items its enforcement requires.
- **Backlog item -> Epic**: the PM refines a large item into an Epic; the PM's critical peer gaps it.
- **Epic -> Blueprint**: once an Epic is `ready`, the Architect writes the Blueprint.
- **Blueprint -> Task**: the Architect slices the Blueprint into Tasks.
- **Task -> Patch**: the Engineer implements a Task as a Patch.
- **Patch -> Release report**: the accumulated patch is the subject of the Release report.
- **Release report -> main**: the Owner critiquing the report is the merge gate.

The small-fix shortcut branches the spine at the Backlog item: a small or urgent item goes **directly
to the Engineer**, skipping Epic, Blueprint and Task. The Engineer judges smallness; if the work turns
out not to be small, the Engineer's `finding(down)` routes to the PM, who `promote`s it into the full
spine as an Epic. So the shortcut and the spine share one recovery edge.

### The mesh (author and critic at every level)

At every level of the spine, one agent of the role authors and a different agent of the same role
critiques, in the critical lens (fresh context, its own model):

| Level | Author (authorial lens) | Critic (critical lens) |
|---|---|---|
| ADR | Owner + Explorer | Owner (sovereign) |
| Backlog item, Epic | PM | PM |
| Blueprint, Task | Architect | Architect |
| Patch | Engineer | Engineer |
| Release report | Engineer (critical) or Explorer | Owner (sovereign) |

Same-role review is mandatory. Cross-role review may be added on specific relationships (an Architect
lens across the patches of one Blueprint to catch plan drift) and never replaces it.

### The transactions (the concrete closed set)

From the ADR 0028 kernel, the concrete types and who emits them:

| type | emitted by | target (derived) | purpose |
|---|---|---|---|
| `finding` (direction up) | the critic | author | withhold approval, name a reason, severity and cite |
| `finding` (direction down) | any role, with its one admissible reason | parent-author | the work handed to me forces a decision above my boundary |
| `resolved` | the finding's author (via a document edit) | none | close a finding by editing the document, a pointer to the id |
| `approve` | the critic | none | pass the artifact to the next level |
| `log` | any role | none | record information, no target |
| `question` | any role | the knowledge owner | ask for a decision the emitter must not make |
| `promote` | PM (on a down finding, or a triaged note) | Epic | send work back into the full spine |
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
| Owner | none — the Owner decides, never refuses downward |

The Engineer's down finding is the one the process leans on most: a Task is admissible to the Engineer
only if it leaves zero architectural decisions, and "under-specified" names the gaps (`missing`) the
Architect must next resolve.

### The blocker-vs-scar line and the reject loop

A finding is a **blocker** when it violates an accepted ADR, a fitness function, or an acceptance test;
anything else is a **scar**. Blockers route back and stop the level; scars do not stop work and become
backlog items (triaged by the Explorer).

The Owner's reject loop over a Release report has three outcomes, all expressed in existing
transactions:

- **merge**: the Release report reaches `delivered` and the Owner merges.
- **merge-with-scars**: merge and append backlog items for the scars the report revealed.
- **send-back**: the Owner appends a `finding(down)`, stated as a *symptom* at the product boundary,
  never a root cause. Routing is mechanical: if the report claimed the evidence, the finding targets
  the Architect (the plan failed); if the report did not cover the evidence, it targets the critic (the
  evidence is missing; source it). The Architect is the only role that roots-causes, splitting a plan
  failure from a conformance failure.

### The fitness function, cross-cutting

A fitness function is the executable evidence of a decision (ADR 0027). It is **proposed either at the
ADR** (the decision's own evidence) **or later by the Architect** (when a Blueprint shows a check is
needed), and it is **authored by an Architect and critiqued by an Architect** wherever proposed. Once
present, it guards every patch: validation runs it on the accumulated patch and each future patch,
which is why a machine-checkable decision survives rot when a critic is not looking.

### The two Owner gates

The Owner is a critic exactly twice — the ADR (intent) and the Release report (delivery). Every other
level runs on the mesh without the Owner. An intermediate Owner sign-off happens only if an Epic names
a product decision worth interrupting for.

## Consequences

- The process is a set of tables (spine, mesh, transactions, reasons, blocker-vs-scar). Refining it —
  adding a role, changing a review, reordering a gate — edits the tables, not the kernel of ADR 0028.
- Samba implements one generic kernel once, and this process is the first data over it. Implementing
  the R&A model becomes: per-kind `Machine` (ADR 0023), one transaction appender, one routing resolver,
  and this process's tables.
- The reject loop, the small-fix recovery, and the fitness-function proposal points all reduce to
  `finding`/`resolved`/`promote` with target relations; nothing here adds a routing rule, which
  confirms the kernel.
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
        OWN0 -.emits intent.-> BL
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
        ARC_A["Architect (authorial)"] -.authors.-> BP
        ARC_A -.authors.-> TSK
        ARC_A -. "may propose" .-> FF
        ARC_C["Architect (critical)"] -.critiques.-> BP
        ARC_C -.critiques.-> TSK
    end

    subgraph BUILD["Level 3 · Build (Engineer)"]
        TSK -->|implemented-by| P["Patch"]
        ENG_A["Engineer (authorial)"] -.authors.-> P
        ENG_C["Engineer (critical)"] -.critiques.-> P
        P -->|depends-on| P2["Patch"]
        P2 -->|accumulated| ACC["Accumulated patch (derived Value)"]
    end

    subgraph RELEASE["Level 4 · Release (critic + Owner)"]
        ACC -->|produces| RR["Release Report"]
        ENG_C -.authors.-> RR
        OWN1["Owner"] -.critiques.-> RR
        RR -->|merge| M["Merge to main"]
    end

    BL -->|"small fix (direct to Engineer)"| SF["Small-fix work"]
    SF -->|done| P
    SF -. "finding(down): not actually small" .-> PM_A
    PM_A -. "promote → Epic" .-> EP

    OWN1 -. "symptom → critic (no evidence)" .-> ENG_C
    OWN1 -. "symptom → Architect (plan wrong)" .-> ARC_A

    FF -. "guards (runs on every patch)" .-> P
    FF -. "guards" .-> P2
```

The fitness function is cross-cutting: proposed at the ADR or by the Architect, but authored and
critiqued by the Architect wherever proposed, and guarding every patch once present.