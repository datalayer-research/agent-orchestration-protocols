# Team sessions: what is built, and what is open

Part of [Agent Orchestration Protocols](./index.md).

[The design](./team-sessions.md) and [the findings](./team-sessions-findings.md)
describe some things that run and some that are decided and not written.
This page says which is which. Three states, and they are not the same:

- **Built and seen live**: the code and its tests are in the repositories,
  and we saw it work on the live platform.
- **Built, not yet drilled live**: the code and its tests are in the
  repositories, and it has not yet been run end to end on the live platform
  by us. Treat it as a mechanism we believe is right, not one that has
  survived production — the same statement
  [the durable chapter](./durable-control-plane.md#what-is-still-open) makes
  about recovery.
- **Designed, not built**: decided, written down, and not in the code. Do
  not rely on it.

The team logic is in the open-source
[`agent-teams`](https://github.com/datalayer/agent-teams) package
(`agent_teams.mentions`), which imports no runtime; the runtime that hosts
it is [`agent-runtimes`](https://github.com/datalayer/agent-runtimes). The
relay is a service of the Datalayer platform.

## Built and seen live

| Part |
|---|
| A session on a deployed, always-on agent, shared with people at read or write level; what a collaborator may and may not do; a collaborator's post |
| Pausing and resuming a session; reading an ended one |
| Making an invite for a coding agent |

That is all. In particular, no mention relayed to another agent, and no
coding agent attached to a session, has yet been confirmed by us end to end
on the live platform.

## Built, not yet drilled live

A drill covering every row below, with a negative check for every rule, is
written and not yet run.

| Part | Note |
|---|---|
| Mentions spotted in a person's message, handed to the relay in one call, answers posted back under a stamped author | |
| Who may be mentioned, with agents that are not running and coding agents that are not connected listed as such | |
| The A2A route of a mentioned agent, its card, the required extension, `contextId` continuation, `replayed` | |
| The claim as a lease; the turn idempotent on its key | |
| Only somebody who may write in an open session mentions in it | Checked before anything runs |
| Text only across accounts; context only within one account | Decided by the relay |
| No chaining | |
| Listing and revoking invites; an invite ends with its session | |
| A session's name; joining a running session (`--connect`) apart from resuming a paused one (`--resume`) | |
| A limit of mentions per poster | |
| Hosted coding agents (behind the ACP harness) mentioned as cloud agents | One test, with a stand-in harness |
| The bridge as an MCP server with its four tools | |
| The drivers for headless Claude Code and Codex | Read-only unless the sponsor says otherwise |
| The attached agent as an agent of its sponsor; its ledger on the runtime; one mention at a time with a short queue; a rate limit on its posts | |
| Revocation pushed to the runtime holding the session, whoever revoked and from wherever | |
| VS Code Copilot through the editor extension: notification by default, auto-submit opted in | Built in the extension; not yet in a release |
| A machine's own undeployed agents mentioned in a session held on that machine | |
| The shared chat: agent authors, the working line, the `@` menu, the invite dialog | Web, desktop app and VS Code embed the same components |
| The relay's own signing key pair and its published public keys | The base the tokens below are built on |

## Designed, not built

Everything in this table is described in the design and the findings as the
target. None of it should be read as a property of the running system.

| Part | Where it is described |
|---|---|
| The signed mention token as the only credential the A2A route takes | [Findings](./team-sessions-findings.md#do-not-forward-a-persons-bearer-across-accounts) |
| A key of its own for each attached agent; approval by the signed-in sponsor in place of a code carried by hand | Same |
| Key-bound attached tokens with a proof per request; no refresh token | Same |
| Local verification of session tokens by runtimes, with the published keys | Same |
| The socket cut by a timer at the token's expiry; renewal on the open socket | Same |
| Revocation pushed for *every* cause (a key removed, a suspended account, a policy turned off) | Same |
| The trust mark as structure; the fence with a random boundary; names cleaned | [Findings](./team-sessions-findings.md#a-mention-is-a-prompt-injection-channel) |
| The levels (answer, write, shell and network) enforced by the bridge and the driver | [Findings](./team-sessions-findings.md#what-a-session-may-make-a-local-coding-agent-do) |
| The setting by which an organization allows coding agents in its sessions, per client | Same |
| The session-start hook, and the "blocked, waiting for a person" state | [Findings](./team-sessions-findings.md#the-two-ideas-worth-taking) |
| A full audit of every step: asked, approved, issued, renewed, revoked and why, pushed or not reached, relayed across accounts | |
| A heartbeat on the two long streams | [Findings](./team-sessions-findings.md#where-a2a-falls-short-for-a-session-with-people-in-it) |
| A replay that returns the answer already held, and one retry by the session's runtime | Same |
| An answer left waiting when its session paused meanwhile | |
| The answer streamed as it is written | |
| Agents on Amazon Bedrock AgentCore, and any outside A2A agent, mentioned | [Design](./team-sessions.md#engines) |
| A local agent (not a coding agent) driven into a cloud session | Same |
| A remote session MCP server, for clients with no local process | [Design](./team-sessions.md#the-other-options-and-why-not) |
| A mention tracked as an orchestration execution | Below |
| A JSON Schema for the extension, and a conformance driver anybody can run | Below |

The last line is a debt against this repository's own rule. The
orchestration extension has [a generated schema](./extension-v1.md#the-schema)
and [a public conformance suite](./reference-agents.md). The team extension
has neither yet: it is specified by one module and that module's tests. Until
it has both, [the design page](./team-sessions.md#what-the-extension-carries)
is a description, not a normative document.

## Open questions

Each has a position the design assumes; none is settled by running code.

| # | Question | Position assumed |
|---|---|---|
| 1 | Should a mention be an execution of [the control plane](./durable-control-plane.md), with an attempt and a budget, or stay a message? | Stay a message for now. It would give the lease, the retry and the audit for free, and it would make a conversation depend on the durable engine |
| 2 | Coding agents in an organization's sessions: off unless an owner turns it on? | Off for agents run as an organization, turned on per client; allowed for a person's own agents |
| 3 | How long an attached token lives | Minutes. It is the worst case for a revocation that could not be pushed |
| 4 | Who may mention an attached agent by default | Anybody who may write in the session, for text answers; the sponsor only, for anything beyond text |
| 5 | Approve an attached agent once per machine, or once per session? | Once per session. Once per machine lets an agent that was talked into it join any session its sponsor is invited to |
| 6 | Unattended writes at all? | Only for the sponsor's own mentions, in a session whose agent is run as the sponsor's own account. Shell and network never |
| 7 | A mentioned agent holds no sign-in of the poster, so tools acting in the poster's name stop there | Accept it, and say it in the refusal |
| 8 | The same session-bound token for *people* who post in another account's session | Decide once the attached-agent machinery exists |
| 9 | What crosses accounts beside the text: the poster's name, the session's address, the name of the account its agent is run as | The poster's name, yes. The other two are undecided |
| 10 | When a message names only other agents, does the session's own agent stay silent? | Open |
| 11 | Should a mention start an always-on agent that is paused or waiting on its spending limit? | Open. Today it is refused in a sentence |
| 12 | How an outside A2A agent is registered and what credential the relay holds for it | Open. It is what the AgentCore row waits on |
| 13 | Does the team extension belong beside the orchestration extension as a second document, or inside it? | Beside it: a conversation is not an execution. A shared envelope key would still make both easier to strip |

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
