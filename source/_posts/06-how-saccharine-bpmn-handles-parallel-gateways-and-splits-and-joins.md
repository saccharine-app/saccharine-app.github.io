---
title: "How Saccharine BPMN Handles Parallel Gateways (AND Splits and Joins)"
description: "How Saccharine BPMN runs AND splits and joins across Laravel queue workers using per-coroutine process_tokens rows and deferred Fiber closures."
date: 2026-12-16T13:13:00-05:00
categories: [bpmn, engineering]
tags: [bpmn, durable-workflow]
cover_image: /assets/images/posts/how-saccharine-bpmn-handles-parallel-gateways.jpg
---

## How Saccharine BPMN Handles Parallel Gateways (AND Splits and Joins)

On a BPMN diagram, a parallel gateway looks deceptively simple. A single sequence flow enters a diamond marked with a plus sign, two or three arrows leave it, those branches eventually converge on a second plus-sign diamond, and the process continues as a single line. In the `Demo: Parallel Fulfillment` workflow seeded by `bpmn:demo`, for instance, an approved order splits at `Gateway_Split` to run `Capture Payment (Task_Payment)` and `Reserve Stock (Task_Warehouse)` at the same time before meeting at `Gateway_Join` to send the confirmation.

Underneath that diagram, though, parallel gateways force an execution engine to give up its simplest assumption: that a running process only ever has one active position. Once a token splits across concurrent Laravel queue workers, you have to solve two distinct problems: how to synchronize the branches without hand-rolling brittle join counters, and how to track multiple simultaneous positions without concurrent workers overwriting each other's database state.

### 1. Splits, Joins, and Offloading the Sync Barrier

In BPMN 2.0, the same `parallelGateway` element plays two opposite roles depending on its position in the graph. `ParallelGatewayHandler` distinguishes them by counting outgoing edges in process_edges:

* **AND Split (**  **`outgoingEdges->count() > 1`**  **):**  One flow enters, multiple flows leave. The parent coroutine spawns an isolated child workflow for each outgoing target node, waits for every branch to finish, merges their returned `$userData` arrays back into the parent state, and advances past the converging join gateway.
* **AND Join (converging**  **`parallelGateway`**  **):**  Multiple flows enter, one flow leaves. When a child branch reaches this node, it does not try to advance past the join on its own; it cleans up its token and returns `[null, $userData]` so the parent's synchronization barrier receives that branch's payload.

Building a manual join barrier in a relational database is notoriously fiddly because you have to track expected branch counts, handle out-of-order arrivals, and guard against partial failures. Offloading that barrier to `durable-workflow`'s `all()` primitive sidesteps all of it. If Branch A hits a human approval step that takes five minutes while Branch B finishes an automated service task in two seconds, Branch B simply returns its state and goes idle. The parent coroutine stays suspended at `all()` until the final branch resolves, merges each branch's output into `$userData`, and calls `findPostJoinNode()` to locate the node immediately following the matching join gateway and resume sequential execution. Along the way, `ParallelGatewayHandler` records both the split and the join through `logTelemetry()` (backed by `sideEffect()`), so replaying the parent workflow as branches complete never floods the console with duplicate split messages.

### 2. Why a JSONB Token Array Couldn't Survive Concurrent Workers

In the earliest prototypes of the engine, `workflow_instances` (later renamed `process_instances`) tracked execution state with a single `current_node_id` column. That worked fine for linear paths and exclusive gateways, where only one node is active at a time. The moment a parallel gateway spawns concurrent child workflows on background workers, a single column falls apart because whichever branch finishes a step last blindly overwrites `current_node_id` for the entire process.

My first instinct was to replace `current_node_id` with a JSON/JSONB array column (something like `active_nodes`) on the instance table. From an Eloquent perspective, an array feels like a natural representation of multiple active tokens. In a concurrent queue environment, however, it introduces a classic lost-update race condition.

Suppose Branch A (`Task_A`) and Branch B (`Task_B`) finish at the exact same millisecond on separate queue workers:

1. Worker A reads `active_nodes: ["Task_A", "Task_B"]`.
2. Worker B reads `active_nodes: ["Task_A", "Task_B"]`.
3. Worker A removes its own node and writes `["Task_B"]`.
4. Worker B removes its own node and writes `["Task_A"]`.

Worker B just wiped out Worker A's update, leaving `Task_B` permanently stuck on the Live Cockpit even though the task already completed. Rather than fighting row locks or database-specific `JSON_REMOVE` queries, I moved active pointers into a dedicated `process_tokens` table (originally `workflow_tokens`).

| Approach | Concurrency Safety | Global Querying | Laravel Integration |
| ------ | ------ | ------ | ------ |
| Single `current_node_id` column | Unsafe; last writer overwrites all other branches | "Fast, but inaccurate during parallel runs" | Simple column update
| JSON/JSONB `active_nodes` array | Prone to lost updates unless using raw JSON SQL functions | Slower to aggregate across all instances | Requires array casting and manual diffing |
| Separate `process_tokens` table | Safe; workers execute atomic inserts and deletes per row | Fast indexed queries by `bpmn_element_id` | Clean `hasMany` relationship on `ProcessInstance` |

Each row in `process_tokens` is keyed by both `process_instance_id` and `durable_workflow_id` (the unique ID of the specific parent or child coroutine) alongside `bpmn_element_id`. Because Worker A and Worker B each own a distinct `durable_workflow_id`, their `ProcessToken::updateOrCreate(...)` calls (wrapped in `sideEffect()` so replays do not re-execute them) never collide. When a child branch hits the converging `parallelGateway` join or an `endEvent`, `cleanupToken()` deletes only the row matching that branch's `durable_workflow_id`, leaving sibling tokens untouched until they finish.

### 3. The v2 Fiber Trap: Deferred Closures at `all()`

Even after `process_tokens` solved concurrent state tracking, migrating from `durable-workflow` v1 (PHP Generators) to v2 (native PHP Fibers) exposed a subtle execution bug in `ParallelGatewayHandler`. After updating most of the codebase and tests to `Workflow\V2`, `ParallelGatewayTest` was the main holdout: both child branches and their service tasks started, never reached the join, and ended with a failed workflow status.

In v1, `ParallelGatewayHandler` built an array of `ChildWorkflowStub::make(...)` objects and `yield`ed them into `all($parallelStubs)`. In v2, `ChildWorkflowStub` is gone, replaced by the functional `Workflow\V2\child()` helper, and calling `child()` directly inside a foreach loop suspends the parent Fiber immediately on the first branch before the second branch is even scheduled.

Querying `workflow_failures` and `workflow_history_events` directly from the failing Pest test pointed straight to the fix. Instead of invoking `makeChildWorkflow()` eagerly inside the loop, `ParallelGatewayHandler` builds an array of deferred closures:

```php
$parallelTasks = [];
foreach ($outgoingEdges as $edge) {
    $targetId = $edge->target_node_id;
    $parallelTasks[] = fn () => $workflow->makeChildWorkflow(
        $version->id,
        $userData,
        $targetId,
        $instanceId
    );
}

$branchResults = all($parallelTasks);
```

Under the hood, `all()` handles `\Closure` entries through `WorkflowFiberContext::whileInactive()`, resolving each branch concurrently before suspending the parent Fiber on `AllCall`. With that change, both child branches scheduled together, hit the join barrier, and merged their payloads cleanly.

### 4. Proving It Outside In-Memory Tests

Automated tests on SQLite are great for catching logic errors, but parallel gateways are one of those features you want to watch run across real queue jobs. After getting the v2 refactor and workbench changes in place, I modified a "hello, world" process to swap an exclusive gateway for a parallel split/join with `SendNotificationActivity` configured on each branch (each carrying its own `camunda:inputParameter` log message) and watched both branches execute and converge in the queue logs.

That same multi-hop behavior is also what later exposed the `queue:work --stop-when-empty` timing issue in GitHub Actions: because a single parallel split dynamically dispatches multiple child runs and follow-up tasks across sub-second boundaries, `ParallelGatewayTest` was one of the tests that needed `drainWorkflowQueue()` to keep draining until every cascading job finished.

Between atomic `process_tokens` rows and deferred closures in `all()`, parallel gateways ended up being one of the cleaner parts of the engine once those two traps were out of the way. The same child-workflow machinery also turned out to be the foundation for Call Activities and inline Sub-Processes, which are probably worth their own write-up soon.
