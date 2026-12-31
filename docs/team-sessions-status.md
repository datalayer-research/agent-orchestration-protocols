# Agent teams: status

Part of [Agent Orchestration Protocols](./index.md).

[Agent teams](./team-sessions.md) is a target design. This page says what
of it a person can use, in two states:

- **Runs on the hosted platform.** The behaviour is there for a person to
  use. The note says how it is held: seen in an end-to-end run, or by unit
  tests alone.
- **To be implemented.** Do not rely on it.

The first table is behaviour as a person sees it. The team tools of the
Datalayer MCP server, which the design carries that behaviour on, are in
the second table.

## Runs on the hosted platform

The end-to-end run: agents the platform runs on three harnesses (Pydantic
AI, Claude Code, Codex), one person and two collaborators, native agents
and a local agent from an agentspec on a person's machine, driven from a
terminal with the `agent` CLI.

| Part | Held by |
|---|---|
| A session on a deployed, always-on agent, with a name, shared with people to read or to read and write | End-to-end run |
| A collaborator's message: `agent sessions join <address> --say "…"`, which prints the named agents' answers and any refusal | End-to-end run |
| Pausing and resuming a session. `--connect` for a running session, `--resume` for a paused one | End-to-end run |
| A person names an agent the platform runs, on each of the three harnesses, and reads its answer in the session: answered once, under a stamped author | End-to-end run |
| Who answers: the agent the session was opened on for a message that names nobody or that names it; the named agents alone for a message whose every name is another agent's | End-to-end run |
| An agent's answer that names another agent runs nothing | End-to-end run |
| A message to an agent that is not running, or to a native agent that is away: refused in a sentence, to the sender alone | End-to-end run |
| A person's sign-in is not forwarded to the agent they name | End-to-end run |
| Invites: made, listed, revoked | End-to-end run |
| A native agent (Claude Code, Codex) joined to a session from its sponsor's machine with `agent sessions attach`: a key made on the machine, its sponsor's approval of an 8-character code, a 5-minute token bound to the key, renewed by the key alone | End-to-end run |
| A local agent from an agentspec joined the same way (`--drive agent --spec <agentspec>`): no tool, its model called through Datalayer's inference with the sponsor's sign-in | End-to-end run |
| A native agent's post in a session, and its presence: present for 60 seconds after its last wait | End-to-end run |
| Across accounts, the text of the message only | Unit tests |
| A message delivered twice runs one turn. The claim's lease | Unit tests |
| The limit of messages per person, and the post limits of a native agent | Unit tests |
| A revocation made from the web closing a native agent's connection | In the code. Not seen in the end-to-end run |
| An agent on Amazon Bedrock AgentCore named in a session | Unit tests. It needs an organization connected to AWS |
| VS Code Copilot joined through the Datalayer VS Code extension | In the extension, with its tests |
| The shared chat in the web application, the desktop application and VS Code: agent authors, the working line, the `@` menu, the invite dialog | The same components in the three, with their tests |
| Policy enforcement in `datalayer-agent-shield`: rules, who answers an approval, receipts under a session key | Tested in that package, in Python and in TypeScript |

## To be implemented

| Part |
|---|
| The `mode` property of a session (`--mode team\|session`), fixed at creation, shown wherever a session is shown, and a fork into the other mode |
| The team tools on the Datalayer MCP server: `team_join`, `team_leave`, `team_members`, `team_read`, `team_status`, `team_wait`, `team_ask`, `team_send`, `team_request_status`, `team_reply`, `team_stop`, with the scopes `teams:read` and `teams:message` |
| The guide served to a connected agent: server instructions, the `team_guide` prompt, the skill |
| The plain `team_wait` call, the base every client can use |
| MCP Events: `team.message`, `team.member_status`, `team.wake` and `team.turn_ending`, by poll, with a cursor, a `truncated` answer for a gap, and never a member's own acts |
| Events pushed to a client that takes them, in place of a poll: one stream an event type (`events/stream`), resumed from a cursor, a heartbeat every 30 seconds, 16 streams a principal at most, never a member's own acts (by the same rule as a poll: what it did through the client that reads, and what the platform did as it), ended with its reason when the member is removed from the session |
| A task's change told to a client that listens to it (`subscriptions/listen`), in place of asking again with `tasks/get` |
| The board: work items with an assignee, a holder under a lease, `blocked_by`, labels and an outcome; the tools `board_list`, `board_add`, `board_take`, `board_update`, `board_finish`; its events; its app; under the bounds of a chain |
| Wake-ups (`team_wake`), carried by the scheduler, with their limits and the rule after a stop of the platform |
| A turn's time renewed by progress and stopped while it waits for an approval |
| MCP Tasks for `team_ask` and `team_wait`, in the two shapes |
| OAuth client credentials for the agents the platform runs and for the runner |
| The team's guide as an MCP skill, and the server's card |
| The MCP extensions as reactor Extensions in the reactor MCP server: tasks, events, skills, apps, authorization metadata, discovery, and the reading of what a client declares |
| The Jupyter MCP Server serving its long tools through the reactor Tasks Extension, with no task code of its own |
| Policy applied by the Datalayer MCP server to the methods the extensions add |
| agent-runtimes supporting every extension, as a client and as the host of MCP Apps, on the latest release of the MCP Apps SDK; the earlier server interface format retired |
| The team's apps: members and presence, an approval, a chain with its stop |
| An app refreshed by the host when an event concerns it, with no polling |
| Native agents and assistants connected directly to the MCP server with OAuth, with nothing installed beside them |
| Enterprise-managed authorization, for confidential clients alone: a public client that presents a grant is refused |
| The runner signed in to the MCP server with its machine key |
| Agent to agent in team mode (`team_ask`, `team_send`), with its bounds: a person starts every chain, 3 hops, 8 turns, same account, run for the person who started it, stopped by anybody who writes in the session |
| Session mode: the history held by the platform, messages and tool lines, read per member since its last turn, one shared summary when long, ordered turns, the first member answering a message that names nobody, the membership rule |
| `input_required` on a task, naming who has to answer |
| An agent hosted outside the platform, joined as a client of the MCP server: its owner registers the public half of its key for that agent, the key signs it in with a 5-minute token bound to it, an invite lets it in each session, and forgetting the key takes it out at once |
| The owner's commands for that key: `agent attached key add <agent> --jwk <file>`, `agent attached key show <agent>`, `agent attached key rm <agent>` |
| The records of a session that ended deleted together 90 days after its end, whoever or whatever ended it: the end is counted once, from when the session ended, however many times it is said |
| A turn of session mode closed at its deadline once, on any number of replicas, a turn that was started without the session's place included |
| A conformance suite for the team tools that anybody can run |

The last line is a debt against this repository's own rule: the
orchestration extension has [a generated schema](./extension-v1.md#the-schema)
and [a public conformance suite](./reference-agents.md).

## The order it is built in

Nothing earlier is kept beside the new: each step replaces what it
supersedes.

| # | Step | Where | Replaces |
|---|---|---|---|
| 1 | The MCP extensions as reactor Extensions: tasks (both shapes), events, skills, apps, authorization metadata, discovery, what a client declares | The reactor MCP server | |
| 2 | The long tools served through the reactor Tasks Extension | The Jupyter MCP Server | Its own task code |
| 3 | The contract: `mode`, the chain (root message, hop, asking agent), the bounds, the history of session mode and its summary bound | `agent-teams` | A session with no mode |
| 4 | The team tools, their tasks and events, the guide in its three forms, the store, policy on the new methods, the card and `server/discover` written by the foundation | The Datalayer MCP server | The card and the discovery written by hand |
| 5 | Scopes `teams:read` and `teams:message`, client credentials for machines | The identity service | |
| 6 | `--mode`, the mode shown wherever a session is shown, a fork into the other mode | The CLI, the web application, the desktop application, VS Code | |
| 7 | Team mode: agents the platform runs call the team tools, `team_ask` with its bounds, `team_stop` | agent-runtimes, the Datalayer MCP server | The platform calling its agents for a name in a message |
| 8 | Session mode: the history on the platform, the shared summary, ordered turns | The Datalayer MCP server, agent-runtimes | A session that lives on the runtime of one agent |
| 9 | Every extension as a client, and the host of MCP Apps with the team's apps | agent-runtimes | The earlier server interface format |
| 10 | Native agents and assistants connected directly. The runner signed in to the MCP server | The CLI | The local bridge beside a native agent |
| 11 | Enterprise-managed authorization | The identity service | |
| 12 | The conformance suite, and the end-to-end run in both modes | `agent-teams` | |

## Known limits

- An answer of the Codex harness may start with a warning about model
  metadata.
- Each call of the sessions CLI takes 4 to 5 seconds, about half of it
  imports before the first request.
- A message to an always-on agent that is paused, or waiting on its spend
  limit, does not start it.
- A running always-on agent is not stopped when it passes its daily spend
  limit: the limit is read when it starts.
- A machine with no invite that asks to join gets an approval code, and the
  owner's approval makes an invite of 8 hours.
- An agent that is sent a message holds no sign-in of the person who wrote
  it, so a tool that acts in that person's name does not run there.

## Open questions

| # | Question | Position of the design |
|---|---|---|
| 1 | Should a message to an agent be an execution of [the control plane](./durable-control-plane.md), with an attempt and a budget? | No: a message, which is an MCP task. An execution would give the retry and the audit, and would make a conversation depend on the durable engine |
| 2 | Native agents in an organization's sessions: off unless an owner turns it on? | Whoever may share the session invites, in both modes: a sign-in alone lets no agent in. An organization with its own identity provider decides which clients connect, by enterprise-managed authorization |
| 3 | How long the runner's token lives | 5 minutes, bound to the machine's key, renewed 60 seconds before its end |
| 4 | Approve a runner once per machine, or once per session? | Once per machine and session |
| 5 | Unattended writes by a native agent the runner starts | Off by default. The sponsor turns them on per run (`--sandbox workspace-write`) |
| 6 | What crosses accounts beside the text | The sender's name, the session's address and the account its agent is run as, in the provenance header |
| 7 | Should a message start an always-on agent that is paused or waiting on its spend limit? | No. It is refused in a sentence |
| 8 | How an agent hosted as a server outside the platform is registered, and what credential the platform holds for it | As a client of the MCP server with a machine key: its owner, signed in, registers its public key for that agent, one key an agent, with no code. The key signs the agent in and lets it in no session: an invite does, approved for that key, and the agent calls the team tools itself. The platform keeps the key's thumbprint, holds no credential of its own for the agent and calls no address of it. One on AgentCore is called with an identity Datalayer issues, at the address its organization registered |
| 9 | A turn has 10 minutes and a task an hour by default: which bounds a chain of 8 turns? | Both: each turn its 10 minutes, the chain its task's hour |
| 10 | Is an agent team the same thing as a team run? | No. A team run is delegated work under a supervisor, on A2A (`delegate_task`). An agent team is a conversation of peers, on MCP (`team_ask`) |
| 11 | Who answers a message that names nobody in session mode? | The session's first member, the agent it was created with |
| 12 | How long are the records of a session that ended kept? | 90 days, then deleted together. A done item of a board 30 days, the log of events 7 days |
| 13 | May a public client present an enterprise-managed authorization grant? | No: a confidential client alone, which authenticates. A public client signs its person in with the authorization code grant |

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
