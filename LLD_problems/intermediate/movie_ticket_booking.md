# Movie Ticket Booking (BookMyShow)

## Requirements

- Browse movies by city, theater, language, genre
- View showtimes for a movie at a theater
- Select seats from a seat layout (screen layout)
- Seat types: Standard, Premium, Recliner (different prices)
- Reserve seats temporarily (10-minute hold during payment)
- Complete booking — confirm seats, generate ticket
- Cancel booking (refund policy)
- Concurrent booking prevention — two users cannot book same seat
- Admin: add movies, theaters, screens, shows

## Core Classes

```
BookingSystem
 ├── cities: Map<String, City>
 ├── movies: Map<String, Movie>
 ├── theaters: Map<String, Theater>
 ├── shows: Map<String, Show>
 └── bookingManager: BookingManager

City
 ├── name: String
 └── theaters: List<String>

Theater
 ├── id: String
 ├── name: String
 ├── location: Location
 └── screens: List<Screen>

Screen
 ├── id: String
 ├── name: String (Screen 1, Screen 2)
 ├── layout: SeatLayout
 └── shows: List<Show>

Movie
 ├── id: String
 ├── title: String
 ├── language: String
 ├── genre: String
 ├── duration: int (minutes)
 └── rating: double

Show
 ├── id: String
 ├── movie: Movie
 ├── screen: Screen
 ├── startTime: DateTime
 ├── endTime: DateTime
 ├── pricing: Map<SeatType, Double>
 └── seatManager: SeatManager

Seat
 ├── id: String
 ├── row: char
 ├── column: int
 ├── type: SeatType (standard, premium, recliner)
 ├── status: SeatStatus (available, reserved, booked)

SeatManager
 ├── seats: Map<String, Seat>
 ├── areSeatsAvailable(List<String>): boolean
 ├── reserveSeats(List<String>, userId, expiryTime): boolean  (10-min hold)
 ├── confirmBooking(List<String>): boolean
 └── releaseExpiredReservations()

Booking
 ├── id: String
 ├── user: User
 ├── show: Show
 ├── seats: List<Seat>
 ├── totalAmount: double
 ├── status: BookingStatus (pending, confirmed, cancelled)
 ├── createdAt: DateTime
 └── expiresAt: DateTime (for pending reservations)

Payment
 ├── id: String
 ├── booking: Booking
 ├── amount: double
 ├── method: PaymentMethod
 └── status: PaymentStatus (pending, success, failed)

SeatLockProvider (interface)
 ├── lockSeats(showId, seats, userId)
 ├── unlockSeats(showId, seats, userId)
 └── validateLock(showId, seatId, userId): boolean
 ├── InMemorySeatLockProvider
 └── RedisSeatLockProvider  (for distributed)
```

## Key Design Decisions

- Seat lock with expiry (10 min) — prevents double booking during payment
- Lock provider abstraction allows switching from in-memory to Redis
- SeatManager is the single source of truth for seat state per show
- Show has its own pricing per seat type (not per screen)
- Booking holds show + seats + user; payment is a separate transaction
- Scheduled job releases expired reservations (poller or TTL-based)

## Edge Cases

- Two users select overlapping seats → second user's lock fails, informed to pick different seats
- Payment timeout → release locks, seats become available again
- Payment fails after seat lock → release locks, notify user
- Seat map shows temporary reservations as "locked" (not available) to other users
- Bulk booking (10+ seats) → lock all or none (transactional)
- Cancellation after show started → partial refund or no refund based on policy
- Screen layout changes → show references current screen layout snapshot
