# Notification System

## Requirements

- Send notifications via multiple channels: Email, SMS, Push Notification, In-App
- Each notification has: recipient, template, channel, priority, scheduled time
- Template engine — compile templates with variables
- Rate limiting per channel per recipient
- Retry failed notifications with backoff
- Bulk notification support (send to multiple recipients)
- Track delivery status: sent, delivered, read, failed
- Notification preferences per recipient (opt-in/opt-out per channel)
- Priority queue — high-priority sent before low-priority

## Core Classes

```
NotificationService
 ├── channelRegistry: Map<ChannelType, NotificationChannel>
 ├── templateEngine: TemplateEngine
 ├── queueManager: QueueManager
 ├── rateLimiter: RateLimiter
 └── trackingService: TrackingService

Notification
 ├── id: String
 ├── recipient: Recipient
 ├── channel: ChannelType (email, sms, push, inApp)
 ├── templateName: String
 ├── variables: Map<String, Object>
 ├── priority: Priority (high, medium, low)
 ├── scheduledAt: DateTime (nullable)
 ├── status: NotificationStatus
 └── retryCount: int

Recipient
 ├── userId: String
 ├── email: String (nullable)
 ├── phone: String (nullable)
 ├── deviceTokens: List<String> (for push)
 └── preferences: Map<ChannelType, Boolean>

NotificationChannel (interface)
 ├── send(notification): boolean
 ├── getChannelType(): ChannelType
 ├── getDeliveryLag(): Duration
 └── isHealthy(): boolean

EmailChannel implements NotificationChannel
 ├── smtpServer: SmtpServer
 ├── fromAddress: String
 └── send(notification) { render template, send via SMTP }

SMSChannel implements NotificationChannel
 ├── provider: SmsProvider (Twilio, etc.)
 └── send(notification) { send SMS via provider API }

PushChannel implements NotificationChannel
 ├── provider: PushProvider (FCM, APNs)
 └── send(notification) { send to device tokens }

InAppChannel implements NotificationChannel
 ├── store: InAppNotificationStore
 └── send(notification) { save to DB for in-app fetch }

TemplateEngine
 ├── templates: Map<String, Template>
 ├── compile(templateName, variables): String
 └── registerTemplate(name, body)

Template
 ├── name: String
 ├── subject: String (for email)
 ├── body: String (with placeholders like {{name}})
 └── channelTemplate: Map<ChannelType, String> (channel-specific body)

QueueManager
 ├── queues: Map<Priority, Queue<Notification>>
 ├── enqueue(notification)
 ├── dequeue(): Notification (priority-based)
 └── acknowledge(id)

RateLimiter
 ├── rules: Map<ChannelType, RateLimitRule>
 └── isAllowed(recipient, channel): boolean

RetryStrategy (interface)
 ├── shouldRetry(notification): boolean
 ├── getDelay(attempt): Duration
 └── getMaxRetries(): int
 ├── ExponentialBackoff implements RetryStrategy
 └── FixedDelay implements RetryStrategy

TrackingService
 ├── statusUpdates: Map<String, List<StatusUpdate>>
 ├── markSent(notificationId)
 ├── markDelivered(notificationId)
 ├── markRead(notificationId)
 ├── markFailed(notificationId, error)
 └── getDeliveryStatus(notificationId): List<StatusUpdate>

NotificationDispatcher
 ├── workerCount: int
 ├── dispatch(notification)  — runs on worker thread
 └── retryFailed(notification)
```

## Key Design Decisions

- Strategy pattern for notification channels — adding a new channel doesn't change core logic
- Template engine compiles templates with variables before dispatch
- Priority queue — three levels (high, medium, low); high drained first
- Rate limiter with token bucket or sliding window per channel per recipient
- Retry with exponential backoff + jitter to avoid thundering herd
- Template per channel — email has subject + HTML body, SMS has plain text, push has title + body
- Dispatch workers poll queue, send via appropriate channel, update tracking

## Edge Cases

- Recipient opted out of a channel → skip that channel, try fallback (e.g., email if SMS blocked)
- All channels blocked → log, notify sender, don't spam retry
- Rate limit exceeded → re-queue with delay, or drop based on priority
- Template variable missing → render with empty string or throw (configurable)
- Provider down → circuit breaker, mark channel unhealthy, route to fallback
- Bulk notification to 10k recipients → batch, rate-limit per batch, async processing
- Scheduled notification for past time → send immediately
- Notification read receipt → only for in-app/push with tracking pixel or read timestamp
