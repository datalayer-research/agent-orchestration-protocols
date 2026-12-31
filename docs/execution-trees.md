# Execution trees

Part of [Agent Orchestration Protocols](./index.md).

A worker that is itself an orchestrator. The single-level case is mostly a
durability problem. The tree is mostly an **authority** problem.

## Children are requested, not taken

A worker asks the control plane to create a child. The control plane
resolves the worker, authorises the context and dispatches. A worker never
dispatches a child itself.

The reason is what a worker is: remote workers, protocol metadata, artifacts
and requested actions are untrusted. A worker that can dispatch can escape
its own depth limit, its own budget and its own context scope, because all
three are enforced where the dispatch is decided. So the `delegate_task`
tool an agent has is a *request*. Subagent examples run unchanged through
that path: it costs the agent author nothing.

## Authority is split

One enforcement point would be the strongest position: the identity service
issues and validates capability-scoped delegation tokens, so a compromised
orchestrator cannot widen a child's authority. It is the wrong place for all
of it, because the identity service would have to carry a model of
orchestration (depth, capability, fan-out) that means nothing to anything
else it does.

The split holds because each side checks only what it already understands:

- **Identity enforces resource scope.** The child's credential is the
  execution's own short-lived key, narrowed to the subset of the context
  manifest the child may see. No model of orchestration is needed to check
  it.
- **The control plane enforces orchestration limits** (remaining depth,
  permitted capabilities, remaining budget) at the command boundary, because
  those are its own concepts.

A child can widen neither. The test that matters: neither refusal path can
be satisfied by the other service.

## What the tree costs, and who pays

Two budgets that look like one:

- The **model budget** (tokens, requests, cost per run) folds a delegated
  run's usage into its parent's. The control plane sets its limits from the
  execution's policy.
- The **platform budget** is a reservation and its credits, which is what
  meters compute. A tree mints one reservation on the root and children draw
  against it.

Exhausting either cancels the subtree. The two record *different* reasons,
because "you ran out of tokens" and "you ran out of credits" send a person
to two different places.

Spend per node comes from the workers. A budget's cost is a limit, not a
measurement, and credits are held per tree, not per node. Workers answer
each turn with the tokens they used and the cost of their model where they
can price it ([`usage`](./extension-v1.md#fields-a-worker-sends)), and the
control plane records it on the attempt the turn ended. Without that, a tree
can say what it was allowed to spend and not what it spent.

## A retry is a rerun

A finished execution cannot move again. Terminal states are absorbing, which
is what makes a cancel racing a completion safe. So "run this node again" is
not a transition. It re-delegates the finished node's agent, objective,
context and policy as a **new execution**: under its parent while the parent
still runs, and as a new root otherwise.

A retry edge out of `completed` raises questions with no good answer: what
happens to the first result, which artifact is the answer, what a subscriber
sees. Without the edge, none of them is asked.

## Mixed protocols under one parent

The scenario that justifies the canonical model is an A2A child and an ACP
child under one parent, producing one trace and one consolidated artifact
set. It passes. Nothing in the parent knows which protocol either child
speaks. The only protocol-specific line is a dictionary from a protocol to
its adapter.

This is [gap 9](./gaps.md) observed: parent, root and child relationships
are not expressible in either protocol, and the tree is held entirely in the
control plane's own records. A worker in a Datalayer tree does not know it
is in one.

## Teams are trees

A team specification (members with roles and dependencies, a supervisor, a
delegation depth, a context-sharing mode) describes an execution tree
without naming one. Execution mode and member dependencies give the
schedule, the supervisor is the root execution, and the context mode maps
onto the manifest's shared and private flags. No new concept is needed.

In [`agent-teams`](https://github.com/datalayer/agent-teams), one run of a
team owns one session per seat, opened at the seat's first task and held
until the run ends. A seat is a model, a native agent behind a harness, or
an A2A agent, including one deployed on Amazon Bedrock AgentCore.

A team run is delegation: a supervisor hands tasks to seats, over A2A and
ACP. People and agents working together in a session are
[an agent team](./team-sessions.md), whose members speak MCP.
