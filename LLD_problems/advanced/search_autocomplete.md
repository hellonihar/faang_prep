# Search Autocomplete

## Requirements

- Real-time prefix search returning top N suggestions
- Suggestions ranked by frequency/recency/personalization
- Index large dataset (millions of strings) efficiently
- Handle typos and partial matches (fuzzy search)
- Support personalization per user (recent searches, location)
- Freshness — new trending queries should appear quickly
- Low latency (p99 < 50ms) for autocomplete
- Manage memory usage with trie compression

## Core Classes

```
AutocompleteService
 ├── trie: Trie
 ├── ranker: Ranker
 ├── personalizer: Personalizer
 └── fallbackEngine: FuzzySearchEngine

TrieNode
 ├── children: Map<Character, TrieNode>
 ├── isEndOfWord: boolean
 ├── frequency: int (total)
 └── topSuggestions: List<Suggestion> (cached top N at this prefix)

Suggestion
 ├── text: String
 ├── frequency: int
 ├── trendScore: double (recent boost)
 ├── freshness: long (last updated timestamp)
 └── source: QuerySource (user history, trending, global)

Trie
 ├── root: TrieNode
 ├── insert(query, frequency)
 ├── search(prefix): List<Suggestion>
 │   └── Traverse to prefix node, return cached topSuggestions
 ├── delete(query)  — decrement frequency, cleanup
 └── updateFrequency(query)

Ranker
 ├── globalFrequencyWeight: 0.4
 ├── trendWeight: 0.3
 ├── freshnessWeight: 0.1
 ├── personalizationWeight: 0.2
 └── score(query, userContext): double

Personalizer
 ├── userHistory: Map<UserId, LRUCache<Query, Timestamp>>
 ├── userLocation: Map<UserId, Location>
 ├── getPersonalizedBoost(query, user): double
 └── recordSearch(userId, query)

FuzzySearchEngine
 ├── levenshteinDistance(a, b): int
 ├── correctSpelling(prefix): String
 │   └── Use BK-tree or SymSpell for fast fuzzy lookup
 └── getSuggestions(prefix, maxEdits): List<Suggestion>

// Trie compression — Radix Tree / Patricia Trie
CompressedTrieNode
 ├── prefix: String (merged single-child nodes)
 ├── children: Map<Character, CompressedTrieNode>
 ├── isEndOfWord: boolean
 └── frequency: int

TrendDetector
 ├── recentQueries: SlidingWindowCounter<Query>
 ├── windowSize: Duration (e.g., 1 hour)
 ├── getTrendingQueries(): List<TrendingQuery>
 └── decayFunction(frequency, age): double

IndexBuilder
 ├── build(dataset: Stream<QueryLog>)
 │   └── Batch insert into trie, compute top K per node (BFS)
 └── incrementalUpdate(query, delta)
```

## Key Design Decisions

- Trie with cached top-N suggestions per node — O(L) lookup, O(1) retrieval of results
- Rank score = weighted combination of global frequency, trend, freshness, personalization
- Personalization: user's recent searches get boosted; results from user's location prioritized
- Fuzzy fallback: if prefix yields < N results, use SymSpell with edit distance 1-2
- Trie compression: Radix Tree (Patricia Trie) merges single-child nodes to reduce memory
- Trend detection via sliding window counter — queries spiking in last hour get high trendScore
- Incremental updates: insert/rebalance top-N cache periodically (async, not on critical path)
- Cold start: pre-populate from search logs, bootstrap with default suggestions

## Performance Considerations

| Aspect | Strategy |
|--------|----------|
| Trie memory | Radix Tree + dictionary encoding for common suffixes |
| Top-N cache | Stored per node, updated asynchronously every 5 min |
| Concurrency | Read-write lock or copy-on-write trie |
| Personalization | LRU cache per user, limited to last 200 queries |
| Distribution | Shard by prefix range, replicate for read scalability |
| Fuzzy search | SymSpell precomputed dictionary (sub-millisecond) |

## Edge Cases

- Prefix with no results → fallback to fuzzy search, then show trending queries
- Very short prefix (1 char) → too many results, rank tightly, restrict to top 5
- Special characters / Unicode → normalize before trie insert (lowercase, NFKC normalization)
- Query length limit → truncate at 100 chars
- Profanity / sensitive queries → filter with blocked list before returning
- New trending query not in global trie → insert on first occurrence, boost via trendScore
- User searches same query repeatedly → deduplicate in recent history, boost rank once
- Deleted/blocked queries → tombstone in trie, periodic cleanup
