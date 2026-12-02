---
title: "Queue position, wait estimates and task timings"
description: "Know where a pending Runqy task stands and how long it will wait, read how long each task waited and ran, and follow wait times per queue."
---

# Queue position, wait estimates and timings

runqy tells you three things about the time a task takes:

- **before it runs**: its position in its sub-queue and an estimate of how long it will wait;
- **during and after**: when it entered, started and finished, how long it waited and ran, on which worker and in how many attempts;
- **per queue**: how long recent tasks waited and ran, and what a task enqueued now should expect.

!!! note "Version"
    Available from runqy server v0.4.7. Everything measured from the moment a task starts
    (run times, and therefore wait estimates) needs runqy worker v0.4.4. Older workers keep
    working: see [Mixed versions](#mixed-versions).

## Position and estimated wait of a pending task

While a task is `pending`, `GET /queue/{id}` adds a `queue_position` object to its answer:

```bash
curl http://localhost:3000/queue/<task-id>
```

```json
{
  "Info": {"id": "6f1c9c0e-...", "state": "pending", "queue": "inference.low"},
  "queue_position": {
    "position": 3,
    "queue_pending": 3,
    "estimated_tasks_ahead": 7,
    "estimated_wait_seconds": 40,
    "estimated_wait_low_seconds": 25,
    "estimated_wait_high_seconds": 70,
    "estimated_run_seconds": 4,
    "estimated_total_seconds": 44,
    "estimated_start_at": "2026-12-01T09:48:11Z",
    "estimated_completion_at": "2026-12-01T09:48:15Z",
    "workers": 1,
    "slots": 2
  }
}
```

The same object is in the answer of `POST /queue/add`, in `runqy task get`, on the dashboard's task page and in the Python SDK (`TaskInfo.queue_position`). It is absent once the task has started.

### What is exact and what is estimated

| Field | Nature | Meaning |
|-------|--------|---------|
| `position` | exact | Rank of the task in its own sub-queue. `1` is the next one |
| `queue_pending` | exact | Pending tasks in that sub-queue |
| `estimated_tasks_ahead` | estimate | Tasks expected to be picked before this one, in every queue its workers serve |
| `estimated_wait_seconds` | estimate | Time before a worker picks the task |
| `estimated_wait_low_seconds`, `estimated_wait_high_seconds` | estimate | Bracket around the wait |
| `estimated_run_seconds` | estimate | Mean run time of the sub-queue's recent tasks |
| `estimated_total_seconds` | estimate | Wait plus run: time before the result is ready |
| `estimated_start_at`, `estimated_completion_at` | estimate | The same two moments as timestamps (UTC) |
| `workers`, `slots` | exact | Live workers serving the sub-queue, and their total concurrency |

The position in the sub-queue is exact because a sub-queue is served in order. The rank among *all* tasks cannot be: a worker shares its slots between several sub-queues according to their [priorities](../concepts/queues.md), so tasks of other sub-queues are picked in between. A task that is next in `inference.low` can still have twenty `inference.high` tasks before it.

### How the estimate is computed

The server simulates how the live workers will empty the queues they serve, with the same rules workers apply: weighted priorities, `strict_priority`, idle-only sub-queues. It uses:

- the pending tasks of every sub-queue served by the workers of the task's sub-queue;
- each worker's concurrency, and how long its in-flight tasks have left to run;
- the mean run time of each sub-queue's recent successful tasks (the last 100);
- the rate at which tasks arrived in the *other* sub-queues over the last 10 minutes, assumed to continue. Tasks arriving in the task's own sub-queue land behind it and do not count.

The bracket is the same simulation run twice more: with median run times and no new task (`low`), and with 90th percentile run times (`high`). Use it rather than the single figure when run times vary a lot from one task to another.

The estimate moves as the queues do. It grows if a burst of higher-priority tasks arrives, and shrinks if a worker joins. It does not anticipate a change of the arrival rate, a worker crashing, or the autoscaler adding a second machine.

### When there is no estimate

The estimated fields are `null` and `reason` says why. `position` and `queue_pending` are always there.

| `reason` | Meaning |
|----------|---------|
| `no_workers` | No live worker serves the sub-queue |
| `queue_paused` | The sub-queue is paused: nothing is dequeued |
| `starved` | Workers serve the sub-queue, but higher-priority queues receive tasks faster than those workers run them. Typical of a low sub-queue of a `strict_priority` queue, or an idle-only sub-queue, under sustained load |
| `no_duration_data` | No task of these queues has completed yet, or the workers do not record run times. `estimated_tasks_ahead` is still given |

### Queues without workers: counting on the autoscaler

With [autoscaling](autoscaling.md), a queue often has no worker at the moment a task arrives. Instead of `no_workers`, the estimate then counts on the machine the autoscaler is expected to bring up, and says so:

```json
"queue_position": {
  "position": 1,
  "queue_pending": 1,
  "estimated_wait_seconds": 185,
  "assumption": "scale_up",
  "workers": 0,
  "slots": 0
}
```

This applies when the queue's autoscaling is enabled with a scale-up trigger that reacts to pending tasks (`no_workers`, `queue_depth`, `latency` or `estimated_wait`), provisioning is not paused after failures, and at least one instance of the queue has booted before: the mean time those instances took to get a ready worker is the estimate, minus what a machine already on its way has spent. The machine to come is counted as running one task at a time.

### Showing progress to a user

Poll `GET /queue/{id}` and display the position and the wait. The server reuses its answer for one second per task, so polling faster brings nothing.

```python
import time
from runqy_python import RunqyClient

client = RunqyClient("http://localhost:3000", api_key="dev-api-key")
task = client.enqueue("inference.low", {"prompt": "hello"})

while True:
    info = client.get_task(task.task_id)
    if info.state in ("completed", "archived"):
        break
    pos = info.queue_position
    if pos is None:
        print("running")
    elif pos.estimated_wait_seconds is None:
        print(f"position {pos.position}, no estimate ({pos.reason})")
    else:
        print(f"position {pos.position}, about {pos.estimated_wait_seconds:.0f}s to wait")
    time.sleep(2)
```

### Batches

`POST /queue/add-batch` returns the `queue_position` of the **last** task of the batch: its estimated wait is the time before every task of the batch has been picked.

## Timings of a task

`GET /queue/{id}` also returns a `timings` object, in every state:

```json
"timings": {
  "enqueued_at": "2026-12-01T10:46:56.839Z",
  "first_started_at": "2026-12-01T10:47:00.611Z",
  "started_at": "2026-12-01T10:47:24.102Z",
  "finished_at": "2026-12-01T10:47:25.602Z",
  "pending_seconds": 27.2,
  "run_seconds": 2.3,
  "last_run_seconds": 1.5,
  "total_seconds": 28.8,
  "estimated_wait_seconds": 3,
  "worker": "gpu-1:77",
  "attempts_count": 2,
  "attempts": [
    {"started_at": "2026-12-01T10:47:00.611Z", "run_seconds": 0.8, "worker": "gpu-2:12",
     "outcome": "retry", "error": "CUDA out of memory"},
    {"started_at": "2026-12-01T10:47:24.102Z", "run_seconds": 1.5, "worker": "gpu-1:77",
     "outcome": "completed"}
  ]
}
```

| Field | Meaning |
|-------|---------|
| `enqueued_at` | When the server accepted the task |
| `first_started_at` | When a worker first picked it |
| `started_at` | Start of the latest attempt. Same as `first_started_at` unless the task was retried |
| `finished_at` | When it completed, or failed for good |
| `pending_seconds` | Time spent waiting for a worker, all attempts together |
| `run_seconds` | Time spent running, all attempts together |
| `last_run_seconds` | Run time of the latest attempt that ended |
| `total_seconds` | From `enqueued_at` to `finished_at` |
| `estimated_wait_seconds` | The wait estimated when the task was enqueued, to compare with `pending_seconds` |
| `worker` | Worker running the task, or that ran its latest attempt |
| `attempts` | Each attempt that ended, oldest first. The first 20 are kept; `attempts_count` counts them all |
| `cancelled_by`, `cancelled_at` | On a task [cancelled](enqueueing-tasks.md#cancelling-a-task) before it ran: who cancelled it (`client` or `admin`) and when. Its `finished_at` is the same moment |

Things to know when reading them:

- With retries, `total_seconds` is larger than `pending_seconds + run_seconds`: it also contains the delays between attempts.
- While the task is not finished, the duration of its current step and `total_seconds` are measured up to the moment of the request. A pending task's `pending_seconds` grows at each call.
- A value that was not recorded is left out rather than set to zero.
- Timings live on the task: they disappear with it (`ttl_completed`, `ttl_archived`, see [Task lifecycle](task-lifecycle.md)), and are not kept at all for queues without `redis_storage: true`, whose tasks are removed as soon as they finish.

All timestamps are taken on the Redis server's clock, by the server and by every worker, so the durations do not depend on the clocks of the hosts.

### Attempt outcomes

| `outcome` | Meaning |
|-----------|---------|
| `completed` | The attempt succeeded |
| `retry` | It failed and the task was retried |
| `failed` | It failed for good: no retry left, or a non-retryable error |
| `pending_timeout` | The task was archived without running: it had waited longer than `pending_timeout` |
| `lease_expired` | Its worker stopped renewing the task's lease (crash, lost connection) and another worker recovered the task. The run time goes up to the recovery, the only moment known, so it is overestimated by the detection delay |

## Timings of a queue

The dashboard's queue page has a **Timings** panel for each sub-queue:

| Figure | Meaning |
|--------|---------|
| Wait | Median and 95th percentile of the time recent tasks waited before a worker picked them (the last 200) |
| Run | Median and 95th percentile of the run time of recent successful tasks (the last 100) |
| Estimated wait | What a task enqueued now should expect, with its bracket |
| Arrivals | Tasks enqueued per minute over the last 10 minutes |
| Estimate error | How far the waits estimated at enqueue were from the waits that followed |

The same figures are exported to Prometheus, see [Monitoring](monitoring.md#available-metrics).

### Checking the estimates

When a task is enqueued with `POST /queue/add`, the wait estimated for it is kept on the task. The worker that picks it reports the wait that really happened, and the server compares the two. The **estimate error** of a queue is the median distance between both; the panel also says whether the estimates are optimistic or pessimistic on average.

Look at it before relying on the estimates for a queue: a large error usually means run times that vary a lot (use the bracket), a bursty higher-priority queue, or too few completed tasks yet.

## Alerting and autoscaling on the estimated wait

The estimated wait of a task enqueued now can fire an [email alert](alerting.md):

```yaml
alerts:
  rules:
    - type: estimated_wait
      max_wait: 15m
```

and add a machine to an [autoscaled queue](autoscaling.md):

```yaml
queues:
  inference:
    autoscale:
      scale_up:
        - trigger: no_workers
        - trigger: estimated_wait
          max_wait: "5m"
```

It says more than a number of pending tasks: 50 pending tasks of two seconds and 50 of ten minutes are not the same backlog.

Both look at the workers that exist today, without counting on a scale-up. When there is no estimate (no live worker, no run time recorded yet, starved sub-queue), they stay quiet: keep a `no_workers` rule or trigger next to them.

## Mixed versions

Workers do not have to be upgraded at the same time as the server.

| With | You get |
|------|---------|
| Server v0.4.7, workers older than v0.4.4 | The exact position and `estimated_tasks_ahead`; `enqueued_at` and the pending time of pending tasks; arrival rates. No wait estimate (`no_duration_data`), no start, run, end, worker or attempts, no queue timings. `estimated_wait` rules and triggers stay quiet |
| Server v0.4.7, some workers on v0.4.4 | Estimates work from the run times the upgraded workers record. Tasks run by an older worker have incomplete timings, and its in-flight tasks are counted as halfway through |
| Workers v0.4.4, older server | Nothing changes: the server does not read what the workers record |

Tasks enqueued before the server upgrade have no `enqueued_at`, hence no `total_seconds`.

## Related

- [Getting results](result-delivery.md)
- [Queues and priorities](../concepts/queues.md)
- [Monitoring](monitoring.md)
- [REST API reference](../reference/rest-api.md#get-a-tasks-status-and-result)
