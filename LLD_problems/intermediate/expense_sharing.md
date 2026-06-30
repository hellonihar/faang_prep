# Expense Sharing (Splitwise)

## Requirements

- Users can create groups (e.g., trip, roommates)
- Add expenses within a group — split equally, by percentage, by exact amounts, or by shares
- Track who paid (payer) and who owes (participants)
- Simplify debts — minimize number of transactions to settle everyone
- Show balances per user (total owed, total lent)
- Settle up — record payment between two users
- View group balance sheet

## Core Classes

```
ExpenseManager
 ├── users: Map<String, User>
 ├── groups: Map<String, Group>
 └── balanceSheet: BalanceSheet

User
 ├── id: String
 ├── name: String
 ├── email: String
 └── groups: List<String>

Group
 ├── id: String
 ├── name: String
 ├── members: List<String>
 └── expenses: List<Expense>

Expense (abstract)
 ├── id: String
 ├── amount: double
 ├── paidBy: String (userId)
 ├── participants: List<String>
 ├── groupId: String
 └── split(): Map<String, Double>
 ├── EqualExpense extends Expense
 ├── PercentageExpense extends Expense
 ├── ExactExpense extends Expense
 └── ShareExpense extends Expense

BalanceSheet
 └── balances: Map<String, Map<String, Double>>  (owedBy → owesTo → amount)
 ├── addExpense(expense)
 ├── getBalance(userId): Map<String, Double>
 ├── getGroupBalances(groupId): Map<String, Map<String, Double>>
 └── settleUp(userFrom, userTo, amount)

DebtSimplifier
 └── simplify(balances): List<Transaction>
     └── Uses max-heap/min-heap: push all net creditors and debtors,
          match largest debtor to largest creditor

Transaction
 ├── from: String
 ├── to: String
 └── amount: double
```

## Key Design Decisions

- Polymorphic Expense with strategy-like split methods
- Balance sheet tracks `Map<owedBy, Map<owesTo, amount>>` — bidirectional netting
- Debt simplification: compute net balance per user, then match largest debtor to largest creditor using heaps (O(n log n))
- Each expense updates the balance sheet atomically
- No double-entry bookkeeping — simpler than full accounting software

## Edge Cases

- Percentage expenses that don't sum to 100% → adjust proportionally or error
- Rounding errors in percentage splits → adjust largest share to make amounts add up
- User added to expense but not in group → should not happen (validate membership)
- User settles more than they owe → partial settlement allowed, remaining balance stays
- Group has no members → cannot add expense
- User leaves group → settle all outstanding balances first
- Multiple currencies → introduce Currency and exchange rates (optional for this scope)
