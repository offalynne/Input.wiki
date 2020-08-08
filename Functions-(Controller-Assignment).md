### `input_assignment_tick(leaveVerb, maxPlayers)`

*Returns:* Integer, a value from enum `INPUT_ASSIGNMENT_STATE` (see below)

|Name        |Datatype                  |Purpose                                                                                    |
|------------|--------------------------|-------------------------------------------------------------------------------------------|
|`leaveVerb` |[Verb](Verbs-and-Variants)|[Verb](Verbs-and-Variants) that lets a player leave the game or abort controller assignment|
|`maxPlayers`|integer                   |Number of players that are allowed to join the game|

If `maxPlayers` is `1` then players cannot abort controller assignment.