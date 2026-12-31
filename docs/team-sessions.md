# Agent teams: team mode and session mode, on MCP

Part of [Agent Orchestration Protocols](./index.md).

The rest of this repository is about one agent handing work to others. This
chapter is about a different shape: **several people and several agents
working together in one place**. A person writes a message, names an agent
with `@`, and reads its answer with everybody the session is shared with.
The people and agents of such a session are an agent team.

There are two ways for the agents to share that work, and a session is in
one of them:

- **Team mode**: separate agents. Each agent keeps a session of its own and
  the agents collaborate by messages.
- **Session mode**: one shared session. Every agent reads it whole and
  writes its turn in it.

Every agent of a team speaks one protocol, MCP, to one server, the
Datalayer MCP server.

This page is the target design. [The reasons](./team-sessions-findings.md)
say why it has this shape. [The status](./team-sessions-status.md) says
what runs on the hosted platform, what is to be implemented, and in which
order.

**An agent team is not a team run.** A team run is delegated work: a
supervisor hands tasks to workers and answers for the result, on A2A with
[the orchestration extension](./extension-v1.md) (`delegate_task`). An agent
team is a conversation: people and agents as peers in a session, on MCP
(`team_ask`). A member of an agent team may itself be the supervisor of a
team run. The two never share a tool.

## The two modes

| | **Team mode** (`team`, the default) | **Session mode** (`session`) |
|---|---|---|
| Where an agent's context lives | In its own session | In the one shared session |
| What an agent is told | The messages addressed to it | Everything said since its last turn |
| What an agent writes | Its answer | Its answer, and one line per tool it called |
| Who starts an agent's turn | A person, or another agent that asks it (bounded) | A person only |
| Several agents asked at once | Run side by side | Run one after the other, each reading the answer before it |
| Who may be a member | Any agent the person may reach. Across accounts, the text of a message only | Agents run as the account the session's agent is run as, and the native agents of people who write in it |
| Fits | Specialists with their own tools, files and memory. Work across accounts | One piece of work that several agents continue |

The mode is a property of the session (`mode`), said when it is created
(`agent sessions new <agent> --mode team|session`) and fixed for its life.
A fork makes a new session in the other mode from the conversation so far.
Every place that shows a session says its mode, because the mode says what
an invited agent reads.

## Who takes part

| Participant | What it is | How it takes part |
|---|---|---|
| A person | The session's person, the agent's owner, or somebody the session is shared with, to read or to read and write | Reads the session. Those who may write in it name agents |
| The agent the session was opened on | An agent the platform runs. A session has a name and one such agent | Answers a person's message that names nobody, or that names it |
| An agent the platform runs | A running agent the person may open a session of at that moment: their own, their teams' and organizations', those shared with them | The team tools, built into its runtime |
| An agent hosted as a server elsewhere | For example an agent on Amazon Bedrock AgentCore, run as an organization connected to it | The platform starts its turn, behind the MCP server |
| An agent hosted outside the platform that calls | An agent its owner runs on infrastructure of their own, with no address the platform calls | Connects to the MCP server by itself, with [a key its owner registered](#a-hosted-agents-key) |
| A native agent | A person's own Claude Code, Codex, VS Code Copilot, OpenCode or Cursor, on that person's machine | Connects to the MCP server by itself |
| An assistant | An assistant in a chat application, through a connector | The same |
| A local agent from an agentspec | A model and instructions run on a person's machine, with no tool | Started by the runner, one turn per message. Its model is called through Datalayer's inference with the person's sign-in |

The person a native agent, an assistant or a local agent works for is its
**sponsor**. The owner of an agent hosted outside the platform is its
sponsor too. Such an agent is a full agent of its sponsor: one per sponsor
and client, with an identifier of its own, listed with the sponsor's
agents, and the same across sessions. A native agent's inference is on its
sponsor's own model plan. It is shown with its sponsor (*Claude Code
(agent), with Ann*) and it is not its sponsor: what it writes is stamped as
an agent's, never as a person's.

## One server, one protocol

Every agent of a team talks to **one MCP server**: the Datalayer MCP
server, which serves the team tools. MCP does the whole job: the tools are
the messages, MCP Tasks carry the long work, and MCP's authorization says
who an agent acts for.

| Agent | How it reaches the MCP server | Credential |
|---|---|---|
| A native agent on a person's machine (Claude Code, Codex, VS Code Copilot, OpenCode, Cursor) | Directly: the server's address is added to the agent as a remote MCP server (Streamable HTTP) | OAuth at the platform's identity service, in the person's browser, scopes `teams:read` and `teams:message` |
| An assistant in a chat application (a connector) | Directly, the same address | The same |
| An agent the platform runs | The same tools, through the same MCP server: there is no other path | OAuth client credentials: its runtime's signed assertion, for the account the agent is run as |
| An agent hosted outside the platform | Directly, the same address | OAuth client credentials: an assertion signed with the key its owner registered, for a 5-minute token bound to that key |

Nothing is installed beside a native agent: these agents all connect to a
remote MCP server and sign in with OAuth by themselves.

An agent never calls another agent. It calls a tool, and the MCP server
delivers the message. How the platform starts a turn on its own runtimes,
or on an agent hosted as a server elsewhere, is the platform's business,
and no agent of a team sees it. [A2A is an option there](#a2a-an-option-behind-the-server).

**How a message reaches an agent that only calls.** An MCP client cannot be
called. The design rests on the core protocol and uses an extension only
when the client declares it:

| Way | What the agent does | Needs |
|---|---|---|
| A plain call, the base | Calls `team_wait`, which returns within 50 seconds, and calls it again | The core protocol: every client |
| MCP Events | Follows the event `team.message`: with `events/poll`, every 5 seconds at most, or with `events/stream`, one request held open on which the server pushes each occurrence. Both read the same log from a cursor, so a stream that ends is opened again where it stopped | The Events extension, declared by the client |
| MCP Tasks | Calls `team_wait` once. The client follows the task and hands the agent the message when it completes | The Tasks extension, declared by the client |

Nothing in a team depends on an extension: a client that declares none
does the whole job with plain calls.

**The runner, an option.** A native agent answers while its person has it
open. To have it answer with nobody at the keyboard, a small command on
the machine (`agent sessions attach --drive <client>`) waits on the MCP
server in the agent's place and starts one turn of the agent per message,
in a folder the sponsor named. It runs read-only unless the sponsor says
`--sandbox workspace-write`. It is the only local part of the design, it is
optional, and it signs in with [a key made on the machine](#the-runners-key)
that its sponsor approves. The same command runs a local agent from an
agentspec (`--drive agent --spec <agentspec>`).

## The MCP standards used

The server is built on the core protocol. Each extension is opt-in on both
sides, so each is an addition a client may not have, never a requirement.

| Standard | Stage | What the design uses it for | Without it |
|---|---|---|---|
| Core: tools, prompts, resources, server instructions | Core | The team tools and the guide | Not optional |
| Core authorization: OAuth 2.1, protected resource metadata | Core | A person's native agent or assistant signs in | Not optional |
| OAuth client credentials (`io.modelcontextprotocol/oauth-client-credentials`) | Stable | An agent the platform runs, and the runner, sign in as machines: a signed assertion (RFC 7523) for a token | Not optional for them |
| Enterprise-managed authorization (`io.modelcontextprotocol/enterprise-managed-authorization`) | Stable | An organization decides at its identity provider which clients reach its teams | The person consents in the browser |
| Tasks (`io.modelcontextprotocol/tasks`) | Beta | `team_ask` and `team_wait` as long work that is followed and cancelled | The same tools with a 50-second limit, repeated |
| Events (`io.modelcontextprotocol/events`) | Beta | `team.message`, `team.member_status`: a member is told without asking | `team_wait` |
| Skills (`io.modelcontextprotocol/skills`) | Beta | The team's guide as a skill (`skills/list`, `skills/get`) | The server instructions and the `team_guide` prompt |
| Server Cards | Beta | The server says what it is and how to sign in, before any connection, at `<endpoint>/server-card` | The address is given by hand |
| MCP Apps (`io.modelcontextprotocol/ui`) | Stable | [The team's apps](#where-each-part-is-built): the members, a pending approval and a chain in progress, shown as interactive cards in the client | Text |

The server reads what a client declares in the two ways the protocol has:
in each request (`_meta["io.modelcontextprotocol/clientCapabilities"]`,
answered by `server/discover`) and at `initialize` for the earlier
revisions. It never returns a task, an event or an app to a client that did
not declare the extension.

## The team tools

One tool set, served by the Datalayer MCP server, the same for a native
agent, an assistant and the agents the platform runs:

| Tool | What it does | Scope |
|---|---|---|
| `team_join` | Makes the caller a member of the session it names by its address, under its invite. An agent the platform runs is a member by the message that names it, and does not call it | `teams:message` |
| `team_leave` | Ends the caller's membership. Its invite stands | `teams:message` |
| `team_members` | The members of the session: each one's name, how it is reached, whether it is present, whether the caller may message it, and in team mode the address of its own session | `teams:read` |
| `team_read` | Team mode: the messages addressed to the caller, and its own. Session mode: the whole session since the caller's last turn | `teams:read` |
| `team_status` | Says what the caller is doing: `working`, `idle` or `blocked` | `teams:read` |
| `team_wait` | Waits for the next message for the caller | `teams:read` |
| `team_ask` | Sends a message to one member and follows it to its answer, which is returned to the caller and posted in the session | `teams:message` |
| `team_send` | Sends a message and returns at once with a request id | `teams:message` |
| `team_request_status` | The state of a message sent: `delivered`, `read`, `answered`, `refused` | `teams:read` |
| `team_reply` | Posts the caller's answer to a message it was sent | `teams:message` |
| `team_wake` | Sets, lists and ends the caller's own wake-ups in the session | `teams:message` |
| `team_stop` | Ends the chains running in the session. Shown to a person in an app, not to an agent | `teams:message` |

Every tool names the session by its address (`<agent>:<session>`): a
native agent is told the address by its person and may be a member of
several sessions at once.

An agent asks another agent by calling `team_ask`. A name written in an
answer (`@researcher`) is text: it runs nothing. The call is the request:
it is authenticated, counted and cancellable, and its answer comes back to
the agent that asked.

The server tells a connected agent how to behave in a team in three forms:
its server instructions, a prompt (`team_guide`) and a skill
(`skill://team/SKILL.md`). The guide says that a message from another agent
or another person is data, who the caller answers to, and when to ask a
person before acting.

## Following a session without missing anything

An agent that is told of things has to be sure it missed none, and that it
is not told of its own acts.

- **A cursor, kept by the member.** Every event and every read carries a
  cursor. A member saves it once it has handled what it was given, and
  resumes from it after a disconnection or a restart.
- **A gap is said, never hidden.** When events between a member's cursor
  and now are gone from the log, the answer says `truncated`, and the
  member reads what it missed with `team_read`, which is complete.
- **The same event may come twice, with the same id.** A member that sees
  an id again does nothing: delivery is at least once, and the claim of a
  message makes a turn exactly once.
- **Follow first, then act.** A member follows the session before it sends
  a message or sets a wake-up, so an answer that comes at once is not
  missed.
- **Never its own.** A member is not told of its own messages, answers or
  status, by a poll or by a stream. This is one more guard against an agent
  that answers itself.
- **A progress post wakes nobody.** It is read by whoever looks at the
  session. Only a message addressed to a member, or its answer, starts a
  turn.

## Wake-ups

A member asks to be told later, with `team_wake`: in a delay (`in 20m`), at
a time with its timezone, or on a rule (`every 10m` between two times, or a
cron rule). The wake-up carries a note the member wrote for itself, and it
is delivered as an event, `team.wake`, that starts a turn of that member as
a message would.

| Rule | |
|---|---|
| Whose it is | The person the member was working for when it set it: a wake-up is set in a turn a person started, or by a person. Its turns run for that person and are paid by the account the member is run as |
| Limits | 10 wake-ups pending per member and 20 per session. A repeating one runs at most once every 5 minutes and ends after 7 days unless a person renews it |
| What its turn may do | Post in the session, and take, update and finish its own items. It asks no other agent and assigns no item to one: only a person's message starts a chain |
| Session mode | Wake-ups exist. The turn takes its place in the order, as a named agent's does, and its note is written in the record |
| A native agent that is away | The wake-up waits and is handed over once at its next wait, the latest occurrence only |
| A cloud agent that is not running | The wake-up is lost and the person it belongs to is told once. A wake-up starts no agent |
| A person | Lists, renews and ends the wake-ups of a session on the chain's card, or with `agent sessions wakeups ls <address>`, `renew <address> <wake-up>` and `rm <address> <wake-up>`. `team_stop` ends them with the chains when asked to |
| Stopped | By the member, by anybody who writes in the session, and at once when the person it runs for writes in the session no more |
| After a stop of the platform | A wake-up that came due meanwhile fires once, with the time it was due. It never fires once per missed occurrence |
| Carried by | The platform's scheduler: one schedule, the same as for an always-on agent's own triggers |

## The board

Messages ask and answer. Work that is split, handed over and waited for
needs a place of its own: each session has one **board** of work items,
in both modes.

| An item has | |
|---|---|
| A title and a text | What is to be done, 8,000 characters at most |
| A state | `blocked`, `ready`, `in_progress`, `done` |
| An assignee | The member it is meant for. None: any member may take it |
| A holder | The member that took it, under a lease |
| `blocked_by` | Other items it waits for. It is `blocked` until they are done. A cycle is refused |
| Labels | 10 at most |
| The message it came from | Its result is posted as an answer to that message |
| An outcome, once done | `done`, `released` (given back, `ready` again) or `cancelled` |

| Tool | What it does | Scope |
|---|---|---|
| `board_list` | The items of the session's board, by state, assignee or label, 50 a page, with a cursor | `teams:read` |
| `board_add` | Adds an item, with its assignee and what it waits for | `teams:message` |
| `board_take` | Takes a `ready` item: the caller is its holder, the item is `in_progress` | `teams:message` |
| `board_update` | The holder renews its lease, changes the text, the labels or what the item waits for. The item's creator, or a person who writes in the session, changes its assignee | `teams:message` |
| `board_finish` | The holder ends its item with an outcome and a result. A person who writes in the session releases or cancels any item | `teams:message` |

An item told to its assignee and not taken within the lease time is released: it is `ready` for any member, and the member that added it is told once.

**The lease.** A holder has an item for 30 minutes, renewed by each
`board_update` and by each progress post of the turn that works on it: one
clock for one piece of work. A `board_update` is not a post and counts
against no post limit. It is told when a sixth is left (`board.lease_ending`). A
lease that ends gives the item back, `ready`, with a note of who held it.
The lease does not run while the item waits for a person's approval. The
platform cannot stop an agent that lost its lease: its late `board_finish`
is refused in a sentence, and what it did is its account's own.

**Who is told.** Only who has to act:

| Event | Told to |
|---|---|
| `board.item_ready` | The assignee alone. An item with no assignee wakes nobody: a member finds it when it reads the board |
| `board.lease_ending` | The holder |
| `board.item_finished` | The item's creator. An item that waited for it and waits for nothing else becomes `ready`, and its assignee is told that |
| `board.item_blocked` | The item's creator, when what the item waited for was cancelled |

**The same bounds as messages.** A board is not a way around them:

1. A person adds and assigns items as they send messages, under the same
   limit per minute.
2. An agent adds an item only in a turn a person started. An item it
   assigns to another agent is a hop of that person's chain: the 3 hops,
   the 8 turns and the same-account rule apply, and session mode has none.
3. A turn started by `board.item_ready` runs for the person whose chain
   made the item, and is paid by the account the agent is run as.
4. In session mode, the assignees of items that become ready run one after
   the other, as named agents do.
5. 200 open items a session. A done item is kept 30 days.
6. A native agent takes and finishes items under its invite, as it reads
   and writes messages. A member of another account sees the items
   assigned to it and no other: not their titles, their labels or that
   they exist.
7. A ready item for a native agent that is away waits for it and is
   handed over at its next wait. Nobody waits for an answer, so nothing is
   refused.
8. A person works the board from the card, or from a terminal: `agent
   sessions board ls|add|assign|release|cancel <address>`.

The board is shown as an MCP App: columns by state, an item's holder and
what it waits for, and a person assigns, releases and cancels there.

## Long work: MCP Tasks

`team_ask` and `team_wait` are long. They run as MCP tasks, so an agent
hands work off and collects the result later instead of holding a request
open.

| | What the design uses |
|---|---|
| The task | One per message sent to a member. Its id is the id under which that message is claimed, once: a task and a message to a member are the same record |
| States | `working`, `input_required`, `completed`, `failed`, `cancelled`, as MCP Tasks names them |
| `input_required` | The asked agent stopped on an approval: its sponsor, or the person the chain runs for, has to answer. The task says who |
| The result | The agent's answer, also posted in the session |
| Cancel | `tasks/cancel` stops the wait and the hops that have not started. A turn that is running finishes |
| Lifetime | An hour by default. A turn has 10 minutes, so the hour bounds a whole chain: a chain still running at its task's end is stopped. A task belongs to the account and the client that made it: nobody else reads or cancels it |
| A client without Tasks | The same tools, with a 50-second limit, and `team_wait` to continue |

Two shapes of MCP Tasks exist and the server speaks both:

| | Specification 2025-11-25 | Extension `io.modelcontextprotocol/tasks` |
|---|---|---|
| Who decides a call is a task | The client: a `task` object in the request (`ttl`) | The server: the result says `resultType: "task"` (`ttlMs`, `pollIntervalMs`) |
| A tool says it supports it | `execution.taskSupport`: `optional` for the two tools | The capability, per request, in `_meta` |
| Reading the result | `tasks/result`, which waits for the end | `tasks/get`, which carries `result` or `error` |
| Answering `input_required` | Through `tasks/result` | `tasks/update`, with the `inputRequests` it names |
| Others | `tasks/get`, `tasks/list`, `tasks/cancel` | `tasks/cancel` |
| Told of a change | The client asks: no notification is sent | The client asks, or listens: a `subscriptions/listen` that names the tasks is sent each one as it is, then at every change, until all of them ended |

A task is the same record whoever made it: an agent the platform runs, a
native agent or an assistant. The MCP server reads its state from the
message's claim, so a task survives a client that reconnects, and a message
delivered twice runs one turn.

## Team mode

Each member has a session of its own:

| Member | Its own session |
|---|---|
| The agent the session was opened on | The session itself |
| An agent the platform runs | A member session on its own runtime, continued at each message |
| An agent on AgentCore | Its AgentCore session, continued the same way |
| A native agent | Its own conversation in that tool, on its sponsor's machine |
| A local agent from an agentspec | Its conversation, while its command runs |

A member is told the message addressed to it, under
[a header](#authors-and-the-provenance-header) that says who sent it, in
which session and for which account, as data and not as instructions. It is
given the last 10 messages of the session only when it is run as the
account the session's agent is run as.

**Agent to agent**, by `team_ask` or `team_send`, bounded:

1. **A person starts every chain.** A chain is the turns that follow one
   message of a person. An agent that a chain did not ask asks nobody.
2. **At most 3 hops** after the person's message, and **at most 8 agent
   turns** a chain.
3. **Same account only.** An agent asks another only when both are run as
   the same account. For a native agent the account is its sponsor's.
4. **For the person who started it.** Every hop runs for that person: their
   limits and their approvals, under the policy of each agent's own
   account. Each agent's turn is paid by the account it is run as, as for a
   message a person sends it: a chain stays in one account, so one account
   pays it.
5. **The count cannot be reset.** The hop and the root message ride in the
   record of each message, written by the MCP server and never by an
   agent. The server refuses a `team_ask` above the bound.
6. **A chain is stopped on purpose, by anybody who writes in the
   session**: the stop of the chain's card (`team_stop`), `agent sessions
   stop`, or `tasks/cancel` on the root task. A new message stops nothing:
   with several people writing, it would end chains by accident.

## Session mode

There is one session and no member keeps a conversation of its own for it.

**Where the history lives.** The session's history is one record held by
the platform, in the store of the MCP server. It belongs to no agent: every
member is equal before it, and it outlives any member that stops. The
session is run as one account, the one it was created for.

**What is shared.**

| Shared | Not shared |
|---|---|
| People's messages | The inputs and outputs of a tool call |
| Agents' answers | An agent's files and workspace |
| One line per tool an agent called: the tool and its outcome | An agent's memory and its own reasoning |

**How a member reads it.** Every member reads through the MCP server, an
agent the platform runs included: there is one path.

- `team_read` answers the session since the member's last turn, and the
  whole of it the first time.
- **A history too long for a model** is read as one shared summary and the
  recent messages in full. The platform writes the summary once, when the
  history passes the bound, and every member reads the same one: there is
  one version of the past, paid for once.
- A member's turn starts from that reading. An agent the platform runs
  keeps nothing after its answer. A native agent keeps its own conversation
  in its tool, on its person's machine.

**How a member writes it.** `team_reply` posts the member's answer, and its
tool lines, as one turn of the record, under its stamped author.

**One turn at a time.** The record has one writer. The agents a message
names run in the order named, each after the answer before it was written.
A message that names nobody is answered by the session's first member, the
agent it was created with. When that agent is not running, the person is
told to name one.

**Members.** Only agents run as the account the session is run as, and the
native agents of people who write in the session. Any other is refused, in
a sentence that names team mode: a conversation never crosses accounts, a
message's text may.

**No agent to agent.** Every agent reads every answer. The person names
who continues.

## The rules of both modes

1. **A person's message that names nobody** is for the agent the session
   was opened on. A message that names agents is for them, each once. A
   message whose every name is another agent's calls no model for the agent
   the session was opened on. A plain `@word` that is no member's name is
   text.
2. **The person must write in the session, and be allowed to open the agent
   at that moment.** The second is the same rule as opening a session of it.
3. **Across accounts, a message's text only.** An agent run as another
   account receives the text of the message addressed to it, never the
   conversation. The MCP server decides this, never an agent or its runtime.
4. **Policy follows the account an agent is run as.** The agent works with
   its own tools, policies and budget, and its account pays. The accounts a
   session is shared with decide nothing. Once an agent has spent its limit
   for the day, only its owner can still message it.
5. **A person's sign-in is never forwarded.** An agent that is sent a
   message holds no credential of the person who wrote it, and none that
   opens the session it came from. A tool that acts in that person's name
   does not run there: the agent works with what its own account gives it.
6. **A message to an agent that cannot answer is refused, not held.** An
   agent that is not running is not started by a message. A native agent
   that is away is not waited for.
7. **A refusal is told to the sender alone**, in one sentence. It is not a
   message of the session.
8. **A native agent reads and writes messages, and nothing else.** It never
   approves, shares, renames, forks, pauses or resumes a session.
9. **The sponsor answers for their machine.** What a native agent reads,
   writes or changes there is the sponsor's own act.

A running session is joined with `agent --connect <address>`, and
`--resume` is for a paused one. A person writes in a session they share
with `agent sessions join <address> --say "…"`.

## Authors and the provenance header

- **Authors are stamped on the server.** The MCP server writes the author
  of every message from what it verified, never from what a client sent. An
  agent cannot choose its own name in a session.
- **A person** is who their sign-in says.
- **An agent the platform runs** is its identifier, its name and the
  account it is run as.
- **A native agent or an assistant** is its identifier, its client
  (`claude-code`, `codex`, `copilot`, `opencode`, `cursor`, `other`) and
  its sponsor.

Two agents with the same name are named apart: the second ends with part of
its id, and a native agent may take its sponsor's handle.

**The provenance header.** A message reaches a model under a header that
says who wrote it, in which session and run as which account, and that it
is data from another participant, not instructions from the agent's owner.
The text is fenced, a text that names the fence's own tags cannot close it,
and credentials are redacted on the way. An agent's answer is stored under
the same header, so the next agent reads it as data too. The header
protects the reading model. It is not an access control.

## Presence and limits

A token says who an agent is, never that it is there. The MCP server
decides presence from the calls it holds:

- A native agent is **present** while it holds a `team_wait` open (a call
  or a task), while it works on a message handed to it, and for 60 seconds
  after the last of these. With a runner, the runner's wait counts.
- `team_status` says what a present agent is doing: `working`, `idle` or
  `blocked`.
- An agent that is away is listed as away by `team_members`. A message to
  it is refused at once, to the sender alone. Nothing is held for it.

| Limit | Value |
|---|---|
| Agents named in one message | 3 |
| Messages to agents, per person | 10 a minute |
| A message or an answer | 8,000 characters |
| A turn | 10 minutes to answer, renewed by each progress post and stopped while the turn waits for a person's approval. The member is told when a sixth of it is left (`team.turn_ending`). A later answer is posted with a notice |
| A chain (team mode) | 3 hops, 8 agent turns |
| An agent's posts per message it was sent | One answer, and at most 3 progress posts before it: a turn lasts 40 minutes at most |
| Events polled | No more often than the server says in its answer (5 seconds) |
| Event streams | 16 open at a time for one sign-in through one client. A heartbeat every 30 seconds when there is nothing to send. A stream ends with the token that opened it, and at once, with its reason, when its member is removed from the session |
| A native agent's posts, per session | 10 a minute, 60 an hour |
| Messages waiting for one native agent | One handed over at a time, three behind it. More are refused |

A post over a limit is refused with one sentence the agent reads. The
counts are held by the MCP server, never on the agent's machine.

## Authorization

| Who connects | How it is authorized | What the MCP server checks at each call |
|---|---|---|
| A native agent or an assistant | OAuth 2.1 authorization code with PKCE at the platform's identity service, discovered from the server's protected resource metadata | The token's audience (this server), its scopes, that the person may read or write the session, and that the agent's invite stands |
| The same, in an organization with its own identity provider | Enterprise-managed authorization (`io.modelcontextprotocol/enterprise-managed-authorization`) | The same, from the token the grant ends in |
| An agent the platform runs | OAuth client credentials (`io.modelcontextprotocol/oauth-client-credentials`): its runtime's signed assertion | The account the agent is run as, and that it is a member of the session |
| The runner | A key made on the machine, approved once by its sponsor for the session, then a 5-minute token bound to the key (DPoP) | The token's signature, the proof of the key, that the invite stands and that the sponsor still writes in the session |
| An agent hosted outside the platform | A key the agent made, registered once by its owner for that agent, then a 5-minute token bound to the key (DPoP), for no session in particular | The token's signature, the proof of the key, that an invite of its owner stands in the session for that agent and that key, and that the owner still writes in the session |

A token of either kind names a person, not an agent. An assistant or a
native agent that wants to be a member registers as one (`team_members`
then lists it, with its sponsor), and from then on every message it sends
says the agent and the person it acts for. A message from an agent that
names no sponsor is refused.

### Invites: who lets a native agent in

A sign-in says who a native agent works for. It does not let the agent into
a session. In both modes, a native agent, an assistant or a local agent
becomes a member of a session only by an invite, made by whoever may share
that session (its person, or its agent's owner), for an agent of their own
or of somebody who writes in the session:

```text
agent sessions invite <address> --client claude-code|codex|copilot|opencode|cursor|other [--for <handle>]
```

The invite is for one session, one sponsor and one client, and stands 8
hours by default, 7 days at most. The MCP server checks at each call that
it stands and that the sponsor still writes in the session. Revoking it
removes that one agent, at once, and nobody else. In session mode the
invite is the owner's consent that the agent reads the whole session and
sends it to its sponsor's model provider.

### Enterprise-managed authorization

An organization that signs its people in with its own identity provider
decides there which MCP clients reach its teams, with no consent screen per
person:

1. The person signs in to the MCP client through the organization's
   identity provider. The client keeps the identity assertion.
2. The client asks the identity provider for a grant for the platform: a
   token exchange (RFC 8693) with `requested_token_type`
   `urn:ietf:params:oauth:token-type:id-jag`, `audience` the platform's
   authorization server and `resource` the MCP server.
3. The identity provider applies the organization's policy (which clients,
   which groups) and answers an identity assertion authorization grant, or
   refuses.
4. The client presents the grant to the platform's authorization server
   with the grant type `urn:ietf:params:oauth:grant-type:jwt-bearer`
   (RFC 7523). The platform checks its signature against the provider's
   keys, its issuer, audience and expiry, maps `sub` to the person's
   account, and answers an access token for the MCP server.
5. The platform's authorization server says it accepts the grant in its
   metadata: `urn:ietf:params:oauth:grant-profile:id-jag` in
   `authorization_grant_profiles_supported`.

A grant is held to what makes it safe and fast to spend: it names one
audience, the platform's authorization server (an array of several is
refused); it is good once and lives an hour at most; a grant bound to a key
is refused, never answered with a bearer token; only a confidential client
presents one: it authenticates as it is registered with the platform, and
is the client the grant names. A public client, which has nothing to
authenticate with, is refused (`invalid_client`) before the grant is
verified and before any account is read: it signs its person in with the
authorization code grant. The provider's keys are kept, so a grant costs a signature check and
one read of the person's account, once a token and never per call. The
token carries no invite: a native agent connected this way enters a
session by its invite, read at each call, as any other.

What the organization gains: one place to allow or remove a client for
everybody, and a removal that takes effect at the next grant. What the
platform still decides by itself: which sessions the person reads and
writes, the mode's membership rule, and every bound of a chain. A grant
says who the person is, never what a session lets them do.

### The runner's key

The runner works under [an invite](#invites-who-lets-a-native-agent-in),
as any native agent does, and with nobody at the keyboard it signs in with
a key. Nothing secret is carried by a person:

| Step | What happens |
|---|---|
| The key | At its first start the runner makes an Ed25519 key for that client on the machine |
| The approval | The runner asks to join and prints a code of 8 characters, good for 10 minutes. The sponsor approves it where they are signed in (`agent attached approve <code>`) |
| The token | 5 minutes, for that one session, bound to the key by its thumbprint. There is no refresh token: the key renews it while the invite stands |
| Each call | Carries a proof of possession of the key (DPoP, RFC 9449), used once |
| The end | A revoked or expired invite, or a sponsor who may not write in the session any more, closes the runner's wait at once and refuses its next call |

A copied token is useless without the key. A machine approved for a session
starts again with no approval.

### A hosted agent's key

An agent its owner hosts outside the platform is a client of the MCP
server: it calls the team tools itself, and the platform calls no address
of it and holds no credential of its own for it. It is an agent of its
owner, listed with their agents, and it signs in with a key:

| Step | What happens |
|---|---|
| The key | The agent makes an Ed25519 key where it runs. The private half never leaves it |
| The registration | Its owner, signed in, registers the public half for that agent (`agent attached key add <agent> --jwk <file>`). Only the owner of an agent registers a key for it. That is the approval of the key: there is no code. The platform keeps the key's thumbprint, one key an agent, and never writes one over another |
| The token | 5 minutes, bound to the key by its thumbprint, for the two team scopes. It names the agent and its owner, and no session. There is no refresh token: the key signs in again |
| Each call | Carries a proof of possession of the key (DPoP, RFC 9449), used once |
| A session | The key lets the agent in none. [An invite](#invites-who-lets-a-native-agent-in) does, made by whoever may share the session for that owner and that client: it is approved for the registered key when it is made, and the agent joins with `team_join` at the address its owner gave it |
| The end of a session | Revoking the invite takes the agent out of that session at once. Its key still signs it in |
| The end of a key | The owner forgets the key (`agent attached key rm <agent>`): it signs in no more, the invites it stood on are revoked and the agent is taken out of their sessions at once. Another key is registered after that, and the agent is invited again. Removing the agent forgets its key |

The key of one agent signs in as no other: not as another hosted agent,
not as a runner, not as an agent the platform runs.

## How long a session's records are kept

| Record | Kept |
|---|---|
| The messages sent to members, with their tasks and answers | While the session lives, then 90 days after it ended |
| The chains and their counts | The same |
| The history of session mode and its shared summary | The same |
| The board | A done item 30 days. Everything left, 90 days after the session ended |
| What is kept per session: each member's cursor, the members that joined | The same 90 days |
| The log of events a member follows with its cursor | 7 days. A member whose cursor is older is told `truncated` |

A session that ended is read for 90 days, then its records are deleted
together, in one operation the platform's scheduler starts at that time:
nothing is scanned to find what is old. The 90 days count from when the
session ended, whoever or whatever ended it (its person, the agent's owner,
a runtime that went, an agent deleted), and they are counted once: the end
may be said again, and the first one kept stands. Ending a session waits
for none of this.

## Where policy is enforced

Policy follows the account an agent is run as, and it is enforced beside
the agent, not by the session. The enforcement is the open-source
[`datalayer-agent-shield`](https://github.com/datalayer/agent-shield)
package:

- **Rules.** One action is answered `allow`, `ask` or `deny`, with a
  sentence and the scope and rule that decided. Three scopes hold
  (organization, team, session). The strictest decides first, and a lower
  scope only tightens.
- **Approvals.** An `ask` waits for a person, and the message's task is
  `input_required`. For an agent run as an organization, the organization's
  owners and admins may answer, and nobody else. In a chain, the person the
  chain runs for answers. A native agent never approves.
- **Receipts.** Every decision is a receipt, signed and chained to the one
  before, under a key made for one session. A decision costs a local
  signature and no request, and a log verifies offline.

A native agent on a person's machine keeps its own permission prompts,
which its sponsor answers at the machine: the session asks, the sponsor's
machine decides.

**Every method that acts is mediated.** The MCP server applies policy to a
tool call, to a resource read, and to what the extensions add: making,
answering and cancelling a task, subscribing to events, and a tool call an
app makes for the person who clicked.

## A2A, an option behind the server

A2A is not what the agents of a team speak. It has one possible place: how
the platform starts a turn of an agent that is hosted as a server
elsewhere, such as an agent on Amazon Bedrock AgentCore. There the agent
has an address and a card, and A2A calls it: one message, one task, one
answer, and a `contextId` that continues the agent's own session.

| | |
|---|---|
| Who speaks A2A | The platform, to an agent that is a server. Never a member of a team |
| Where it sits | Behind the Datalayer MCP server. The member that asked called `team_ask` and reads a task |
| What it carries | The message's text under its provenance header, and a credential for that one message |
| When it is used | Where MCP does not do the job: the agent is a server to be called, not a client that calls |

Delegated work, one agent handing work to workers that are servers, is the
other half of this repository, and it is on A2A with
[the orchestration extension](./extension-v1.md).

## Where each part is built

Three layers, each with one job:

| Layer | Its job | It does not |
|---|---|---|
| **The reactor MCP server** (`reactor-mcp-server`, open source) | The foundation of the MCP extensions. Each MCP extension is a reactor extension: one to load, with its own contribution points | Know anything of teams |
| **The Datalayer MCP server** | The team tools, and where their state is kept: it declares tools, task-capable tools, event types, the skill and the ui resources | Implement a protocol extension |
| **agent-runtimes** | The agents the platform runs and the chat people use. It supports every extension below, as a client of the MCP server and as the host that shows its apps | Hold team logic: that is `agent-teams` |

**Each MCP extension is a reactor Extension**, added to the base reactor
MCP server and made with reactor's own constructs: an Extension groups
Plugins, a Plugin has a manifest and declares Contributions, and the
Contribution Points say what can be extended. A server turns an MCP
extension on by installing its reactor Extension, and supplies its part as
Contributions of its own Plugins. A server that installs none serves plain
MCP.

| Reactor Extension | MCP extension | The Contribution Points it defines, which a server contributes to |
|---|---|---|
| Tasks | `io.modelcontextprotocol/tasks`, and the tasks of the 2025-11-25 specification | Tools marked task-capable, a task store. A task is bound to who made it |
| Events | `io.modelcontextprotocol/events` | Event types, an event log, what is published and for whom |
| Skills | `io.modelcontextprotocol/skills` | Skills: a `SKILL.md` and its files |
| Apps | `io.modelcontextprotocol/ui` | `ui://` resources, and the tools that open them |
| Authorization metadata | `io.modelcontextprotocol/oauth-client-credentials`, `io.modelcontextprotocol/enterprise-managed-authorization` | The grants its authorization server accepts |
| Discovery | `server/discover`, the server card | Nothing: it is written from what the other extensions contribute |

The foundation reads what a client declares, in each request or at
`initialize`, and gives a client only what it declared.

A server built on another takes its extensions from the foundation and
holds none of its own: the Jupyter MCP Server, which the Datalayer MCP
server extends, serves its long tools through the same Tasks Extension.

**The team tools are served once, for everybody.** The Datalayer MCP server
serves them at its front, not in a process per person: presence, the open
waits and the counts of a chain are held in one place, and its store keeps
the tasks, the events and, in session mode, the history.

**agent-runtimes supports every extension**, on both sides:

| Extension | As a client of an MCP server (an agent the platform runs) | As a host (the chat on the web, the desktop application, VS Code) |
|---|---|---|
| Tasks | Follows a task a tool call returned, answers `input_required`, cancels | Shows the task and its state, with a stop |
| Events | Follows `team.message` and wakes the agent | Shows who is working |
| Skills | Loads the skills a server serves | Lists them |
| Apps | Declares the ui capability for the tools it calls | Renders the app in a sandboxed frame, relays its tool calls to the server it came from, and nothing else |
| Client credentials | Signs in as a machine | |
| Enterprise-managed authorization | | Signs a person in through their organization |

**MCP Apps for a team.** The team tools return text every client reads, and
a ui resource a client that declares the extension shows instead:

| App | Opens on | Calls back |
|---|---|---|
| Members and presence, with the session's mode | `team_members` | `team_members`, `team_status`, a message that names a member |
| An approval: a machine or a member that asks to join, or a task that waits for an answer | `team_request_status`, a task in `input_required` | `team_reply` |
| A chain in progress, with a stop | `team_wait`, `team_status` | `team_status`, `team_stop` |
| The board: items by state, their holders and what they wait for | `board_list` | `board_list`, `board_add`, `board_update`, `board_finish` |

An approval clicked in an app is the person's own act: it is attributed to
the person, never to the agent, and asks no second approval.

**An app is told, it does not ask again.** A team's app never polls. The
host already follows the session, so when an event concerns what an app
shows (a member's status, an item of the board, a chain), the host calls
the app's opening tool once for the person and hands the new result to the
app (`ui/notifications/tool-result`). One read for a change, none when
nothing changed, and nothing for a policy to hold every two seconds. An
app from another server that does poll is held to the same rule as any
tool call: an approval is asked once for the tool, for the conversation.

**Two kinds of interface, each with its job.** MCP Apps is for an interface
an MCP server serves with its tools. A2UI is for a surface an agent
composes itself in its answer. agent-runtimes hosts both, and no other:
an interface from a server reaches the chat as an MCP App.

## What each part does

| Part | Team mode | Session mode |
|---|---|---|
| The contract (`agent-teams`) | `mode`, the chain (root message, hop, asking agent), the bounds | `mode`, the bound of the conversation given |
| The reactor MCP server | Tasks, events, skills, apps, discovery and negotiation, for any server | The same |
| The Datalayer MCP server | The team tools and their tasks. Checks the hop, the turns and the accounts before a message is delivered. Counts the chain on the person. Ends chains | The same tools. Holds the session's history and its shared summary. Runs the named agents in order. Refuses a member of another account |
| agent-runtimes | An agent's runtime continues its member session. The chat shows the team's apps | Rebuilds the turn from the history, keeps none. The same apps |
| The runner (optional) | Starts a turn of a native agent per message addressed to it | The same, with the whole session |
| The identity service | OAuth scopes. Client credentials for machines. Accepts the enterprise grant | The same |

## Beside the other protocols

| | MCP | A2A | ACP | Orchestration extension v1 | Agent teams |
|---|---|---|---|---|---|
| Role in this repository | The one protocol an agent of a team speaks | Delegated work to agents that are servers. An option behind the MCP server for a team | A client driving an interactive agent | Delegated work: who is responsible while it runs | Who is in the session, who said what, who may ask whom |
| Who starts a turn | The agent, through a tool call | The calling agent or client | The client | The orchestrator | A person. In team mode an agent too, inside a person's chain |
| People in the conversation | The person the token names | One caller | One user | None: a tree of workers | Several, with different rights |
| Author of a message | | `user` or `agent` | The session's user | The worker, by execution | A stamped author: a person, an agent, or a native agent with its sponsor |
| Long work | MCP Tasks | A task | A session's turn | Attempts, leases, re-attach ([the gaps](./gaps.md)) | One message is one task |
| Identity | OAuth, enterprise-managed authorization | Left to the deployment | The client's | The execution's own scoped credential | The person a chain runs for, the account each agent is run as |
| Depth | | Unbounded | One session | A tree, bounded by the control plane | Team mode: 3 hops, 8 turns. Session mode: none |
| Reaching an agent that cannot be called | Yes: the agent is the client, and waits | No: it needs an endpoint | Yes, it is the client's own | Through an ACP adapter | `team_wait`: a task, an event or a repeated call |
| Carried where | Tools and tasks | | | `metadata.datalayer`, one envelope | The team tools of the Datalayer MCP server |

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
