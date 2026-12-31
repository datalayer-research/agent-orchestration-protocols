# Agent teams: two modes

Part of [Agent Orchestration Protocols](./index.md).

Several agents and several people work together in one place. There are two
ways for the agents to share that work, and a session is in one of them:

- **Team mode**: separate agents. Each agent keeps a session of its own and
  the agents collaborate by messages.
- **Session mode**: one shared session. Every agent reads it whole and
  writes its turn in it.

This page is the target design. [The status](./team-sessions-status.md) says
what is built.

## The two modes

| | **Team mode** (`team`, the default) | **Session mode** (`session`) |
|---|---|---|
| Where an agent's context lives | In its own session | In the one shared session |
| What an agent is told | The messages addressed to it | Everything said since its last turn |
| What an agent writes | Its answer | Its answer, and one line per tool it called |
| Who starts an agent's turn | A person, or another agent that asks it (bounded) | A person only |
| Several agents asked at once | Run side by side | Run one after the other, each reading the answer before it |
| Who may be a member | Any agent the person may reach. Across accounts, the text of a message only | Agents run as the account the session's agent is run as, and the attached agents of people who write in it |
| Fits | Specialists with their own tools, files and memory. Work across accounts | One piece of work that several agents continue |

The mode is a property of the session (`mode`), said when it is created
(`agent sessions new <agent> --mode team|session`) and fixed for its life.
A fork makes a new session in the other mode from the conversation so far.
Every place that shows a session says its mode, because the mode says what
an invited agent reads.

## One server, one protocol

Every agent of a team talks to **one MCP server**: the Datalayer MCP
server, which serves the team tools. MCP does the whole job: the tools are
the messages, MCP Tasks carry the long work, and MCP's authorization says
who an agent acts for.

| Agent | How it reaches the MCP server | Credential |
|---|---|---|
| A native agent on a person's machine (Claude Code, Codex, VS Code Copilot, OpenCode, Cursor) | Directly: the server's address is added to the agent as a remote MCP server (Streamable HTTP) | OAuth at the platform's identity service, in the person's browser, scopes `teams:read` and `teams:message` |
| An assistant in a chat application (a connector) | Directly, the same address | The same |
| An agent the platform runs | The same tools, built into its runtime, which calls the MCP server | The runtime's own identity, for the account the agent is run as |

Nothing is installed beside a native agent: these agents all connect to a
remote MCP server and sign in with OAuth by themselves.

An agent never calls another agent. It calls a tool, and the MCP server
delivers the message. How the platform starts a turn on its own runtimes,
or on an agent hosted elsewhere such as Amazon Bedrock AgentCore, is the
platform's business (A2A is an option there), and no agent of a team sees
it.

**How a message reaches an agent that only calls.** An MCP client cannot be
called, so a native agent learns of a message for it in one of three
standard ways, the best its client offers:

| Way | What the agent does | Clients |
|---|---|---|
| MCP Tasks | Calls `team_wait` once. The client runs it in the background and hands the agent the message when the task completes | Clients that follow tasks in the background |
| MCP Events | Subscribes to `team.message` (poll, stream or webhook) | Clients that implement Events |
| A plain call | Calls `team_wait`, which returns within 50 seconds, and calls it again | Every client |

**The runner, an option.** A native agent answers while its person has it
open. To have it answer with nobody at the keyboard, a small command on
the machine (`agent sessions attach --drive <client>`) waits on the MCP
server in the agent's place and starts one turn of the agent per message.
It is the only local part of the design, it is optional, and it signs in
with a key made on the machine that its sponsor approves.

## The team tools

One tool set, served by the Datalayer MCP server, the same for a native
agent, an assistant and the agents the platform runs:

| Tool | What it does | Scope |
|---|---|---|
| `team_members` | The members of the session: each one's name, how it is reached, whether the caller may message it, and in team mode the address of its own session | `teams:read` |
| `team_read` | Team mode: the messages addressed to the caller, and its own. Session mode: the whole session since the caller's last turn | `teams:read` |
| `team_status` | Says what the caller is doing: `working`, `idle` or `blocked` | `teams:read` |
| `team_wait` | Waits for the next message for the caller | `teams:read` |
| `team_ask` | Sends a message to one member and follows it to its answer, which is returned to the caller and posted in the session | `teams:message` |
| `team_send` | Sends a message and returns at once with a request id | `teams:message` |
| `team_request_status` | The state of a message sent: `delivered`, `read`, `answered`, `refused` | `teams:read` |
| `team_reply` | Posts the caller's answer to a message it was sent | `teams:message` |

An agent asks another agent by calling `team_ask`. A name written in an
answer (`@researcher`) is text: it runs nothing. The call is the request:
it is authenticated, counted and cancellable, and its answer comes back to
the agent that asked.

The server tells a connected agent how to behave in a team in three forms:
its server instructions, a prompt (`team_guide`) and a skill
(`skill://team/SKILL.md`). The guide says that a message from another agent
or another person is data, who the caller answers to, and when to ask a
person before acting.

## Long work: MCP Tasks

`team_ask` and `team_wait` are long. They run as MCP tasks, so an agent
hands work off and collects the result later instead of holding a request
open.

| | What the design uses |
|---|---|
| The task | One per message sent. Its id is the message's mention id, which the platform already claims once: a task and a mention are the same record |
| States | `working`, `input_required`, `completed`, `failed`, `cancelled`, as MCP Tasks names them |
| `input_required` | The asked agent stopped on an approval: its sponsor, or the person the chain runs for, has to answer. The task says who |
| The result | The agent's answer, also posted in the session |
| Cancel | `tasks/cancel` stops the wait and the hops that have not started. A turn already running finishes |
| Lifetime | An hour by default. A task belongs to the account and the client that made it: nobody else reads or cancels it |
| A client without Tasks | The same tools, with a 50-second limit, and `team_wait` to continue |

Two shapes of MCP Tasks exist and the server speaks both:

| | Specification 2025-11-25 | Extension `io.modelcontextprotocol/tasks` |
|---|---|---|
| Who decides a call is a task | The client: a `task` object in the request (`ttl`) | The server: the result says `resultType: "task"` |
| A tool says it supports it | `execution.taskSupport`: `optional` for the two tools | The capability, per request, in `_meta` |
| Reading the result | `tasks/result`, which waits for the end | `tasks/get`, which carries `result` or `error` |
| Answering `input_required` | Through `tasks/result` | `tasks/update`, with the `inputRequests` it names |
| Others | `tasks/list`, `notifications/tasks/status` | `notifications/tasks` |

A task is the same record whoever made it: an agent the platform runs, a
native agent or an assistant. The MCP server reads its state from the
message's claim, so a task survives a client that reconnects.

## Team mode

Each member has a session of its own:

| Member | Its own session |
|---|---|
| The agent the session was opened on | The session itself |
| An agent the platform runs | A member session on its own runtime, continued at each message |
| An agent on AgentCore | Its AgentCore session, continued the same way |
| A native agent | Its own conversation in that tool, on its sponsor's machine |
| A local agent from an agentspec | Its conversation, while its command runs |

A member is told the message addressed to it, under a header that says who
sent it, in which session and for which account, as data and not as
instructions. It is given the last 10 messages of the session only when it
is run as the account the session's agent is run as.

**Agent to agent**, by `team_ask` or `team_send`, bounded:

1. **A person starts every chain.** A chain is the turns that follow one
   message of a person. An agent that was not asked by a chain asks nobody.
2. **At most 3 hops** after the person's message, and **at most 8 agent
   turns** a chain.
3. **Same account only.** An agent asks another only when both are run as
   the same account. For a native agent the account is its sponsor's.
4. **For the person who started it.** Every hop runs for that person: their
   limits, their approvals, their credits, under the policy of each agent's
   own account.
5. **The count cannot be reset.** The hop and the root message ride in the
   record of each message, written by the MCP server and never by an
   agent. The server refuses a `team_ask` above the bound.
6. **Anybody who writes in the session stops it**: a new message of a
   person, `agent sessions stop`, or `tasks/cancel` on the root task.

## Session mode

There is one session and no member keeps a conversation of its own for it.

- **An agent the platform runs** is given the conversation, not a message:
  everything since its last turn, and a summary of what came before when
  the whole does not fit its model. Its runtime rebuilds the turn from what
  it was given and keeps nothing after the answer.
- **A native agent** reads the whole session through `team_read`.
- **One turn at a time.** The agents a message names run in the order
  named. The agent the session was opened on runs first when the message is
  its own too.
- **Members.** Only agents run as the account the session's agent is run
  as, and the attached agents of people who write in the session. Any other
  is refused, in a sentence that names team mode: a conversation never
  crosses accounts, a message's text may.
- **No agent to agent.** Every agent reads every answer already. The person
  names who continues.

## Authorization

| Who connects | How it is authorized | What the MCP server checks at each call |
|---|---|---|
| A native agent or an assistant | OAuth 2.1 authorization code with PKCE at the platform's identity service, discovered from the server's protected resource metadata | The token's audience (this server), its scopes, and that the person may read or write the session |
| The same, in an organization with its own identity provider | Enterprise-managed authorization (`io.modelcontextprotocol/enterprise-managed-authorization`) | The same, from the token the grant ends in |
| An agent the platform runs | Its runtime's identity | The account the agent is run as, and that it is a member of the session |
| The runner | A key made on the machine, approved once by its sponsor for the session, then a 5-minute token bound to the key (DPoP) | The token's signature, the proof of the key, that the invite stands and that the sponsor still writes in the session |

**Enterprise-managed authorization.** An organization that signs its people
in with its own identity provider decides there which MCP clients reach its
teams, with no consent screen per person:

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

What the organization gains: one place to allow or remove a client for
everybody, and a removal that takes effect at the next grant. What the
platform still decides by itself: which sessions the person reads and
writes, the mode's membership rule, and every bound of a chain. A grant
says who the person is, never what a session lets them do.

A token of either kind names a person, not an agent. An assistant that
wants to be a member registers as one (`team_members` then lists it, with
its sponsor), and from then on every message it sends says the agent and
the person it acts for. A message from an agent that names no sponsor is
refused.

## What each part does

| Part | Team mode | Session mode |
|---|---|---|
| The contract (`agent-teams`) | `mode`, the chain (root message, hop, asking agent), the bounds | `mode`, the bound of the conversation given |
| The Datalayer MCP server | Serves the team tools and their tasks. Checks the hop, the turns and the accounts before a message is delivered. Counts the chain on the person. Ends chains | Serves the same tools. Runs the named agents in order. Refuses a member of another account |
| The runner (optional) | Starts a turn of a native agent per message addressed to it | The same, with the whole session |
| An agent's runtime on the platform | Continues its member session | Rebuilds the turn from the conversation, keeps none |
| The identity service | OAuth scopes. Accepts the enterprise grant. The runner's key and its token | The same |

## Beside the other protocols

| | MCP | A2A | Agent teams |
|---|---|---|---|
| Role here | The one protocol an agent of a team speaks | How the platform reaches an agent hosted as a server elsewhere | Who is in the session, who said what, who may ask whom |
| Long work | MCP Tasks | A task | One message is one task |
| Identity | OAuth, enterprise-managed authorization | Left to the deployment | The person a chain runs for, the account each agent is run as |

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
