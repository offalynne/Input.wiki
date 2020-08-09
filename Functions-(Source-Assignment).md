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

*Returns:* Boolean, indicating whether the player's [input source](Input-Sources) and/or [gamepad](https://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/controls/gamepad%20input/index.html) was changed this frame

|Name           |Datatype      |Purpose                                             |
|---------------|--------------|----------------------------------------------------|
|`[playerIndex]`|integer       |Player to target. If not specified, player 0 is used|