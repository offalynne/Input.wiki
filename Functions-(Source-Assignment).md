### `input_assignment_tick(minPlayers, maxPlayers, leaveVerb)`

*Returns:* Boolean, indicating whether a player attempted to abort controller assignment

|Name        |Datatype                  |Purpose                                                                                    |
|------------|--------------------------|-------------------------------------------------------------------------------------------|
|`minPlayers`|integer                   |Minimum number of players that are required to play the current game mode                  |
|`maxPlayers`|integer                   |Maximum number of players that are allowed to play the current game mode                   |
|`leaveVerb` |[verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that lets a player leave the game or abort controller assignment|

&nbsp;

&nbsp;

### `input_hotswap_tick([playerIndex])`

*Returns:* Boolean, indicating whether the player's [input source](Input-Sources) was changed this frame

|Name           |Datatype      |Purpose                                             |
|---------------|--------------|----------------------------------------------------|
|`[playerIndex]`|integer       |Player to target. If not specified, player 0 is used|