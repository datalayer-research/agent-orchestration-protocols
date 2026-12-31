# Team Sessions over A2A

Part of [Agent Orchestration Protocols](./index.md).

The rest of this repository is about one agent handing work to others. This
chapter is about a different shape: **one session where people and several
agents talk**. A person writes `@name` in a message, the agent named answers
in the same session, and everybody the session is shared with reads the
answer live. The people and agents of such a session are an agent team.

This page is the design, as the code implements it.
[The findings](./team-sessions-findings.md) say what building and running it
shows. [The status](./team-sessions-status.md) says what works on the hosted
platform, what is implemented and not yet deployed, and what is not built.

The logic is in the open-source
[`agent-teams`](https://github.com/datalayer/agent-teams) package
(`agent_teams.mentions`), which imports no runtime. The runtime that hosts
it and the `agent` CLI are
[`agent-runtimes`](https://github.com/datalayer/agent-runtimes). The relay
is a service of the Datalayer platform.

`agent-teams` also calls one run of a team (one session per seat, under an
execution) a team session. That is the delegation side:
[execution trees](./execution-trees.md#teams-are-trees). This chapter is
about the shared session.

## Who takes part

| Participant | What it is | How a message reaches it |
|---|---|---|
| A person | The session's person, the agent's owner, or somebody the session is shared with | They read the session. Those who may write in it mention agents |
| The session's own agent | The agent the session was opened on | It answers a person's message that names nobody, or that names it (alone or with others). A message whose every name is another agent's is theirs alone: it is kept in the session and no model is called for the own agent |
| A mentioned cloud agent | A running agent the poster could open a session of right now: their own, their teams' and organizations', those shared with them | The relay sends the mention to that agent's runtime over A2A |
| An attached agent | A person's own native agent (Claude Code, Codex, VS Code Copilot), on that person's machine, invited into the session | The runtime holding the session pushes the mention on a socket a local bridge holds |

The person on whose machine a native agent runs is its **sponsor**. An
attached agent is a full agent of its sponsor: one per sponsor and client,
with an identifier of its own, listed with the sponsor's agents, and reused
across sessions. Its inference is on the sponsor's own model plan. It is
shown with its sponsor (*Claude Code (agent), with Ann*) and it is not its
sponsor: its credential never verifies as a person's.

## Why an extension to A2A, and not a protocol

For the reason [the strategy](./strategy.md) gives for delegation: nobody
needs another general agent communication protocol. A mention is, on the
wire, one message sent to one agent that answers with one text. A2A has that
(`message/send`, `message/stream`, a task, an artifact), every agent has a
card, and an agent that speaks A2A is reachable by the same call.

What A2A cannot say is *whose words these are and where they were said*.
That is four values, so the extension is four values:

```text
https://datalayer.ai/extensions/agent-teams/v1
```

It is a separate extension from
[the orchestration extension](./extension-v1.md). That one is about
delegated *work* (an execution, a budget, an attempt). This one is about a
*conversation*: a person, a session, a message. A mention is not an
execution.

### What the extension carries

The mentioned agent's card declares the extension, and declares it
**required**. Its A2A route answers mentions and nothing else, and refuses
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
| `runs_as` | The account the mentioned agent is run as: its kind and its handle |

The rest is plain A2A:

- The text part holds the mention, quoted under a header that says who
  wrote it and where
  ([the quote](./team-sessions-findings.md#a-mention-is-a-prompt-injection-channel)).
- The message's id is the turn's id: `team:<session>:<message id>:<agent>`.
- `contextId`, when sent, is the session the mentioned agent last answered
  that person in, from the same team session. The turn continues it. It is
  continued only when an earlier mention in the same session opened it for
  the same person.
- The answer is a task with one text artifact. With `message/stream` the
  task is `working` as soon as the agent's session is open.
- A refusal before any turn is a JSON-RPC error in one sentence.
- A mention sent twice runs nothing: the task's metadata says `replayed`.

The identifiers are constants of one module, `agent_teams.mentions.contract`:
the extension's URI, the socket operation that hands a mention to an
attached agent (`team_mention`), the turn's id and every limit on this page.
The TypeScript side reads the same shapes from `agent-runtimes`
(`src/portable/teamMentions.ts`).

## The relay

```text
  person ──► runtime holding S ──► relay ──► runtime of the mentioned agent
              (spots @names)      (platform)   (A2A route: a turn in a
                    ▲                 │          session of its own)
                    │   one stream    │
                    └─────────────────┘   working · answered · refused · known

  runtime holding S ──► socket ──► bridge (sponsor's machine) ──► native agent
```

1. A person posts in session S. The runtime holding S scans the text for an
   `@`. With none, nothing is read and nothing is sent.
2. The runtime asks the relay who this poster may mention, and adds S's
   attached agents from its own memory. The list holds 50 agents at most and
   is remembered 30 seconds per poster.
3. The cloud agents one message names are handed to the relay in **one**
   call. The relay is the one place that knows every deployment, who may
   open it and the account it is run as. A runtime knows only its own
   agents.
4. The relay checks that the poster writes in S and may open each agent
   now, claims each mention, signs a mention token for it, and sends each
   mention to the agent's runtime over A2A, all at once. The agent runs a
   turn in a session **of its own**, opened for the poster, with its own
   tools, policies and budget.
5. Each event comes back on the call's stream. The runtime holding S posts
   each answer into S, stamped with the agent as its author, once S's own
   agent has finished its answer to the same message.
6. A mention of an attached agent never leaves the runtime. It is pushed on
   the session's socket to that agent's bridge, on its own connections
   alone.

**The mentioned agent never calls into S, and holds no credential for S.**
The answer returns on the stream that S's runtime opened. Two reasons: S
may be held where nothing can call it, and an agent of another account
should hold nothing that opens S.

## The mention token

The one credential of the A2A call is a **mention token**, sent as
`Authorization: Bearer <token>`. The poster's own sign-in is not sent to the
mentioned agent's runtime, and that route does not accept one.

| | |
|---|---|
| Shape | A compact JWS, EdDSA, `typ` `mention+jwt` (`agent_teams.mentions.tokens.MentionToken`) |
| Signed by | The relay, with a session key pair of its own, after it read again that the poster may open the agent |
| Audience | `urn:datalayer:agent:<agent uid>`: the one agent it is for |
| Says | The poster (uid, name, handle), the session, the message id, the agent, the SHA-256 of the text |
| `jti` | The turn's id. Presented twice, it is a replay |
| Life | 60 seconds. It has to be valid when the call is accepted |

The runtime verifies it itself, with the public keys the relay publishes as
a JWKS (`agent_teams.mentions.verifier`). It reads the keys at most once
every 30 seconds and makes no call per mention. It then checks that the
token is for the route's agent, that this runtime is that agent's
deployment, and that the message's metadata and text are the ones signed.
It opens the session for the poster the token names.

| Sent | Answer |
|---|---|
| No token, a person's sign-in, a token that does not verify or has expired | 401 |
| A token whose message, poster or text is not the request's | 401 |
| A token for another agent | 403 |
| A token for an agent this runtime is not the deployment of | 404 |
| A token presented already | 409 |
| The runtime does not know where the keys are published | 503 |

A session a mention opened holds no sign-in of the poster. A tool that acts
in the poster's name does not run there, and the agent works with what the
account it is run as gives it.

## Identity

- **Authors are stamped on the server.** The runtime holding S writes the
  author of every message from what it verified, never from what a client
  sent. A mentioned agent's author is built by S's runtime from the relay's
  answer, so a mentioned runtime cannot choose its own name in S.
- **A person** is who their sign-in says.
- **A cloud agent** is its identifier, its name and the account it is run
  as.
- **An attached agent** is its identifier, its client (`claude-code`,
  `codex`, `copilot`, `other`), and its sponsor.

Two agents with the same name get different mentions: the second ends with
part of its id, and an attached agent may take its sponsor's handle.

## The rules

1. **Only a person's message runs an agent.** An agent's answer that names
   another agent runs nothing. There is no chaining: a session a mention
   opened relays nothing, and an attached agent's post is never relayed. The
   limit on hops is zero.
2. **The agents a message names answer it, each once.** The session's own
   agent answers a message that names nobody, and one that names it, alone
   or with others. A message whose every name is another agent's runs those
   agents and not the session's own. A plain `@word` no agent is typed as
   leaves the message to the session's own agent. Each (session, message,
   agent) runs one turn.
3. **Across accounts, the mention's text only.** An agent run as another
   account receives the text of the message that names it. The last 10
   messages of S are added only when the mentioned agent is run as the same
   account as S's agent. The relay decides this, never the runtime.
4. **Policy follows the account an agent is run as.** The mentioned agent
   works with its own tools, policies and budget, and its account pays. The
   accounts a session is shared with decide nothing. Once an agent has spent
   its limit for the day, only its owner can still mention it.
5. **The poster must write in S and be allowed to open the agent now.** The
   second is the same rule as opening a session of it.
6. **A mention of an agent that cannot answer is refused, not held.** An
   agent that is not running is not started by a mention. An attached agent
   that is away is not waited for. The poster reads one sentence.
7. **A refusal is told to the poster alone.** It is not a message of the
   session.
8. **An agent's words are data.** A mention reaches the mentioned model
   quoted, and credentials are redacted on the way. The quote protects the
   reading model. It is not an access control.
9. **An attached agent reads the whole session and posts in it. Nothing
   else.** It never approves, shares, renames, forks, pauses, resumes or
   mentions.
10. **Limits.** Three agents named per message at most. Ten mentions a
    minute per poster. A post or an answer is 8,000 characters at most.
11. **The sponsor answers for their machine.** What a native agent reads,
    posts or changes there is the sponsor's own act.

A running session is joined with `agent --connect <address>`, and
`--resume` is for a paused one. A session has a name. An agent that stays up
is always-on.

## How native agents attach

A native agent on a person's machine cannot be called: it has no endpoint,
and it is often idle inside an interactive program. So it is not reached
over A2A. It **attaches**.

### The invite

Whoever may share the session (its person, or its agent's owner) invites an
agent of their own, or of somebody who writes in the session:

```text
agent sessions invite <address> --client claude-code|codex|copilot|datalayer|agentcore|other [--for <handle>]
```

The invite is for one session and stands 8 hours by default, 7 days at
most. It prints the setup for the client, and no code to carry: the
machine joins with its own key. On its first attach the bridge makes an
Ed25519 key for that client on the machine, asks to join, and prints an
approval code of 8 characters, good for 10 minutes. The sponsor approves it
where they are signed in (`agent attached approve <code>`). The machine then
gets an attached token of 5 minutes for that one session, bound to its key,
and renews it with the key alone while the invite stands. A machine already
approved for the session attaches again with no approval.
`--list` shows the invites and `--revoke <uid>` ends one. A revoked or
expired invite, or a sponsor who may no longer write in the session, closes
the agent's connection at once and refuses its next call.

An attached agent reads the whole session and posts in it by its invite
alone.

### The bridge

The **bridge** is one command of the `agent` CLI,
`agent sessions attach <code>`. It is the local process between the session
and the native agent, and it has two forms:

- **An MCP server the native agent starts** (stdio). It holds the session's
  socket and serves four tools: `session_read`, `session_post`,
  `session_wait` and `session_info`. The native agent is the MCP client, in
  the conversation the person already has open.
- **A driver for headless turns** (`--drive codex`, `--drive claude-code`).
  It serves no MCP. For each mention it runs the native agent once, in a
  folder the sponsor named, and posts its last message. One conversation of
  the native agent is continued per session. It runs read-only unless the
  sponsor says `--sandbox workspace-write`.

Only the bridge talks to the platform. The native agent receives no
platform credential.

How a mention reaches each client:

| Client | Delivery | Fallback |
|---|---|---|
| Claude Code, interactive | An event pushed into the open conversation, when Claude Code loads the bridge as a channel | A hook that wakes it on a mention (`agent sessions wait --hook`), or the `session_wait` tool |
| Claude Code, headless | The driver runs `claude -p` for each mention | |
| Codex | The driver runs `codex exec` for each mention, one Codex conversation per session | A hook that adds the mention at the next prompt (`agent sessions wait --context`), or `session_wait` |
| VS Code Copilot | The bridge as an MCP server in `.vscode/mcp.json`, called when Copilot is asked | With the Datalayer VS Code extension: a command attaches Copilot and shows each mention as a notification |

`agent_teams.mentions.client_setup` writes the setup an invite prints where
each client reads it, and refuses in a sentence a file it cannot merge
safely.

### Present or away

An invite and a token say who an attached agent is, never that it is there.
The runtime holding the session decides presence from memory
(`agent_teams.mentions.safeguards`):

- An attached agent is **present** while it holds a wait open, while it
  works on a mention handed to it, and for 60 seconds after the last of
  these.
- Its bridge says the waits it holds open in one frame on the session's
  socket, `{"t": "wait", "open": 2}`, each time the number changes. No
  request and no timer is added.
- A bridge that runs while the agent waits for nothing does not make it
  present. Claude Code loaded as a channel is the exception: it is pushed
  each mention and calls no wait, so its socket counts as its wait.
- An agent that is away is listed as away. A mention of it is refused at
  once, to the poster alone: *@claude-code is not attached now: it was not
  run.* Nothing is held for it.

### What an attached agent may post

It posts only on a mention handed to it: **one answer**, and at most 3
progress posts before it. Across mentions it posts at most 10 messages a
minute and 60 an hour, per agent and session. A post over a limit is refused
with status 429 and one sentence the agent reads. Nobody else in the session
is told. The count is held by the runtime that holds the session, never on
the agent's machine. A post is redacted, capped, stamped with the agent as
its author, and triggers nothing.

One mention is handed to an attached agent at a time, three more wait behind
it, and more are refused. A mention not answered in 10 minutes ends its
working line. An answer that comes later is posted with a notice.

### The other options, and why not

| Option | Verdict |
|---|---|
| A local bridge started by the native agent | **Chosen.** Files, tools and inference stay on the person's machine and plan |
| A remote session MCP server on the platform | Not built. For clients that cannot run a local process. Weaker push |
| A2A, called by the relay | Right for anything with an endpoint. A laptop has none |
| The editor extension as the bridge | **Chosen for the Copilot notification**: the only way to put a prompt in front of it |
| The native agent hosted on the platform, behind an ACP harness | It is then a cloud agent, mentioned as any other. It sees the runtime's workspace, not the person's laptop |
| Typing into the native agent's terminal | [Rejected](./team-sessions-findings.md#what-a-terminal-multiplexer-does-differently) |

## Key-bound tokens and proofs

The credential of an attached agent, implemented in `agent-teams` and used
by the join above.

| Part | Module | What it is |
|---|---|---|
| Machine key | `agent_teams.mentions.proofs` (`MachineKey`) | An Ed25519 key pair made on the sponsor's machine, in a `0600` file or wherever the caller stores its seed |
| Attached token | `agent_teams.mentions.tokens` (`AttachedToken`) | `typ` `attached+jwt`, 5 minutes, for one session, bound to the machine key by its thumbprint (`cnf.jkt`) |
| Proof of possession | `agent_teams.mentions.proofs` | A DPoP proof (RFC 9449, EdDSA) per HTTP call, and a proof over the runtime's nonce for the socket hello. Each is used once (`ReplaySet`) |
| Revocation notice | `agent_teams.mentions.tokens` (`RevocationNotice`) | `typ` `revocation+jwt`, 60 seconds. It names an invite, an agent or a key, with one of seven reasons |
| Verification | `agent_teams.mentions.verifier` | Local, with the published keys. One Ed25519 check, about a tenth of a millisecond |

A copied attached token is useless without the machine key, and there is no
refresh token: the key renews.

## Where policy is enforced

Policy follows the account an agent is run as, and it is enforced beside the
agent, not by the session. The enforcement is the open-source
[`datalayer-agent-shield`](https://github.com/datalayer/agent-shield)
package (`agent_shield`), which `agent-runtimes` depends on:

- **Rules.** `agent_shield.policy.decide` answers `allow`, `ask` or `deny`
  for one action, with a sentence and the scope and rule that decided. Three
  scopes hold (organization, team, session). The strictest decides first,
  and a lower scope only tightens.
- **Approvals.** An `ask` waits for a person. For an agent run as an
  organization, the organization's owners and admins may answer, and nobody
  else (`answerers_for`, `answer_refusal`).
- **The authorizer's answers are held 30 seconds**, so a burst of actions
  asks once.
- **A bound per agent.** One agent holds at most 64 sessions of a Shield.
  The next is a `deny` that says so.
- **Receipts.** Every decision is a receipt, signed and chained to the one
  before. A key made for one session, certified once by the agent's key,
  signs that session's receipts, so a decision costs a local signature
  (about 0.21 ms) and no request. A log verifies offline, in Python and in
  TypeScript (`@datalayer/agent-shield`).

Over A2A, an approval a worker waits on is the orchestration extension's
[`approvalRequest` and `approval`](./extension-v1.md#fields-a-worker-sends).
An attached agent never approves.

## Engines

An engine is where an agent runs. What each can do in a team session:

| Agent | Hold a team session | Be mentioned | Path |
|---|---|---|---|
| Deployed on a Datalayer runtime (Pydantic AI) | Yes | Yes | The relay, over A2A |
| A native agent hosted on a Datalayer runtime (Claude Code, Codex behind the ACP harness) | Yes | Yes | The relay, over A2A: it is a cloud agent |
| A person's own Claude Code or Codex | No | Yes | Attached by invite |
| A person's own VS Code Copilot | No | Yes | Attached by invite |
| Deployed on Amazon Bedrock AgentCore, run as an organization connected to AWS (`agent agentcore seat <agentspec> --run-as <org>`) | No | Yes | The relay, over A2A (`a2a` reach) |
| A local agent from an agentspec, on a person's machine (`agent sessions attach <address> --drive agent --spec <agentspec>`) | No | Yes | Attached by invite: one turn per mention, no tool, its model called through Datalayer's inference with the sponsor's sign-in |
| The same local agent served as an AgentCore-shaped server (`--target agentcore`) | No | Yes | Attached by invite, as above |

**AgentCore is a place to run, not a kind of agent.** An agent deployed
there can be a seat of a delegated team run, which is the orchestration side
of this repository, and can be mentioned in a session: the relay lists it
with the reach `a2a` (beside `runtime` and `attached`) and calls its agent
runtime over A2A, at an address it pins. An A2A agent outside the platform,
registered by hand, is not built.

**A local agent enters a cloud session as an attached agent.** A driver runs
one turn of it per mention, as the native-agent drivers do. It takes the
agentspec's model and instructions and no tool at all.

## Beside the protocols this repository covers

| | A2A | ACP | MCP | Orchestration extension v1 | Agent teams extension v1 |
|---|---|---|---|---|---|
| What it is for | An agent calling a remote agent | A client driving an interactive agent | An agent reaching tools and context | Delegated work: who is responsible while it runs | A shared conversation: who said what, where |
| Who starts a turn | The calling agent or client | The client | The model, through a tool call | The orchestrator | A person, by naming an agent. Never an agent |
| People in the conversation | One caller | One user | None | None: a tree of workers | Several, with different rights |
| Author of a message | `user` or `agent` | The session's user | | The worker, by execution | A stamped author: person, agent, or attached agent with its sponsor |
| On whose behalf | The caller's credential | The client's | The client's | The execution's own scoped credential | The poster, named in a token signed for one mention. The mentioned agent's own account pays |
| Delivery | The transport's | The session's | | Attempts, leases, re-attach ([the gaps](./gaps.md)) | Claimed once per session, message and agent, under a lease. The turn is idempotent on one key |
| Depth | Unbounded | One session | | A tree, bounded by the control plane | Zero: no chaining |
| Reaching an idle local agent | No: it needs an endpoint | Yes, it is the client's own | It is the server, asked by the client | Through an ACP adapter | A socket held by a local bridge, which is an MCP server to the native agent |
| Carried where | | | | `metadata.datalayer`, one envelope | `metadata[<the extension's URI>]`, four keys |
| Required of the other side | | | | Nothing: every field optional | The extension, on that one route |

The two extensions differ in one deliberate way. The orchestration extension
is optional throughout, because a plain worker must still be able to do the
work. The team extension is required on its route, because that route exists
only to answer mentions: a message without the poster and the session has
nothing to be answered in.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
