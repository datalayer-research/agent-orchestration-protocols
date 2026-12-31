# The strategy

Part of [Agent Orchestration Protocols](./index.md).

One agent hands work to others. The question this work exists to answer is
not *how do agents talk* — several protocols already answer that — but
**who is responsible for the work while it runs**, and what has to be true
for that responsibility to survive a disconnect, a crash, a redeploy and a
retry.

## Four claims

**1. Orchestration is not a transport.** The execution model must not depend
on A2A, ACP, HTTP, WebSocket or stdio. What an orchestrator owns is an
execution: an identity, a parent, a lifecycle, attempts, a budget, a context
manifest and artifacts. None of that is protocol-shaped, and a design that
put it on the wire would have to be redesigned for the next protocol. The
canonical model is therefore written once, and each protocol is an adapter
that translates commands down and observations up — reporting explicitly
what it cannot do rather than answering as if it had.

**2. Use the protocols that exist.** A2A is the durable remote binding, ACP
the interactive one for IDEs and native agents, MCP the tool and context
binding. The gap report is the evidence for the only thing we propose adding:
[nine fields](./gaps.md) A2A cannot express about delegated work. Nobody
needs another general agent communication protocol, and proposing one would
have been the fastest way to be ignored. Where the agents are clients that
cannot be called, as the members of [an agent team](./team-sessions.md)
are, MCP is the protocol they speak, and A2A stays behind the server.

**3. The platform is authoritative, not the session.** A protocol session and
a remote task are *projections* of a durable execution, never the source of
truth. This is the claim with the most consequences: it means an open
WebSocket, a live process or an SDK object can never be the thing that knows
what is happening, and everything about recovery follows from taking it
seriously. See [the durable control plane](./durable-control-plane.md).

**4. Reference context, do not copy it.** A worker is handed a notebook by
name and version — `datalayer:notebook/<uid>@<version>` — with a
short-lived credential scoped to exactly that, not a copy of the bytes. The
measure that matters is context bytes referenced against bytes copied, and
the security property falls out of the same decision: a worker that was given
one notebook can reach one notebook.

## What we are not trying to do

A general peer-to-peer agent network; a replacement for A2A, ACP or MCP;
standardised model-internal memory; automatic discovery across untrusted
public networks; consensus between autonomous agents. The first optimisation
target is deliberately narrow — **one orchestrator managing a tree of
workers** — because that is the shape almost every real delegation has, and
because a mesh is much harder to make recoverable, auditable or affordable.

## Why an extension rather than a protocol

Every field in the [gap table](./gaps.md) was declared missing by an adapter,
skipped by a conformance scenario, or seen missing in a working two-protocol
run. Three candidate fields are [left out](./out-of-scope.md) because no
scenario needs them. That rule (*one gap, one field, and a named scenario or
it goes*) is the whole difference between an extension a standards body
might take and a wish list.

Keeping every field optional and capability-negotiated is the other half.
A plain A2A worker that implements none of it still runs, with
[reduced guarantees that are reported rather than hidden](./plain-workers.md).
An extension that a worker had to implement to participate would be a
protocol wearing a smaller word.

## What is built

| Part | State |
|---|---|
| The canonical model and two adapters: one scenario over A2A and ACP, with no orchestration logic that knows which | Built. See [the method](./method.md) and [the gap table](./gaps.md) |
| A durable control plane: executions that outlive the process that dispatched them | Built. See [the chapter](./durable-control-plane.md) |
| Execution trees: children requested and not taken, authority narrowing at every level | Built. See [the chapter](./execution-trees.md) |
| The extension, published: [specification](./extension-v1.md), [reference worker and public conformance suite](./reference-agents.md), [interoperability traces](./interoperability.md) | Built. Three fields are specified and not on the wire |
| Ecosystem: descriptor mappings, directory integration, native framework adapters where A2A and ACP cannot reach | Not built. The OASF mapping is [written down](./oasf-and-agntcy.md) |
