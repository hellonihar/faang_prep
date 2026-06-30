# Pub-Sub Engine

## Requirements

- Producers publish messages to topics (channels)
- Consumers subscribe to topics and receive messages
- Multiple consumers per topic — each gets all messages (fan-out)
- Consumer groups — load balance across competing consumers (each message to one consumer in group)
- At-least-once and at-most-once delivery semantics
- Message persistence — survive broker restart
- Message ordering guarantees per partition
- Dead letter topic for undeliverable messages
- Retry with backoff for failed messages
- Schema registry — validate message format
- Wildcard/pattern subscriptions (e.g., `orders.*`)
- Backpressure — slow consumers don't crash the system
- Horizontal scalability — add broker nodes for higher throughput

## Core Classes

```
Broker
 ├── topics: Map<String, Topic>
 ├── consumerManager: ConsumerManager
 ├── messageStore: MessageStore
 ├── dispatcher: Dispatcher
 └── schemaRegistry: SchemaRegistry

Topic
 ├── name: String
 ├── partitions: List<Partition>
 ├── config: TopicConfig
 │   ├── retentionMs: long
 │   ├── maxMessageBytes: int
 │   └── replicationFactor: int
 └── subscribe(consumer): Subscription

Partition
 ├── id: int
 ├── messages: List<Message> (ordered, append-only)
 ├── currentOffset: long
 ├── leader: BrokerNode
 ├── followers: List<BrokerNode>
 └── append(message): void

Message
 ├── id: UUID
 ├── key: String (nullable — for partitioning)
 ├── value: byte[]
 ├── headers: Map<String, String>
 ├── schemaVersion: int
 ├── topic: String
 ├── partition: int
 ├── offset: long
 ├── timestamp: long
 └── checksum: long

Producer
 ├── id: String
 ├── acks: AcksMode (none, leader, all)
 ├── publish(topic, message): PublishResult
 │   └── Partition selection: hash(key) % partitionCount or round-robin
 └── close()

Consumer
 ├── id: String
 ├── groupId: String (nullable)
 ├── subscriptions: Set<String>
 ├── assignedPartitions: Map<TopicPartition, Offset>
 ├── poll(timeout): List<Message>
 ├── commit(offsets): void  (synchronous)
 ├── seek(topicPartition, offset): void
 └── close()

ConsumerGroup
 ├── groupId: String
 ├── members: List<Consumer>
 ├── partitionAssignor: PartitionAssignor
 ├── offsetManager: OffsetManager
 └── rebalance(): void
     └── Triggered on consumer join/leave — reassign partitions

OffsetManager
 ├── committedOffsets: Map<ConsumerGroupId, Map<TopicPartition, Long>>
 ├── commit(groupId, offsets)
 ├── getCommittedOffset(groupId, topicPartition): Long
 └── autoCommitInterval: Duration

Dispatcher
 ├── dispatch(partition, message): void
 │   └── For each consumer subscribed: push (push-based) or queue for poll (pull-based)
 ├── acknowledge(consumer, messageId)
 └── retryQueue: Map<MessageId, RetryEntry>

MessageStore (interface)
 ├── append(topicPartition, message): long (offset)
 ├── read(topicPartition, offset, maxCount): List<Message>
 ├── getLatestOffset(topicPartition): long
 └── trim(topicPartition, retentionMs): void

SchemaRegistry
 ├── schemas: Map<String, Schema>
 ├── register(schema): int (version)
 ├── validate(message, topic): boolean
 └── getSchema(topic, version): Schema

DeadLetterTopic
 ├── originalTopic: String
 ├── messages: List<DeadLetterMessage>
 ├── reason: String
 └── retryCount: int

Subscription
 ├── consumer: Consumer
 ├── topicPattern: String (exact or wildcard)
 ├── deliverySemantic: DeliverySemantic (at_least_once, at_most_once)
 ├── batchSize: int
 └── maxPollInterval: Duration
```

## Delivery Semantics

| Semantic | Guarantee | Implementation |
|----------|-----------|----------------|
| At-most-once | Message delivered 0 or 1 time | Fire-and-forget acks; no retry |
| At-least-once | Message delivered ≥1 time (may duplicate) | Ack after processing; retry on failure |
| Exactly-once | Message delivered exactly 1 time | Idempotent consumers + transactional acks (hard to achieve in practice) |

## Key Design Decisions

- Pull-based model (Kafka-style) — consumers poll for messages; handles slow consumers gracefully (backpressure)
- Partition-level ordering — messages within a partition are ordered; cross-partition ordering not guaranteed
- Consumer groups enable load balancing; partition rebalance triggers on consumer join/leave
- Offset management by consumer group — auto-commit or manual commit for control
- Persistence via append-only log (WAL-style) on disk; replicated for fault tolerance
- Schema registry ensures producers and consumers agree on message format
- Dead letter queue for messages that exceed max retries
- Push-based alternative for low-latency use cases (with backpressure via reactive streams)

## Edge Cases

- Consumer crashes → rebalance triggers, partitions reassigned, messages redelivered (at-least-once)
- Producer gets ack timeout → retries publish; consumer sees duplicates unless dedup
- Partition rebalance → all consumer processing pauses, offsets may be committed after rebalance
- Message too large → reject at broker config level (maxMessageBytes)
- Schema evolution → backward compatible (new fields optional); forward compatible (unknown fields preserved)
- Broker failure → leader election for partitions (if replicated); producers retry on new leader
- Lagging consumer → consumer falls behind retention window → messages expire → data loss
- Idempotent producer → deduplicate by message ID to avoid duplicates in exactly-once scenario
- Wildcard subscription explosion → restrict subscription pattern depth to prevent performance issues
- Offset commit failed → consumer may process same messages again (at-least-once behavior)
