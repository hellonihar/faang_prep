# Payment Gateway

## Requirements

- Accept payments via multiple payment methods: Credit/Debit Card, UPI, Net Banking, Wallet
- Two-phase payment: Authorize → Capture (or Sale = authorize + capture in one step)
- Refund (full or partial)
- Idempotency — retrying same request twice doesn't double charge
- Routing to multiple acquirers/banks (retry on failure, fallback)
- Webhook/callback for asynchronous payment confirmation
- Fraud detection and risk scoring
- Reconciliation: match settled transactions with captured amounts
- Payouts / settlements to merchants
- Transaction dashboard with search, filtering, reporting

## Core Classes

```
PaymentGateway
 ├── merchantManager: MerchantManager
 ├── paymentRouter: PaymentRouter
 ├── transactionManager: TransactionManager
 ├── fraudEngine: FraudEngine
 └── reconciliationService: ReconciliationService

Merchant
 ├── id: String
 ├── name: String
 ├── apiKeys: List<ApiKey>
 ├── webhookUrl: String (nullable)
 ├── supportedCurrencies: List<Currency>
 ├── feeStructure: FeeStructure
 └── settlementSchedule: SettlementSchedule

PaymentRequest
 ├── idempotencyKey: String (UUID, unique per request)
 ├── merchantId: String
 ├── amount: int (in smallest currency unit, e.g., cents)
 ├── currency: String
 ├── paymentMethod: PaymentMethod
 ├── paymentMethodDetails: CardDetails / UpiDetails / etc.
 ├── description: String (nullable)
 ├── metadata: Map<String, String>
 └── returnUrl: String (redirect after payment)

PaymentResponse
 ├── transactionId: String
 ├── status: PaymentStatus
 ├── authorizationCode: String (nullable)
 ├── errorCode: String (nullable)
 └── redirectUrl: String (for 3DS / Net Banking redirect)

PaymentStatus:
 PENDING, AUTHORIZED, CAPTURED, FAILED, REFUNDED, PARTIALLY_REFUNDED, DECLINED

Transaction
 ├── id: String
 ├── idempotencyKey: String
 ├── merchant: Merchant
 ├── paymentRequest: PaymentRequest
 ├── amount: int
 ├── capturedAmount: int
 ├── refundedAmount: int
 ├── status: PaymentStatus
 ├── acquirerReference: String (from bank)
 ├── fee: int
 ├── netAmount: int (captured - fee)
 ├── createdAt: DateTime
 └── events: List<TransactionEvent>

PaymentRouter
 ├── acquirers: List<Acquirer>
 ├── route(request): Acquirer
 │   └── Based on payment method, currency, transaction amount, success rate, cost
 ├── fallbackOrder(request): List<Acquirer>
 └── healthCheck(): Map<AcquirerId, HealthStatus>

Acquirer (interface)
 ├── authorize(paymentRequest): AuthorizationResponse
 ├── capture(transactionId, amount): CaptureResponse
 ├── refund(transactionId, amount): RefundResponse
 └── getStatus(transactionId): TransactionStatus

FraudEngine
 ├── rules: List<FraudRule>
 ├── evaluate(paymentRequest): FraudScore
 │   └── Velocity check, amount threshold, IP geolocation, device fingerprint, BIN lookup
 ├── block(method, reason)
 └── getDecision(score): FraudDecision (approve, review, decline)

IdempotencyService
 ├── usedKeys: Map<String, Transaction>
 ├── isProcessed(idempotencyKey): boolean
 ├── getResult(idempotencyKey): PaymentResponse
 └── register(key, transaction)

SettlementEngine
 ├── createSettlement(merchantId, from, to): Settlement
 ├── calculateAmounts(transactions): SettlementBreakdown
 └── initiatePayout(settlement): PayoutResult

ReconciliationService
 ├── importAcquirerReport(file/stream): List<SettlementRecord
 ├── reconcile(transactions, records): List<Discrepancy>
 └── resolveDiscrepancy(discrepancy): ReconciliationResult
```

## Key Design Decisions

- Amounts in smallest currency unit (cents, paise) — no floating point
- Idempotency key prevents duplicate charges on retry
- Two-phase payments (authorize → capture) for scenarios like ride completion or hotel checkout
- Strategy pattern for acquirers — each acquirer implements a common interface with retry logic
- Payment router uses weighted random or circuit breaker per acquirer
- Transaction event sourcing — every state change recorded as an immutable event
- Webhook delivery with retry (at-least-once) and idempotency on merchant side

## Edge Cases

- Double charge on retry without idempotency → prevented by idempotency key
- Payment authorized but never captured → auto-release authorization after expiry (24h-7d)
- Partial refund: refundedAmount tracked alongside capturedAmount
- Acquirer down → route to fallback acquirer (if available)
- Disputed transaction → chargeback workflow, adjust settlement
- Currency conversion → external FX rate provider, lock rate at authorization time
- Pending payment (UPI, Net Banking) → webhook/callback updates the status, fallback to polling
- Settlement failure → retry with escalated priority, notify finance team
- 3DS authentication redirect → merchant must preserve idempotency context via returnUrl parameter
