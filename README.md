# Coding Task — Concurrent Job Runner

**Time:** ~30 minutes for the core task, then we pick extensions together  
**Language:** Rust (a Cargo skeleton is in this repo; `cargo run` works out of the box)

---

## Brief

You have a list of jobs to run. Each job has a name, a simulated duration, and a chance of failure.

The jobs live in `jobs.json`. The file also contains some fields (`timeout_ms`, `depends_on`, `max_attempts`)
that you can ignore until later — the core task only needs these:

| Name                 | Duration (ms) | Fail rate |
|----------------------|---------------|-----------|
| `transcode-1`        | 400           | 0%        |
| `transcode-2`        | 300           | 30%       |
| `generate-thumbnail` | 150           | 0%        |
| `virus-scan`         | 800           | 0%        |
| `upload-asset`       | 500           | 20%       |
| `send-webhook`       | 200           | 50%       |
| `cleanup`            | 100           | 0%        |

Simulate duration with a sleep. Simulate failure by drawing a random number and comparing it against the fail rate.

If you'd rather hard-code the table to get going, that's fine — reading the file can come later.

---

## Core task

1. Read the jobs from `jobs.json`
2. Run them concurrently, with a maximum of **3 jobs running at the same time**
3. Print each result **as it completes** — success or failure, with the job name and how long it took
4. After all jobs finish, print a summary: total jobs, succeeded, failed, and total wall-clock time

Output format is up to you. Readable is better than fancy.

---

## Extensions

We don't expect you to get through all of these. Pick whatever you find most interesting, or we'll suggest one.
Each one changes the shape of the program a bit, and that's the point — we'd like to see how you adapt.

### 1. Timeouts

Some jobs have a `timeout_ms`. A job that runs longer than its timeout is not a failure, it's a timeout,
and it should be reported and counted as such.

*Worth deciding:* what does `bool` for success become? What happens to the job that was still running?

### 2. Retries

A failed job should be retried, up to `max_attempts` in total, with a short backoff between attempts.
Report how many attempts a job took.

*Worth deciding:* should a timed-out job be retried? Does a job hold its concurrency slot while it waits to retry?

### 3. Dependencies

Some jobs have `depends_on`. A job may only start once all of its dependencies have **succeeded**.
If a dependency fails, the dependent job never runs and should be reported as skipped.

Reject an invalid job list (unknown dependency, cycle) with a clear error before running anything.

*Worth deciding:* where does a job wait for its dependencies, and can that waiting deadlock the pool?

### 4. Graceful shutdown

On Ctrl-C, stop starting new jobs, let running jobs finish, report the ones that never ran, and still print the summary.

*Worth deciding:* how does the shutdown signal reach every job? What would change if you wanted to interrupt running jobs too?

### 5. Testability

Make the runner testable without real sleeping and without randomness. Write a test that proves the
concurrency limit is never exceeded, and one for whichever extension you did.

*Worth deciding:* what does the runner need to be generic over, and what stays concrete?

---

## Notes

- You're welcome to use any tools you normally would, including AI assistants
- A partial solution is fine — we'll go through it together as you work
- There's no single right answer; we're interested in how you think and make decisions
