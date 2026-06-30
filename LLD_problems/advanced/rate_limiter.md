# Rate Limiter

## Requirements

- Limit requests per user/IP/API key within a time window
- Support multiple rate limit rules (e.g., 10 req/sec, 1000 req/hour)
- Algorithm choices: Token Bucket, Sliding Window Log, Sliding Window Counter, Leaky Bucket
- Distributed rate limiting across multiple servers (eventual consistency)
- Dynamic rule updates without restart
- Return remaining quota, reset time in response headers (X-RateLimit-*)
- Handle burst vs smooth traffic patterns
- Configurable rule storage: in-memory, Redis, database

## Core Classes

```
RateLimiter (interface)
 ├── allow(key, cost): RateLimitResult
 └── getRemainingQuota(key): RateLimitInfo

TokenBucketRateLimiter implements RateLimiter
 ├── rules: Map<String, TokenBucketRule>
 ├── buckets: Map<String, TokenBucket>
 ├── allow(key): boolean
 └── refillBuckets()  // periodic or on-demand

TokenBucket
 ├── capacity: int
 ├── tokens: AtomicDouble
 ├── refillRate: double (tokens per second)
 ├── lastRefillTimestamp: AtomicLong
 └── tryConsume(cost): boolean

SlidingWindowLogRateLimiter implements RateLimiter
 ├── windowSize: long (millis)
 ├── maxRequests: int
 ├── logs: Map<String, Deque<Long>>  (key → sorted timestamps)
 └── allow(key): boolean
     └── Remove expired timestamps, check if count < max

SlidingWindowCounterRateLimiter implements RateLimiter
 ├── windowSize: long
 ├── subWindowSize: long (e.g., 1 sec for a 60 sec window)
 ├── counters: Map<String, Map<Long, AtomicInteger>>
 └── allow(key): boolean
     └── Weighted count from current + previous sub-window

RateLimitRule
 ├── key: String (pattern like "user:${userId}")
 ├── windowSize: Duration
 ├── maxRequests: int
 ├── burstMultiplier: double (allow short bursts)
 └── cost: int (default 1)

RateLimitResult
 ├── allowed: boolean
 ├── remaining: int
 ├── resetTime: long (epoch millis)
 └── retryAfter: Duration (if denied)

RuleManager
 ├── rules: List<RateLimitRule>
 ├── getMatchingRules(key): List<RateLimitRule>
 ├── addRule(rule)
 ├── updateRule(rule)
 └── removeRule(ruleId)

DistributedRateLimiter
 ├── localCache: RateLimiter (fallback)
 ├── redisClient: RedisClient
 ├── allow(key): boolean
 └── Uses Lua scripts for atomic Redis operations
```

## Rate Limiting Algorithms

| Algorithm | Pros | Cons | Best For |
|-----------|------|------|----------|
| Token Bucket | Simple, handles bursts well | Memory per key | General purpose, API gateways |
| Leaky Bucket | Smooth output, fixed rate | No burst support | Traffic shaping |
| Fixed Window | Simple, low memory | Thundering herd at window boundary | Simple limits |
| Sliding Window Log | Most accurate | O(n) memory per key (timestamps) | Low-volume, high accuracy |
| Sliding Window Counter | Good accuracy, low memory | Slightly stale near boundary | Most production systems |

## Key Design Decisions

- Token bucket for general purpose — refill on each request (lazy) rather than background thread
- Sliding window counter for distributed Redis implementation (Lua script for atomicity)
- Rule matcher uses most restrictive matching rule when multiple match
- Cost allows weighting expensive endpoints (cost=5 for write, cost=1 for read)
- Response headers follow standard format: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- Configuration via YAML or admin API, hot-reloaded

## Edge Cases

- Clock skew in distributed setup → use Redis TTL with absolute time, not relative
- Key cardinality explosion (millions of unique keys) → use probabilistic counters (Bloom filter) or fixed number of buckets
- Burst at start of window → token bucket naturally allows bursts up to capacity
- Concurrent requests race on token decrement → CAS or Lua atomic ops
- Rule for IP blocks large number of users → need hierarchical limiting (IP → user → API key)
- Redis down in distributed mode → fallback to local in-memory rate limiter (allow slightly more traffic)
- Long-lived connections (WebSocket) → count initial connection, not each message
