---
status: proposed
date: 2026-11-28
supersedes: []
---

# 0030: Adopt R&A before adding harnesses, and the harness policy

## Scope

This ADR decides two things: (1) that Samba adopts the Roles and Artifacts model (ADRs 0027 to 0029)
before it adds any agent backend beyond Claude, and (2) the policy for which harnesses Samba supports
and what a harness must be, to be adoptable. It does not decide the implementation of any harness; the
one-shot-versus-persistent runtime question is ADR 0036.

## Context

Samba today runs one agent, the `claude` CLI, one-shot per turn (ADR 0006). The Owner wants to run
more agent backends because what limits his work is access to models, not the tooling around them.
DeepSeek Harness (DSH) is the first candidate, and Hermes (Nous Research's agent) is named for later.

There are two paths, and the order matters:

1. Build one more agent adapter now (the `claude_cli.py` pattern), or
2. Build the R&A model first, so a harness is one more *runtime* below the Session model.

The second is correct, because the first would bake Claude's one-shot, per-turn process shape into
Samba a second time, for a harness (DSH) that does not share it.

## Decision

### Adopt R&A before adding harnesses

Samba implements the R&A model (ADRs 0027, 0028, 0029) as the shape work flows through, and treats a
harness as a **runtime below the Session model**: where sessions live, not what the process is. This is
already the position of ADR 0027 (Sessions: "a runtime is an implementation detail below this model").
The order is: model, then process (done), then harness, then store.

This matters because the harness and the process are independent axes. A new harness must not change
the roles, the artifacts, the transactions or the routing; it must only change *where and how a session
runs*. If a harness cannot be made to fit that, the harness is dropped or wrapped, not the process
rewritten.

### The harness policy

- Support as many harnesses as Samba can, but in v1 the supported set is **Claude** (historical, the one
  already working) and **DeepSeek Harness** (the first new one), because what limits the work is access
  to models. Hermes is named but not scoped; it is admitted only after a fact-finding pass on its
  headless surface.
- A harness is adoptable when it can be driven as a **runtime** that provides, for each `(agent,
  artifact)` session:
  1. a **session with resume** (the same context can be revisited across turns, matching ADR 0027's
     author-resumes / critic-fresh rule);
  2. an observable **turn boundary** (when a turn is done and its result readable);
  3. some **cost and denial reporting** (to feed `AgentReport.cost_usd` and `denials`, even if coarse or
     absent, in which case the adapter reports absent rather than fabricating).
- A harness that cannot provide these is not admitted as a first-class backend; it may be wrapped
  behind `AgentRunner` only if the wrap can be made honest (the adapter reports what the harness
  cannot, instead of pretending).

### What this means for DSH, specifically

DSH is a long-lived JSON-RPC runtime over stdio: `initialize`, `session/query`, `session/prompt`,
`session/resume`, `session/wait`, `shutdown`, with streamed `session.event` / `session.status` /
`session.query.completed`, and server-to-client `approval/request` and `user-question/ask`. Three
facts differ from Claude and are not evaded here:

- **No per-session cancel and no per-prompt result.** A turn is abandoned by closing the runtime, and a
  prompt receipt is not a result; the client observes the idle boundary itself. This is the one-shot
  versus persistent-runtime question, decided in ADR 0036.
- **No structured-output schema (no `--json-schema`).** Samba cannot ask DSH for a structured outcome
  (done / blocked / continue) the way it asks Claude. Parsing it from the final response text would be
  a weaker contract. ADR 0035 removes the need: an agent acts through Samba commands, so no harness
  has to return a structured result.
- **No budget cap (`--max-budget-usd`).** Only a token output cap; cost reporting depends on what the
  runtime surfaces, and may be absent. ADR 0036 says what Samba does then.

These facts make DSH a runtime of its own *below* the `AgentRunner`, not a copy of `claude_cli.py`:
its adapter holds a JSON-RPC conversation where Claude's reads one stream. That is the point of doing
R&A first: the process does not change, the harness adapter does.

## Consequences

- The R&A model is the gate for all future backend work; no new harness is built before the model is in
  place (its design is accepted in ADRs 0027 to 0029; ADR 0037 says where the first new harness comes
  in the build).
- Adding a harness becomes: a runtime adapter under the `AgentRunner`, a settings type, a loader entry,
  and a fake for the wire. Nothing in the domain, the use cases or the process changes.
- The implementation of DSH was blocked on the one-shot versus persistent-runtime decision, not on
  more modeling. That decision is its own ADR (0036), because it is about the `AgentRunner` lifecycle,
  not the harness policy.
- Decided in ADR 0036: the one-shot versus persistent-runtime choice, the pool versus
  one-runtime-per-worker question, and how a harness that reports no cost or no denials is admitted.
  Still open: the Hermes surface.
- Supersedes nothing, but tightens ADR 0022's old "which non-Claude models are allowed" into a full
  harness policy.
