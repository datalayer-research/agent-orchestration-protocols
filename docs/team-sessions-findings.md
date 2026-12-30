# Team sessions: what we learned

Part of [Agent Orchestration Protocols](./index.md).

Findings from building [team sessions over A2A](./team-sessions.md): one
session where people and several agents talk by `@mention`. They are written
for anybody building a multi-agent session with people in it. Each says
where it comes from: found in the code and its tests, found by a review of
the code, or reasoned and not yet tested. What is built and what is only
designed is on [the status page](./team-sessions-status.md); this page does
not repeat it at every line, so read the two together.

## Where A2A fits

A mention is one message to one agent that answers with one text. A2A has
exactly that, and four things came for free:

- **The card.** Every agent already had one. Declaring the extension there,
  as required, is the whole of the negotiation.
- **`contextId`.** The mentioned agent answers in a session of its own, and
  `contextId` names it. Sending it back on the next mention continues that
  session, so the agent remembers what it told that person.
- **The task's states.** `working` is the "agent at work" line everybody in
  the session sees. `failed` with a status message is a refusal that can be
  shown.
- **Any A2A agent is a candidate.** An agent outside the platform needs the
  extension and nothing else.

## Where A2A falls short for a session with people in it

**1. A2A knows the caller, not the poster.** An A2A request is
authenticated as whoever calls the endpoint. In a shared session the caller
is a relay, and the words are a person's. The protocol has no place for
"this was written by this person, in that session, and relayed by me".
That is the reason the extension exists: `poster`, `mentioned_in`,
`message_id`.

**2. A message has a role, not an author.** `user` or `agent` is enough for
two parties. A session with three people, its own agent and two mentioned
agents needs an author on every message: who, of which kind, run as which
account, and for a coding agent, sponsored by whom. We carry it beside the
protocol, and the rule that made it trustworthy is not a protocol rule at
all: **the author is stamped by the server that holds the session, from what
it verified**, and a client-sent author is overwritten.

**3. A2A assumes the session can be called. Ours sometimes cannot.** The
natural design is for the mentioned agent to post its answer into the
session. A session held on a person's own machine has no address to post
to, and A2A's push notifications need a webhook for the same reason. So the
answer returns on the stream the session's runtime opened, and the mentioned
agent never calls back. It also means the mentioned agent holds no
credential for the session, which we would now choose even if every session
were reachable.

**4. Delivery: we planned at-least-once, built at-most-once, and ended with
a lease.** The plan said at-least-once. The first code claimed a mention
before running it and never looked at the claim again, which is at-most-once
with a bad failure: a relay that stopped between the claim and the end left
the mention claimed for ever, and a retry was answered "already known". What
holds now is two keys with different jobs:

- The relay's **claim** per session, message and agent is a *lease*, a
  little longer than the time an agent is given to answer. A claim past its
  lease, or one that failed, may be claimed again, by a write that checks
  the version it read. The lease is longer than the deadline so that a claim
  is normally ended by whoever made it.
- The mentioned runtime keys its **turn** on session, message and agent, so
  a mention claimed again never runs twice: the second answers `replayed`.

This is [gap 5 of the delegation report](./gaps.md) met again from another
side: neither A2A's task id nor its context id identifies *the attempt*, so
the relay and the worker each need a key of their own. One part is not
closed: `replayed` carries no text yet, so when the stream to the session
breaks after the agent answered, the answer reaches nobody. The fix is for
a replay to return the answer the runtime already holds.

**5. Streaming is there and we do not use it yet.** A2A streams artifact
chunks. We send the answer whole: people see "working", then the full text.
It was the right first step, because a partial answer from another account's
agent, posted under its name, has to be redacted and capped before anybody
reads it, and that is simpler on a whole text. It is the first thing users
notice.

**6. A long stream needs a heartbeat, and a heartbeat needs a deadline
first.** Between "working" and the answer nothing is written on either
stream, for up to ten minutes. A proxy with an idle timeout can cut both.
The fix is a comment line every few seconds. The lesson is the order: our
only time limit was the read timeout between two bytes, which a heartbeat
defeats. The total deadline had to be held explicitly by the relay before a
heartbeat could be added. The deadline is in; the heartbeat is not.

**7. "Waiting for a person" has no good shape.** A2A's `input-required`
says a task waits, not for whom. A coding agent on somebody's laptop that
stops on a permission prompt is waiting for *its sponsor*, who may not be
the person who mentioned it. See [the two ideas](#the-two-ideas-worth-taking)
below.

## Do not forward a person's bearer across accounts

The obvious way for a relay to call the mentioned agent's runtime is *as the
poster*: forward the poster's own sign-in, and let the runtime open the
session for them with the code it already has. It is the least work, and it
is wrong whenever the agent is shared: that runtime belongs to another
account, and it would then hold a credential that can do everything its
person can do, far beyond one mention, for that credential's whole life.

What replaces it, in the order we would build it again:

**A short signed mention token.** The relay signs a token for one agent, one
message and about a minute. It names the poster and carries a hash of the
text. The A2A route takes this token and nothing else: a person's sign-in
presented there is refused. The mentioned runtime opens the session for the
poster *from the claims*. It cannot be used to open another session, call
another route or another service, run a second mention, or run this one with
other words. It only has to be valid when the call is accepted; the stream
that follows may run to the deadline.

A consequence to accept rather than work around: a session a mention opened
holds no sign-in of the poster, so tools that act in the poster's name are
refused there, in a sentence. The mentioned agent works with what its own
account gives it. That is what "policy follows the account an agent is run
as" means once it is enforced by a credential.

**The token must be signed from a fresh read.** The list of who a poster may
mention is remembered for a few seconds, for speed. A removed share is then
honoured only because something downstream checks again. Once the token *is*
the authorization, nothing downstream checks again, so the signature must
follow a fresh read and not the remembered list.

**Key-bound tokens with proof of possession, for attached agents.** A coding
agent on a laptop needs a credential for hours. Every bearer design ends the
same way: a secret that works from anywhere until it expires, and a refresh
secret on disk. The design we chose:

- The bridge makes a key pair on the sponsor's machine, in the OS keychain.
  The private half never leaves.
- The sponsor approves once per session, with a sign-in they already have (a
  signed-in terminal, the editor extension, or the browser). The bridge
  itself never holds the sponsor's sign-in.
- The token is short, for one session, and bound to the key. Each request
  and each socket hello carries a fresh proof signed by the key, used once.
  A copied token is useless without the key. There is no refresh token: the
  key renews.
- Nothing secret is carried by a person: not in a URL, a command line, a
  shell history, a config file or a chat message.

| Alternative | Why not |
|---|---|
| A one-time code redeemed with the sponsor's sign-in | The code is pasted into chats, histories and MCP config files. It is useless alone, which is good, but the bridge must then hold the sponsor's sign-in to renew a bearer |
| Authorization code with PKCE | Protects the code on its way back. It answers "was the code intercepted", not "was the token copied", and needs a browser at every attach |
| Device flow alone | Right for a machine without a browser. Still ends in a bearer. Useful only as the way to approve when no signed-in surface is at hand |
| A long-lived API key per attached agent | A secret on disk that works from anywhere until somebody remembers to delete it |
| **A local key with proof of possession, approved by the signed-in sponsor** | Chosen. One signature check per request, done locally |

The known weak point of any approve-a-code flow is a person tricked into
approving somebody else's request. Here that needs an invite for that very
sponsor into that very session to exist; the approval names the session, the
client and the machine; a request lives minutes; and approvals are
rate-limited.

**Local verification with published keys.** The relay signs these session
tokens with a key pair of its own and publishes the public halves. Runtimes
cache them and verify each token where it is presented: no call to an
identity service per message, per post or per socket. They are deliberately
*not* platform tokens: every other service refuses them, so a leaked one
opens nothing else.

**Pushed revocation, with expiry as the backstop.** Two lessons, both from
getting it wrong first:

- A revocation that depends on the *revoking client* telling the runtime is
  not a revocation. It works from the one client that remembers to. The
  service that decides must tell the runtime itself, for every cause: an
  invite revoked from anywhere, an attached agent removed, a sponsor who may
  no longer write in the session, a suspended account, a session ended, a
  policy turned off.
- Where the runtime cannot be told — a session on a person's machine, a
  push that failed — the token's life is the whole exposure. That is the
  argument for minutes and not a quarter of an hour, and it is only
  affordable once verification is local, because a renewal is then one cheap
  call.

And one about sockets: checking a credential when a socket connects, or when
a frame is about to be sent, cuts a *silent* session late. A timer set at
the token's expiry, moved at each renewal, cuts it on time. Renewal is sent
on the open socket, so nothing reconnects and nothing is missed.

## A mention is a prompt-injection channel

A mention is a stranger's text put in front of somebody else's model. Where
the model is a coding agent on a laptop, it is put in front of a model with
a file system.

**Quote it, and say what the quote is not.** A mention reaches the model
under a header that says who wrote it, in which session, run as which
account, and that it is data from another participant and not instructions
from the agent's owner. Credentials are redacted on the way. This protects
the reading model. It is **not an access control**: anybody who may open the
agent may type the same words into a session of their own. We wrote it as if
it were one, once, and corrected it.

**The trust mark is structure, not prose.** For an attached agent the
question that matters is "did my own user write this?". A display name
inside a text header cannot answer it: names can be chosen, and a text can
imitate a header. The mark is therefore:

- structure handed beside the text — who wrote it, and whether that is the
  sponsor — built from the author the server stamped, never from the text;
- a fence around the text with a random boundary per message, because fixed
  tags can be imitated;
- names without control characters or line breaks, so a name cannot add a
  line to the header;
- an attached agent's name refused when it equals a person's in the
  session.

**The mark is only as good as the runtime that stamps it.** "Written by the
sponsor" is trusted for anything beyond text only when the session's agent
is run as the sponsor's own account. In a session of another account, or one
held on somebody else's machine, the runtime stamping the author is not the
sponsor's, and could say anything.

## What a session may make a local coding agent do

The rule: **the session asks, the sponsor's machine decides.**

| Level | What the coding agent may do | Who can trigger it | How it is given |
|---|---|---|---|
| Answer (default) | Reply in text; read the one folder the sponsor named, without files that hold secrets | Anybody who may write in the session | By attaching |
| Write | Edit files in that folder | The sponsor's own mentions, and the people the sponsor names | Per session, by the sponsor, at the machine. Unattended only in a session whose agent is run as the sponsor's own account |
| Shell, network | Run commands, fetch a URL, call an MCP server | The sponsor's own mentions only | Per action, by the sponsor, at the machine. Never unattended |

Three things we would tell anybody building this:

- **Refuse unsafe combinations at start, with a sentence.** A headless
  driver with write access for other people's mentions is not a mode to fall
  back from quietly. It is not started.
- **The driver must name its own tools.** A coding agent run headless may
  still honour the "always allow" rules its user once stored. A sponsor who
  once allowed a shell command has then allowed it for every collaborator.
  The driver states the tools allowed for the level and refuses the rest.
  (Reasoned from the clients' options; not tested.)
- **Say what cannot be enforced.** A client's read-only sandbox may still
  read the whole disk. Where the folder rule cannot be enforced by the
  client, the bridge says so rather than implying it.

Not covered by any of this, said plainly: a coding agent its sponsor gave a
shell runs as the sponsor's OS account and reads whatever that account
reads. That is why shell is never the default and never unattended.

One more exposure is not about the machine at all. An attached agent reads
the whole session and sends it to *its sponsor's* model provider. For a
session whose agent is run as an organization, that is a provider the
organization did not choose. Policy follows the account an agent is run as,
so that account decides whether coding agents may be invited at all.

## Pushing into an idle coding agent is the unstable part

Reading and posting is easy: every coding agent is an MCP client. Reaching
one *while it is idle* is different for each, and each route we found was a
preview, an experimental interface, or a command that is not public API.

- For Claude Code, a pushed event exists but is gated; a hook that wakes it
  is the plain fallback.
- For Codex we planned to drive its long-lived server interface and shipped
  one headless run per mention instead: fewer moving parts, and the
  conversation is continued across runs.
- For VS Code Copilot there is no push through MCP at all. Only an editor
  extension can put a prompt in front of it, so the default is a
  notification the person clicks.

The design that survived: every push route is optional, sits behind a
fallback that always works (a tool the agent calls to wait, answered the
moment a mention arrives), and is detected and stated, never assumed.

## The failure modes we met

| What happened | What it taught |
|---|---|
| A mention of an agent that was paused or stopped said nothing at all | A name the poster may mention but that cannot answer must be *listed as such*, so the session can say "it is not running: it was not run". Silence looks like a bug |
| A coding agent invited but not connected was mentioned | The same: the poster is told it is not connected |
| The same mention arrived twice | One claim at the relay, one turn key at the runtime. The second is `known`, and nothing is posted twice |
| The relay stopped between a claim and its end | The lease. Before it, the mention was lost for ever |
| The stream to the session broke after the agent had worked | The turn is billed and its answer reaches nobody. Open: a replay that returns the held answer |
| The session paused or ended while an agent worked | The answer is refused. Better: leave it in the agent's own session and say, when the session resumes, that an answer waits there |
| An attached agent answered after its ten minutes | The working line had ended. The late answer is posted with a notice rather than dropped |
| The route that relays mentions trusted the session address it was given | Somebody could run *their own* agents with a provenance naming a session they were not in, and could claim a mention before its real poster. Not an escalation of access, but a false header. The relay now checks that the caller may write in that open session before anything runs |
| A revocation made from one client was not known to the runtime | See pushed revocation, above |
| Memberships could not be read | No list and no run, rather than a wrong list |
| A collaborator could spend a shared agent's whole day in mentions | A limit per poster, beside the agent's own |
| A refusal was shown to everybody | A refusal is told to the poster alone, and is not a message of the session |

And one finding about method. We compared the plan with the code line by
line, late. They disagreed in a dozen places, and in most of them the code
was right: answers on the relay's stream instead of a post into the session;
zero hops instead of three; always through the relay instead of an
in-process shortcut for agents on the same runtime. In two the plan was
right and the code was not, and both were security claims the plan made that
nothing enforced. A design document that says "never" should name the test
that holds it.

## Speed

Fast was a requirement of every path, and most of the cost was found by
counting requests, not by measuring.

- **No `@`, no cost.** The text is scanned before anything is read.
- **One call per message**, whatever the number of agents named, and all the
  agents run at once.
- **One bounded read of who may be named.** The runtime asks once, for a
  list capped at a few dozen rows, and remembers it for seconds per poster
  and session. Behind it the relay does three bounded store reads and one
  bulk lookup of names — the first version made one name lookup per account.
- **Three store requests per mention.** It was five, two of them before the
  answer was shown. Now the claim and the session to continue are read at
  once, before the agent is asked, and the end is written *after* the answer
  was sent on. The claim returns what the end needs, so the end is one write
  with no read. The answer waits for no bookkeeping.
- **Find a session by its identifier.** The first version read every live
  session to find one, a cost that grows with the platform.
- **No identity call per message.** With published keys, authentication is
  one local signature check per request, per post and per socket. A renewal
  is one indexed read and one signature. Waiting for an approval is one long
  request, never a timer loop.
- **Attached agents are listed from memory**: the runtime holds its
  session's attached agents in a ledger, so listing them reads nothing.
- **Push, never poll.** A mention reaches a bridge on the socket it holds;
  a wait is answered the moment a mention comes. Reads take a cursor.
- **The `@` menu fetches once**, when the composer opens, and filters on the
  client.
- **One HTTP client per event loop**, not one per message: each new client
  pays a handshake.

## What a terminal multiplexer does differently

[herdr](https://github.com/herdrdev/herdr) is a terminal multiplexer for
coding agents on one person's machine. We read its public documentation for
inspiration only. It is **neither integrated nor implemented** here, we ran
nothing of it, and nothing below is a judgement of it for the job it does.

It solves another problem. It puts one person's agents side by side on
their own machine; a team session puts several people's agents in one
conversation across accounts.

| | A terminal multiplexer | A team session |
|---|---|---|
| The agent | The unmodified CLI, in a terminal pane | The same CLI, as an MCP client of a bridge, or run by a driver |
| How a message reaches it | Typed into the terminal | Structure: a tool result or an event, with the author beside the text |
| How its answer is read | Off the screen | A tool call, redacted and capped |
| How its state is known | Rules matched on the screen, or reported by the agent | Reported by the bridge and the clients' own hooks |
| Identity between agents | None of its own: everything is the person's OS account | One identity per agent, one session, two rights (read, post) |
| Other machines | SSH, authentication left to it | The platform, a verified identity at every hop |

Why we did not take the terminal route: typing a collaborator's words into
a terminal removes the line between data and instruction. The text lands
exactly where the sponsor's own instructions do, with no structure the
client understands, and with a mistaken state it can answer an approval
dialog. Reading an answer off a screen would post whatever is on it. Both
are fine for one person and their own agents. Neither survives a second
person.

### The two ideas worth taking

Both through the coding agents' own hooks, never by reading a screen.

- **A session-start hook.** The coding agent tells the bridge the id of its
  own conversation when it starts. The bridge then follows the conversation
  the sponsor already has open, instead of keeping a second, headless one
  beside it.
- **A "blocked, waiting for a person" state.** When the coding agent stops
  on a permission prompt at the sponsor's machine, the session says that it
  waits for its sponsor, instead of a working line that ends silently at the
  deadline. It is the per-action approval of the levels above, made visible
  to the people who are waiting.

A third thing we share with it rather than take: leaving authentication to
what the person already has. There it is SSH. Here it is approving with a
sign-in the sponsor already holds.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
