# Background jobs

<!-- id: architecture-background-jobs | tags: architecture, async, jobs -->

[简体中文](background-jobs.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use background jobs for work that may outlast the client's wait or needs to continue after disconnection. Examples include importing a large file, generating a report, or transcoding.

## Design and trade-offs

- The API accepts the request, persists a job, and returns a job ID. A worker claims the job, executes it, and records the outcome. The client looks up the ID to see whether the job is pending, running, successful, or failed.
- Make accepted jobs claimable. If a job store and queue are separate, provide a recovery path between recording and dispatching a job. Define an idempotency key for retryable work so repeating the same logical job does not duplicate its writes.
- Background processing supports progress, recovery, and retries and adds state, scheduling, and cleanup. Synchronous handling is usually simpler when work is short and the caller needs the immediate result.

See [Microsoft's asynchronous request-reply pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply).
