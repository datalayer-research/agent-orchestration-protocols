# Fields that no scenario needs

Part of [Agent Orchestration Protocols](./index.md).

Three candidate fields do not pass the rule of [the method](./method.md):
a field needs a named scenario. None of the three is in the extension.

**Pause and resume.** Both adapters refuse both, and none of the fifteen
scenarios pauses anything. An execution can be held on the orchestrator's side
by not dispatching the next attempt, which covers a paused *execution*; what
needs a protocol is pausing a worker that is already mid-turn, and no
adapter scenario asks for that. **No adapter command.** What the extension
does carry is a request: [`pause`](./extension-v1.md#fields-an-orchestrator-sends)
asks a worker to stop at a checkpoint, and a worker that does answers
`paused`.

**Trace propagation.** It is not missing from A2A. The W3C traceparent rides
on the HTTP request headers and the `httpx` instrumentation carries it without
anyone's help, which is exactly how the example's artifacts came out carrying
the tree's trace id. It *is* missing from ACP, where a WebSocket has no
per-message header and the adapter can only stamp the connection's handshake —
so a trace per turn is not expressible there. That makes it a question for
ACP's own evolution, not a field in an A2A extension. **Not in the
extension.**

**Worker release, or `terminate`.** Both adapters refuse it, and for the same
reason: `tasks/cancel` and a cancelled turn stop *work*, and neither protocol
has a notion of who owns a worker or of handing one back. No scenario covers
it, and one question is open: whether terminating an execution may release
a worker another execution is attached to, or only one this tree created. A
field defined before that question is answered would be a field defined
against a guess. **Not in the extension.**
