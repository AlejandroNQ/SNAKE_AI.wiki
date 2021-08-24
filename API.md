# The API:
SNAKE_AI uses a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) web API which can be accessed from anywhere, making it language independent.

## Structure:
Game data is handled as a [JSON](https://en.wikipedia.org/wiki/JSON) [object](https://en.wikipedia.org/wiki/Associative_array) according the following structure:
```
   API DATA STRUCTURE (JSON)
  [L] games                         │		DATA TYPE CHEATSHEET:
   └─[C] (Game)                     │
      ├─[S] name                    │		 [L] -> Array (list)
      ├─[I] max_players             │		 [C] -> Composite object (dict)
      ├─[I] max_food                │		 [S] -> String
      ├─[L] users                   │		 [I] -> Integer
      │  └─[S] (ip)                 │		 [B] -> Boolean
      └─[C] data                    │
         ├─[C] game                 │
         │  ├─[B] ongoing           │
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

while most of these keys are pretty self-explanatory, there are some details worth mentioning:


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















