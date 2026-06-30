# Vending Machine

## Requirements

- Supports multiple products with different prices
- Accepts coins and notes (denominations configurable)
- Tracks inventory — dispense product if available and sufficient payment
- Return change optimally (minimum coins)
- Handle exact change, insufficient payment, out-of-stock
- Cancel transaction — return full payment
- Admin operations: refill products, collect cash, set prices

## Core Classes

```
VendingMachine
 ├── inventory: Inventory
 ├── paymentHandler: PaymentHandler
 ├── dispenser: Dispenser
 └── state: VendingMachineState (idle, ready, dispensing, refunding)

VendingMachineState (interface)
 ├── selectProduct(VendingMachine, productId)
 ├── insertMoney(VendingMachine, Money)
 ├── dispense(VendingMachine)
 └── refund(VendingMachine)
 ├── IdleState
 ├── ReadyState
 ├── DispensingState
 └── RefundState

Product
 ├── id: String
 ├── name: String
 ├── price: int (in cents)
 └── quantity: int

Inventory
 ├── products: Map<String, Product>
 ├── addProduct(id, qty)
 ├── deductProduct(id): boolean
 └── isAvailable(id): boolean

PaymentHandler
 ├── balance: int
 ├── acceptedDenominations: List<Denomination>
 ├── insertMoney(Money)
 ├── getBalance(): int
 └── refund(): List<Money>

ChangeCalculator
 └── calculateChange(amount): List<Money>  (greedy coin change)
```

## Key Design Decisions

- State pattern for machine behavior — clean transitions between Idle → Ready → Dispensing → Refund
- Prices in cents (integer) to avoid floating-point rounding errors
- Greedy algorithm for change — works if denominations are canonical (1, 5, 10, 25)
- Inventory lock during transaction to prevent race conditions with admin refills
- PaymentHandler tracks inserted money, ChangeCalculator handles optimal coin return

## Edge Cases

- Product out of stock → display unavailable, stay in Idle state
- Insufficient payment → continue accepting money until sufficient or user cancels
- Exact change unavailable → return all money and cancel (or flash "exact change only")
- Simultaneous admin refill and user purchase → synchronize on inventory
- Coin jam / note jam → error state with refund
- Maximum capacity for coin return → alert admin to collect cash
