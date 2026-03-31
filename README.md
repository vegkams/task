# Coding Task — Concurrent Job Runner

**Time:** 30 minutes  
**Language:** Your choice

---

## Brief

You have a list of jobs to run. Each job has a name, a simulated duration, and a chance of failure.

Use the following jobs:

| Name                 | Duration (ms) | Fail rate |
|----------------------|---------------|-----------|
| `transcode-1`        | 400           | 0%        |
| `transcode-2`        | 300           | 30%       |
| `generate-thumbnail` | 150           | 0%        |
| `upload-asset`       | 500           | 20%       |
| `send-webhook`       | 200           | 50%       |
| `cleanup`            | 100           | 0%        |

Simulate duration with `sleep`. Simulate failure by generating a random number and comparing it against the fail rate.

---

## Requirements

1. Print each result as it completes — success or failure, with the job name and how long it took
2. After all jobs finish, print a summary: total jobs, succeeded, failed, and total wall-clock time
3. Run jobs concurrently, with a maximum of **3 jobs running at the same time**

Output format is up to you. Readable is better than fancy.

---

## Notes

- You're welcome to use any tools you normally would, including AI assistants
- A partial solution is fine — we'll go through it together as you work
- There's no single right answer; we're interested in how you think and make decisions