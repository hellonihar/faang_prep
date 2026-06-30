# Hotel Booking System

## Requirements

- Browse rooms by type, price, availability
- Book room for date range — check availability before confirming
- Cancel booking (refund policy varies by rate plan)
- Room types: Single, Double, Suite, Deluxe
- Different rate plans: Non-Refundable (lower rate), Flexible (higher rate)
- Guest check-in / check-out
- Housekeeping and maintenance tracking
- Search with filters: dates, room type, max price, amenities

## Core Classes

```
Hotel
 ├── rooms: List<Room>
 ├── reservationManager: ReservationManager
 ├── pricingEngine: PricingEngine
 └── searchEngine: SearchEngine

Room
 ├── id: String
 ├── roomType: RoomType
 ├── floor: int
 ├── pricePerNight: double
 ├── amenities: List<Amenity>
 ├── status: RoomStatus (available, occupied, maintenance, cleaning)
 └── capacity: int

RoomType (enum): SINGLE, DOUBLE, SUITE, DELUXE
RoomStatus (enum): AVAILABLE, OCCUPIED, MAINTENANCE, CLEANING

Guest
 ├── id: String
 ├── name: String
 ├── contact: Contact
 ├── paymentMethod: PaymentMethod
 └── loyaltyPoints: int

Reservation
 ├── id: String
 ├── guest: Guest
 ├── room: Room
 ├── checkIn: LocalDate
 ├── checkOut: LocalDate
 ├── status: ReservationStatus (confirmed, checkedIn, checkedOut, cancelled)
 ├── totalAmount: double
 ├── ratePlan: RatePlan
 └── created: DateTime

RatePlan (interface)
 ├── getBasePrice(room, season): double
 ├── getCancellationRefund(total, daysBeforeCheckin): double
 └── getModificationPolicy(): String
 ├── NonRefundableRate
 └── FlexibleRate

PricingEngine
 ├── basePrice(room)
 ├── seasonalMultiplier(date)
 ├── weekendMultiplier(date)
 └── calculateTotal(room, checkIn, checkOut, ratePlan): double

AvailabilityService
 ├── isAvailable(room, checkIn, checkOut): boolean
 ├── getAvailableRooms(RoomType, checkIn, checkOut): List<Room>
 └── blockRoom(room, checkIn, checkOut): boolean
```

## Key Design Decisions

- Aggregates room availability over time, not per-night slots (cleaner for date-range queries)
- Reservation holds a reference to a specific room — no overbooking
- Rate Plan strategy pattern: each plan defines pricing and refund rules
- Search engine filters rooms by type, price range, dates, amenities
- Status workflow: Confirmed → CheckedIn → CheckedOut or Cancelled
- Cancellation refund calculated by rate plan (Flexible = full refund up to 24h before, NonRefundable = 0%)

## Edge Cases

- Double booking prevention — check availability + book in same transaction (pessimistic/optimistic lock)
- Guest no-show → auto-cancel after 24h, charge first night
- Early check-in / late check-out → charge half-day or proportional rate
- Overlapping maintenance schedule → don't book when maintenance is scheduled
- Group booking → multiple rooms for same guest under one reservation group
- Seasonal pricing (peak season markup) → handled by PricingEngine multipliers
- Partial cancellation of multi-night stay → recalculate remaining nights based on rate plan
