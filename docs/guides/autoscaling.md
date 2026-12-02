---
title: "GPU Autoscaling on RunPod and Vast.ai"
description: "Let runqy rent GPU workers on RunPod or Vast.ai when a queue has work and destroy them when they go idle: triggers, providers, safety rules and setup."
---

# GPU autoscaling

runqy can **provision GPU workers on demand** for a queue and **destroy them when they are no
longer needed**. Instances are rented from a cloud provider (RunPod, Vast.ai), boot the
`runqy-worker` image, register with your server like any other worker, and are torn down once idle.

Autoscaling is configured **per parent queue** with an `autoscale` block, next to `deployment`.

## How it works

```mermaid
sequenceDiagram
    participant S as runqy server (autoscaler)
    participant P as Provider (RunPod / Vast.ai)
    participant W as runqy-worker (rented GPU)
    S->>S: queue has pending tasks, no worker
    S->>P: create instance (image + RUNQY_* env, RUNQY_INSTANCE_ID=as-…)
    P->>W: boot container
    W->>S: POST /worker/register
    W-->>S: heartbeats (instance_id, active tasks)
    S->>S: correlate worker ↔ instance, track activity
    S->>P: destroy instance once idle
```

1. Every `poll_interval` (default 30s), the autoscaler reads the queue's pending/active tasks,
   latency and live workers.
2. If a **scale-up trigger** fires, it asks the provider for an instance. The machine boots the
   worker image with `RUNQY_SERVER_URL`, `RUNQY_API_KEY`, `RUNQY_QUEUES` and a correlation id
   `RUNQY_INSTANCE_ID`.
3. The worker registers and echoes its instance id in every heartbeat, along with how many tasks
   it is running. This is how the autoscaler links a worker to the machine it pays for.
4. When a **scale-down trigger** fires, idle instances are destroyed at the provider.

!!! info "Three identifiers"
    - **Instance id** (`as-…`): created by the autoscaler before renting the machine; shown in
      `runqy autoscale status` and the dashboard.
    - **Provider id**: the pod/contract id at RunPod or Vast.ai, used to query and destroy it.
    - **Worker id** (`host:pid`): chosen by the worker process when it starts.

## Prerequisites

| Requirement | Why |
|-------------|-----|
| `RUNQY_VAULT_MASTER_KEY` | Provider credentials are stored encrypted. Without it, providers cannot be created. |
| `RUNQY_PUBLIC_URL` | The URL the rented machine uses to reach your server (`http://localhost` is useless to a GPU in a datacenter). |
| `RUNQY_WORKER_API_KEY` | Sent to the rented machine. The **admin key is never sent** to third-party hosts. |
| Redis reachable from the internet | Workers receive the server's `REDIS_HOST:REDIS_PORT` at registration and connect directly. Protect it with a password and TLS. |

Real providers refuse to provision until `RUNQY_PUBLIC_URL` and `RUNQY_WORKER_API_KEY` are set
(the server logs the reason, and an `autoscale_failure` [alert](alerting.md) is raised). The
`mock` provider is exempt.

## 1. Register a provider

Providers are named configurations, created once and referenced by queues.

```bash
runqy autoscale providers create my-mock --type mock
runqy autoscale providers create gpu-runpod --type runpod \
  --config '{"api_key":"rpa_xxx","gpu_type_id":"NVIDIA GeForce RTX 4090","cloud_type":"SECURE"}'
runqy autoscale providers create gpu-vast --type vastai \
  --config '{"api_key":"xxx","gpu_name":"RTX 4090","max_price_per_hour":0.6}'
```

You can also manage providers from the dashboard's **Autoscaling** page. Secrets are masked when
read back; saving a form without retyping them keeps the stored values.

### Provider types

**`mock`** — dry run. Records instances and logs what it would do; boots nothing. Use it to test
your triggers. You can play the rented machine yourself by starting a worker with
`RUNQY_INSTANCE_ID=<as-…>`.

**`runpod`** — RunPod REST API.

| Key | Required | Description |
|-----|----------|-------------|
| `api_key` | yes | RunPod API key |
| `gpu_type_id` | no | Exact RunPod GPU id, e.g. `NVIDIA GeForce RTX 4090`. Takes precedence over the queue's `instance.gpu` |
| `gpu_type_ids` | no | Acceptable GPU ids in order of preference; RunPod rents the first available. Cheap types are often out of stock, so a list makes rentals much more reliable. Takes precedence over `gpu_type_id` |
| `cloud_type` | no | `SECURE` (default) or `COMMUNITY` |
| `container_disk_gb` | no | Used when the queue sets no `instance.disk_gb` |
| `volume_in_gb`, `volume_mount_path` | no | Optional persistent volume. None by default (RunPod would otherwise create and bill a 20 GB volume) |
| `min_cuda_version` | no | Restrict hosts to CUDA versions from this one up to `13.0` (off by default: RunPod matches exact versions and its API stops at 13.0, so recent hosts on CUDA 13.1+ would be excluded) |

**`vastai`** — Vast.ai marketplace: rents the **cheapest offer** matching the GPU models, price and disk.

| Key | Required | Description |
|-----|----------|-------------|
| `api_key` | yes | Vast.ai API key |
| `gpu_name` | no | Vast GPU name, e.g. `RTX 4090` (`RTX_4090` is accepted too). Takes precedence over the queue's `instance.gpu` |
| `gpu_names` | no | Acceptable Vast GPU names, e.g. `["RTX 3090", "RTX 4090", "RTX A5000"]`. The **cheapest** offer among them is rented: the list has no order of preference, `max_price_per_hour` keeps it from picking a card that is too expensive. One model is often out of stock or overpriced, so a list makes rentals more reliable and cheaper. Takes precedence over `gpu_name` |
| `max_price_per_hour` | no | Price cap; takes precedence over the queue's `instance.max_price_per_hour` |
| `disk_gb` | no | Used when the queue sets no `instance.disk_gb` |
| `onstart` | no | Optional on-start script |
| `verified_only` | no | Rent only machines verified by Vast (default `true`) |
| `exclude_countries` | no | ISO country codes to avoid (default `["CN"]`: pulling from ghcr.io and cloning from GitHub is slow or blocked there). `[]` allows every country |
| `countries` | no | Allow-list of ISO country codes (overrides `exclude_countries`) |
| `min_download_mbps` | no | Minimum host download bandwidth (default `100`): the worker image weighs several GB. A queue can ask for more with `instance.min_download_mbps`. The figure is the host's own speed test, not a guarantee: a host that is too slow in practice is avoided after its first failed boot (see [below](#safety-rules)) |
| `min_cuda_version` | no | Only hosts whose driver supports this CUDA version (default `"12.8"`; `"none"` disables) |

The account may run machines runqy does not manage (e.g. hand-made production instances).
runqy only reads and destroys the instances it created, and refuses to destroy any instance
whose label (Vast.ai) or pod name (RunPod) does not start with `runqy-`.

!!! note "Why the provider wins for the GPU name"
    Each provider names GPUs differently, so the exact id lives in the provider configuration.
    The queue's `instance.gpu` is the generic fallback.

    To give queues different GPU classes, register several providers with the same API key,
    e.g. `vast-24g` (`gpu_names` of 24 GB cards, higher price cap) for GPU queues and
    `vast-cheap` (no GPU filter, low price cap) for light workers, and point each queue's
    `autoscale.provider` at the right one.

Vast.ai names must match exactly (`RTX 3090`, `RTX A5000`): a misspelt name raises no error, it
simply never matches. When nothing matches, the error lists the searched models.

## 2. Enable autoscaling on a queue

```yaml
queues:
  inference:
    priority: 10
    deployment:
      git_url: "https://github.com/example/models.git"
      branch: "main"
      startup_cmd: "python main.py"
    autoscale:
      enabled: true
      provider: gpu-runpod
      min_workers: 0
      max_workers: 4
      poll_interval: "30s"
      boot_timeout: "20m"
      max_boot_failures: 5          # instances in a row that never boot before provisioning is suspended
      scale_up:
        - trigger: no_workers       # tasks pending and nobody listening -> 1 instance
        - trigger: queue_depth      # more than 50 pending -> one more instance
          threshold: 50
        - trigger: latency          # oldest pending task older than 5m -> one more instance
          max_latency: "5m"
        - trigger: schedule         # pre-warm 2 instances on weekdays at 08:00, held 10h
          cron: "0 8 * * 1-5"
          workers: 2
          duration: "10h"
      scale_down:
        - trigger: idle             # destroy an instance idle for 10m
          timeout: "10m"
        - trigger: schedule         # back to min_workers every night
          cron: "0 22 * * *"
      instance:
        gpu: "RTX 4090"
        image: "ghcr.io/publikey/runqy-worker:inference"
        disk_gb: 50
        max_price_per_hour: 0.60
        min_ram_gb: 32              # system RAM, not GPU memory
        min_vcpu: 8
        min_download_mbps: 500      # Vast.ai: faster hosts for a queue that downloads a lot at boot
```

The same block is editable in the dashboard (queue configuration → Autoscaling). A complete
example lives in [`examples/autoscale.yaml`](https://github.com/Publikey/runqy/blob/main/examples/autoscale.yaml).

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `false` | Turn autoscaling on for this queue |
| `provider` | — | Name of a registered provider (required when enabled) |
| `min_workers` | `0` | Instances always kept |
| `max_workers` | — | Upper bound (required, ≥ 1) |
| `poll_interval` | `30s` | How often this queue is evaluated |
| `boot_timeout` | `20m` | An instance without a ready worker after this is destroyed |
| `max_boot_failures` | `5` | After this many instances in a row that never became ready, provisioning is suspended for 24 hours (or until `runqy autoscale resume <queue>`) |
| `instance.gpu` / `image` / `disk_gb` / `max_price_per_hour` | — | What to rent (see provider precedence above) |
| `instance.min_ram_gb` | provider default | Minimum system RAM in GB. RunPod: `minRAMPerGPU` (its default is 8 GB). Vast.ai: offers with at least this `cpu_ram` |
| `instance.min_vcpu` | provider default | Minimum vCPUs. RunPod: `minVCPUPerGPU` (its default is 2). Vast.ai: offers with at least this many effective vCPUs |
| `instance.min_download_mbps` | provider setting | Vast.ai only: offers advertising at least this download speed. Overrides the provider's `min_download_mbps` for this queue. Ignored by RunPod |

### Scale-up triggers

| Trigger | Fields | Fires when |
|---------|--------|------------|
| `no_workers` | — | Tasks are pending and **no** live worker (managed or manual) serves the queue → at least 1 instance |
| `queue_depth` | `threshold` | More than `threshold` tasks pending → one more instance |
| `latency` | `max_latency` | The oldest pending task has waited longer than `max_latency` → one more instance |
| `estimated_wait` | `max_wait` | Tasks are pending and a task enqueued now would wait longer than `max_wait`, according to the [wait estimate](wait-estimates.md) → one more instance. Server v0.4.7 |
| `schedule` | `cron`, `workers`, `duration` | The cron fired → at least `workers` instances, held for `duration` (default: one poll interval) |

`estimated_wait` scales on the time tasks are going to wait rather than on their number, so
one threshold fits queues whose tasks last two seconds and queues whose tasks last ten minutes.
It is computed from the workers that exist, without counting on a machine still booting, and
like the other "one more instance" triggers it does not add an instance while one is booting.
Without an estimate (no live worker, no run time recorded yet) it does not fire: pair it with
`no_workers`. Like `latency`, it only fires while tasks are pending: busy workers and an empty
queue do not rent a machine.

```yaml
scale_up:
  - trigger: no_workers
  - trigger: estimated_wait
    max_wait: "5m"
```

### Scale-down triggers

| Trigger | Fields | Effect |
|---------|--------|--------|
| `idle` | `timeout`, `sub_queues` | Destroys instances whose worker has not started or finished a task for `timeout`, oldest first |
| `schedule` | `cron` | Goes back to `min_workers`, regardless of idleness (busy workers are still spared) |

Cron expressions use the standard 5 fields (`minute hour day month weekday`).

### Watching only some sub-queues

By default `no_workers`, `queue_depth`, `latency` and `estimated_wait` look at every sub-queue of the queue. Add
`sub_queues` to make a trigger watch only some of them, for example to rent machines for paid
users while free users simply wait for the machines already running:

```yaml
queues:
  inference:
    sub_queues:
      - name: premium
        priority: 10
      - name: standard
        priority: 3
    autoscale:
      scale_up:
        - trigger: no_workers
          sub_queues: [premium]      # standard tasks alone never rent a machine
        - trigger: latency
          max_latency: "1m"
          sub_queues: [premium]
        - trigger: queue_depth       # no sub_queues: counts premium + standard
          threshold: 200
```

Names are short sub-queue names (`premium`, not `inference.premium`). A YAML file naming a
sub-queue the queue does not have is rejected at load; a config saved through the API or the
dashboard is not checked against the other sub-queues, so the server logs a warning instead and
that trigger never fires. Paused sub-queues count as empty, as for the whole-queue triggers.

The `idle` trigger takes `sub_queues` too. Only tasks of the listed sub-queues then keep an
instance alive: one that has run nothing but other sub-queues' tasks for `timeout` is scaled
down. It is drained first, so the task it is running still finishes. This is how a queue with an
[idle-only sub-queue](../concepts/queues.md#idle-only-sub-queues-priority-0) stops paying for
machines that only have free work left:

```yaml
queues:
  inference:
    sub_queues:
      - name: premium
        priority: 10
      - name: free
        priority: 0
    autoscale:
      scale_up:
        - trigger: no_workers
          sub_queues: [premium]      # free tasks never rent a machine
      scale_down:
        - trigger: idle
          timeout: "10m"
          sub_queues: [premium]      # free tasks never keep one alive
```

Rented machines still listen on every sub-queue of the queue, so they serve free tasks whenever
they have nothing else to do. Keep the two sides consistent: if a scale-up trigger counts a
sub-queue that `idle` ignores, machines are rented for it and released again. Workers that do not
report their activity per sub-queue (older releases) count every task, as without `sub_queues`.

## Safety rules

The autoscaler spends real money, so it errs on the side of not leaking machines and not killing work.

**It never stacks instances.** While an instance is still booting, `queue_depth` and `latency`
hold the current count instead of adding one per poll. Provisioning failures (no offer, bad key,
price too low) back off exponentially: poll interval × 2ⁿ, capped at 10 minutes.

**It ignores paused work.** Pending tasks of a paused sub-queue do not count as load, so no
machine is rented for tasks no worker will take. `min_workers` and schedules still apply.

**It never destroys busy or protected workers.** Idleness is measured per instance from the
worker's own activity. A worker running a task, or one that touched a task in the last 30 seconds,
is never scaled down, not even by a `schedule`. Protected instances are skipped (see below).

**It drains before it destroys.** A scale-down first [drains](worker-control.md#drain-and-resume)
the worker: it stops taking tasks, and the machine is destroyed once the worker reports
`drained`. If new work arrives meanwhile and the instance is kept, the worker is resumed.
Workers older than runqy-worker v0.4.0 do not drain and are destroyed right away; a task they
picked up at that exact moment returns to the queue when its lease expires.

**It cleans up what it pays for.** An instance is destroyed and marked `failed` when:

- the provider reports it failed or terminated (it is destroyed anyway, e.g. to free Vast.ai storage);
- no worker became ready within `boot_timeout` (bad image, crash loop, dependency failure);
- its worker stopped heart-beating for 5 minutes (machine died or hung).

A teardown is recorded before calling the provider and retried every evaluation until the
provider confirms, so a provider error or a server restart cannot leave an untracked machine.

**It moves on from broken hosts.** On marketplaces like Vast.ai, some machines cannot start the
container at all (Docker or GPU errors on the host). Such an instance is destroyed as soon as the
provider reports it, its machine is avoided for 24 hours, and the next instance is rented after a
short pause (30s, doubling up to 10 minutes) instead of the boot-failure backoff below.

**It slows down when machines never boot, then stops.** When an instance is destroyed because no
worker became ready (bad image, task crashing at startup, host too slow to download what the task
needs), the next instance waits `boot_timeout`, then 2×, 4×… up to one hour. On Vast.ai that
machine is also avoided for 24 hours, since the cheapest offer is often the same host again.
After `max_boot_failures` instances in a row (default 5), the cause is no longer one bad host:
provisioning is **suspended for 24 hours** and an `autoscale_failure` alert says so. Each failed
boot bills a whole `boot_timeout`, so retrying every hour only adds to the invoice. Fix the image,
the task code or the queue config, then lift the suspension:

```bash
runqy autoscale resume inference
```

The dashboard's Autoscaling page has the same **Resume now** action on a paused queue. Left
alone, one instance is tried again after the 24 hours. The first worker that becomes ready
resets the count. A machine that worked and then died (preemption, crash) does not count.

**Pauses survive restarts.** The provisioning pauses above and the Vast.ai hosts to avoid are
kept in Redis (`runqy:autoscale:backoff`, `runqy:autoscale:provider-state:<provider>`): a server
restart, a new leader or a provider config change does not forget them and rent a broken setup
again.

**One server decides.** When several runqy servers share one Redis, a Redis lock elects a single
autoscaler.

## Protecting an instance

Protect an instance to keep it through scale-downs (debugging, a long warm-up you don't want to
redo):

```bash
runqy autoscale protect as-1234…
runqy autoscale unprotect as-1234…
```

A worker can also declare itself protected at boot with `RUNQY_PROTECTED=true`.

## Monitoring

```bash
runqy autoscale status
```

```text
INSTANCE ID   QUEUE      PROVIDER    STATUS   WORKER          PROTECTED  COST
as-231d…      inference  gpu-runpod  running  a1b2c3:7        false      $0.4120
```

The dashboard's **Autoscaling** page shows the same, plus provider management. Instance states:
`provisioning` → `booting` → `running` → `draining` → `terminated`, or `failed` (with the reason in
its metadata). `booting` means the provider reports the machine up but no worker has registered
yet (image pull, dependency install). `runqy autoscale status` and the dashboard show the GPU actually rented and its hourly price, as reported by the provider (RunPod: the pod's price, Savings Plans included; Vast.ai: the rented offer). Costs are that price times the time each instance was alive; the queue's `instance.max_price_per_hour` is only used for providers that report no price.

**Machine logs.** `runqy autoscale logs <instance-id>` returns a machine's output: live while it
exists, otherwise the last 200 lines saved before it was destroyed. They are saved when an
instance fails (never became ready, lost its worker) and when the provider reports a running
machine as stopped, so the reason a worker went away is still there afterwards. A normal
scale-down saves nothing.

Pair autoscaling with [alerts](alerting.md): the `autoscale_failure` rule emails you when
provisioning fails or an instance is destroyed for failure.

## Testing locally with the mock provider

1. Create a mock provider and point a queue at it (`provider: my-mock`, short `boot_timeout` and
   `idle` timeout for a quick test).
2. Enqueue a few tasks: the autoscaler creates an instance within one poll interval.
3. Copy its id from `runqy autoscale status` and start a worker as that machine:
   ```bash
   RUNQY_SERVER_URL=http://localhost:3000 RUNQY_API_KEY=<worker key> \
   RUNQY_QUEUES=inference RUNQY_INSTANCE_ID=as-… runqy-worker
   ```
4. Watch the instance get its worker, process the tasks, then be scaled down once idle. Stop
   the worker yourself afterwards; the mock cannot.
5. Don't start a worker for the next instance: after `boot_timeout` it is destroyed as `failed`.
