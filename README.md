[![Datalayer](https://images.datalayer.io/legacy/datalayer-25.svg)](https://datalayer.ai)

[![Become a Sponsor](https://img.shields.io/static/v1?label=Become%20a%20Sponsor&message=%E2%9D%A4&logo=GitHub&style=flat&color=1ABC9C)](https://github.com/sponsors/datalayer)

# ⚗️ 📡 Agent Orchestration Protocols

Read more on https://datalayer.ai/research/agents/orchestration-protocols.

The documents are in [`docs/`](./docs/index.md), starting from its index.
Each page states what exists and what is known now.

**Delegation: one agent hands work to others**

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

**Team Sessions: people and several agents in one session**

- [The design](./docs/team-sessions.md): one session where people name
  agents with `@`: a small A2A extension, a relay, a signed token per
  mention, native agents (Claude Code, Codex, VS Code Copilot) attached
  from a person's machine, and where policy is enforced.
- [Findings](./docs/team-sessions-findings.md): where A2A fits and falls
  short with people in the session, credentials, prompt injection, observed
  behaviour and measured cost.
- [Two modes](./docs/team-modes.md): the target design. Team mode
  (separate agents that collaborate by messages) and session mode (one
  shared session), on one MCP server, with MCP Tasks and MCP's
  authorization.
- [Status](./docs/team-sessions-status.md): what works on the hosted
  platform, what is implemented and not yet deployed, what is not built,
  the known limits and the open questions.
