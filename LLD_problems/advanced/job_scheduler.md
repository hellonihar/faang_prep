# Job Scheduler

## Requirements

- Schedule jobs at fixed rate, cron expression, or delayed execution
- Recurring and one-time jobs
- Job priority — high priority jobs executed before low priority
- Job chaining / DAG dependencies — job B runs after job A succeeds
- Retry with backoff on failure; max retries configurable
- Dead letter queue — jobs that exceeded retries
- Persist jobs to survive system restarts
- Distributed execution — multiple worker nodes pick up jobs
- Cron expression parsing (standard 5/6-field format)
- Job timeout — kill job if exceeds max execution time
- Webhook/callback on job completion (success/failure)
- Job history & audit trail

## Core Classes

```
JobScheduler
 ├── jobStore: JobStore
 ├── triggerManager: TriggerManager
 ├── executorPool: ExecutorPool
 ├── workerManager: WorkerManager
 ├── failureHandler: RetryHandler
 └── dependencyResolver: DependencyResolver

Job
 ├── id: String
 ├── type: String (handler class or function name)
 ├── payload: Map<String, Object>
 ├── priority: Priority (LOW, MEDIUM, HIGH, CRITICAL)
 ├── status: JobStatus (scheduled, running, completed, failed, retrying, cancelled)
 ├── maxRetries: int
 ├── retryCount: int
 ├── timeout: Duration
 ├── tags: Map<String, String>
 ├── createdBy: String
 └── createdAt: DateTime

Trigger (interface)
 ├── getNextFireTime(after: DateTime): DateTime?
 ├── isRecurring(): boolean
 └── getTriggerType(): TriggerType
 ├── SimpleTrigger (delay, interval, repeat count)
 ├── CronTrigger (cron expression)
 └── OneTimeTrigger (specific DateTime)

JobInstance
 ├── jobId: String
 ├── executionId: String
 ├── workerId: String (nullable)
 ├── status: ExecutionStatus (running, success, failed, timeout)
 ├── startedAt: DateTime
 ├── completedAt: DateTime (nullable)
 └── result: String (nullable)

Executor (interface)
 └── execute(job): ExecutionResult
 ├── Java reflection executor
 ├── Script executor
 ├── HTTP call executor
 └── Container executor (Kubernetes job)

JobStore (interface)
 ├── save(job)
 ├── getNextDueJobs(limit): List<Job>
 ├── updateStatus(jobId, status)
 ├── getJobHistory(jobId, from, to): List<JobInstance>
 └── acquireJob(jobId, workerId): boolean (optimistic lock)

RetryHandler
 ├── maxRetries: int
 ├── backoffStrategy: BackoffStrategy
 ├── shouldRetry(job): boolean
 │   └── job.retryCount < maxRetries AND failure is retryable
 └── scheduleRetry(job): DateTime

BackoffStrategy (interface)
 └── getDelay(attempt): Duration
 ├── FixedBackoff
 ├── ExponentialBackoff (base^attempt + jitter)
 └── LinearBackoff (base * attempt)

DeadLetterQueue
 ├── dlq: Queue<Job>
 ├── push(job)
 └── poll(): Job

DependencyResolver
 ├── dependencies: Map<String, List<String>> (jobId → dependsOn)
 ├── isReady(job): boolean (all dependencies completed)
 └── onJobComplete(job) → trigger dependent jobs

DistributedCoordinator
 ├── leaderElection: (ZooKeeper / etcd / Redis)
 ├── taskPartitioning: consistent hashing by jobId
 ├── acquireGlobalLock(jobId): boolean
 └── heartbeat(workerId, ttl)

Worker
 ├── id: String
 ├── status: WorkerStatus (idle, busy, draining, offline)
 ├── currentJobs: List<String>
 ├── heartbeatInterval: Duration
 └── processJob(job): void
```

## Key Design Decisions

- Polling model: scheduler polls job store for due jobs at a configurable interval
- Optimistic locking on job acquisition (CAS on status + version) — prevents double execution
- Trigger interface allows multiple scheduling strategies (cron, interval, one-time)
- Job dependencies resolved via DAG — topological order execution
- Retry with exponential backoff + jitter to avoid thundering herd on recovery
- Distributed coordination via leader election for job dispatch, worker heartbeat for failure detection
- Dead letter queue for manual inspection of permanently failed jobs
- Timeout enforced at executor level (interrupt thread or context deadline)

## Edge Cases

- Long-running job timeout → force kill, mark as timeout, retry if configured
- Worker crashes mid-job → other workers detect missing heartbeat → re-acquire job (at-least-once semantics)
- Job scheduled for past time → fire immediately on next poll cycle
- Cron job fires while previous instance still running → skip or allow concurrent (configurable)
- Daylight saving time → cron triggers use UTC internally
- Job dependency cycle → detect on registration, reject
- Job store unavailable → buffer in memory queue, fail over to replica
- High-priority jobs starve low-priority → weighted scheduling or priority queues with aging
- Job payload too large → store reference (S3 URL) instead of inline data
- Missed scheduled time due to scheduler down on restart → catch-up policy: fire all missed or skip (configurable per trigger)
