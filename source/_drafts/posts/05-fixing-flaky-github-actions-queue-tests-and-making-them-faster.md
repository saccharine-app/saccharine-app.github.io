---
title: "Fixing Flaky GitHub Actions Queue Tests (and Making Them Faster)"
description: "How do you let a background process pause for days or weeks waiting on a manager’s approval without tying up system resources?"
date: 2026-12-10T15:30:00-05:00
categories: [bpmn]
tags: [bpmn]
cover_image: /assets/images/posts/the-flowchart-that-actually-runs-what-is-bpmn.jpg
---


## Fixing Flaky GitHub Actions Queue Tests (and Making Them Faster)

There is a specific kind of frustration reserved for tests that pass every time on your own machine and stall silently on GitHub Actions. That is what happened to Saccharine BPMN's Pest suite: locally, ParallelGatewayTest ran all seven steps to completion with a single `Artisan::call('queue:work', '--stop-when-empty' => true)`. On GitHub (ubuntu-latest, PHP 8.5, Laravel 13.45.0, Orchestra Testbench 11.3.1), it stopped after two steps, right after spawning child workflows, and left the parent workflow sitting in waiting instead of completed.

Worse, it wasn't just ParallelGatewayTest. ErrorBoundaryEventTest and TimerIntermediateEventTest were failing in CI too. Untangling why a single `queue:work --stop-when-empty` call behaved differently across environments not only turned the GitHub Actions matrix green, it also shaved off a 37-second sleep penalty and made the whole test suite noticeably faster.

### 1. Ruling Out Version Drift (and Fighting Diagnostic Blindness)

In our test setup, `phpunit.xml` sets `QUEUE_CONNECTION` to sync, while `TestCase::getEnvironmentSetUp()` overrides `queue.default` to `database`, `database.default` to `:memory:` SQLite, and `queue.failed.driver` to `null` so integration tests can exercise real background execution. My first suspect for the CI failure was dependency drift. Because a Composer package doesn't commit `composer.lock`, GitHub Actions was pulling newer releases of `durable-workflow/workflow` (`2.48.3`, and then `2.48.4`) than the `2.46.3` I had installed locally. Matching `2.48.4` on my own machine didn't reproduce the failure, though; it still passed locally and still failed in CI. Switching `TestCase.php` from `RefreshDatabase` to `DatabaseMigrations` didn't change anything either.

Trying to inspect what was actually happening inside CI turned into its own mini-detour:

* **Querying the wrong row (and forgetting**  **`->get()`**  **):**  My first diagnostic pass wrote `$lastRun = DB::table('workflow_runs')->orderByDesc('id')` without calling `->first()` or `->get()`, which dumped an unexecuted `Query\Builder` object instead of database state. Even after fixing that, `orderByDesc('id')` only grabbed the newest child run (`Task_Invoice`), hiding the parent run's status.
* **Silent queue failures:**  Because `queue.failed.driver` was set to `null` and `Queue::failing` only wrote to `Log::error()`, exceptions never surfaced in GitHub Actions console output on an in-memory SQLite test run.
* **Aborting early with**  **`dd()`**  **:**  Dropping `dd()` inside the test's failure check killed the run before the rest of the suite or assertions could finish, and pushing repeated debug commits to main just cluttered the repository history.

Switching to a non-aborting diagnostic block that wrote JSON straight to `STDERR` (capturing every row in `workflow_runs`, `workflow_tasks`, `workflow_failures`, `workflow_history_events`, and `jobs`, alongside `fwrite(STDERR, ...)` inside `Queue::failing`) finally gave me a clean picture of what CI was doing—without polluting main if run on a temporary branch or inside a matching local PHP 8.5 container.

### 2. Why `--stop-when-empty` Behaved Differently in CI

The `STDERR` dump showed no uncaught exceptions in `workflow_failures`. Instead, it showed a timing and dispatch mismatch between `durable-workflow` and Laravel's database queue driver.

On ubuntu-latest, the runner was executing steps 30 to 50 milliseconds apart:

Parent workflow_tasks row available_at:     2026-12-04 18:05:46.943328
Child 1 workflow_tasks row available_at:    2026-12-04 18:05:46.975377
Child 2 workflow_tasks row available_at:    2026-12-04 18:05:46.988456
Activity 1 workflow_tasks row available_at: 2026-12-04 18:05:47.053479

Under `durable-workflow` v2, multi-hop processes (parallel child splits, error boundary fallbacks, and intermediate timers) don't execute in a single flat queue job. Each Fiber suspension dispatches follow-up tasks dynamically onto the queue. Meanwhile, `durable-workflow` tracks `available_at` in `workflow_tasks` with microsecond precision, whereas Laravel's `DatabaseQueue` stores `available_at` as an integer Unix timestamp (`int`).

That combination exposed two separate problems with how the tests were driving the worker:

1. **A single**  **`--stop-when-empty`**  **pass isn't enough for cascading Fibers:**  Depending on timing, sub-second rounding across a second boundary, and how `DatabaseQueue::pop()` checks `available_at > currentTime()`, `queue:work --stop-when-empty` on a fast CI runner can poll jobs, see no immediately due job on that exact tick, and exit early while child runs are still in waiting.
2. **Naive looping hits Laravel's 3-second**  **`--sleep`**  **penalty:**  When I tried looping `Artisan::call('queue:work', '--once' => true, '--stop-when-empty' => true)`, any iteration that polled a queue with a future-dated or unavailable job hit Laravel's default `--sleep=3` setting—sleeping for three full seconds per miss and inflating `ParallelGatewayTest` to roughly 37 seconds.

### 3. Replacing `queue:work` with `drainWorkflowQueue()`

Instead of guessing how many worker ticks a multi-hop workflow needs, the test harness needed to drain the jobs table explicitly and deterministically. I added a `drainWorkflowQueue()` helper to `Saccharine\Bpmn\Tests\TestCase`—which Pest automatically binds to `$this` inside every test via `pest()->extend(Saccharine\Bpmn\Tests\TestCase::class)` in `tests/Pest.php`.

The helper eliminates both the missed hops and the 3-second sleep penalty with three rules:

* **Guard the loop with**  **`DB::table('jobs')->exists()`**  **:**  Only invoke `queue:work` while rows actually remain in the jobs table.
* **Pass**  **`'--sleep' => 0`**  **and**  **`'--tries' => 1`**  **:**  Prevent Laravel's worker loop from sleeping three seconds whenever a job isn't immediately claimable.
* **Fast-forward test time on future**  **`available_at`**  **timestamps:**  Check `DB::table('jobs')->min('available_at')` when jobs remain unexecuted after a pass. If `$nextAvailableAt > now()->timestamp`—whether from integer second-boundary rounding or a timer duration like `PT0S` or `PT1H`—calling `$this->travelTo(...)` makes the delayed job immediately due without idling in real time.

In practice, single-pass tests like `ParallelGatewayTest`, `ErrorBoundaryEventTest`, and `TimerIntermediateEventTest` simply call `$this->drainWorkflowQueue()` after starting the workflow. Multi-step interactive tests (like User Tasks or Suspend/Resume flows) call `$this->drainWorkflowQueue()` to reach the wait state, fire `submitUserTask()` or an update, and call `$this->drainWorkflowQueue()` again to finish the remaining nodes.

There is one small edge case to keep in mind with time travel: because `$this->travelTo(...)` advances Laravel's test clock (`Carbon::getTestNow()`), it stays pinned at that timestamp for the rest of the test. For timer assertions that is usually what you want, and if a test ever needs real wall-clock time afterward, `$this->travelBack()` resets it.

### 4. Faster and More Reliable Than Before

Once I swapped the naked `Artisan::call('queue:work', '--stop-when-empty' => true)` calls in `ParallelGatewayTest.php`, `ErrorBoundaryEventTest.php`, and `TimerIntermediateEventTest.php` for `$this->drainWorkflowQueue()`, the entire Pest suite turned green on GitHub Actions.

The nice surprise was the side effect on test speed. Dropping the `--sleep=3` penalty and using `$this->travelTo(...)` on future-scheduled jobs cut `ParallelGatewayTest` down from ~37 seconds to well under a second, and smoothed out the slight delays that used to show up between steps in simulated workflow runs. It was a reminder that when an async test only passes locally by luck of your machine's timing, fixing the root cause in the test harness pays off twice.
