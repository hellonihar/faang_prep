# Snake and Ladder

## Requirements

- Board with 100 cells (1–100)
- Snakes: head (higher cell) → tail (lower cell)
- Ladders: start (lower cell) → end (higher cell)
- 1–4 players, each with a unique color/token
- Players roll a 6-sided die; token moves forward by roll
- Landing on snake head → slide down to tail
- Landing on ladder start → climb up to end
- First to reach exactly cell 100 wins
- If roll overshoots 100, stay in place
- Multiple players can occupy the same cell

## Core Classes

```
Game
 ├── board: Board
 ├── players: List<Player>
 ├── dice: Dice
 ├── turnManager: TurnManager
 └── status: GameStatus (inProgress, completed)

Board
 ├── cells: List<Cell>  (size 101, index 0 unused)
 ├── snakes: Map<Integer, Integer>  (head → tail)
 └── ladders: Map<Integer, Integer>  (start → end)

Cell
 ├── number: int
 ├── snakeEnd: int?  (if cell is a snake head)
 ├── ladderEnd: int? (if cell is a ladder start)
 └── getNextPosition(): int  (returns snakeEnd/ladderEnd or number)

Player
 ├── id: String
 ├── name: String
 ├── token: TokenColor
 ├── position: int (1–100)
 └── isWinner: boolean

Dice
 └── roll(): int  (1–6)

TurnManager
 ├── currentPlayerIndex: int
 ├── players: List<Player>
 ├── nextTurn(): Player
 └── hasWinner(): boolean

SnakesAndLaddersBuilder
 ├── setBoardSize(100)
 ├── addSnake(head, tail)
 ├── addLadder(start, end)
 ├── addPlayer(name, color)
 └── build(): Game
```

## Key Design Decisions

- Board cells store snake/ladder mappings directly — O(1) lookup on landing
- Snakes and ladders validated: head > tail, start < end, no chaining
- Builder pattern for game configuration
- TurnManager handles round-robin turn order
- Exact-reach-100 rule prevents overshoot wins

## Edge Cases

- Snake head on ladder start or vice versa → resolve based on board config order
- Multiple snakes on same path → a snake tail could be a ladder start (same cell)
- Player rolls 6 three times in a row → some variants have penalty (not implemented here)
- All players except one eliminated → remaining player wins by default
- Infinite loop check: if a snake tail connects to a ladder that goes back to the same snake → detect and prevent
- Position tracking: cell 0 is start (before first roll), cell 1–100 is board
