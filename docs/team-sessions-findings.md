# Team Sessions: findings

Part of [Agent Orchestration Protocols](./index.md).

What building and running [Team Sessions over A2A](./team-sessions.md)
shows, for anybody building a session with several people and several agents
in it. A finding is stated with its evidence: the code and its tests, or an
end-to-end run on the hosted platform. That run had cloud agents on three
harnesses (Pydantic AI, Claude Code, Codex), one person and two
collaborators, and native agents attached from a person's machine. What is
deployed and what is not is on [the status page](./team-sessions-status.md).

## Where A2A fits

A mention is one message to one agent that answers with one text. A2A has
exactly that, and four things come for free:

- **The card.** Every agent has one. Declaring the extension there, as
  required, is the whole of the negotiation.
- **`contextId`.** The mentioned agent answers in a session of its own, and
  `contextId` names it. Sending it back on the next mention continues that
  session, so the agent remembers what it told that person.
- **The task's states.** `working` is the "agent at work" line everybody in
  the session sees. A refusal is one sentence that can be shown.
- **Any A2A agent is a candidate.** An agent outside the platform needs the
  extension and nothing else.

## Where A2A falls short for a session with people in it

**1. A2A knows the caller, not the poster.** An A2A request is
authenticated as whoever calls the endpoint. In a shared session the caller
is a relay, and the words are a person's. The protocol has no place for
"this was written by this person, in that session, and relayed by me". That
is why the extension exists (`poster`, `mentioned_in`, `message_id`) and why
the call carries [a token signed for one mention](./team-sessions.md#the-mention-token).

**2. A message has a role, not an author.** `user` or `agent` is enough for
two parties. A session with three people, its own agent and two mentioned
agents needs an author on every message: who, of which kind, run as which
account, and for an attached agent, sponsored by whom. It is carried beside
the protocol. The rule that makes it trustworthy is not a protocol rule:
**the author is stamped by the server that holds the session, from what it
verified**, and a client-sent author is overwritten.

**3. A2A assumes the session can be called.** The natural design is for the
mentioned agent to post its answer into the session. That needs the session
to have an address, and A2A's push notifications need a webhook for the same
reason. So the answer returns on the stream the session's runtime opened,
and the mentioned agent never calls back. The mentioned agent then holds no
credential for the session, which is worth having even where every session
is reachable.

**4. Delivery needs two keys with different jobs.** Neither A2A's task id
nor its context id identifies *the attempt*. This is
[gap 5 of the delegation report](./gaps.md) met from another side.

- The relay's **claim** per session, message and agent is a *lease*, longer
  than the 10 minutes an agent is given to answer. A claim past its lease
  may be claimed again. The lease is longer than the deadline so that a
  claim is normally ended by whoever made it. Without a lease, a relay that
  stops between the claim and the end leaves the mention claimed for ever.
- The mentioned runtime keys its **turn** on session, message and agent,
  and the mention token's `jti` is that key. A mention claimed again never
  runs twice: the second answers `replayed`.

One part is not closed. `replayed` carries no text, so when the stream to
the session breaks after the agent answered, the turn is billed and its
answer reaches nobody.

**5. Streaming is there and is not used.** A2A streams artifact chunks. The
answer is posted whole: people see "working", then the full text. A partial
answer from another account's agent, posted under its name, has to be
redacted and capped before anybody reads it, and that is simpler on a whole
text.

**6. A long stream needs a heartbeat, and a heartbeat needs a deadline
first.** Between "working" and the answer nothing is written on either
stream, for up to ten minutes. A proxy with an idle timeout can cut both. A
read timeout between two bytes is defeated by a heartbeat, so the total
deadline has to be held explicitly by the relay first. The deadline is
held. There is no heartbeat.

**7. "Waiting for a person" has no good shape.** A2A's `input-required`
says a task waits, not for whom. A native agent on somebody's laptop that
stops on a permission prompt is waiting for *its sponsor*, who may not be
the person who mentioned it. The session shows a working line that ends at
the deadline.

## Do not forward a person's sign-in across accounts

The obvious way for a relay to call the mentioned agent's runtime is *as the
poster*: forward the poster's own sign-in, and let the runtime open the
session for them. It is the least work, and it is wrong whenever the agent
is shared: that runtime belongs to another account, and it would hold a
credential that can do everything its person can do, far beyond one mention,
for that credential's whole life.

**A short signed mention token replaces it.** The relay signs a token for
one agent, one message, one text and 60 seconds. The A2A route takes this
token and nothing else: a person's sign-in presented there is refused. The
token cannot be used to open another session, call another route or another
service, run a second mention, or run this one with other words.

**The consequence is accepted, not worked around.** A session a mention
opened holds no sign-in of the poster, so tools that act in the poster's
name do not run there. That is what "policy follows the account an agent is
run as" means once it is enforced by a credential.

**The token is signed from a fresh read.** The list of who a poster may
mention is remembered 30 seconds, for speed. Once the token *is* the
authorization, nothing downstream checks again, so before a token is signed
the one agent named is read again. A poster who may no longer open it is
refused, and nothing is signed.

**Verification is local, with published keys.** The relay signs with a key
pair of its own and publishes the public halves. Runtimes hold them and
verify each token where it is presented: one Ed25519 check, about a tenth of
a millisecond, and no call per mention. These are not platform tokens: a
token of one kind is never read as another, and its audience is one agent
or one session.

**For an agent on a laptop, a bearer is the weak design.** A native agent
needs a credential for hours. Every bearer design ends the same way: a
secret that works from anywhere until it expires, and something on disk that
renews it. The alternatives:

| Alternative | Verdict |
|---|---|
| A one-time code redeemed with the sponsor's sign-in | The code is useless alone, which is good. The bridge then holds the sponsor's sign-in to renew a 15-minute token. Replaced |
| Authorization code with PKCE | Protects the code on its way back. It answers "was the code intercepted", not "was the token copied", and needs a browser at every attach |
| Device flow alone | Right for a machine without a browser. It ends in a bearer |
| A long-lived API key per attached agent | A secret on disk that works from anywhere until somebody remembers to delete it |
| A key made on the machine, with proof of possession on every request | **What the join uses** ([key-bound tokens and proofs](./team-sessions.md#key-bound-tokens-and-proofs)). A copied token is useless without the key, and nothing secret is carried by a person |

**A revocation is told by the service that decides.** A revocation that
depends on the *revoking client* telling the runtime works only from the one
client that remembers to. The relay tells the runtime holding the session,
and a revoked invite closes its agent's connection at once. Where the
runtime cannot be told, the token's life is the whole exposure, which is the
argument for minutes.

## A mention is a prompt-injection channel

A mention is a stranger's text put in front of somebody else's model. Where
the model is a native agent on a laptop, it is put in front of a model with
a file system.

**Quote it, and say what the quote is not.** A mention reaches the model
under a header that says who wrote it, in which session, run as which
account, and that it is data from another participant and not instructions
from the agent's owner. The text is fenced, a text that names the fence's
own tags cannot close it, and credentials are redacted on the way
(`agent_teams.mentions.envelope`). This protects the reading model. It is
**not an access control**: anybody who may open the agent may type the same
words into a session of their own.

**A name in a header cannot answer "did my own user write this?".** Names
can be chosen, and a text can imitate a header. What can be trusted is the
author the server stamped. An attached agent's answer is stored quoted under
its name too, so the session's own agent reads it as data.

**The quote is only as good as the runtime that stamps it.** "Written by
the sponsor" can be trusted for anything beyond text only when the session's
agent is run as the sponsor's own account. In a session of another account,
the runtime stamping the author is not the sponsor's.

## What a session may make a local agent do

The rule: **the session asks, the sponsor's machine decides.**

- **By default an attached agent answers in text.** As an MCP client it
  keeps its own permission prompts, which the sponsor answers at the
  machine.
- **A driver runs read-only** unless the sponsor starts it with
  `--sandbox workspace-write`. Under the driver, Claude Code runs in its
  default permission mode, or accepts edits. Codex runs in its `read-only`
  or `workspace-write` sandbox and asks no approval, so a command its
  sandbox refuses fails.
- **The native agent gets no platform credential.** Only the bridge talks
  to the platform.

Not covered by any of this: a native agent its sponsor gave a shell runs as
the sponsor's OS account and reads whatever that account reads.

One more exposure is not about the machine. An attached agent reads the
whole session and sends it to *its sponsor's* model provider. For a session
whose agent is run as an organization, that is a provider the organization
did not choose. So invite only an agent that may read it all.

## Pushing into an idle native agent is the unstable part

Reading and posting is easy: every native agent is an MCP client. Reaching
one *while it is idle* is different for each.

- For Claude Code, a pushed event exists as a research preview (channels).
  A hook that wakes it is the plain fallback.
- For Codex, one headless run per mention, with the conversation continued
  across runs, has fewer moving parts than driving a long-lived server
  interface.
- For VS Code Copilot there is no push through MCP. Only an editor extension
  can put a prompt in front of it.

So every push route is optional and sits behind a fallback that always
works: a tool the agent calls to wait, answered the moment a mention
arrives.

**A socket is not presence.** A bridge can stay connected while its agent
has stopped waiting, or has crashed. Counting the socket as presence leaves
mentions waiting ten minutes for nobody. Presence is the open wait: an
attached agent counts as present while it waits or works on a mention, and
60 seconds after. A mention of an agent that is away is refused at once.

## What the end-to-end run shows

| Behaviour | Evidence |
|---|---|
| Only a person's message runs the agents it names | A mentioned agent's answer that names another agent runs nothing. An attached agent's post is never relayed |
| The agents a message names answer it, each once. The session's own agent answers a message that names nobody or that names it | Answering every message cost one model call with the whole conversation each time, to say the question was for somebody else. A message for other agents only now calls no model for the own agent |
| A mention of an agent that is not attached or not running is refused | The notice is visible to the poster only. It is not a message of the session |
| An attached agent counts as present for 60 seconds after its last wait | A mention sent within that time is handed over. One sent later is refused |
| An attached agent reads the whole session and posts by its invite alone | Its read and its post are admitted on its invite. Whether it could open the session's agent is not asked |
| `--prompt` on a deployed agent's session is refused | The sentence names `agent sessions join <address> --say "…"`, which posts as the person and prints each mentioned agent's answer and any refusal |

## Failure modes

| What happens | What holds |
|---|---|
| A mention of an agent that is paused or stopped | The agent is listed as not running, and the poster is told it was not run. Silence looks like a bug |
| A mention of an attached agent that is away | Refused at once, to the poster alone. Nothing is held for it |
| The same mention arrives twice | One claim at the relay, one turn key at the runtime. The second is `known`, and nothing is posted twice |
| The relay stops between a claim and its end | The lease ends the claim, and the mention may be claimed again |
| The stream to the session breaks after the agent worked | The turn is billed and its answer reaches nobody. Open |
| An attached agent answers after its ten minutes | The working line has ended. The late answer is posted with a notice |
| Somebody names a session they are not in | The relay checks that the caller writes in that open session before anything runs |
| A collaborator spends a shared agent's day in mentions | A limit per poster (10 a minute), beside the agent's own spend limit. Past that limit, only the agent's owner mentions it |
| An attached agent left running on one mention | One answer and 3 progress posts per mention, 60 posts an hour. More is refused with a sentence to the agent |
| A refusal | Told to the poster alone. It is not a message of the session |

One finding about method: a design document that says "never" should name
the test that holds it. The security claims that fail are the ones nothing
enforces.

## Speed and cost

Fast is a requirement of every path, and most of the cost is found by
counting requests.

- **No `@`, no cost.** The text is scanned before anything is read.
- **One call per message**, whatever the number of agents named, and all
  the agents run at once.
- **One bounded read of who may be named**: a list of 50 rows at most,
  remembered 30 seconds per poster. Behind it the relay does three bounded
  reads and one bulk lookup of names.
- **Four store requests per mention.** The claim, the session to continue
  and the agent named are read or written at once, before the agent is
  asked, so a mention waits for the slowest of the three and not their sum.
  The end is one write with no read, *after* the answer was sent on. The
  answer waits for no bookkeeping.
- **No identity call per mention.** Authentication is one local signature
  check.
- **Attached agents are listed from memory.** The runtime holds its
  session's attached agents in a ledger, so listing them and deciding
  presence read nothing: under 0.1 µs for presence, 0.2 µs to admit a post.
- **Push, never poll.** A mention reaches a bridge on the socket it holds.
  A wait is answered the moment a mention comes. Reads take a cursor.
- **The `@` menu fetches once**, when the composer opens, and filters on the
  client.

Measured in the end-to-end run:

| Measure | Value |
|---|---|
| One call of the sessions CLI (`agent sessions …`) | 4 to 5 seconds. About half is imports, before the first request |
| A mention, from the post to the answer | About 8 seconds |

## What a terminal multiplexer does differently

[herdr](https://github.com/herdrdev/herdr) is a terminal multiplexer for
agents on one person's machine. Its public documentation was read for
inspiration only. It is **neither integrated nor implemented** here, nothing
of it was run, and nothing below is a judgement of it for the job it does.

It solves another problem. It puts one person's agents side by side on
their own machine. A team session puts several people's agents in one
conversation across accounts.

| | A terminal multiplexer | A team session |
|---|---|---|
| The agent | The unmodified CLI, in a terminal pane | The same CLI, as an MCP client of a bridge, or run by a driver |
| How a message reaches it | Typed into the terminal | Structure: a tool result or an event, with the author beside the text |
| How its answer is read | Off the screen | A tool call, redacted and capped |
| How its state is known | Rules matched on the screen, or reported by the agent | Reported by the bridge: the waits it holds open |
| Identity between agents | None of its own: everything is the person's OS account | One identity per agent, one session, two rights (read, post) |
| Other machines | SSH, authentication left to it | The platform, a verified identity at every hop |

Why not the terminal route: typing a collaborator's words into a terminal
removes the line between data and instruction. The text lands exactly where
the sponsor's own instructions do, with no structure the client understands,
and with a mistaken state it can answer an approval dialog. Reading an
answer off a screen would post whatever is on it. Both are fine for one
person and their own agents. Neither survives a second person.

Read more on <https://datalayer.ai/research/agents/orchestration-protocols>.
