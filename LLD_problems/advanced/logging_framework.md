# Logging Framework

## Requirements

- Multiple log levels: DEBUG, INFO, WARN, ERROR, FATAL
- Multiple appenders: Console, File, Database, Network (Socket/HTTP)
- Configurable log format (timestamp, level, thread, class, message)
- Logger hierarchy — child loggers inherit config from parent (package-level)
- Asynchronous logging — non-blocking for high throughput
- Dynamic log level changes at runtime (no restart)
- Log rotation: size-based, time-based, or both
- MDC (Mapped Diagnostic Context) for request-scoped metadata
- Fluent logging API — `logger.info("User {} logged in", userId)`

## Core Classes

```
LogManager (Singleton)
 ├── rootLogger: Logger
 ├── loggerCache: Map<String, Logger>
 └── configManager: LogConfigManager

Logger
 ├── name: String (fully qualified class name)
 ├── level: Level
 ├── parent: Logger (nullable — hierarchical)
 ├── appenders: List<Appender>
 └── isAdditive: boolean (inherit parent appenders)

Level (enum with ordinal):
 DEBUG(100), INFO(200), WARN(300), ERROR(400), FATAL(500)

LogEvent
 ├── timestamp: long
 ├── level: Level
 ├── loggerName: String
 ├── threadName: String
 ├── message: String
 ├── mdc: Map<String, String>
 ├── throwable: Throwable (nullable)
 └── arguments: Object[] (for parameterized messages)

Appender (interface)
 ├── append(LogEvent)
 └── getName(): String

ConsoleAppender extends Appender
 ├── target: OutputStream (stdout / stderr)
 └── layout: Layout

FileAppender extends Appender
 ├── filePath: String
 ├── rollingPolicy: RollingPolicy
 ├── append: boolean
 └── layout: Layout

RollingPolicy (interface)
 ├── shouldRoll(event): boolean
 └── getArchiveName(currentFile): String
 ├── SizeBasedRollingPolicy (triggered by file size threshold)
 └── TimeBasedRollingPolicy (triggered by date/time)

DatabaseAppender extends Appender
 ├── dataSource: DataSource
 ├── tableName: String
 └── sql: String (INSERT statement)

AsyncAppender (decorator)
 ├── wrappedAppender: Appender
 ├── queue: BlockingQueue<LogEvent>
 ├── worker threads
 └── append(event) → enqueue (non-blocking)

Layout (interface)
 └── format(LogEvent): String
 ├── PatternLayout (e.g., "%d [%t] %-5p %c - %m%n")
 └── JSONLayout (structured logging)

LogConfigManager
 ├── configSource: ConfigSource (file, env, API)
 ├── getLevel(loggerName): Level
 ├── setLevel(loggerName, level)
 └── reload()

Filter (interface)
 └── decide(LogEvent): FilterDecision (DENY, NEUTRAL, ACCEPT)
 ├── LevelFilter (deny below threshold)
 ├── MarkerFilter (accept/reject specific markers)
 └── MDCFilter (filter based on MDC value)
```

## Key Design Decisions

- Logger hierarchy: `com.foo.Bar` has parent `com.foo`, which has parent root — child inherits parent config unless overridden
- Async appender wraps a synchronous appender with a bounded blocking queue + worker thread
- MDC implemented via `ThreadLocal<Map<String, String>>` — inherited by child threads in thread pools
- Parameterized logging (`"User {} logged in"`) uses `{}` placeholder substitution — avoids string concatenation when level is disabled
- Layout pattern string compiled into tokens for performance
- Config file watched for changes with reload trigger
- Fluent builder for logger configuration

## Edge Cases

- Async appender queue full → blocking policy (block caller) or discard policy
- File appender on network drive → handle write failures gracefully (failover to fallback appender)
- Log level change for parent propagates to children only if children haven't explicitly set their level
- Circular appender references → detect and prevent
- MDC cleanup in thread pools — must clear after request completes (use interceptor)
- High-throughput logging GC pressure → use pooled LogEvent objects, direct buffer writing
- FATAL level events may trigger additional actions (email alert, pagerduty) via a custom appender
