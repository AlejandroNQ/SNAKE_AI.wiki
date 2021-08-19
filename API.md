## The API:
SNAKE_AI uses a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) web API which can be accessed from anywhere, making it language independent.

## Structure:
Game data is handled as a [JSON](https://en.wikipedia.org/wiki/JSON) [object](https://en.wikipedia.org/wiki/Associative_array) according the following structure:
```
[L] games                                 │
 └─[C] (Game)                             │
    ├─[S] name                            │
    ├─[I] max_players                     │
    ├─[C] data                            │         DATA TYPE CHEATSHEET:
    │  ├─[I] height                       │
    │  ├─[I] width                        │         [L] -> Array (list)
    │  └─[L] board                        │         [C] -> Composite object (dict)
    │     └─[L]                           │         [S] -> String
    │        └─[I]                        │         [I] -> Integer
    ├─[L] players                         │         [B] -> Boolean
    │  └─[C] (Player)                     |
    │     ├─[I] id                        │
    │     ├─[I] x                         │
    │     ├─[I] y                         │
    │     ├─[B] alive                     │
    │     ├─[I] dir                       │
    │     ├─[I] prevdir                   │
    │     └─[I] score                     │
    └─[L] food                            │
       └─[C] (Food)                       │
          ├─[I] id                        │
          ├─[I] x                         │
          ├─[I] y                         │
          └─[I] value                     │
```

```python
{
  "name": "dummy",
  "max_players": 2,
  "data": {
    "game": {
      "height": 16,
      "width": 16,
      "board": [
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],
        [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]
      ]
    },
    "players": [],
    "food": [
      {
        "id": 0,
        "x": 6,
        "y": 6,
        "value": 1
      },
      {
        "id": 1,
        "x": 10,
        "y": 10,
        "value": 1
      }
    ]
  }
}
```

while most of these keys are pretty self-explanatory, there are some details worth mentioning:

### Board:

`game.board` is the main source of information about the game state in any given moment. It is an array of `game.height` arrays (python lists again) of length `game.width` integers which contains both the [food] and all the [snakes]. A typical board may look something like this:
```
                  actual int values                                 graphic representation (console GUI)

    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · · · · · · · · · · · · · · 
    0  0 -1  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · @ · · · · · · · · · · · · · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · · · · · · · · · · · · · · 
    0  0 28  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · + · · · · · · · · · · · · · 
    0  0 25 22 19  0  0  0  0  0  0  0  0  0  0  0          │         · · ╚═══╗ · · · · · · · · · · · 
    0  0  0  0 13  0  0  0  0  0  0  0  0  0  0  0          │         · · · · ║ · · · · · · · · · · · 
    0  0  0  0 10  0  0  0  0  0  0  0  0  0  0  0          │         · · · · ║ · · · · · · · · · · · 
    0  0  0  0  7  4  1  0  0  0  0  0  0  0  0  0          │         · · · · ╚═══╗ · · · · · · · · · 
   11 14  0  0  0  0  0  0  0  0  0  0  0  2  5  8          │        ───┐ · · · · · · · · · · · └──── 
    0 20  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · │ · · · · · · · · · · · · · · 
    0 23  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · + · · · · · · · · · · · · · · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · · · · · · · · · · · · · · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · · · · · · · · · · · · · · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · · · · · · · · · · · · · · 
    0  0  0 -1  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · @ · · · · · · · · · · · · 
    0  0  0  0  0  0  0  0  0  0  0  0  0  0  0  0          │         · · · · · · · · · · · · · · · · 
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

### Food:

### Players:

## Accessing data:
Different parts of the [data](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_messages) can be accessed using a standard [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) methods. In particular, only GET and PUT methods are accepted.

`base_url = 'https://alejandronq.pythonanywhere.com/'`

## Examples

### Python - 
#### GET
```Python
import requests as req
import json

base_url = 'https://alejandronq.pythonanywhere.com'

data = json.loads(req.get(base_url + '/data').text)                #retrieves the whole data dictionary
game = json.loads(req.get(base_url + '/data/game').text)           #retrieves just the data.game object
board = json.loads(req.get(base_url + '/data/game/board').text)    #retrieves just the data.game.board array

#NOT CURRENTLY SUPPORTED
player = json.loads(req.get(base_url + '/player').text)              #retrieves whichever player you have been assigned to
```

#### PUT
```Python
import requests as req
import json


req.put(base_url + "/player0/dir", data = json.dumps({'dir':player['dir']})) 
```

**NOTE:** Looking for any specific language not listed here? You can help expand this list















