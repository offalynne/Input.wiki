### `input_assignment_tick(leaveVerb, maxPlayers, abortFunction)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                                                                    |
|------------|--------------------------|-------------------------------------------------------------------------------------------|
|`leaveVerb` |[verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that lets a player leave the game or abort controller assignment|
|`maxPlayers`|integer                   |Number of players that are allowed to join the game|
|`abortFunction`|function/method|Callback function that is executed when a player tries to abort controller assignment (tries to leave with zero players connected)|

If `maxPlayers` is `1` then players cannot abort controller assignment.

&nbsp;

&nbsp;

### `input_hotswap([playerIndex])`

*Returns:* Boolean, indicating whether the player's [input source](Input-Sources) was changed this frame

|Name           |Datatype      |Purpose                                             |
|---------------|--------------|----------------------------------------------------|
|`[playerIndex]`|integer       |Player to target. If not specified, player 0 is used|