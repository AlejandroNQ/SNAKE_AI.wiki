# Game

A game is an instance of the class `Game` described below.

## Attributes
```
   [C] (Game)                     │
    ├─[S] name                    │		 [L] -> Array (list)
    ├─[I] max_players             │		 [C] -> Composite object (dict)
    ├─[I] max_food                │		 [S] -> String
    ├─[L] users                   │		 [I] -> Integer
    │  └─[S] (ip)                 │		 [B] -> Boolean
    └─[C] data                    │
       ├─[C] game                 │
       │  ├─[I] height            │
       │  ├─[I] width             │
       │  └─[L] board             │
       │     └─[L]                │
       │        └─[I]             │
       ├─[L] players              │
       │  └─[C] (Player)          │
       │     ├─[I] id             │
       │     ├─[I] x              │
       │     ├─[I] y              │
       │     ├─[B] alive          │
       │     ├─[I] dir            │
       │     ├─[I] prevdir        │
       │     └─[I] score          │
       └─[L] food                 │
          └─[C] (Food)            │
             ├─[I] id             │
             ├─[I] x              │
             ├─[I] y              │
             └─[I] value          │
```

Although most of these keys are pretty self-explanatory, there are a few worthy of further explanation:
### Board:
`game.board` is the main source of information about the game state at any given moment. It is an array of `game.height` arrays (python lists again) of length `game.width` integers which contains both the [food] and all the [snakes]. A typical board may look something like this:
```
                  actual int values                                 graphic representation (console GUI)

    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0 -1  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  @  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0 28  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  +  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0 25 22 19  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ╚═════╗  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0 13  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ║  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0 10  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ║  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0  7  4  1  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ╚═════╗  ·  ·  ·  ·  ·  ·  ·  ·  · 
   11 14  0  0  0  0  0  0  0  0  0  0  0  2  5  8          │        ────┐  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  └─────── 
    0 20  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  │  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0 23  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  +  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0 -1  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  @  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  · 
```
it's coded in the following way:
  * zeros are empty squares
  * negative numbers represent food with its magnitude being the value of each food item (higher values make snakes grow more). Although for now, the game only spawns food with value = 1.
  * positive values represent spaces taken by snakes according to the following criterion:
    * let `n` be the number of players in the current game (for the example above n=2) and let `p = players[i]` be the player with id = *i* for *i* in {0,...,n-1} (`p.id = i`). Then, `game.board[p.y][p.x]` (which corresponds to p's head) is calculated as:
```
    game.board[p.y][p.x] = (p.score - 1) * (n + 1) + (p.id + 1).
```
Thus, for any slot `game.board[i][j]` with a positive integer the following operations can be performed:
  * `game.board[i][j] % (n + 1) - 1` returns the id of the player to whom it belongs.
  * `game.board[i][j] / (n + 1) + 1` returns the distance from the tail (the tail being 1 and the head being `p.score`)

For any given player, all slots in its snake are [congruent](https://en.wikipedia.org/wiki/Modular_arithmetic#Congruence) [modulo](https://en.wikipedia.org/wiki/Modular_arithmetic) n to its `id` plus one (in the example: player 0 is shown as ╚═╗ on the right and player 1 as └─┐)



## Methods
While all of these methods can be accessed via web, most of them are intended to be used exclusively through the [Client GUI](https://github.com/AlejandroNQ/SNAKE_AI/wiki/Client-APP)

### `/game/list`
*GET only.*

Will return a JSON list containing all active games following this structure:
```
  [L]
   └─[C]
      ├─[S] name
      ├─[I] max_players
      └─[I] current_players
```
This is important since all games are identified by name.

#### Example
If there is only one active game with name "dummy" at capacity (1/2) the request would return:
```python
[
    {
        "name": "dummy",
        "max_players": 2,
        "current_players": 1
    }
]
```
### `/game/new/<name>/<max_players>`
*GET only.*

Will create a new instance of `Game` in `games` with name `<name>` with `<max_players>` player slots available. Will return an error if the name is already taken. However, on success, it will return a link to [join](https://github.com/AlejandroNQ/SNAKE_AI/wiki/Game#gamejoinname) the newly created game.

### `/game/remove/<name>`
*GET only. Admin only.*

Used internally to delete a game after it's finished. Will return error if called without [authorization](https://github.com/AlejandroNQ/SNAKE_AI/wiki/Authorized-users).

### `/game/join/<name>`
*GET only.*

Will include you in the selected game and notify internally that you are now part of it. Once you are part of a game

### `/game/leave`
*GET only.*

Automatically leaves whatever game you are on. Will return error if you are no part of any game.

### `/game/<name>/<path>`
#### GET
Returns the attribute pointed by `<path>`, which can contain any number of slashes `/` to separate keys or indices to navigate as deep as desired.

##### Examples
`/game/dummy/data/players/0` will return
```
{
    "id": 0,
    "x": 3,
    "y": 3,
    "dir": 4,
    "prevdir": 4,
    "score": 4,
    "alive": true
}
```
`/game/dummy/data/players/0/score` will return `4`

`/game/dummy/data/game/board/1` will return `[0, 0, 0, 0, 0, 0, 0, 0]`

#### PUT
Allows [authorized users](https://github.com/AlejandroNQ/SNAKE_AI/wiki/Authorized-users) to update any attribute in the game `name` given its path.

