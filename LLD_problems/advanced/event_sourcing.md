# Event Sourcing Model

## Requirements

- Store all state changes as an append-only sequence of events
- Current state is derived by replaying events (state = fold(events))
- Events are immutable and never deleted
- Supports event replay to rebuild state or project into read models
- Snapshot mechanism to avoid replaying the entire event stream
- Concurrent append safety (optimistic locking on stream version)
- CQRS — separate write model (commands → events) from read model (projections)
- Event versioning — schema evolution over time
- Event store: append, read stream by aggregate ID, read all events since global position
- Projections: subscribe to event stream, build denormalized read models

## Core Classes

```
EventStore (interface)
 ├── appendToStream(streamId, events, expectedVersion): AppendResult
 ├── readStream(streamId, fromVersion, maxCount): List<Event>
 ├── readAllEvents(globalPosition, limit): List<Event>
 └── subscribe(subscriber): Subscription

Event
 ├── id: UUID
 ├── streamId: String (aggregate type + aggregate ID)
 ├── eventType: String
 ├── data: Map<String, Object> (JSON or serialized)
 ├── metadata: EventMetadata
 ├── version: int (stream-level sequence number)
 ├── globalPosition: long (global sequence)
 └── timestamp: DateTime

EventMetadata
 ├── correlationId: UUID (traces command that caused the event)
 ├── causationId: UUID (traces parent event)
 ├── userId: String (who triggered it)
 └── timestamp: DateTime

Aggregate (abstract base)
 ├── id: String
 ├── version: int
 ├── changes: List<Event> (uncommitted)
 ├── applyEvent(event): void
 ├── markChangesCommitted(): void
 └── loadFromHistory(events): void (replay)

CommandHandler (interface)
 └── handle(command): List<Event>

Repository (abstract)
 ├── aggregateType: Class<A>
 ├── save(aggregate): void
 │   └── append uncommitted events to store with expected version
 └── load(id): Aggregate
     └── read events from store, replay onto new aggregate instance

Projection (interface)
 ├── project(event): void
 └── getView(): ReadModel

Projector
 ├── projections: List<Projection>
 ├── subscribeToEventStore()
 ├── processEvents(events): void
 └── checkpoint: long (last processed global position)

Snapshot
 ├── streamId: String
 ├── version: int
 ├── state: byte[] (serialized aggregate state)
 ├── timestamp: DateTime
 └── snapshotFrequency: int (every N events)

SnapshotRepository
 ├── saveSnapshot(aggregate)
 ├── loadLatestSnapshot(streamId): Snapshot
 │   └── Load snapshot + replay subsequent events
 └── deleteOldSnapshots(streamId, keepCount)

EventUpcaster
 ├── upcast(event): List<Event>
 │   └── Transform old event format to current schema
 └── upcasters: Map<String, Upcaster>

Subscription
 ├── streamId: String (nullable — all streams if null)
 ├── lastProcessedPosition: long
 ├── processEvents(events)
 └── acknowledge(position)
```

## Example Domain — Bank Account

```
Command:  OpenAccount(accountId, owner, initialDeposit)
Event:    AccountOpened(accountId, owner, balance)
          → apply: this.balance = initialDeposit

Command:  DepositMoney(accountId, amount)
Event:    MoneyDeposited(accountId, amount, newBalance)
          → apply: this.balance += amount

Command:  WithdrawMoney(accountId, amount)
          → validate(balance >= amount)
Event:    MoneyWithdrawn(accountId, amount, newBalance)
          → apply: this.balance -= amount

Projection: AccountBalanceProjection
  → maintains a Map<accountId, balance> for fast queries
```

## Key Design Decisions

- Aggregate = consistency boundary; events within a stream are ordered and versioned
- Optimistic concurrency: append with `expectedVersion` — reject if stream modified concurrently
- Event type stored as string (not class) — supports schema evolution
- Upcasters transform historical events to current schema on replay
- Snapshot every N events (configurable, e.g., 100) — stores full aggregate state
- Projections are materialized views — eventually consistent, rebuilt from event stream
- Global position enables ordered processing across all streams (for projections)
- Command/Query Responsibility Segregation (CQRS) naturally follows from event sourcing

## Edge Cases

- Concurrent append to same stream → `expectedVersion` mismatch → retry command
- Projection falls behind event store → eventually catches up; can lag by seconds
- Event schema changed → upcaster transforms old events during replay
- Snapshot corruption → fall back to full replay from stream start
- Very long stream → snapshot eliminates O(n) replay cost
- Deleted aggregate → soft delete via event, never physically remove events
- GDPR right to erasure → anonymize events (scrub PII) not delete (append-only)
- Event ordering guarantee → per stream: ordered by version; global: ordered by position only within a single event store node
- Poison event (fails projection repeatedly) → skip and log, manual fix and rewind
