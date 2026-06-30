# Library Management System

## Requirements

- Add, update, delete books and members
- Search books by title, author, ISBN, category
- Borrow / return books with due dates
- Calculate and collect fines for overdue returns
- Limit max books per member (e.g., 5)
- Reservation system — hold a book if all copies checked out
- Notify member when reserved book becomes available
- Librarian dashboard: overdue reports, issued books, member activity

## Core Classes

```
Library
 ├── catalog: Catalog
 ├── memberManager: MemberManager
 ├── transactionManager: TransactionManager
 └── notificationService: NotificationService

Book
 ├── isbn: String
 ├── title: String
 ├── author: String
 ├── category: Category
 └── copies: List<BookCopy>

BookCopy
 ├── barcode: String (unique)
 ├── status: BookStatus (available, borrowed, reserved, damaged)
 └── location: String (shelf number)

Catalog
 ├── searchByTitle(title): List<Book>
 ├── searchByAuthor(author): List<Book>
 └── searchByISBN(isbn): Book

Member
 ├── id: String
 ├── name: String
 ├── contact: Contact
 ├── borrowedBooks: List<Loan>
 ├── reservationQueue: Queue<Reservation>
 └── canBorrow(): boolean

Loan
 ├── bookCopy: BookCopy
 ├── member: Member
 ├── borrowDate: DateTime
 ├── dueDate: DateTime
 └── returnDate: DateTime (nullable)

Reservation
 ├── book: Book
 ├── member: Member
 ├── reservedAt: DateTime
 └── status: ReservationStatus (waiting, fulfilled, cancelled)

FineCalculator
 └── calculateFine(daysOverdue, bookType): double
```

## Key Design Decisions

- Book vs BookCopy distinction — a book has many copies, each with its own status
- Search delegated to Catalog with OOP-friendly filter methods (or pluggable search strategy)
- Reservation queue per book — first-come-first-served when a copy is returned
- Fine calculation strategy (different rates for reference books, children's books, etc.)
- Notification service (email/SMS) via Observer/Strategy

## Edge Cases

- Member tries to borrow when already at max limit → reject
- All copies borrowed → allow reservation, notify when available
- Book copy gets damaged → mark damaged, notify admin, offer next available copy or cancel reservation
- Fine payment during return → pay fine or block further borrowing until paid
- Multiple reservations for same book → FIFO fulfillment
- Member returns book late, pays fine, immediately borrows same book → allowed (no cool-down)
