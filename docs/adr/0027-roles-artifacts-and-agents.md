---
status: accepted
date: 2026-11-19
supersedes: []
---

# 0027: Work is roles, artifacts and agents, and review is a lens

## Scope

This is an umbrella ADR. It records the strategic and tactical design of the Roles and Artifacts (R&A)
model in one place rather than split it across several decisions, because the pieces (roles, artifacts,
agents, sessions, the review lens) are one system and read as one. The Owner chose this deliberately;
the ADR history is meant to be consolidated later, when a coherent design matters more than a raw
record of past decisions. The one-decision rule of ADR 0001 is relaxed here on purpose.

## Context

The Owner is the bottleneck: he reviews every plan and every piece of work, and the queue stalls
waiting for him. He wants to move from senior developer to product owner: he owns product exploration,
the backlog, high-level feature plans (Epics), and approving a finished feature. He does not own PR
reviews or micro-nits on code. For that to be safe he must trust that the agents produce quality code
that survives architectural rot, code rot, and the entropy of new features. That trust requires a
process, not a single decision.

Today Samba has one artifact (the `Task`), two hardcoded stages (`plan`, `work`), and "review" is a
folder, not a thing with an owner or a state. A process has to be changeable: roles and artifacts
will be renamed, added and removed. So the abstractions must come first, and their specific reifications
after.

## Decision

### The three base abstractions

- **Role** is a function an agent or a human fulfills in the process (Owner, Explorer, PM, Architect,
  Engineer). It is data, not code and not a person.
- **Artifact** is the durable record of executed work: decisions, todos, things done, feedback. It has
  a state machine (it can be in different states). It records the current state of the knowledge about
  the work it represents.
- **Agent** is a specific instance of a role: `Architect(id=D1)`, not the role "Architect". An agent
  has an id, a role, a model and a tool profile. It is "the guy" who does the work and owns a session.

Author is not a role; **author is an agent**. Exactly one agent authors an artifact, and only the author
edits it.

### Lenses

An agent acts through a lens: a task, a prompt, a model, tools and an amount of context, all keyed by
the pair **(role, lens)**, coupled with the artifact it is acting on. The lens is what selects the
prompt, the tools, the permissions and the model.

The lens space is **open**, like the artifact space: we name the lenses we know so far, not a closed
set, and we expect to discover more. The two we know today:

- The **authorial lens**: how that role *creates* an artifact. An authorial agent resumes its session.
- The **critical lens**: how that role *judges* an artifact someone else authored. A critical agent
  always starts fresh, with its own reviewer-configured model and context.

A candidate third lens has been observed but not yet settled: the **evaluative lens**, the posture of a
downstream author judging whether its input artifact is sufficient to act on (the Engineer deciding
whether a Task is buildable). It is distinct from both authorial and critical and is likely the right
home for the `finding(down)` refusal, but it is recorded here as open, not decided.

The model for a lens is decided by the combination role + lens, not by the role alone. An Engineer
might author with one model and critique with a stronger one, and the pair differs per role
(Owner, PM, Architect, Engineer each have their own authorial and critical models).

### Roles

The v1 roles. They are not claimed to be final; they are a first, conservative process.

- **Owner**: the human using Samba. Approves intent (ADRs, Epics, bugfixes) and a finished feature.
  Owns the backlog. Single-player for now; multiplayer is explicitly out of scope.
- **Explorer**: pairs with the Owner for design work: explores business ideas, rules, data, usage and
  architecture, and makes decisions with the Owner. It is the interactive co-author with the Owner,
  not a peer-review role and not a row-author of a produced artifact. This is where the Owner spends
  most of his time.
- **PM**: the product person. Authors and refines the intent artifacts (backlog items, Epics): turns a
  backlog item into an Epic, sizes work, writes business requirements and acceptance criteria. Judges
  intent artifacts with the critical lens.
- **Architect** (was "Designer"): the technical lead or staff engineer. Has long-term concerns about
  the product, knows the code and the architecture deeply. Produces the Blueprint and slices it into
  tasks. Does not implement. Work reaches the Engineer with zero architectural decisions left to make,
  only local implementation detail.
- **Engineer** (was "Implementer"): the senior engineer who implements. Takes a task, reads the
  Blueprint, writes the code. Makes no architectural decisions; they are made at the task. The
  Engineer's only admissible refusal of a Task is under-specification: the plan does not give enough to
  execute without making decisions bigger than the Engineer's. It never disputes a decision already
  made at the Blueprint or the ADR.

Review is not a role and not a job title. Review is the critical lens (above).

### The author/reviewer symmetry

Every artifact has one role-type, and that role appears twice on the artifact, with the two lenses we
know so far (authorial and critical):

- **One agent of that role authors it** (authorial lens), and a **different agent of the same role
  critiques it** (critical lens, fresh context, its own model).
- A PM authors an Epic and a different PM critiques the Epic; an Architect authors a Task and a
  different Architect critiques the Task; an Engineer authors a Patch and a different Engineer
  critiques the Patch.

Same-role review is **mandatory** for the process. Cross-role review can be added later on specific
relationships (for example an Architect lens across the patches of one Blueprint, to catch plan drift)
and never replaces the mandatory same-role review.

The one exception is the **ADR**: it is authored by the Owner and Explorer together (Explorer as the
interactive co-author), and its review is the Owner's sovereign decision (accept, supersede, reject),
not the critical lens of a peer. There is only one Owner.

### The artifact test, and the open/closed axis

An artifact **is an aggregate**. A thing is an Artifact if and only if it passes all five of these,
and fails the test if it misses any one, in which case it is a Value, a derived view or a typed link:

1. **It has an identity that persists through change.** You can point at "this Patch" or "this
   Blueprint", and it is the same thing across its states.
2. **It has exactly one author-role and one critic, one-to-one.** "Who edits this" and "who judges
   this" each have one answer. Nobody owns the accumulated patch, so it is not an artifact.
3. **It has a state machine of its own.** Its states are about its own lifeline, not a function of
   other artifacts. A status that is always derived (the Epic is "done" when its patches are merged)
   means you have a link, not a state.
4. **Its invariants hold at every save.** The artifact is the consistency boundary: one operation
   changes one artifact, its rules are whole at every save, and a change that would need two saves to
   stay consistent is either one artifact split wrongly, or a rule that must be derived, not written.
5. **It earns a place.** Something links to it or it links to something, through a typed link or the
   patch DAG. If nothing points at it and it points at nothing, it is a note, not an artifact.

The artifact space is **open**: a thing that passes the five-part test is an artifact. The role space is
**closed**: a role is added only when the process needs a new function, never because a new artifact
appeared. A role authors many artifact kinds (one-to-many); an artifact has one author-role (one-to-one).
This is why the design tolerates new artifact kinds and resists new roles.

### Artifacts

Each artifact has exactly one author (an agent) and one reviewer (a different agent of the same role,
in the critical lens), except the ADR. Only the author edits its own artifact; other artifacts may be
part of an agent's read context.

- **ADR** (`proposed`, `accepted`, `superseded`, `rejected`): a rule about how the software is built.
  Produced in the exploration phase, driven by DDD, iterated between Owner and Explorer. Holds every
  architectural-level decision (a bounded context and its language, a data model, values, aggregates).
  When the Owner accepts one, it may spawn backlog items. A conflict with a past ADR is the Owner's call:
  keep the old one or supersede it.
- **Backlog item** (`proposed`, `accepted`, `rejected`, `done`): a provisional unit of work, not yet
  refined: possibly ambiguous, possibly not worth doing, not uniform in size. Sources: the Owner and
  Explorer, work an ADR requires, and non-blocking findings from a reviewer, triaged by the Explorer
  (see Triage below). This is the one place the Owner makes the **intent** judgement: is this worth
  building at all. Once a backlog item becomes an Epic or a Task, the Owner is out of the loop until
  merge. A PM refines an accepted one into an Epic or a Task (small fixes skip the full process). When
  the Epic or Task it became is done, the backlog item is done.
- **Epic** (`todo`, `designed`, `ready`, `done`): what a large backlog item becomes. A substantial
  document: justification, business reasoning, readiness and completion criteria, functional and
  non-functional requirements, acceptance tests. Authored by a PM, critiqued by a different PM. An Epic
  is **ready** when its PM critical review approves it against a written checklist: the requirements and
  acceptance tests are complete and unambiguous enough that an Architect can write a Blueprint whose
  tasks make no architectural decisions. There is no Owner gate here: "is this what I want" was decided
  at the backlog item, and once an Epic is emitted it gets built.
- **Blueprint** (was "Technical execution plan", "TEP") (`todo`, `under review`, `approved`, `done`):
  the Architect's complete guide for reaching an Epic. Makes all architectural decisions: what entities
  and adapters to create, where they live, how they integrate. Stops short of writing the code. Authored
  by an Architect, critiqued by a different Architect, iterated.
- **Task** (`todo`, `under review`, `done`): the Architect's specification, sliced from the Blueprint,
  for the Engineer to execute. Authored by the Architect, carries the technical detail so the Engineer
  makes no architectural decision. Small so the Engineer's and the reviewer's contexts stay small. May
  be rejected by the Engineer when it under-specifies the work.
- **Patch** (`under review`, `approved`, `merged`): the Engineer's delta: the code change fulfilling a
  task, reviewed and merged in dependency order. Authored by an Engineer, critiqued by a different
  Engineer. Its dependency edge (what it merges before or after) lives here, not on the task.
- **Spec delta** (`under review`, `approved`, `merged`): the Architect's delta: a change to the living
  spec that keeps it faithful to the accepted ADRs. Authored by an Architect, critiqued by a different
  Architect, living in the same patch DAG as the code. This is how the spec stays current, and why
  "patch" means a delta of any author-role, not an Engineer's artifact.
- **Fitness function** (`under review`, `approved`, `merged`): an executable check the Architect
  authors and the validation runs, that fails when the code violates a machine-checkable decision (see
  Evidence below). Authored by an Architect, critiqued by a different Architect, merged in the DAG. The
  invariant it guards is "the check matches the decision it enforces."
- **Release report** (`drafted`, `delivered`): the evidence artifact produced before the Owner merges a
  finished Epic: what to look at first, risk-ordered, centred on executed results and fitness-function
  output. It answers, with behavior evidence, correctness, efficiency, concurrency, bugs and
  architecture-soundness, and states what remains unverified and what the reviews did not check. It is
  not prose summaries of the code, and it is not only the product question. Authored by an agent in the
  critical lens (the Engineer's critic, or the Explorer); its exact author is decided in the process
  ADR.

The stacked or accumulated view of patches is **derived, not an artifact**. It is not an aggregate and
has no author: it is a value on the Epic, a DAG of pointers to the patches, recomputed whenever a
pre-review or a merge needs it. Task "done" is likewise derived from its patch being merged.

The inventory, as a table (empty cells are open questions, not settled):

| Artifact | Author (role) | Critic (role) | States | Invariants | Links |
|---|---|---|---|---|---|
| ADR | Owner + Explorer (co-authored) | Owner (sovereign) | proposed, accepted, superseded, rejected | an accepted ADR is never edited, only superseded | supersedes (ADR); spawns backlog items |
| Backlog item | PM | PM | proposed, accepted, rejected, done | the Owner's intent judgement happens here, once | refined-into (Epic or Task) |
| Epic | PM | PM | todo, designed, ready, done | "ready" = requirements decouple the Blueprint | refines (Backlog item); implemented-by (accumulated patch) |
| Blueprint | Architect | Architect | todo, under review, approved, done | makes every architectural decision the tasks need | derives-from (Epic); derives (Tasks) |
| Task | Architect | Architect | todo, under review, done | carries enough detail that the Engineer decides nothing | derives-from (Blueprint); implemented-by (Patch) |
| Patch (code delta) | Engineer | Engineer | under review, approved, merged | the delta is atomic and reviewable as one unit | implements (Task); depends-on (Patch) |
| Spec delta | Architect | Architect | under review, approved, merged | keeps the living spec faithful to the accepted ADRs | implements (ADR); depends-on (Patch or Spec delta) |
| Fitness function | Architect | Architect | under review, approved, merged | the check matches the decision it enforces | implements (ADR or Task); depends-on (Patch) |
| Release report | Engineer (critical) or Explorer | Owner | drafted, delivered | answers correctness, efficiency, concurrency, bugs, architecture with evidence; names unverified | critiques (accumulated patch); precedes merge |

Each Links cell names the target and the verb as the row-artifact *points out*. The same edge reads
once, from its source: a Backlog item is `refined-into` an Epic, and the Epic `refines` the Backlog
item; a Patch `implements` a Task, and the Task is `implemented-by` the Patch. So `refines` and
`derives` and `implements` are one-way and every pair is consistent in both directions.

Reading the table as a link audit: two edges are still unstated and belong to the process ADR, not
here — what `critiques` points at for the Epic and the Blueprint (the critic is a role, but the
artifact's own inbound/outbound links for review are not yet fixed). Everything else links.

The Owner appears as a critic exactly twice, at the two ends of the autonomy boundary: on the **ADR**
(at intent, the sovereign decision) and on the **Release report** (at delivery, "add detail or add
more behavior tests and evidence, then re-draft"). Between those two, the author/critic symmetry runs
without the Owner. The Owner's critique on a Release report is the same typed `request_change` as every
other critique, and it loops back through the process: more tests become a backlog item and a Task and
a Patch, the evidence refreshes, and a new Release report is drafted. It is iterative, not a one-shot
up or down vote.

### Authorship, access, and the transaction log

- **Author** (who edits) and **access** (who reads) are two different relations. A critic never edits
  the artifact it critiques.
- An artifact is a base document plus a **transaction log**: everyone relevant may append typed
  transactions (`request_change(reason, severity)`, `approve`, `reject`, `question`, ...) onto it, and
  the artifact's **state is derived** from the fold of that log. A review is a sequence of typed
  transactions on the artifact, never a sibling `Review<...>` artifact.
- The semantic is append-only; whether the store keeps the full immutable history is a later, separate
  decision, not made here.

### Evidence: fitness functions and the critical lens

An architectural decision, at acceptance, declares its **evidence**: either an executable check (a
fitness function) or a review criterion (for the critical lens). A decision with neither is not
finished.

- A fitness function is an **artifact**: an executable check the Architect authors and the validation
  runs, that fails when the code violates a machine-checkable decision (for example "the domain imports
  no adapter" as an architecture test). It is what keeps architecture from rotting: the check runs on
  every future patch, not just when a critic is around.
- The critical lens judges what a check cannot: taste, naming, a context that feels wrong, a plan that
  does not decouple its tasks enough. Review is for what is not machine-checkable; the fitness function
  is for what is.
- A decision may need both: the fitness function keeps the objective part honest, and the critic checks
  the part a test cannot express.

### The living spec and "landed"

- An **ADR is a delta** over a living model: some ADRs are deltas over the architecture model (a
  bounded context, a data model, values, aggregates), and some are deltas over the process model
  (roles, harnesses, test levels). The word "architecture" covers both the software's model and the
  process's structure; the two delta kinds are a categorization, not two artifact kinds.
- The **living spec** is the projection of those deltas: the current architecture (or process) read as
  one coherent whole, authored by the Architect (or Explorer with the Owner for a context's language),
  updated by deltas, and checked for drift against the code by validation, not by hand.
- Whether an ADR "has landed on code" is **not a state of the ADR**. It is a derived link: the spec
  carries a computed table of `ADR -> the patches that implement it -> whether the spec-vs-code check
  passes`, and "the spec says it implements ADRs 1 through N" is that table, recomputed, never
  hand-maintained. A backlog item "implement ADR N" stays open until that link lands.
- Changing the spec is itself a **delta** in the same patch DAG, not a patch by an Engineer: a
  **code delta** is authored by an Engineer and critiqued by an Engineer, and a **spec delta** is
  authored by an Architect and critiqued by an Architect. "Patch" is the generic word for a delta in
  the DAG, not an Engineer's artifact. The exact choreography of who emits which delta in which order
  is the process ADR.

### Where a decision lives

The line between the decision artifacts is how long the decision binds others:

- An **ADR** is a commitment future Epics must respect (it binds across the product, until superseded).
- A **Blueprint** fixes the interfaces and invariants the Tasks of this one Epic share (it binds across
  the Epic).
- A **Task** holds the reversible, local choices the Engineer owns (it binds only inside the Task).

This is why the Engineer's only refusal is under-specification, never disagreement: a decision made at
the Blueprint or the ADR is not the Engineer's to re-litigate.

### Triage and typed links

- A reviewer never writes a backlog item. A reviewer appends typed notes (`nit`, `suggestion`,
  `request_change`, `approve`, ...) onto the reviewed artifact's log. The **Explorer** (with the Owner,
  or alone for trivially decidable ones) **triages** those notes into: promote to a backlog item (needs
  the Owner), defer, or dismiss. The Owner sees only the promoted ones, batched.
- Artifacts are linked by **typed links**, which is what makes the derived views computable. Each verb
  reads from its source going out, and the reverse is named, never reused backwards:
  - `refines` / `refined-into`: Epic refines Backlog item; Backlog item refined-into Epic or Task.
  - `derives-from` / `derives`: Blueprint derives-from Epic; Blueprint derives Tasks.
  - `implements` / `implemented-by`: Patch implements Task; Task implemented-by Patch; accumulated
    patch implements Epic.
  - `depends-on`: Patch (or Spec delta) -> Patch (or Spec delta), the DAG edge.
  - `critiques`: the critical-lens relationship (an agent critiques an artifact).
  - `guards`: Fitness function -> the decision (ADR) or Task it enforces.
  - `supersedes`: ADR -> ADR.

### Sessions

- A **session** is the context one agent accumulates for one artifact, keyed by `(agent, artifact)`. It
  is not the identity; the agent is. A session is a value owned by an agent.
- Authorial sessions resume; critical sessions never do. This is the producer/critic asymmetry, and the
  critical lens gets its force from it: the critic sees only the artifact and the evidence it is given,
  so it shares no blind spot with the author.
- A **runtime** (or host process) is where sessions live. Several sessions may share one runtime, or a
  session may own a process. The runtime is an implementation detail below this model, decided in the
  harness-policy ADR, not here.

### Patch graph and merge order

- Patches form a dependency DAG. The merge order is the DAG's topological order; the accumulated view is
  derived from it.
- The design does not require the earlier "wave" machinery. What it requires is: a detailed plan (the
  Blueprint) that pre-decides architecture so tasks decouple, a dependency DAG that defines merge order,
  and a review criterion: "does this Blueprint decouple the tasks enough?"

## Consequences

- `Task` stops being the one aggregate. The R&A model splits today's task into what the Architect
  authors (the Task specification) and what the Engineer authors (the Patch), with reviews as the
  critical lens over each.
- The review protocol (rounds, severities, contests, escalation) is a separate, later ADR built on the
  critical lens and the transaction log. The process ADR covers the choreography: which role emits
  which delta in which order, the patch DAG and staggered merge, and cascading rework. Dependencies and
  merge grouping are also a later ADR.
- The physical store (file or folder, how the transaction log is written) and the ubiquitous-language
  table are folded into this document's vocabulary but their storage form is decided separately.
- The current ADRs 0021, 0022 and 0023 are precursors and will be superseded or absorbed when the
  history is consolidated; 0024, 0025 and 0026 are deferred and may be scrapped.
- Open, to be settled later (not blocking this model): whether the author's answer to a critic runs in
  the author's resumed session or a fresh one (leaning resume, here decided by the asymmetry rule);
  the exact list of role+lens model pairs per project; whether critical lenses ever cross roles on
  specific relationships; whether "defer" on a triaged note has a time limit or a re-triage; and the
  **evaluative lens**, observed as the downstream author's input-check (the `finding(down)` refusal),
  but not yet settled as a first-class lens.