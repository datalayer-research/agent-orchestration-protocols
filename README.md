[![Datalayer](https://images.datalayer.io/legacy/datalayer-25.svg)](https://datalayer.ai)

[![Become a Sponsor](https://img.shields.io/static/v1?label=Become%20a%20Sponsor&message=%E2%9D%A4&logo=GitHub&style=flat&color=1ABC9C)](https://github.com/sponsors/datalayer)

# ⚗️ 📡 Agent Orchestration Protocols

Read more on https://datalayer.ai/research/agents/orchestration-protocols.

The documents are in [`docs/`](./docs/index.md), starting from its index.

Two subjects, and which protocol does what:

| Subject | Protocol | Where |
|---|---|---|
| **Agent teams**: several people and several agents working together | **MCP**. Every agent of a team talks to one server, the Datalayer MCP server: its tools are the messages, MCP Tasks carry the long work, MCP's authorization says who an agent acts for | [Agent teams](./docs/team-sessions.md) |
| **Delegation**: one agent hands work to workers hosted as servers | **A2A** (and ACP), with an optional orchestration extension | [The strategy](./docs/strategy.md) |

A2A is used where an agent is a server that is called. For a team it is an
option behind the MCP server, for an agent hosted as a server elsewhere,
and no member of a team sees it.

**Agent teams: people and several agents, on MCP**

- [The design](./docs/team-sessions.md): team mode (separate agents, each
  with its own session, that collaborate by messages) and session mode (one
  shared session), the team tools of the Datalayer MCP server, MCP Tasks,
  how native agents (Claude Code, Codex, VS Code Copilot) connect and sign
  in, agent to agent and its bounds, authors, presence, limits and policy.
- [The reasons](./docs/team-sessions-findings.md): why MCP, what A2A cannot
  say with people in the conversation, credentials, a message as a
  prompt-injection channel, what a session may make a local agent do,
  failure modes and speed.
- [Status](./docs/team-sessions-status.md): what runs on the hosted
  platform, what is to be implemented, the known limits and the open
  questions.

**Delegation: one agent hands work to others, on A2A**

- [The strategy](./docs/strategy.md): why orchestration is modelled apart
  from any transport, why the proposal is an extension to A2A and not
  another protocol, what is out of scope, and what is built.
- [How the gaps were found](./docs/method.md): the conformance scenarios and
  the two-protocol example the gap report is written from.
- [The gaps, and the field each one maps to](./docs/gaps.md): nine things
  A2A and ACP cannot say about delegated work.
- [Fields that no scenario needs](./docs/out-of-scope.md),
  [two things that are not gaps](./docs/not-gaps.md), and
  [what a plain worker still gets](./docs/plain-workers.md).
- [The extension, specified](./docs/extension-v1.md): the normative
  document, with its [JSON Schema](./docs/extension-v1.schema.json): URI,
  negotiation on both protocols, the envelope, every field, and what is
  specified and not on the wire.
- [A durable control plane](./docs/durable-control-plane.md): what makes a
  delegation outlive the process that dispatched it, and where the fifteen
  conformance scenarios are proved.
- [Execution trees](./docs/execution-trees.md): a worker that is itself an
  orchestrator: authority, budgets, reruns, and mixed-protocol children
  under one parent.
- [Reference agents, and a public conformance suite](./docs/reference-agents.md):
  the smallest worker that speaks the extension, and six scenarios anybody
  can run.
- [Interoperability](./docs/interoperability.md): traces against `a2a-sdk`,
  and which A2A version each side speaks.
- [OASF and AGNTCY, evaluated](./docs/oasf-and-agntcy.md): a field-by-field
  mapping read from the schema. Not built.
