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

The versions: `agent-runtimes` 1.14.30, `agent-teams` 1.1.17,
`datalayer-agent-shield` 0.2.43, `fasta2a` 2.1.5.

The end-to-end run: cloud agents on three harnesses (Pydantic AI, Claude
Code, Codex), one person and two collaborators, native agents and a local
agent from an agentspec attached from a person's machine, driven from a
terminal with the `agent` CLI.

## Works on the hosted platform

| Part |
|---|
| A session on a deployed, always-on agent, with a name, shared with people to read or to read and write |
| A collaborator's post: `agent sessions join <address> --say "…"`, which prints the mentioned agents' answers and any refusal |
| Pausing and resuming a session. `--connect` for a running session, `--resume` for a paused one |
| A mention of a cloud agent on each of the three harnesses: handed to the relay, sent over A2A with a mention token, answered once, posted back under a stamped author |
| Who answers: the session's own agent for a message that names nobody or that names it, alone or with others; the named agents alone for a message whose every name is another agent's |
| No chaining: an agent's own post runs no agent, and an attached agent's post is not relayed |
| A mention of an agent that is not running, or of an attached agent that is away: refused with a notice visible only to the poster |
| Invites: made, listed, revoked. A native agent attached with its bridge (`agent sessions attach`), reading the whole session |
| The join by machine key: an Ed25519 key per client on the machine, the sponsor's approval of an 8-character code, a 5-minute token bound to the key, renewed by the key alone. No code carried by hand |
| A local agent from an agentspec attached to a session (`--drive agent --spec <agentspec>`, and `--target agentcore`): no tool, its model called through Datalayer's inference with the sponsor's sign-in |
| An attached agent's post into a deployed agent's session |
| A mention of an always-on agent that is not running: refused in a sentence, never a gateway's status |
| Presence of an attached agent: present for 60 seconds after its last wait |
| `--prompt` on a deployed agent's session: refused, naming `agent sessions join <address> --say "…"` |

## Implemented, not yet deployed

Nothing: what is released is rolled out.

## Implemented, not covered by the end-to-end run

| Part | Note |
|---|---|
| A mention across accounts: the text only, no context of the session | Untested end to end. Decided by the relay, held by unit tests |
| The mention replayed with the same id (`replayed`, `known`), and the claim's lease | Unit tests |
| The limit of mentions per poster, and the post limits of an attached agent | Unit tests |
| A revocation made from the web closing an attached agent's connection | Not reachable from a terminal |
| VS Code Copilot through the Datalayer VS Code extension: attach command, a notification per mention | In the extension. Copilot with the bridge in `.vscode/mcp.json` needs no extension |
| The shared chat in the web application, the desktop application and VS Code: agent authors, the working line, the `@` menu, the invite dialog | The same components in the three |
| An agent deployed on Amazon Bedrock AgentCore mentioned in a session (the contract's `a2a` reach, `agent agentcore seat`) | Unit tests. Not run end to end: it needs an organization connected to AWS |
| An ended shared session staying readable by its collaborators | Deployed, not seen in the run |
| Policy enforcement in `datalayer-agent-shield`: who answers an approval, the 30-second hold of the authorizer's answers, the bound per agent, receipts under a session key | Tested in that package, in Python and in TypeScript |

## Not built

| Part |
|---|
| An A2A agent outside the platform, registered by hand, mentioned in a session |
| [The two modes](./team-modes.md) of a session: team mode and session mode, and the `mode` property |
| The team tools on the Datalayer MCP server (`team_members`, `team_ask`, `team_send`, `team_wait`, `team_read`, `team_reply`, `team_status`), with MCP Tasks |
| An agent asking another agent (`team_ask`), bounded to 3 hops and 8 turns a person's message, same account |
| An assistant with no local process connected to the MCP server with OAuth, and enterprise-managed authorization |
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
- A running always-on agent is not stopped when it passes its daily spend
  limit: the limit is read when it starts.
- A machine with no invite that asks to join gets an approval code, and the
  owner's approval makes an invite of 8 hours.
- A mentioned agent holds no sign-in of the poster, so a tool that acts in
  the poster's name does not run there.

## Open questions

| # | Question | Position the code takes |
|---|---|---|
| 1 | Should a mention be an execution of [the control plane](./durable-control-plane.md), with an attempt and a budget, or stay a message? | A message. An execution would give the lease, the retry and the audit, and would make a conversation depend on the durable engine |
| 2 | Native agents in an organization's sessions: off unless an owner turns it on? | No setting. Whoever may share the session invites |
| 3 | How long an attached token lives | 5 minutes, bound to the machine's key, renewed 60 seconds before its end |
| 4 | Approve an attached agent once per machine, or once per session? | Once per machine and session: an invite is for one session, and a machine approved for it attaches again with no approval |
| 5 | Unattended writes by a driven native agent | Off by default. The sponsor turns them on per run (`--sandbox workspace-write`) |
| 6 | What crosses accounts beside the text | The poster's name, the session's address and the account its agent is run as, in the quote's header |
| 7 | Should a mention start an always-on agent that is paused or waiting on its spend limit? | No. It is refused in a sentence |
| 8 | How an outside A2A agent is registered, and what credential the relay holds for it | Open for an agent outside the platform. One on AgentCore is called with an identity Datalayer issues, at the address its organization registered |
| 9 | Does the agent teams extension belong beside the orchestration extension, or inside it? | Beside it: a conversation is not an execution |

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
