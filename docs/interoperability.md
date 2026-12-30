# Interoperability

Part of [Agent Orchestration Protocols](./index.md).

Traces in two directions against
[`a2a-sdk`](https://pypi.org/project/a2a-sdk/), the A2A project's own
implementation, which is independent of `fasta2a`:

- an `a2a-sdk` client against [the reference worker](./reference-agents.md);
- Datalayer's dispatch pattern against a worker built on `a2a-sdk` alone,
  which knows nothing of the extension.

The suite is `tests/test_standard_client_compatibility.py` in
[`agent-teams`](https://github.com/datalayer/agent-teams). It runs in CI on
every push, with `a2a-sdk` pinned at `0.3.26` and `fasta2a` at `2.0.x`.

## Which A2A version each side speaks

| Side | Package | What it serves or reads |
|---|---|---|
| The reference worker in this suite | `fasta2a` 2.0.x | A card with `supportedInterfaces` and `protocolVersion: "1.0"`, and results wrapped in a named key (`{task}`, `{message}`) |
| The standard client in this suite | `a2a-sdk` 0.3.26 | A card with a top-level `url`, and a bare `Task` or `Message` as the result |
| Datalayer's runtimes | `fasta2a` 2.1.x | The same card and objects. It also answers the A2A 1.0 method names (`SendMessage`, `SendStreamingMessage`) with 1.0 enum values, and from 2.1.5 serves A2A 1.0 over gRPC when the optional `grpc` extra is installed (`pip install 'fasta2a[grpc]'`). Without the extra nothing of gRPC is imported |

Every `fasta2a` version here negotiates
[extensions](https://a2a-protocol.org/latest/topics/extensions/) the same
way (`fasta2a.extensions`): the card declares them, a client activates some
on the `A2A-Extensions` header, the server answers on the same header with
the ones it activated, and a `message/send` or `message/stream` that leaves
a `required` extension inactive is refused with a `-32600` error before any
task is created. Both extensions of this repository ride on that mechanism.


The two findings below are a version mismatch between these rows. They are
held as tests on the pinned versions, so a change on either side shows as a
failing assertion. The suite does not run an A2A 1.0 client against
`fasta2a` 2.1.x.

## A standard client, against the reference worker

`a2a-sdk`'s own client code against
[`agent_teams.a2a.reference_worker`](./reference-agents.md). The reference
worker hands `fasta2a`'s `FastA2A` nothing about the card or the response
shape, so both findings are properties of `fasta2a` 2.0.x and not of the
worker.

### The served card has no top-level `url`

`fasta2a` writes `supportedInterfaces`. `a2a-sdk` 0.3.26 requires `url`, and
its card resolver refuses the card:

```text
GET /.well-known/agent-card.json →

{
  "name": "datalayer-orchestration-reference-worker",
  "supportedInterfaces": [
    { "protocolBinding": "JSONRPC", "url": "http://localhost:8000", "protocolVersion": "1.0" }
  ],
  "capabilities": {
    "extensions": [
      { "uri": "https://datalayer.ai/extensions/orchestration/v1", "required": false }
    ]
  }
  # no top-level "url"
}

A2ACardResolver.get_agent_card() raises A2AClientJSONError:
  JSON Error: Failed to validate agent card structure: [{"type":"missing",
  "loc":["url"],"msg":"Field required", ...}]
```

### The result of `message/send` is wrapped

`fasta2a.schema.SendMessageResult` and `StreamResponse` (the first event of
`message/stream`) are `{task: Task}` or `{message: Message}`. `a2a-sdk`
0.3.26 reads `SendMessageSuccessResponse.result` as a bare `Task` or
`Message`. Its two client implementations (`A2AClient` and `ClientFactory`)
share one JSON-RPC transport and fail the same way, on the first response of
any exchange:

```text
POST / → message/send →

{"jsonrpc": "2.0", "id": "...", "result": {"task": {"id": "...", ...}}}

A2AClient.send_message() raises pydantic.ValidationError (7 errors):
  SendMessageSuccessResponse.result.Task.contextId
    Field required [input_value={'task': {'id': '0a78ad67...'}}]
  SendMessageSuccessResponse.result.Task.id
    Field required [input_value={'task': {'id': '0a78ad67...'}}]
  ... (5 more, one per required Task or Message field)
```

So an `a2a-sdk` 0.3.26 client cannot complete `message/send` against a
`fasta2a` 2.0.x worker. Both tests assert the error itself
(`pytest.raises`).

### What interoperates

The request side. `a2a-sdk`'s own request models build the request. It is
sent over raw HTTP, because that client cannot parse the reply, and the
reply is read by hand (`result["task"]`). The worker answers it, extension
fields included:

```text
POST / → message/send, header A2A-Extensions: https://datalayer.ai/extensions/orchestration/v1

{"jsonrpc": "2.0", "id": "...", "method": "message/send",
 "params": {"message": {"kind": "message", "role": "user",
   "parts": [{"kind": "text", "text": "What is the capital of France?"}]}}}

GET tasks/get, polled to a terminal state →

{
  "status": { "state": "completed" },
  "history": [
    { "role": "user", "parts": [{"text": "What is the capital of France?"}] },
    { "role": "agent", "parts": [{"text": "echo: What is the capital of France?"}],
      "metadata": { "datalayer": { "usage": {
        "currency": "USD", "inputTokens": 30, "outputTokens": 36
      } } } }
  ]
}
```

The worker answers with what it spent.

## Datalayer, against a standard worker

The reverse direction: the hand-built JSON-RPC dispatch pattern of the
reference worker's conformance suite, against a worker built entirely on
`a2a-sdk`'s own server framework
(`a2a.server.agent_execution.AgentExecutor`). `fasta2a` is on neither side.
The worker stands in for any A2A implementation that does not know the
extension.

```text
POST / → message/send, header A2A-Extensions: https://datalayer.ai/extensions/orchestration/v1

{"params": {"message": {"parts": [{"text": "hello from Datalayer"}],
  "metadata": {"datalayer": {
    "execution": {"executionId": "exec_1", "rootExecutionId": "exec_1", "depth": 0},
    "budget": {"outputTokens": 4000},
    "checkpoint": {"checkpointId": "ckpt-nobody-here-reads"}
  }}}}}

→ (this worker's DefaultRequestHandler waits for the executor; no polling needed)

{
  "result": {
    "status": {
      "state": "completed",
      "message": {
        "parts": [{"text": "echo: hello from Datalayer"}]
        # no "metadata" key at all — not stripped, not read, not
        # acknowledged: this worker has never heard of "datalayer"
      }
    }
  }
}
```

The delegation completes. The execution reference, the budget and the
checkpoint are sent, and none is read or refused. A worker that implements
none of the extension runs, completes and answers, as
[the plain-worker chapter](./plain-workers.md) says.

## The browser client, against a live reference worker

`agent-runtimes`' own browser client (`src/protocols/A2AAdapter.ts`) is
tested against a spawned `agent_teams.a2a.reference_worker` process, over a
socket, with `fetch` unmocked on either side
(`src/protocols/__tests__/a2aReferenceWorkerLive.test.ts`). Two rules of
the client make it work with both result shapes:

- **The card is read at `/.well-known/agent-card.json`.** That is the path
  `fasta2a` serves and `a2a-sdk`'s `A2ACardResolver` defaults to.
  `/.well-known/agent.json` answers 404 on a `fasta2a` worker, and a client
  that treats the card as optional then reads the extension as unsupported.
- **Results are normalized before routing.** `fasta2a` wraps every result
  and event in a named key (`{task}`, `{statusUpdate}`, `{message}`,
  `{artifactUpdate}`), with no `kind` field, and its `TaskStatusUpdateEvent`
  has no `final` field. `normalizeA2AResult()` reshapes the wrapper into the
  `kind`-tagged form, and `final` is inferred from a terminal state when it
  is absent. A worker that sends `kind` passes through unchanged.

## Reading these yourself

```bash
git clone https://github.com/datalayer/agent-teams
cd agent-teams
pip install -e ".[a2a,test]"
pytest tests/test_standard_client_compatibility.py -v
```

Four tests: one per finding, and one for what completes in each direction.

The browser client's test, in [`agent-runtimes`](https://github.com/datalayer/agent-runtimes):

```bash
git clone https://github.com/datalayer/agent-runtimes
cd agent-runtimes
npm install
npx vitest run src/protocols/__tests__/a2aReferenceWorkerLive.test.ts
```

It spawns an `agent_teams.a2a.reference_worker` process on a free port and
drives it with an unmocked `fetch`. It needs `python3` with `agent-teams`
installed, and skips itself otherwise.
