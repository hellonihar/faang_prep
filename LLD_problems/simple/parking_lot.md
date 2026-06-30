# Parking Lot System

## Requirements

- Multiple floors, each with multiple parking spots
- Different spot types: Compact, Large, Handicapped, Motorcycle, Electric (with charging)
- Track spot availability per type and floor
- Assign nearest available spot on entry
- Calculate fees on exit (hourly/daily rates vary by spot type)
- Support prepaid booking and hourly billing
- Handle multiple entry/exit gates

## Core Classes

```
ParkingLot
 ├── floors: List<ParkingFloor>
 ├── entryGates: List<EntryGate>
 ├── exitGates: List<ExitGate>
 └── ticketManager: TicketManager

ParkingFloor
 ├── floorNumber: int
 ├── spots: Map<SpotType, Queue<ParkingSpot>>
 └── displayBoard: DisplayBoard

ParkingSpot
 ├── id: String
 ├── spotType: SpotType
 ├── floor: int
 ├── isAvailable: boolean
 └── vehicle: Vehicle (nullable)

Ticket
 ├── id: String
 ├── spot: ParkingSpot
 ├── vehicle: Vehicle
 ├── entryTime: DateTime
 └── exitTime: DateTime (nullable)

Vehicle (abstract)
 ├── licensePlate: String
 └── spotType: SpotType
 ├── Car extends Vehicle
 ├── Bike extends Vehicle
 ├── Truck extends Vehicle

PricingStrategy (interface)
 └── calculateCost(Ticket, duration): double
 ├── HourlyPricing implements PricingStrategy
 └── DailyPricing implements PricingStrategy
```

## Key Design Decisions

- Strategy pattern for pricing (different spot types, peak/off-peak)
- Spot assignment: maintain a queue per spot type per floor for O(1) nearest-spot assignment
- Floor-based display boards update via Observer pattern
- ParkingLot acts as a Facade to entry/exit gates
- Ticket contains all info needed for billing — no separate customer table needed
- Concurrency: synchronize spot allocation across gates

## Edge Cases

- All spots of requested type full → show nearest available alternative type (e.g., compact car in large spot)
- Electric vehicle without available charging spot → offer regular spot + waitlist
- Lost ticket → bill from start of day or max daily rate
- Vehicle leaves after free grace period expired → no charge
- Multiple gates trying to assign same spot concurrently → CAS or synchronized block
