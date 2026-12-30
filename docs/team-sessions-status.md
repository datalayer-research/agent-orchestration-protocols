# Team Sessions: status

Part of [Agent Orchestration Protocols](./index.md).

What exists of [Team Sessions](./team-sessions.md), in four states:

- **Works on the hosted platform**: released, deployed, and seen working in
  an end-to-end run.
- **Implemented, not yet deployed**: released in the packages, not rolled
  out to the hosted platform.
- **Implemented, not covered by the end-to-end run**: in the code with its
  tests. Treat it as a mechanism believed right, not one seen working on the
  hosted platform.
- **Not built.** Do not rely on it.

The versions: `agent-runtimes` 1.14.28, `agent-teams` 1.1.14,
`datalayer-agent-shield` 0.2.43, `fasta2a` 2.1.5.

The end-to-end run: cloud agents on three harnesses (Pydantic AI, Claude
Code, Codex), one person and two collaborators, and native agents attached
from a person's machine, driven from a terminal with the `agent` CLI.

## Works on the hosted platform

| Part |
|---|
| A session on a deployed, always-on agent, with a name, shared with people to read or to read and write |
| A collaborator's post: `agent sessions join <address> --say "…"`, which prints the mentioned agents' answers and any refusal |
| Pausing and resuming a session. `--connect` for a running session, `--resume` for a paused one |
| A mention of a cloud agent on each of the three harnesses: handed to the relay, sent over A2A with a mention token, answered once, posted back under a stamped author |
| The session's own agent answering every message |
| No chaining: an agent's own post runs no agent, and an attached agent's post is not relayed |
| A mention of an agent that is not running, or of an attached agent that is away: refused with a notice visible only to the poster |
| Invites: made, listed, revoked. A native agent attached with its bridge (`agent sessions attach`), reading the whole session |
| Presence of an attached agent: present for 60 seconds after its last wait |
| `--prompt` on a deployed agent's session: refused, naming `agent sessions join <address> --say "…"` |

## Implemented, not yet deployed

- An attached agent's post into a deployed agent's session.
- An ended shared session staying readable by its collaborators.
- A relaunch, with addresses, of a running always-on agent.

## Implemented, not covered by the end-to-end run

| Part | Note |
|---|---|
| A mention across accounts: the text only, no context of the session | Untested end to end. Decided by the relay, held by unit tests |
| The mention replayed with the same id (`replayed`, `known`), and the claim's lease | Unit tests |
| The limit of mentions per poster, and the post limits of an attached agent | Unit tests |
| A revocation made from the web closing an attached agent's connection | Not reachable from a terminal |
| VS Code Copilot through the Datalayer VS Code extension: attach command, a notification per mention | In the extension. Copilot with the bridge in `.vscode/mcp.json` needs no extension |
| The shared chat in the web application, the desktop application and VS Code: agent authors, the working line, the `@` menu, the invite dialog | The same components in the three |
| Key-bound attached tokens, proofs of possession and the revocation notice ([the library](./team-sessions.md#key-bound-tokens-and-proofs)) | Implemented and tested in `agent-teams`. The join flow does not use them: it uses a one-time code and the sponsor's sign-in |
| Policy enforcement in `datalayer-agent-shield`: who answers an approval, the 30-second hold of the authorizer's answers, the bound per agent, receipts under a session key | Tested in that package, in Python and in TypeScript |

## Not built

| Part |
|---|
| An agent deployed on Amazon Bedrock AgentCore as a member of a session |
| A local agent on a Datalayer runtime, never deployed, as a member of a session |
| A local agent on an AgentCore-shaped server as a member of a session |
| Any outside A2A agent mentioned (the contract's `a2a` reach) |
| A join by machine key and sponsor approval, with no code carried by hand |
| A remote session MCP server, for clients with no local process |
| A heartbeat on the two long streams |
| A replay that returns the answer already held |
| The answer streamed as it is written |
| A "blocked, waiting for its sponsor" state for an attached agent stopped on a permission prompt |
| A setting by which an organization allows native agents in its sessions, per client |
| A mention tracked as an orchestration execution |
| A JSON Schema for the agent teams extension, and a conformance suite anybody can run |

The last line is a debt against this repository's own rule. The
orchestration extension has [a generated schema](./extension-v1.md#the-schema)
and [a public conformance suite](./reference-agents.md). The agent teams
extension has neither: it is specified by one module
(`agent_teams.mentions.contract`) and that module's tests.

## Known limits

- An answer of the Codex harness may start with a warning about model
  metadata.
- A session opened by a mention (*Mentioned in …*) is not listed by the
  sessions list.
- Each call of the sessions CLI takes 4 to 5 seconds, about half of it
  imports before the first request.
- When the stream to the session breaks after a mentioned agent answered,
  the answer reaches nobody.
- A mention of an always-on agent that is paused, or waiting on its spend
  limit, does not start it.
- A mentioned agent holds no sign-in of the poster, so a tool that acts in
  the poster's name does not run there.

## Open questions

| # | Question | Position the code takes |
|---|---|---|
| 1 | Should a mention be an execution of [the control plane](./durable-control-plane.md), with an attempt and a budget, or stay a message? | A message. An execution would give the lease, the retry and the audit, and would make a conversation depend on the durable engine |
| 2 | Native agents in an organization's sessions: off unless an owner turns it on? | No setting. Whoever may share the session invites |
| 3 | How long an attached token lives | 15 minutes with the code flow. 5 minutes for the key-bound token |
| 4 | Approve an attached agent once per machine, or once per session? | Once per session: an invite is for one session |
| 5 | Unattended writes by a driven native agent | Off by default. The sponsor turns them on per run (`--sandbox workspace-write`) |
| 6 | What crosses accounts beside the text | The poster's name, the session's address and the account its agent is run as, in the quote's header |
| 7 | Should a mention start an always-on agent that is paused or waiting on its spend limit? | No. It is refused in a sentence |
| 8 | How an outside A2A agent is registered, and what credential the relay holds for it | Open. The AgentCore row waits on it |
| 9 | Does the agent teams extension belong beside the orchestration extension, or inside it? | Beside it: a conversation is not an execution |

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
