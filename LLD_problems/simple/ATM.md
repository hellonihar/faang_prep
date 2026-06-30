# ATM System

## Requirements

- Card authentication (card number + PIN)
- Check balance, withdraw cash, deposit cash/checks
- Dispense cash in available denominations (minimum number of notes)
- Daily withdrawal limit per account
- Insufficient funds / daily limit exceeded → reject
- Deposit envelope / cash acceptor for deposits
- Print receipt (optional)
- Session timeout after inactivity
- Admin operations: replenish cash, view transaction logs

## Core Classes

```
ATM
 ├── cashDispenser: CashDispenser
 ├── cardReader: CardReader
 ├── printer: Printer
 ├── screen: Screen
 └── state: ATMState

ATMState (interface)
 ├── insertCard(atm, card)
 ├── authenticate(pin)
 ├── selectTransaction(type)
 ├── executeTransaction(amount)
 └── ejectCard()
 ├── IdleState
 ├── CardInsertedState
 ├── AuthenticatedState
 ├── TransactionState
 └── EjectState

Card
 ├── cardNumber: String
 ├── bank: Bank
 └── encryptedData: byte[]

Account
 ├── accountNumber: String
 ├── holderName: String
 ├── balance: double
 ├── dailyWithdrawn: double
 └── dailyLimit: double

Transaction (abstract)
 ├── transactionId: String
 ├── amount: double
 ├── timestamp: DateTime
 └── execute(): boolean
 ├── Withdrawal extends Transaction
 ├── Deposit extends Transaction
 └── BalanceInquiry extends Transaction

BankService (interface)
 ├── authenticate(cardNumber, pin): Account
 ├── getBalance(account): double
 ├── withdraw(account, amount): boolean
 └── deposit(account, amount): boolean

CashDispenser
 ├── cashAvailable: Map<Denomination, int>
 └── dispense(amount): Map<Denomination, int>

Receipt
 ├── transactionId, amount, account (masked), timestamp, balance
```

## Key Design Decisions

- State pattern for ATM workflow — clear transitions
- BankService abstracts the banking backend (ATM doesn't know database internals)
- Cash dispensing uses greedy algorithm based on available denominations
- Denomination class: 100, 200, 500, 2000 notes
- Session timeout via timer — returns to Idle state and ejects card
- Transaction logging via Command pattern (supports audit)

## Edge Cases

- Insufficient funds → display message, offer smaller amount or cancel
- ATM out of cash → show "Out of Service" or dispense available denominations only
- Card swallowed (invalid PIN after 3 attempts) → retain card, notify bank
- Deposit envelope not inserted within timeout → cancel deposit
- Power failure mid-transaction → ATM goes offline, all transactions are idempotent (use transaction IDs)
- Network failure → use last synced balance snapshot, queue transactions for later sync
- User walks away without taking cash → retract cash after timeout, log discrepancy
