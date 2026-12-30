# Team sessions over A2A

Part of [Agent Orchestration Protocols](./index.md).

The rest of this repository is about one agent handing work to others. This
chapter is about a different shape: **one session where people and several
agents talk**. A person writes `@name` in a message, the agent named answers
in the same session, and everybody the session is shared with reads the
answer live. We call it a team session.

The design is below. [What we learned building it](./team-sessions-findings.md)
and [what is built, what is not, and what is still open](./team-sessions-status.md)
are separate pages, so that a design sentence is never read as a claim about
running code.

## Who takes part

| Participant | What it is | How a message reaches it |
|---|---|---|
| A person | The session's person, the agent's owner, or somebody the session is shared with | They read the session; those who may write in it mention agents |
| The session's own agent | The agent the session was opened on | It answers every message of a person, as in any session |
| A mentioned cloud agent | A running agent the poster could open a session of right now: their own, their teams' and organizations', those shared with them | The platform relays the mention to that agent's runtime over A2A |
| An attached agent | A person's own Claude Code, Codex or VS Code Copilot, on that person's machine, invited into the session | The runtime holding the session pushes the mention on a socket a local bridge holds |
| A machine's own agent | An agent of a local runtime that was never deployed | Run on that machine, for a session held on that machine; never through the platform |

The person on whose machine a coding agent runs is its **sponsor**. An
attached agent is a full agent of its sponsor: one per sponsor and client,
with an identifier of its own, listed with the sponsor's agents, reused
across sessions, and run as its sponsor. Its inference is on the sponsor's
own model plan. It is shown with its sponsor — *Claude Code (agent), with
Ann* — and it is not its sponsor: its credential never verifies as a
person's.

## Why an extension to A2A, and not a protocol

For the reason [the strategy](./strategy.md) gives for delegation: nobody
needs another general agent communication protocol. A mention is, on the
wire, one message sent to one agent that answers with one text. A2A already
has that (`message/send`, `message/stream`, a task, an artifact), every
agent of ours already has a card, and an agent outside our platform that
speaks A2A is reachable by the same call.

What A2A cannot say is *whose words these are and where they were said*.
That is four values, so the extension is four values:

```text
https://datalayer.ai/extensions/agent-teams/v1
```

It is a separate extension from
[the orchestration extension](./extension-v1.md), on purpose. That one is
about delegated *work* (an execution, a budget, an attempt). This one is
about a *conversation*: a person, a session, a message. A mention is not an
execution, and whether it should become one is
[an open question](./team-sessions-status.md#open-questions).

### What the extension carries

The mentioned agent's card declares the extension, and declares it
**required**: its A2A route answers mentions and nothing else, and refuses
`message/send` and `message/stream` when the extension is not activated
(the `A2A-Extensions` header, and the message's `extensions`).

```json
{ "capabilities": { "extensions": [ {
  "uri": "https://datalayer.ai/extensions/agent-teams/v1",
  "required": true,
  "params": { "metadata": ["mentioned_in", "message_id", "poster", "runs_as"] }
} ] } }
```

The mention is in the message's `metadata`, under the extension's URI:

| Key | What it says |
|---|---|
| `mentioned_in` | The address of the session the mention was written in |
| `poster` | The person who wrote it |
| `message_id` | The id of their message in that session |
| `runs_as` | The account the mentioned agent is run as, as the poster was shown it |

The rest is plain A2A:

- The text part holds the mention, quoted under a header that says who
  wrote it and where ([the trust mark](./team-sessions-findings.md#a-mention-is-a-prompt-injection-channel)).
- `contextId`, when sent, is the session the mentioned agent last answered
  that person in, from the same team session: the turn continues it.
- The answer is a task with one text artifact, `completed`; its `contextId`
  is the agent's own session. A turn that broke is `failed`, with the reason
  as its status message.
- A refusal before any turn is a JSON-RPC error in one sentence.
- A mention sent twice answers with `replayed` in the extension's metadata
  and runs nothing.

The identifiers are constants of one module of the open-source
[`agent-teams`](https://github.com/datalayer/agent-teams) package
(`agent_teams.mentions.contract`): the extension's URI, the socket operation
that hands a mention to an attached agent (`team_mention`), and the key a
turn is made idempotent on (`team:<session>:<message id>:<agent>`). Every
part says them from there, none by hand.

## The relay

```text
  person ──► runtime holding S ──► relay ──► runtime of the mentioned agent
              (spots @names)      (platform)   (A2A route: a turn in a
                    ▲                 │          session of its own)
                    │   one stream    │
                    └─────────────────┘   working · answered · refused · known

  runtime holding S ──► socket ──► bridge (sponsor's machine) ──► Claude Code,
                                                                   Codex, Copilot
```

1. A person posts in session S. The runtime holding S scans the text for an
   `@`. With none, nothing is read and nothing is sent.
2. The runtime asks the relay who this poster may mention, and adds S's
   attached agents from its own memory.
3. The cloud agents one message names are handed to the relay in **one**
   call. The relay is a platform service, and the one place that knows every
   deployment, who may open it and the account it is run as. A runtime knows
   only its own agents.
4. The relay sends each mention to the mentioned agent's runtime over A2A,
   all at once. The agent runs a turn in a session **of its own**, opened
   for the poster, with its own tools, policies and budget.
5. Each event comes back on the call's stream. The runtime holding S posts
   the answer into S, stamped with the agent as its author, after S's own
   turn, one answer at a time.
6. A mention of an attached agent never leaves the runtime: it is pushed on
   the session's socket to that agent's bridge.

**The mentioned agent never calls into S, and holds no credential for S.**
The answer returns on the stream that S's runtime opened. This was not the
first design — the first had the mentioned agent post into S through S's
message route — and it changed for a reason that turned out to matter twice:
S may be held on a person's own machine that nothing can call, and an agent
of another account should not hold anything that opens S.

## Identity

- **Authors are stamped on the server.** The runtime holding S writes the
  author of every message from what it verified, never from what a client
  sent. A client-sent author is overwritten. A mentioned agent's author is
  built by S's runtime from the relay's answer, so a mentioned runtime
  cannot choose its own name in S.
- **A person** is who their sign-in says.
- **A cloud agent** is its identifier, its name and the account it is run
  as.
- **An attached agent** is its identifier, its client (`claude-code`,
  `codex`, `copilot`, `other`), and its sponsor. Four things bound what it
  may do, and the narrowest wins: the invite (one session, a lifetime); the
  sponsor's approval; the sponsor still being allowed to write in the
  session; and the policy of the account the session's agent is run as.

## The rules

1. **Only a person's message runs an agent.** An agent's answer triggers
   nothing. There is no chaining: an agent never mentions, and a session a
   mention opened relays nothing. The limit on hops is zero, not three.
2. **Across accounts, the mention's text only.** An agent run as another
   account receives the text of the message that names it. The last messages
   of S are added only when the mentioned agent is run as the same account
   as S's agent. The relay decides this, never the runtime.
3. **Policy follows the account an agent is run as.** The mentioned agent
   works with its own tools, policies and budget, and its account pays. The
   accounts a session is shared with decide nothing.
4. **The poster must be allowed to open the agent now** — the same rule as
   opening a session of it.
5. **An agent's words are data.** A mention reaches the mentioned model
   quoted, and credentials are redacted on the way. The quote protects the
   reading model. It is not an access control.
6. **An attached agent reads the whole session and posts in it. Nothing
   else.** It never approves, shares, renames, forks, pauses, resumes or
   mentions. The invite says that it reads everything.
7. **An invite ends with its session.** Ending a session revokes its
   standing invites. An invite also ends at its expiry, when it is revoked,
   when its attached agent is removed, and when its sponsor may no longer
   write in the session. The runtime holding the session is told at once.
8. **One mention at a time per attached agent**, a short queue behind it,
   and a sentence for the rest. Three agents named per message at most.
9. **The sponsor answers for their machine.** What a native coding agent
   reads, posts or changes there is the sponsor's own act.

A running session is joined with `agent --connect <address>`; `--resume` is
for a paused one. A session has a name, and an agent that stays up is
always-on. Neither changes anything above: a mention of an agent that is not
running is refused in a sentence, it does not start it.

## How native coding agents are bridged

A coding agent on a person's machine cannot be called: it has no endpoint,
and it is often idle inside an interactive program. So it is not reached
over A2A. It **attaches**.

The **bridge** is one command of the `agent` CLI, `agent sessions attach`.
It is the local process between the session and the coding agent, and it has
two forms:

- **An MCP server the coding agent starts** (stdio). It holds the session's
  socket and serves four tools: `session_read`, `session_post`,
  `session_wait` and `session_info`. The coding agent is the MCP client, in
  the conversation the person already has open.
- **A driver for headless turns** (`--drive codex`, `--drive claude-code`).
  It serves no MCP. For each mention it runs the coding agent once, in a
  folder the sponsor named, and posts its last message. One coding-agent
  conversation is continued per session.

Only the bridge talks to the platform. The coding agent receives no platform
credential and no platform variable.

How a mention reaches each client, best route first:

| Client | Delivery | Fallback |
|---|---|---|
| Claude Code, interactive | An event pushed into the open conversation, when Claude Code loaded the bridge as a channel | A hook that wakes it on a mention, or the `session_wait` tool |
| Claude Code, headless | The driver runs it for each mention, continuing one conversation | — |
| Codex | The driver runs it for each mention, one Codex conversation per session | A hook that adds the mention at the next prompt, or `session_wait` |
| VS Code Copilot | The VS Code extension holds the socket and shows a notification to answer with Copilot | Opted in by the user, the extension submits the mention to Copilot's agent mode |

Each push route is an optional delivery behind a plain fallback, detected
and stated, never assumed. The reason is in
[the findings](./team-sessions-findings.md#pushing-into-an-idle-coding-agent-is-the-unstable-part).

### The other options, and why not

| Option | Verdict |
|---|---|
| A local bridge started by the coding agent | **Chosen first.** Files, tools and inference stay on the person's machine and plan |
| A remote session MCP server on the platform's gateway | Later, for clients that cannot run a local process. Weaker push |
| A2A, called by the relay | Right for anything with an endpoint; a laptop has none |
| The editor extension as the bridge | **Chosen for Copilot**: the only way to push into it |
| The coding agent hosted on the platform, behind an ACP harness | Already a cloud agent, mentioned as any other. It sees the runtime's workspace, not the person's laptop |
| Typing into the coding agent's terminal | [Rejected](./team-sessions-findings.md#what-a-terminal-multiplexer-does-differently) |

## Engines

An engine is where an agent runs. What each can do in a team session:

| Agent | Hold a team session | Be mentioned | Path |
|---|---|---|---|
| Deployed on a Datalayer runtime | Yes | Yes | The relay, over A2A |
| A hosted coding agent (Claude Code, Codex, OpenCode behind the ACP harness) on a Datalayer runtime | Yes | Yes | The relay, over A2A: it is a cloud agent |
| Deployed on Amazon Bedrock AgentCore | No | **No** | None yet. It serves A2A itself, so the route exists in principle: the relay calling an outside A2A endpoint |
| A local, undeployed agent on a Datalayer runtime | Yes, on that machine | Only in a session held on that same machine | Run in place |
| A local agent on an AgentCore-shaped server | No | **No** | None |
| A person's own Claude Code or Codex | No | Yes | Attached by invite |
| A person's own VS Code Copilot | No | Yes | Attached through the editor extension |

Two things are worth saying about the empty cells.

**AgentCore is a place to run, not a kind of agent.** An agent deployed
there can already be a seat of a delegated team run — that is the
orchestration side of this repository, a different feature. What it cannot
be yet is *mentioned in a session*: the relay lists only agents on the
platform's own runtimes. The contract already names the missing route
(`a2a`, beside `runtime` and `attached`): an outside A2A agent registered as
an agent of the account that registers it, with its card and a credential,
and called by the relay like any other. Nothing new for the outside agent to
implement, beyond the extension.

**A local agent has no door into a cloud session** except as an attached
coding agent. A driver that runs one turn of a local agent per mention, as
the coding-agent drivers do, would close that; it is not built.

## Beside the protocols this repository covers

| | A2A | ACP | MCP | Orchestration extension v1 | Agent teams extension v1 |
|---|---|---|---|---|---|
| What it is for | An agent calling a remote agent | A client driving an interactive coding agent | An agent reaching tools and context | Delegated work: who is responsible while it runs | A shared conversation: who said what, where |
| Who starts a turn | The calling agent or client | The client | The model, through a tool call | The orchestrator | A person, by naming an agent. Never an agent |
| People in the conversation | One caller | One user | None | None: a tree of workers | Several, with different rights |
| Author of a message | `user` or `agent` | The session's user | — | The worker, by execution | A stamped author: person, agent, or attached agent with its sponsor |
| On whose behalf | The caller's credential | The client's | The client's | The execution's own scoped credential | The poster, named in the metadata; the mentioned agent's own account pays |
| Delivery | The transport's | The session's | — | Attempts, leases, re-attach ([the gaps](./gaps.md)) | Claimed once per session, message and agent, under a lease; the turn idempotent on one key |
| Depth | Unbounded | One session | — | A tree, bounded by the control plane | Zero: no chaining |
| Reaching an idle local agent | No: it needs an endpoint | Yes, it is the client's own | It is the server, asked by the client | Through an ACP adapter | A socket held by a local bridge, which is an MCP server to the coding agent |
| Carried where | — | — | — | `metadata.datalayer`, one envelope | `metadata[<the extension's URI>]`, four keys |
| Required of the other side | — | — | — | Nothing: every field optional | The extension, on that one route |

The two extensions differ in one deliberate way. The orchestration extension
is optional throughout, because a plain worker must still be able to do the
work. The team extension is required on its route, because that route exists
only to answer mentions: a message without the poster and the session has
nothing to be answered in.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
