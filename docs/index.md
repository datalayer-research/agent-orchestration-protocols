# Agent Orchestration Protocols

Two subjects, over the protocols agents already speak (A2A, ACP, MCP):

- **Delegation.** One agent hands work to other agents. What A2A and ACP
  cannot say about that work, and the optional extension that says it.
- **Team Sessions.** People and several agents talk in one session, and a
  person names an agent with `@`.

Every page is written from code that runs and from its tests, not from a
reading of the specifications. Each page states what exists and what is
known now. The code is in four open-source packages:

| Package | Version these pages describe | What it holds |
|---|---|---|
| [`agent-runtimes`](https://github.com/datalayer/agent-runtimes) | 1.14.28 | The runtime, the `agent` CLI, the orchestration adapters and their conformance scenarios |
| [`agent-teams`](https://github.com/datalayer/agent-teams) | 1.1.14 | Team runs, the reference worker, and the team session logic (`agent_teams.mentions`) |
| [`datalayer-agent-shield`](https://github.com/datalayer/agent-shield) | 0.2.43 | Policy enforcement: rules, approvals, signed receipts |
| [`fasta2a`](https://github.com/datalayer/fasta2a) | 2.1.5 | The A2A server: extensions negotiation, optional gRPC serving |

## Delegation

### The strategy

[Why this shape](./strategy.md): four claims (orchestration is not a
transport; use the protocols that exist; the platform is authoritative, not
the session; reference context, do not copy it), what is out of scope, why
the proposal is an extension and not a protocol, and what is built.

### What A2A and ACP cannot express

One parent agent delegates the analysis of a notebook to an A2A worker and
to an ACP worker over one code path. Fifteen orchestration scenarios run
against both. Each gap they show maps to one extension field.

1. [How the gaps were found](./method.md): the scenarios, the two-protocol
   example, and the rule the report is written to.
2. [The gaps, and the field each one maps to](./gaps.md): nine gaps, where
   each shows, and the scenario that needs its field.
3. [Fields that no scenario needs](./out-of-scope.md): pause of a worker in
   mid-turn, trace propagation, and worker release.
4. [Two things that look like gaps and are not](./not-gaps.md): `collect`
   and ACP `loadSession`.
5. [What a plain worker still gets](./plain-workers.md): the reduction for
   a worker that implements no extension field is reported, not hidden.

### The extension, specified

[The normative document](./extension-v1.md): the URI, how it is negotiated
on A2A and on ACP, the one-key envelope, the fields each side sends, the one
method, and the fields that are specified and not on the wire. Optional
throughout: a worker that implements none of it still runs.

### A durable control plane

[The shape](./durable-control-plane.md) that makes a delegation outlive the
process that dispatched it: dispatch inside the durable worker, an unseen
ending recorded as unknown, one run per attempt, and where the fifteen
scenarios are proved.

### Execution trees

[A worker that is an orchestrator](./execution-trees.md): children are
requested and not taken, authority is split between the identity service
and the control plane, two budgets, a retry is a rerun, and a team is a
tree.

### Reference agents, and a public conformance suite

[The worker, and the tests](./reference-agents.md): the smallest thing that
speaks the extension, with no model and no Datalayer control plane, driven
over ASGI HTTP by hand-built JSON-RPC requests. Six scenarios, runnable by
anyone against their own worker.

### Interoperability

[Traces](./interoperability.md) of an `a2a-sdk` client against the
reference worker, and of Datalayer's dispatch against a worker built on
`a2a-sdk` alone. The reference worker's `fasta2a` serves A2A 1.0 shapes and
`a2a-sdk` 0.3.26 reads A2A 0.3 shapes, so that client cannot read the card
or the first result. The other direction completes.

### OASF and AGNTCY, evaluated

[The mapping](./oasf-and-agntcy.md), read from the schema: four of eleven
`Record` fields match the descriptor exactly, `locators` is a download
pointer and not where an endpoint goes, `modules` is the extension point
for the endpoint and the capability vocabulary, and seven descriptor fields
have no OASF home. Not built.

## Team Sessions

One session where people and several agents talk. A person names an agent
with `@`, and the agent answers there for everybody to read.

1. [The design](./team-sessions.md): a second, small A2A extension, the
   relay, the signed token a mention is sent with, who each participant is,
   the rules (text only across accounts, no chaining, policy follows the
   account an agent is run as), how native agents (Claude Code, Codex, VS
   Code Copilot) attach, presence and post limits, where policy is
   enforced, what each engine can do, and a table beside A2A, ACP, MCP and
   the orchestration extension.
2. [Findings](./team-sessions-findings.md): where A2A fits a session with
   people in it and where it falls short, why a person's sign-in is never
   forwarded, a mention as a prompt-injection channel, what a session may
   make a local agent do, failure modes, observed behaviour and measured
   cost.
3. [Two modes](./team-modes.md): the target design. Team mode (separate
   agents, each with its own session, that collaborate by messages) and
   session mode (one shared session). One MCP server serves the team
   tools, native agents reach it through a local connector, long work
   rides on MCP Tasks, and MCP's authorization says who an agent acts for.
4. [Status](./team-sessions-status.md): what works on the hosted platform,
   what is implemented and not yet deployed, what is not built, the known
   limits and the open questions.

## Not written

**What orchestration costs**: acceptance latency, time to first worker
event, context bytes referenced against copied, and the tokens
orchestration itself adds. Not measured.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
