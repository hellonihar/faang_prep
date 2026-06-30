# Ride Sharing (Uber)

## Requirements

- Rider requests a ride with pickup/dropoff locations
- Driver accepts/rejects ride requests
- Match nearby available driver to rider
- Trip lifecycle: requested → accepted → started → completed → cancelled
- Fare calculation: base fare + distance × per_km_rate + time × per_min_rate + surge
- Surge pricing based on demand vs available drivers
- Rating system: rider rates driver, driver rates rider
- Payment processing (simplified)
- Ride history for both riders and drivers

## Core Classes

```
RideService
 ├── riders: Map<String, Rider>
 ├── drivers: Map<String, Driver>
 ├── trips: Map<String, Trip>
 ├── matchingEngine: MatchingEngine
 ├── pricingEngine: PricingEngine
 └── paymentService: PaymentService

Rider
 ├── id: String
 ├── name: String
 ├── contact: String
 ├── location: Location
 ├── rating: double
 └── paymentMethods: List<PaymentMethod>

Driver
 ├── id: String
 ├── name: String
 ├── contact: String
 ├── vehicle: Vehicle
 ├── location: Location
 ├── status: DriverStatus (available, busy, offline)
 ├── rating: double
 └── totalEarnings: double

Vehicle
 ├── licensePlate: String
 ├── model: String
 ├── capacity: int
 └── type: RideType (economy, premium, xl)

Trip
 ├── id: String
 ├── rider: Rider
 ├── driver: Driver (nullable)
 ├── pickup: Location
 ├── dropoff: Location
 ├── status: TripStatus (requested, accepted, started, completed, cancelled)
 ├── fare: double
 ├── startTime: DateTime
 ├── endTime: DateTime (nullable)
 └── cancellationReason: String (nullable)

MatchingEngine
 ├── radiusKm: double
 ├── findNearbyDrivers(location, rideType): List<Driver>
 └── matchRiderToDriver(rider, drivers): Driver
     └── Nearest driver with best rating (or round-robin)

PricingEngine
 ├── baseFare: double
 ├── perKmRate: Map<RideType, Double>
 ├── perMinRate: Map<RideType, Double>
 ├── calculateFare(distance, duration, rideType, demandMultiplier): double
 └── getSurgeMultiplier(location): double

TripState (interface)
 ├── accept(trip, driver)
 ├── start(trip)
 ├── complete(trip)
 └── cancel(trip, reason)
 ├── RequestedState
 ├── AcceptedState
 ├── InProgressState
 └── CompletedState
```

## Key Design Decisions

- State pattern for trip lifecycle management
- Matching engine uses spatial index (grid or quad-tree) for nearby driver lookup — not linear scan
- Surge pricing: track open requests vs available drivers in a region, apply multiplier
- Rating stored as aggregate (total score / count) updated on trip completion
- Fare calculated on trip completion (actual distance/time), estimated upfront for rider quote
- Driver accepts/rejects via push notification or polling

## Edge Cases

- No nearby drivers → rider notified, can wait or cancel
- Driver cancels after accepting → penalty, rematch rider
- Rider cancels after driver is en route → cancellation fee (if beyond grace period)
- GPS signal lost mid-trip → use last known location, estimate fare
- Surge pricing objection → rider shown multiplier upfront, must accept
- Rider and driver rate each other → both ratings hidden until both submitted
- Multiple ride requests sent to same driver → handle one at a time (optimistic lock on driver status)
