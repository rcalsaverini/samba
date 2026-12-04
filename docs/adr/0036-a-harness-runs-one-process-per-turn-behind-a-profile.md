---
status: proposed
date: 2026-12-02
supersedes: []
---

# 0036: A harness runs one process per turn, behind a request that names a profile

## Context

ADR 0030 set the harness policy (Claude and DeepSeek Harness first, Hermes after fact-finding) and
left three things open: whether a runtime lives for one turn or longer, whether runtimes are pooled
or owned by a worker, and what to do with a harness that reports no cost or no denials.

Claude runs as one process per turn and resumes a session by its id (ADR 0006). DSH is a long-lived
JSON-RPC runtime over stdio: it has no cancel for one session, a prompt returns a receipt and not a
result, and the client watches for the idle boundary itself. It has no budget cap, only a cap on
output tokens. It does persist sessions and has `session/resume`.

The Owner first thought of a pool, or of keeping an agent alive to hand it more work. The design
then moved: the key of a context is (agent, artifact), and a critic is always fresh (ADR 0027).

The seam is not neutral yet, against ADR 0019. The domain holds tool rules in Claude's syntax
(`ToolAccess`, `DEFAULT_ALLOW`, `EXPLORE_ALLOW`), the request carries `max_budget_usd` and a `plan`
or `work` kind, and the report assumes a cost and a list of denials always exist.

## Decision

For every harness a turn is one runtime process: started, given one prompt on a new or a resumed
session, watched until it is idle, and shut down; and the request names a profile instead of
carrying a harness's words.

### The lifecycle

- The port keeps its shape: `AgentRunner.run(request) -> AgentReport` and `ready()`. There is no
  open or close and no pool. How long a runtime lives is inside the adapter.
- Claude: as today. DSH: start the runtime, `initialize`, resume the session or open one, send the
  query, wait for idle, read what it reports, `shutdown`. Cancelling a turn is killing the process
  group. The stall and turn timeouts stay in the adapter.
- Why one process per turn: the continuity of a context comes from resuming the session, not from
  a live process, and half of the turns are critics that start fresh anyway. A process per turn
  gives cancellation, isolation, an environment per turn (which carries the turn's identity, ADR
  0035) and recovery after a crash, for nothing. One lifecycle for every harness keeps the use
  cases ignorant of all of them.
- The cost is a start-up per turn. If it is measured to matter for a harness, that adapter may keep
  a runtime alive between the turns of one session, without changing the port. A pool shared by
  several sessions is not planned: it would break the identity of a turn.
- **To verify before the DSH adapter is written**, and to pin in a fake and in the spec as ADR 0006
  did for Claude: that a session persisted by one runtime process can be resumed by another; that
  the idle boundary is reliable; what usage DSH reports; how its approval requests map to a tool
  policy. If resuming across processes does not hold, the DSH adapter keeps one runtime per session
  alive, and the port still does not change.

### The request and the report

- **The request** carries: the profile name (`<role>.<lens>`), the prompt and the system prompt, an
  opaque session reference with a resume flag, the workspace, a log name, and the identity of the
  turn. It carries no tool list, no dollar budget and no `plan` or `work` kind.
- **The report** carries: a summary, the session reference to store, a failure if there was one,
  whether the session was missing, and the cost, the tokens and the denials as optional values.
  Absent means the harness does not report it. An adapter never makes a number up.
- **The caps are Samba's own**: turns per artifact, attempts, seconds per turn, and cost where it
  is reported. A harness that reports no cost or no denials is admitted, with the gap declared: at
  startup Samba warns that the cost cap cannot be enforced for the profiles on it, and the turn cap
  is their bound.

### Profiles

- A profile is what the pair (role, lens) selects: a harness, a model, tool rules and caps. This is
  the Owner's "the model is decided by role plus lens", widened to the harness.
- `WORKFLOW.md` has a section per harness, with that adapter's own settings (today's `claude:`
  keys), and a `profiles:` map:

  ```yaml
  harnesses:
    claude: { command: claude }
    dsh: { command: dsh }
  profiles:
    default:            { harness: claude, model: sonnet }
    engineer.authorial: { harness: dsh, model: deepseek-flash }
    engineer.critical:  { harness: claude, model: opus }
  ```

- A profile's tool rules are written in the syntax of its harness and go to that adapter untouched.
  They never enter the domain. The defaults for each (role, lens) live with each adapter: a critic
  is read-only, an author of a delta may write and commit, and each slot gets the Samba commands it
  may run (ADR 0035).
- A pair with no profile uses `default`. A profile that names an unknown harness is a config error.
- `samba explore` uses the profile `explorer.authorial`. Only Claude has an interactive adapter in
  this version, so that profile must name it.

### The bar for a harness

ADR 0030 asks for a session with resume, an observable turn boundary and honest cost and denial
reporting. A fourth item is added: the agent can run a shell command in its workspace under a tool
policy, because that is how it acts on the process (ADR 0035). Hermes is measured against the four
when its fact-finding is done.

## Consequences

- The domain loses `ToolAccess` and the default allow lists; they move next to the Claude adapter.
  `tests/checks/test_architecture.py` extends its list of harness words to the new adapter.
- Adding a harness is an adapter, its settings, a loader entry and a fake of its wire. No use case
  changes.
- Totals of cost are partial when some profiles run on a harness that reports none, and the board
  says so.
- A turn on DSH is bounded inside by the token cap and outside by Samba's timeout, not by money.
- ADR 0006 stands: Samba drives the program the user installed, as a process, not an SDK. DSH is
  driven the same way, over stdio.
- The `claude:` and `planning:` sections of `WORKFLOW.md` are replaced by `harnesses:` and
  `profiles:` when the task flow is removed (ADR 0037).
- Proposed here without the Owner having said it: one process per turn for DSH too; no pool; the
  optional cost and denials and the warning instead of a refusal; the shape of the config; tool
  rules in each harness's own syntax instead of a neutral permission language; the fourth item of
  the bar; `samba explore` on Claude only.
