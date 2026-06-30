# Elevator System

## Requirements

- Multiple elevators serving multiple floors
- Internal panel: floor buttons inside each elevator
- External panel: up/down buttons on each floor
- Elevator states: idle, moving up, moving down, door open, door closed
- Algorithm to assign nearest suitable elevator to a request
- Handle capacity (max weight / max persons)
- Emergency stop, alarm, fire override mode
- Door open/close with safety sensors (reopen if obstructed)

## Core Classes

```
ElevatorSystem (Singleton)
 ├── elevators: List<Elevator>
 ├── floorRequests: Map<Direction, Set<Integer>>
 └── assignElevator(Request): Elevator

Elevator
 ├── id: int
 ├── currentFloor: int
 ├── direction: Direction (idle, up, down)
 ├── doors: Door
 ├── state: ElevatorState
 ├── internalRequests: TreeSet<Integer>
 ├── capacity: int
 └── currentLoad: int

ElevatorState (interface)
 ├── handleRequest(elevator, floor)
 ├── move(elevator)
 ├── openDoor(elevator)
 └── closeDoor(elevator)
 ├── IdleState
 ├── MovingUpState
 ├── MovingDownState
 └── DoorOpenState

Door
 ├── state: DoorState (open, closed, opening, closing)
 ├── open()
 ├── close()
 └── isObstructed(): boolean

Request
 ├── floor: int
 ├── direction: Direction
 └── timestamp: DateTime

SchedulingStrategy (interface)
 └── assignElevator(elevators, request): Elevator
 ├── NearestElevatorStrategy
 ├── LeastBusyStrategy
 └── ScanStrategy

FloorDisplay
 ├── floorNumber: int
 ├── displays: Map<Direction, Int>
 └── update(elevators)
```

## Key Design Decisions

- State pattern for elevator behavior (idle/moving/door ops)
- Strategy pattern for scheduling algorithms
- Scan (LOOK) algorithm: elevator services requests in current direction, then reverses — better than FCFS
- TreeSet for internal requests (sorted, no duplicates)
- Observer pattern: FloorDisplay subscribes to elevator position updates

## Edge Cases

- All elevators at capacity → queue request, assign when one frees up
- Multiple requests on same floor and direction → batch into one stop
- Fire mode → all elevators go to ground floor, ignore requests, open doors
- Obstruction detected during door close → reverse, reopen, retry after timeout
- Power failure → emergency brakes, backup power to nearest floor and open doors
- Overloaded elevator → alarm, don't close doors, request some passengers to exit
