### `input_assignment_tick(leaveVerb, maxPlayers, callbackFunction)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                                                                    |
|------------|--------------------------|-------------------------------------------------------------------------------------------|
|`leaveVerb` |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that lets a player leave the game or abort controller assignment|
|`maxPlayers`|integer                   |Number of players that are allowed to join the game|
|`callbackFunction`|function/method|Callback function that is executed when an assignment event is triggered. See below|

If `maxPlayers` is `1` then players cannot abort controller assignment.

`INPUT_ASSIGNMENT_STATE` has