# Agent Orchestration Protocols

Two subjects, over the protocols agents speak (MCP, A2A, ACP):

| Subject | Protocol | What the pages say |
|---|---|---|
| **Agent teams.** Several people and several agents work together in a session | **MCP.** Every agent of a team talks to one server, the Datalayer MCP server: its tools are the messages, MCP Tasks carry the long work, MCP's authorization says who an agent acts for | [The target design](./team-sessions.md), its reasons and its status |
| **Delegation.** One agent hands work to workers hosted as servers | **A2A** and ACP, with an optional extension | What A2A and ACP cannot say about that work, and the extension that says it |

A2A is used where an agent is a server that is called. For a team it is an
option behind the MCP server, for an agent hosted as a server elsewhere,
and no member of a team sees it.

The delegation pages are written from code that runs and from its tests,
not from a reading of the specifications. The agent teams pages are a
target design, and [their status](./team-sessions-status.md) says what
runs. The code is in four open-source packages:

| Package | Version the delegation pages describe | What it holds |
|---|---|---|
| [`agent-runtimes`](https://github.com/datalayer/agent-runtimes) | 1.14.30 | The runtime, the `agent` CLI, the orchestration adapters and their conformance scenarios |
| [`agent-teams`](https://github.com/datalayer/agent-teams) | 1.1.18 | Team runs, the reference worker, and the contract of agent teams (the modes, the chain, the bounds) |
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

## Agent teams

Several people and several agents work together in one session, in one of
two modes. Every agent speaks MCP to the Datalayer MCP server.

1. [The design](./team-sessions.md): team mode (separate agents, each with
   its own session, that collaborate by messages) and session mode (one
   shared session every member reads whole, one turn at a time), who takes
   part, the team tools, MCP Tasks, how native agents (Claude Code, Codex,
   VS Code Copilot) and assistants connect and sign in, enterprise-managed
   authorization, agent to agent and its bounds, stamped authors, presence
   and limits, where policy is enforced, where A2A is an option, and a
   table beside MCP, A2A, ACP and the orchestration extension.
2. [The reasons](./team-sessions-findings.md): why the members of a team
   are served by MCP, what A2A cannot say with people in the conversation,
   why a person's sign-in is never forwarded, a message as a
   prompt-injection channel, what a session may make a local agent do,
   failure modes and speed.
3. [Status](./team-sessions-status.md): what runs on the hosted platform,
   what is to be implemented, the known limits and the open questions.

## Not written

**What orchestration costs**: acceptance latency, time to first worker
event, context bytes referenced against copied, and the tokens
orchestration itself adds. Not measured.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
