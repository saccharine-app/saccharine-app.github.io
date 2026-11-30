---
title: "Human-in-the-Loop: How Saccharine BPMN Hibernates User Tasks"
description: "How do you let a background process pause for days or weeks waiting on a manager’s approval without tying up system resources?"
date: 2026-11-30T15:30:00-05:00
categories: [bpmn, engineering]
tags: [bpmn, durable-workflow]
cover_image: /assets/images/posts/human-in-the-loop-user-tasks.png
---

## Human-in-the-Loop: How Saccharine BPMN Hibernates User Tasks

One of the central promises of Business Process Model and Notation is that it does not treat automated systems and human beings as separate universes. On a diagram canvas, an automated service call, an exclusive routing gateway, and a human approval are drawn as adjacent nodes along the same sequence flows.

In actual backend execution, however, that visual continuity conceals an enormous technical gap: automated service tasks can complete in fifty milliseconds while human beings might take three days.

Building support for human tasks (the `<bpmn:userTask>` element in standard BPMN 2.0) was one of the earliest milestones in Saccharine BPMN. While the state-machine mechanics, database hibernation, and token projections are now battle-tested, the actual user interface for completing those tasks is admittedly still an MVP stub. It is tempting for developers to keep a feature quiet until every front-end detail is polished, but being transparent about what already works reliably under the hood, and what remains on the active roadmap, gives a much clearer picture of how the engine actually operates.

### 1. The Queue Worker Dilemma

In a standard Laravel application, background queues are built around an ephemeral, fire-and-forget mental model. A queue worker reserves a job, executes a discrete sequence of procedural PHP code, acknowledges the message, and terminates or moves on to the next payload.

The moment a business process requires human sign-off, that architecture hits a fundamental wall. A background job cannot simply call `sleep(259200)` to wait seventy-two hours for a manager to review an order. Doing so monopolizes a worker thread, consumes server memory, and causes the execution to be abruptly killed whenever a worker restarts during a deployment.

Without an orchestration engine, teams typically resort to fracturing their business logic across multiple disconnected jobs and manual state tables, each with distinct operational trade-offs:

| Architecture | Waiting Mechanism | Worker Resource Cost | Code Continuity |
| ------ | ------ | ------ | ------ |
| Standard Laravel Jobs | Database tables polled by periodic cron jobs ( `schedule:run` ) | Spends queue and database I/O repeatedly scanning tables for changed status flags | Broken; logic is fractured across multiple distinct job classes and controllers |
| Long-Running Processes | Blocking daemon processes ( `sleep()` loops or long socket waits) | Severe; locks a worker thread and monopolizes process memory for days | Continuous in-memory execution, but fragile against server restarts and deployments |
| Durable BPMN Fibers | Non-blocking database checkpoints via PHP 8.1+ Fibers | Zero worker footprint; workers checkpoint state to the database and exit cleanly | Completely unified; a single graph traversal resumes at the exact step where it paused |

In Saccharine BPMN, `<bpmn:userTask>` eliminates this friction by converting human wait states into durable, non-blocking hibernation points.

### 2. How User Tasks Hibernate Under the Hood

When graph execution reaches a `<bpmn:userTask>`, the interpreter delegates the step to `UserTaskHandler`. Because the package runs on native PHP 8.1+ Fibers via `Workflow\V2\Workflow`, the handler operates as a synchronous method returning a concrete two-tuple `[?string $nextNodeId, array $userData]`, while suspension and resumption occur transparently inside the runtime.

The hibernation lifecycle executes through four coordinated steps:

1. **State Projection and Token Tracking**: Right before entering the node handler, the outer interpreter loop wraps a database mutation in `Workflow\V2\sideEffect()` to update `process_tokens`. This records that an active token is currently parked at the user task's `bpmn_element_id` (such as `Task_ManualReview`), allowing the Live Cockpit to immediately pulse the node in vivid green (`.bpmn-active-token`). Because it is wrapped in `sideEffect()`, this database write only executes once on initial traversal and is skipped during deterministic coroutine replays.
2. **Domain Announcement**: The handler dispatches a `UserTaskPending` domain event containing the coroutine run ID (`$workflow->uniqueId()`), the task's human-readable name, and the current `$userData` payload. Host applications can listen for this event to push notifications, update internal task queues, or alert team members.
3. **Fiber Suspension**: Rather than running a polling loop or generator iteration, the handler invokes the workflow's wait helper: 

```php
// In src/Handlers/Nodes/Tasks/UserTaskHandler.php
$closure = fn () => $workflow->hasUnreadInbox()
    || $workflow->isSuspended()
    || $workflow->isHalted();

$workflow->awaitPromise($closure);
```

At that exact moment, the queue worker flushes the workflow execution checkpoint to the database, exits cleanly through `WorkflowFiberContext::leave()`, and terminates the background task. No daemon loops remain running, no worker threads are held open, and no Redis connections are monopolized. The entire process instance hibernates safely inside relational database tables.

### 3. Resuming with V2 Updates and Payload Merging

Waking the sleeping Fiber back up requires passing the human's input back into the engine. During the upgrade to `durable-workflow` v2, this was one of the areas requiring a complete architectural rethink.

In v1, user tasks relied on `#[SignalMethod]` attributes and a hidden Inbox object that acted like an asynchronous hardware interrupt. In v2, signals shifted to sequential mailboxes that must be `await`ed by name. As I found out while refactoring the interpreter loop, named signal mailboxes can clash when a process needs to handle human input while simultaneously remaining responsive to administrative interventions (like pausing or halting a stuck instance).

To resolve this, human task submission was standardized around v2's `#[UpdateMethod]` mutators: 

```php
// In src/Workflows/BpmnInterpreterWorkflow.php
use Workflow\V2\Attributes\UpdateMethod;

#[UpdateMethod]
public function submitUserTask(array $payload): void
{
    $this->inboxPayloads[] = $payload;
}
```

When an operator fills out an approval in the UI or submits a decision via the API, the HTTP controller hits the task submission route:

```php
// In src/Http/Controllers/ProcessInstanceController.php
public function submitUserTask(
    Request $request,
    int $id,
    string $elementId
): JsonResponse
{
    $instance = ProcessInstance::findOrFail($id);
    
    // Verify an active token actually sits at this task
    $hasToken = $instance->tokens()
        ->where('bpmn_element_id', $elementId)
        ->exists();
    
    if (!$hasToken) {
        return response()->json([
            'success' => false,
            'message' => "No active token sitting at element [{$elementId}]."
        ], 422);
    }
    
    $workflow = WorkflowStub::load($instance->durable_workflow_id);
    $workflow->submitUpdate('submitUserTask', $request->input('payload', []));

    return response()->json(['success' => true]);
}
```

Calling `submitUpdate()` mutates the workflow state deterministically and pushes an execution job back onto the Laravel queue. A background worker picks up the job, re-enters `BpmnInterpreterWorkflow::handle()`, replays completed historical steps from the event log, and unblocks the Fiber at the `UserTaskHandler`.

The handler pulls the submitted form response using `$workflow->readNextInboxMessage()`, merges the human payload directly into `$userData`, and resolves the next sequential edge. If the task is followed by an Exclusive Gateway evaluating `manager_action == 'approved'`, the gateway immediately routes the token down the approved path using the fresh data submitted by the human.

#### Combining User Tasks with Boundary Timers

User tasks also hook directly into the `EvaluatesBoundaryEvents` trait. If a business process dictates that an approval cannot sit idle indefinitely, an attached Boundary Timer Event (such as an ISO 8601 duration like `PT24H`) changes the sleep call from `awaitPromise()` to `awaitWithTimeoutPromise($duration, $closure)`.

If the deadline expires before a human submits the form, `awaitWithTimeoutPromise()` returns `false`, the handler flags `$userData['_timer_expired'] = true`, and the token routes down the timer boundary escalation sequence flow rather than continuing to wait.

### 4. Current State of the UI

While the engine mechanics (hibernation, token tracking, update mutations, and payload cascading) are fully verified by automated Pest tests and real queue runs, the user interface is currently very basic.

In the current codebase, the Live Cockpit (`resources/views/instances/track.blade.php`) handles human interaction through a hardcoded modal (`#task-modal-container`). When an operator clicks an active User Task node on the visual canvas, the modal presents exactly three fixed input fields:

1. **Decision**: A basic text or dropdown input.
2. **Approver Name**: The identity of the operator.
3. **Review Notes**: A generic comment text area.

The actual execution context (`$userData`) is displayed in a raw JSON payload inspector in the sidebar, rather than integrated dynamically into the form fields. Submitting the modal packages those three fields into a JSON payload and dispatches a POST request to `/instances/{id}/tasks/{elementId}/submit`.

For testing and demonstration, this is entirely sufficient. It proves that a user task pauses the engine, renders an interactive overlay in the browser, accepts input, and resumes background execution cleanly. However, in a real-world enterprise application, different tasks require entirely different data schemas. An "Approve Invoice" task might have line-item totals and a signature checkbox; a "Customer Intake" task might need names, addresses, and document uploads.

Decoupling the front-end form implementation from the core engine was an intentional choice. Building custom form-rendering widgets directly into the package early on would have coupled the engine to a specific front-end stack and distracted from locking down replay determinism, Fiber suspension, and parallel gateway routing. The engine had to be solid before the forms could be flexible.

### 5. The Road to Milestone 2: Dynamic Form Schemas

On the project roadmap, turning User Tasks from a fixed-field demo into a production-ready feature is mapped to Milestone 2. That transition centers on two architectural additions:

* **Dynamic Form Schemas**: Supporting declarative form definitions (such as JSON Schema or bpmn.io's companion library, `form-js`) linked directly to User Task nodes in the visual designer. Instead of hardcoding HTML inputs in Blade, the Live Cockpit modal will read the schema attached to the active node and dynamically render task-specific inputs.
* **Declarative Data Input/Output Mapping**: Implementing `<camunda:inputOutput>` and mapping `<camunda:outputParameter>` in the XML compiler so developers and business analysts can explicitly filter which `$userData` keys enter a human task, and reshape the returned form fields before they merge back into the global process context.

Acknowledging that the UI is currently an MVP does not diminish the milestone: having long-running background processes hibernate safely across standard Laravel queues without burning worker resources is one of the key architectural features of a BPMN orchestration engine. With the durable foundation firmly in place, building flexible forms on top of it becomes primarily a presentation problem.