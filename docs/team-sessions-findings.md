# Agent teams: the reasons for the design

Part of [Agent Orchestration Protocols](./index.md).

Why [agent teams](./team-sessions.md) have the shape they have, for anybody
building a place where several people and several agents work together.
Each section is a finding, and the decision of the design that follows from
it. What runs is on [the status page](./team-sessions-status.md).

## The members of a team are clients, so the protocol is MCP

**1. A native agent cannot be called.** A person's Claude Code, Codex or VS
Code Copilot has no endpoint, and it is often idle inside an interactive
program. A2A reaches an agent at an address. A laptop has none.

**2. Every native agent is an MCP client that signs in by itself.** They
all connect to a remote MCP server over Streamable HTTP and run OAuth in
the person's browser. So a team tool served by one MCP server reaches all
of them with nothing installed beside them, and a local process that
translates between a session and a native agent has no job left.

**3. One tool set serves every kind of member.** An agent the platform
runs, a native agent and an assistant call the same tools. The rules (who
may ask whom, the bounds, the limits) are then checked in one place, the
server, whatever called.

**4. A2A does one job well, and it is another job.** One message to one
agent that answers with one text, a card, a task and a `contextId` that
continues the agent's own session: that fits an agent hosted as a server.
So A2A stays [an option behind the MCP server](./team-sessions.md#a2a-an-option-behind-the-server),
for the platform to start a turn of such an agent, and for
[delegated work](./strategy.md).

## What A2A cannot say when people are in the conversation

| Need | A2A | The design |
|---|---|---|
| Whose words these are | A request is authenticated as whoever calls the endpoint. With several people, the caller is a service and the words are a person's | The MCP token names the person. The server stamps the author |
| An author on every message | A role, `user` or `agent`. Enough for two parties, not for three people and four agents | A stamped author: who, of which kind, run as which account, and for a native agent its sponsor |
| An answer returned to the session | The answering agent would call the session, which then needs an address, as a push notification needs a webhook | The answer is a task's result, read by whoever asked. The agent asked holds no credential for the session |
| Waiting for a person | `input-required` says a task waits, not for whom. A native agent stopped on a permission prompt waits for its sponsor, who may not be the person who asked | The task is `input_required` and says who has to answer |
| The attempt | Neither a task id nor a context id identifies the attempt ([gap 5](./gaps.md)) | One claim per session, message and agent. The task is that record |

The rule that makes an author trustworthy is not a protocol rule: **the
author is stamped by the server that holds the session, from what it
verified**, and an author sent by a client is overwritten.

## Delivery needs a claim and a key

A message to a member is claimed once per session, message and agent, and
the turn it starts is keyed on the same three values.

- The **claim** is a lease, longer than the 10 minutes an agent is given to
  answer, so that a claim is normally ended by whoever made it. A claim
  past its lease may be claimed again. Without a lease, a server that stops
  between the claim and the end leaves the message claimed for ever.
- The **turn** is idempotent on its key. A message claimed again never runs
  twice.
- The **task** reads its state and its result from the claim. So a client
  that reconnects finds its task, and an answer given while nobody listened
  is still read: a turn is never billed for an answer that reaches nobody.

## An answer is posted whole

MCP and A2A can both stream. An answer is still posted whole: people see
that an agent works, then its full text. A partial answer from another
account's agent has to be redacted and capped before anybody reads it, and
that is simpler and safer on a whole text.

## Agent to agent is a tool call

**A name in an answer is not a request.** An agent's answer may contain
any text, including text it was fed. If `@researcher` in an answer ran the
researcher, anything an agent quotes could run an agent. A tool call is
authenticated, counted, cancellable, and its answer returns to the agent
that asked.

**A chain needs bounds that an agent cannot move.** Agents that ask agents
loop, and spend. So a person starts every chain, a chain is 3 hops and 8
turns at most, and the count is written by the server in each message's
record, never by an agent.

**A chain needs one person to answer for it.** Every hop runs for the
person who started it: their limits and their approvals. Each turn is paid
by the account its agent is run as, one rule for a message from a person
and for a message from an agent. And anybody who writes in the session
stops it, on purpose: a new message that stopped a chain would end the
work of others by accident.

**A sign-in is not an admission.** A native agent that connects by itself
proves who it works for. Whether it may read a session is the decision of
whoever may share that session: an invite, in both modes, that names one
agent and is revoked for that one agent.

**Same account only.** A chain across accounts would let one account's
agent spend another's budget on its own initiative. Across accounts a
person sends a message's text, and that is all.

## The extensions belong to the foundation, the tools to the product

**A protocol extension written in a product is written again in the next
one.** Tasks, events, skills, apps and discovery are the same for any MCP
server. So each is an Extension of the open-source reactor MCP server, a
server turns one on by installing it, and the Datalayer MCP server
contributes only what is its own: the team tools, their event types, the
skill, the apps and the store.

**Discovery is written from what is installed.** A card or a
`server/discover` answer kept by hand drifts from what the server serves.
The foundation writes both from the Extensions installed and what was
contributed to them.

**An extension is never a requirement.** Client support for the extensions
differs from client to client and from release to release. The team tools
work on the core protocol alone, and each extension improves a client that
declares it.

**An interface a server serves is an MCP App.** A team has things to show
that text shows badly: who is present, a request to approve, a chain to
stop. Served as MCP Apps, they appear in every client that hosts apps, the
platform's own chat included, and the click is the person's act.

## Why two modes

**Answering every message is expensive and often useless.** An agent given
the whole conversation at every message pays one model call to say the
question was for somebody else. So in team mode an agent is told only the
messages addressed to it, and a message whose every name is another agent's
calls no model for the agent the session was opened on.

**A specialist keeps its own context.** Its tools, files and memory are in
its own session. Team mode leaves them there.

**Some work is one piece that several agents continue.** Then every agent
has to read everything, in order. That is session mode: one turn at a time,
each agent reading the answer before it.

**A conversation never crosses accounts.** An agent that reads the whole
session sends it to its own model provider. So session mode admits only
agents run as the session's account and the native agents of people who
write in it, and anything else is done in team mode, where a message's text
crosses and nothing more.

**The mode is fixed.** It says what an invited agent reads. A session whose
mode changed would have shown an agent what it was not invited to read.

## A person's sign-in is never forwarded

The obvious way to start a turn of an agent for a person is *as that
person*: forward their sign-in and let the agent's runtime open a session
for them. It is the least work, and it is wrong whenever the agent is
shared. That runtime belongs to another account, and it would hold a
credential that can do everything its person can do, far beyond one
message, for that credential's whole life.

| Decision | Reason |
|---|---|
| An MCP token is for one audience, the MCP server, with two scopes | It reads and messages teams. It opens nothing else |
| The platform starts a turn with a credential for that one message | It cannot open another session, call another service, or run other words |
| That credential is made from a fresh read of who may reach the agent | A list remembered for speed is not an authorization. Once a credential is the authorization, nothing downstream checks again |
| It is verified where it is presented, with published keys | One signature check, and no identity call per message |

**The consequence is accepted, not worked around.** An agent that is sent a
message holds no sign-in of the person who wrote it, so tools that act in
that person's name do not run there. That is what "policy follows the
account an agent is run as" means once a credential enforces it.

## For a process left alone on a laptop, a bearer is the weak design

A native agent with its person at the keyboard signs in as its client does:
OAuth with PKCE, a token for one audience and two scopes. The person is
there, and the client keeps the token.

The runner is another case. It works for hours with nobody there. Every
bearer design for it ends the same way: a secret that works from anywhere
until it expires, and something on disk that renews it.

| Alternative for the runner | Verdict |
|---|---|
| A one-time code redeemed with the sponsor's sign-in | The code is useless alone, which is good. The runner then holds the sponsor's sign-in to renew its token |
| Authorization code with PKCE | Protects the code on its way back. It answers "was the code intercepted", not "was the token copied", and needs a browser at every start |
| Device flow alone | Right for a machine without a browser. It ends in a bearer |
| A long-lived API key per agent | A secret on disk that works from anywhere until somebody remembers to delete it |
| A key made on the machine, with proof of possession on every call | **The design** ([the runner's key](./team-sessions.md#the-runners-key)). A copied token is useless without the key, and nothing secret is carried by a person |

**A revocation is decided where every call is checked.** A revocation that
depends on the revoking client telling somebody works only from the one
client that remembers to. The MCP server checks the invite and the
sponsor's right at each call, and closes an open wait at once. Where a
token cannot be recalled, its life is the whole exposure, which is the
argument for minutes.

**An organization wants one place to decide.** A consent screen per person
and per client gives an organization no say on which clients read its
teams. Enterprise-managed authorization moves that decision to its identity
provider, and a removal there takes effect at the next grant.

## A message is a prompt-injection channel

A message is a stranger's text put in front of somebody else's model. Where
the model is a native agent on a laptop, it is put in front of a model with
a file system.

**Quote it, and say what the quote is not.** A message reaches the model
under a header that says who wrote it, in which session, run as which
account, and that it is data from another participant and not instructions
from the agent's owner. The text is fenced, a text that names the fence's
own tags cannot close it, and credentials are redacted on the way. This
protects the reading model. It is **not an access control**: anybody who
may open the agent may type the same words into a session of their own.

**A name in a header cannot answer "did my own user write this?".** Names
can be chosen, and a text can imitate a header. What can be trusted is the
author the server stamped. An agent's answer is stored quoted under its
name too, so the next agent reads it as data.

**The quote is only as good as the server that stamps it.** That is one
more reason for one server: every author of every session is stamped by the
same service, from the token it verified.

**Say it three times.** A client reads server instructions, a prompt or a
skill, not always all three. The guide is served in the three forms.

## What a session may make a local agent do

The rule: **the session asks, the sponsor's machine decides.**

- **A native agent keeps its own permission prompts**, which the sponsor
  answers at the machine.
- **The runner runs read-only** unless the sponsor starts it with
  `--sandbox workspace-write`. A command the sandbox refuses fails: nobody
  is there to approve it.
- **The MCP token gives two scopes**, to read and to message teams. It
  gives a native agent nothing else of its sponsor's on the platform.

Not covered by any of this: a native agent its sponsor gave a shell runs as
the sponsor's OS account and reads whatever that account reads.

One more exposure is not about the machine. A native agent sends what it
reads to *its sponsor's* model provider. In session mode that is the whole
session, and for a session whose agent is run as an organization it is a
provider the organization did not choose. So invite into session mode only
an agent that may read it all, and use team mode otherwise.

**Why not type into the native agent's terminal.** Typing a collaborator's
words into a terminal removes the line between data and instruction. The
text lands exactly where the sponsor's own instructions do, with no
structure the client understands, and with a mistaken state it can answer
an approval dialog. Reading an answer off a screen would post whatever is
on it. Both are fine for one person and their own agents. Neither survives
a second person.

## Reaching an idle native agent

Reading and writing is easy: every native agent is an MCP client. Reaching
one *while it is idle* differs from client to client, and changes with
their releases.

| Finding | Decision |
|---|---|
| Some clients follow a task in the background, some implement Events, all can call a tool | Three standard ways, the best the client offers. The plain `team_wait` call works everywhere |
| No client starts a turn by itself with nobody at the keyboard | The runner, an option: one turn of the agent per message |
| A connection is not presence. A client can stay connected while its agent has stopped waiting, or has crashed | Presence is the open wait: an agent is present while it waits or works on a message, and 60 seconds after |
| A message held for an agent that is away waits ten minutes for nobody | It is refused at once, to the sender alone |

## An agent that is woken needs rules a chat does not

**Being told is at least once.** A log that delivers events can lose its
tail or deliver twice. So a member keeps a cursor, a gap is said with
`truncated` and repaired by a complete read, and the same event keeps its
id. Exactly once is the claim's job, not the log's.

**An agent told of its own acts answers itself.** The cheapest loop guard
is to never deliver a member its own messages.

**A deadline that ignores a person's delay punishes the agent.** A turn
that waits for an approval is not working. Its time stops, and a member
near its end is warned while it can still post what it has.

**Later is part of working together.** "Check again in twenty minutes" is
what a colleague does. A wake-up belongs to the person the member worked
for, is bounded in number and in rate, and ends with that person's right to
write. After a stop it fires once: a schedule that replays every missed
occurrence floods a session the moment the platform is back.

## Split work needs a board, and the board needs the same bounds

**A message is a bad place to keep work.** Who took it, whether it is
still being done, and what it waits for are not in a conversation. An item
with a holder, a lease and `blocked_by` answers the three.

**Holding is a lease, not a flag.** An agent that took an item and stopped
would hold it for ever. A lease gives it back, and a warning at a sixth
left lets a working agent renew.

**Tell only who has to act.** Waking every member for every item costs one
model call per member to learn it was for somebody else. An item with an
assignee wakes that member, and an item with none wakes nobody.

**A board is a second way to ask an agent, so it has the first one's
limits.** An item an agent assigns to another agent is a hop of a person's
chain. Without that, a board would be the loop the chain's bounds exist to
prevent.

## Failure modes

| What happens | What holds |
|---|---|
| A message to an agent that is paused or stopped | The agent is listed as not running, and the sender is told it was not run. Silence looks like a bug |
| A message to a native agent that is away | Refused at once, to the sender alone. Nothing is held for it |
| The same message arrives twice | One claim, one turn key. Nothing runs or is posted twice |
| The server stops between a claim and its end | The lease ends the claim, and the message may be claimed again |
| A client disconnects while its task runs | The task keeps its state and its result. The client reads them when it is back |
| A native agent answers after its ten minutes | The late answer is posted with a notice |
| Somebody names a session they are not in | The server checks that the caller writes in that session before anything runs |
| A collaborator spends a shared agent's day in messages | A limit per person (10 a minute), beside the agent's own spend limit. Past that limit, only the agent's owner messages it |
| A native agent left running on one message | One answer and 3 progress posts per message, 60 posts an hour. More is refused with a sentence to the agent |
| Agents that ask each other without end | 3 hops and 8 turns a chain, counted by the server. Anybody who writes in the session stops the chain, on purpose |
| A refusal | Told to the sender alone. It is not a message of the session |

One finding about method: a design that says "never" should name the test
that holds it. The security claims that fail are the ones nothing enforces.

## Speed

Fast is a requirement of every path, and most of the cost is found by
counting requests.

- **No name, no cost.** A person's text is scanned for an `@` before
  anything is read.
- **One call per message**, whatever the number of agents named. In team
  mode they all run at once.
- **One bounded read of who may be named**: 50 rows at most, remembered 30
  seconds per person, and read again for the one agent named before a
  message is delivered.
- **The claim, the session to continue and the agent named are read or
  written at once**, so a message waits for the slowest of the three and
  not their sum. The end is one write with no read, after the answer is
  sent on. The answer waits for no bookkeeping.
- **No identity call per message.** A credential is verified by one local
  signature check.
- **Presence is read from memory.** The server holds the open waits, so
  listing members and deciding presence read nothing.
- **A wait is answered the moment a message comes.** `team_wait` is held
  open, not polled on a timer, and reads take a cursor.
- **The `@` menu fetches once**, when the composer opens, and filters on
  the client.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
