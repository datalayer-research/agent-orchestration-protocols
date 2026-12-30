# A durable control plane

Part of [Agent Orchestration Protocols](./index.md).

What makes a delegation outlive the process that dispatched it.

## The shape

An execution is a durable workflow. The control plane owns commands,
canonical state, the store and the event stream. It does **not** dispatch.
Dispatch happens inside the durable worker, which imports the adapters and
speaks A2A and ACP in-process.

The reason for the split: a durable step that hands off to a request handler
cannot be replayed safely, because the handler has already done the thing.
A control plane that dispatches, with a workflow calling it over HTTP, has
that flaw.

The consequence to design for: a **worker process, not a request, holds the
protocol connections** (an A2A HTTP client and an ACP WebSocket) across a
step boundary and a pod roll.

## Six findings

**1. An ending nobody saw is unknown, not failed.** A control plane that
fails an execution because *its own* connection dropped retries work that is
still running. An attempt whose lease expired is recorded as unknown. The
worker is asked again through the handle the attempt recorded (an A2A
`tasks/get`, an ACP session), and whatever the task came to is recorded.
Only work nobody can find again is retried.

**2. The intent record is the whole mechanism.** A step that is not
idempotent writes down that it is about to run, *before* it runs, and the
durable engine records that write. `claim_dispatch` records the attempt and
the claiming process. `dispatch` then sends the objective only from that
process, re-attaches from any other, and with no handle records a lost lease
and does not send twice. Without it, a worker that dies mid-dispatch
delegates the same work twice on recovery.

**3. One run per attempt.** A retry cannot be another step in the same
workflow run, because a replayed step has to find the successor it already
started and not start a second. Attempt *n* has its own run, keyed
`<execution>:attempt-<n>`, which is its identity on every engine. Commands
walk the keys from the newest attempt down. One long run with a loop replays
the loop.

**4. Idempotency is a claim, not a lookup.** Checking whether a key exists
and then creating is two operations and a race. The key is claimed
atomically in the index (create only if absent). A repeated key returns the
first execution. The same key behind *different* work is refused, never
answered with the wrong execution.

**5. The engine is a value, and that is tested, not asserted.** `none`,
`dbos` and `temporal` answer the same six questions, and nothing above the
engine boundary knows which answered. A scenario suite runs on all three,
including the in-process one, which is what catches a step that blocks the
event loop before it reaches a deployment.

**6. A blocking call is a deployment bug.** A step that blocks the event
loop breaks the served in-process engine and the Temporal worker in the same
way. Every blocking call goes off the loop, and the suite that proves it
runs on all three engines.

## Where the conformance scenarios are proved

The fifteen scenarios are claims about three different things, so they are
proved in three places.

| Scenarios | Suite | What it holds constant |
|---|---|---|
| 1–7, 9, 11 | `agent_runtimes/tests/orchestration` in [`agent-runtimes`](https://github.com/datalayer/agent-runtimes), run against three bindings (A2A, ACP, and an ACP worker without `loadSession`) | The **adapter** contract: the same scenario over every protocol, with nothing in the test naming one |
| 14 | The platform's control-plane tests | The **command boundary**: a refusal that names the limit |
| 10, 12, 13, 15 | The platform's durable-service tests | The **platform**: approvals, context grants, artifact commits and mixed-protocol trees, with an engine under them |

The adapter suite is public. The two platform suites are not.

The adapter suite reports each binding's rate at the end of a run. The
useful number is not how many scenarios passed but what share of the ones a
binding *could* run it passed. A scenario a protocol cannot express is
skipped quoting the adapter's own words.

## What is not proved

Recovery is proved against the in-process and fake engines and in the
scenario suites. A worker killed mid-dispatch on a deployment has not been
run. Until it has, the claim is that the mechanism is right, not that it has
survived production.
